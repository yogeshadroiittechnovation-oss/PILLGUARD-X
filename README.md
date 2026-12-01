 PILLGUARD-X
IoT-based Smart Medicine Dispenser using ESP32, servo motors, IR sensors, RTC and Bluetooth. Enables automatic tablet dispensing, medication reminders, patient intake detection, and real-time stock monitoring through an Android app built with MIT App Inventor.

PROGRAMM ;
from machine import Pin, PWM, I2C, UART
import time


bt = UART(2, baudrate=9600, tx=17, rx=16)


i2c = I2C(0, scl=Pin(22), sda=Pin(21))


servo_pins = [13, 12, 14]
servos = []

for pin in servo_pins:
    motor = PWM(Pin(pin), freq=50)
    servos.append(motor)


ir = Pin(27, Pin.IN)
buzzer = Pin(26, Pin.OUT)



slots = [
    {"name": "", "count": 0, "hour": -1,
     "minute": -1, "last": None},
    {"name": "", "count": 0, "hour": -1,
     "minute": -1, "last": None},
    {"name": "", "count": 0, "hour": -1,
     "minute": -1, "last": None}
]

LOW_STOCK = 5
buffer = ""



def bcd_to_dec(value):
    return (value // 16) * 10 + (value % 16)

def get_rtc_time():
    data = i2c.readfrom_mem(0x68, 0x00, 7)

    second = bcd_to_dec(data[0] & 0x7F)
    minute = bcd_to_dec(data[1] & 0x7F)
    hour = bcd_to_dec(data[2] & 0x3F)

    day = bcd_to_dec(data[4])
    month = bcd_to_dec(data[5] & 0x1F)
    year = bcd_to_dec(data[6]) + 2000

    return year, month, day, hour, minute, second



def servo_angle(servo, angle):
    duty = int(1638 + (angle / 180) * 6553)
    servo.duty_u16(duty)

def dispense(slot):
    print("Dispensing:", slots[slot]["name"])

    buzzer.on()
    time.sleep(1)
    buzzer.off()


    servo_angle(servos[slot], 90)
    time.sleep(1)

  
    servo_angle(servos[slot], 0)

    print("Waiting for tablet removal...")

   
    start = time.ticks_ms()

    while time.ticks_diff(time.ticks_ms(), start) < 30000:

      
        if ir.value() == 0:
            return True

        time.sleep_ms(50)

    return False



def notify(message):
    bt.write((message + ";").encode())
    print(message)



def receive_data(data):

    try:
        parts = data.split(",")

        slot_number = int(parts[0][1:]) - 1

        if slot_number not in range(3):
            raise ValueError("Invalid slot")

        name = parts[1].strip()
        count = int(parts[2])
        hour = int(parts[3])
        minute = int(parts[4])

        if not name or count < 0:
            raise ValueError("Invalid medicine details")

        if not (0 <= hour <= 23 and 0 <= minute <= 59):
            raise ValueError("Invalid time")

        slots[slot_number]["name"] = name
        slots[slot_number]["count"] = count
        slots[slot_number]["hour"] = hour
        slots[slot_number]["minute"] = minute
        slots[slot_number]["last"] = None

        notify("SAVED," + str(slot_number + 1))

        notify("STOCK," + str(slot_number + 1)
               + "," + str(count))

        print("Medicine configuration saved")

    except (ValueError, IndexError):
        notify("ERROR,INVALID_DATA")



def check_schedule():

    try:
        year, month, day, hour, minute, second = get_rtc_time()
        today = (year, month, day)

        for i in range(3):

            medicine = slots[i]

            if medicine["count"] <= 0:
                continue

            if (hour == medicine["hour"] and
                minute == medicine["minute"] and
                medicine["last"] != today):

                medicine["last"] = today

                notify("ALERT," + str(i + 1))

                success = dispense(i)

                if success:
                    medicine["count"] -= 1

                    notify("TAKEN," + str(i + 1))

                    notify("STOCK," + str(i + 1)
                           + "," + str(medicine["count"]))

                    if medicine["count"] <= LOW_STOCK:
                        notify("LOW," + str(i + 1)
                               + "," + str(medicine["count"]))

                else:
                    notify("MISSED," + str(i + 1))

    except OSError:
        print("RTC communication error")



print("SMART MEDICINE DISPENSER")
print("System Initializing...")


for servo in servos:
    servo_angle(servo, 0)

buzzer.off()

print("System Ready")
notify("SYSTEM_READY")

while True:

  
    if bt.any():

        received = bt.read()

        if received:
            buffer += received.decode(errors="ignore")

            while ";" in buffer:
                message, buffer = buffer.split(";", 1)

                if message:
                    receive_data(message)

    
    check_schedule()

    time.sleep_ms(200)

