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


# 🚀 PILLGUARD X – Smart Medicine Dispenser

### An IoT-Based Intelligent Medication Management System

![Project](https://img.shields.io/badge/Project-IoT%20Based-blue)
![Platform](https://img.shields.io/badge/Platform-ESP32-green)
![Language](https://img.shields.io/badge/Language-MicroPython-yellow)
![Application](https://img.shields.io/badge/App-MIT%20App%20Inventor-orange)
![Status](https://img.shields.io/badge/Status-In%20Development-purple)

---

## 📌 Project Overview

PILLGUARD X is an IoT-based Smart Medicine Dispenser designed to support elderly people, patients and individuals who require regular medication.

The system uses an ESP32 microcontroller as its central processing unit to automate medicine dispensing, monitor tablet removal and manage medication schedules.

An Android application developed using MIT App Inventor allows caretakers to configure three independent medicine slots by entering medicine names, tablet quantities and scheduled timings through Bluetooth communication.

The system provides medication reminders, tablet-taking confirmation and medicine stock updates to improve medication adherence and reduce the possibility of missed doses.

---

## 🎯 Objectives

- Automate medicine dispensing using servo motors.
- Provide timely medication reminders.
- Detect tablet removal using IR sensors.
- Monitor remaining tablet quantities.
- Allow caretakers to configure medicine schedules through a mobile application.
- Establish wireless communication between ESP32 and Android.
- Improve medication management for elderly people.

---

## ✨ Key Features

### 1. Three-Slot Medicine Management
- Supports three independent medicine storage slots.
- Caretakers can configure medicine names, quantities and timings.
- Each slot maintains its own medication schedule.

### 2. Automatic Medicine Dispensing
- Servo motors control the medicine dispensing mechanism.
- The corresponding slot operates according to the programmed schedule.

### 3. Medicine Reminder System
- RTC module maintains accurate time.
- Buzzer alerts patients when medication is due.

### 4. Tablet-Taking Detection
- IR sensor detects tablet removal from the pickup area.
- ESP32 processes the sensor input to identify confirmed removal.

### 5. Caretaker Notifications
- Medicine should be taken alert.
- Medicine taken confirmation.
- Remaining medicine stock updates.
- Low-stock alerts (planned enhancement).

### 6. Bluetooth Communication
- Connects ESP32 with an Android application.
- Enables wireless medicine configuration.
- Transfers medication status to the caretaker.

---

## 🔧 Hardware Requirements

| Component | Purpose |
|---|---|
| ESP32 | Main controller |
| Servo Motors (3) | Medicine dispensing |
| IR Sensor | Tablet removal detection |
| DS3231 RTC | Time scheduling |
| Buzzer | Medication reminder |
| HC-05 Bluetooth Module (if using MicroPython) | Bluetooth Classic communication |
| Power Supply | Hardware power |
| Medicine Storage | Three tablet compartments |

---

## 💻 Software Requirements

| Software | Purpose |
|---|---|
| Arduino IDE / MicroPython | ESP32 programming |
| MIT App Inventor | Android application development |
| Bluetooth | Wireless communication |
| Embedded C++ / Python | Controller programming |

**Note:** Bluetooth implementation depends on the selected ESP32 firmware. MIT App Inventor BluetoothClient uses Bluetooth Classic SPP. For MicroPython, an HC-05 module can provide this connection.

---

## ⚙️ Working Principle

1. The caretaker opens the Android application.
2. The application connects to ESP32 through Bluetooth.
3. The caretaker enters the medicine name, tablet quantity and dosage time for each slot.
4. ESP32 receives and stores the configuration.
5. The RTC continuously provides the current time.
6. When the scheduled time arrives, the buzzer alerts the patient.
7. The corresponding servo motor operates to dispense the medicine.
8. The IR sensor checks whether the tablet has been removed.
9. ESP32 updates the medicine stock after confirmed removal.
10. The caretaker receives the updated medicine status through Bluetooth.

---

## 📱 Android Application – MIT App Inventor

The mobile application provides a simple interface for caretakers.

### Application Functions

- Bluetooth device connection.
- Medicine name configuration.
- Tablet quantity configuration.
- Medication time selection.
- Three-slot medicine management.
- Medicine-taking status display.
- Remaining stock monitoring.

### Bluetooth Communication Format

Example configuration message:

```text
S1,Paracetamol,30,9,30;
S2,VitaminC,30,13,00;
S3,Aspirin,30,21,00;
```

Message structure:

```text
Slot,Medicine_Name,Quantity,Hour,Minute;
```

---

## 📊 System Architecture

```text
       CARETAKER
           |
           v
    ANDROID APPLICATION
      (MIT App Inventor)
           |
           v
    BLUETOOTH COMMUNICATION
           |
           v
          ESP32
           |
     +-----+------+
     |     |      |
     v     v      v
    RTC  BUZZER  SERVO
                 MOTORS
                   |
                   v
             MEDICINE SLOTS
                   |
                   v
               IR SENSOR
                   |
                   v
             ESP32 PROCESSING
                   |
                   v
          STOCK UPDATE / STATUS
                   |
                   v
           CARETAKER APP
```

---

## 🔔 Notification System

| Event | System Response |
|---|---|
| Scheduled medicine time | Buzzer alert |
| Tablet removed | Medicine taken notification |
| Tablet not removed | Missed-dose notification |
| Remaining stock low | Low-stock notification |
| New medicine configuration | Configuration confirmation |

---

## 🚀 Future Enhancements

- Load-cell integration for weight-based tablet stock verification.
- AI-based medication adherence analysis.
- Wi-Fi connectivity for remote monitoring.
- Cloud-based medicine history.
- Medicine expiry-date monitoring.
- Missed-dose escalation to emergency contacts.
- Improved dispensing mechanism for accurate single-tablet delivery.

---

## 🌍 Applications

- Elderly care centres.
- Home healthcare systems.
- Hospitals and clinics.
- Patients with chronic medication schedules.
- Assisted living facilities.
- Remote patient monitoring.

---

## 💡 Innovation

PILLGUARD X combines embedded systems, IoT, automation and mobile application technology to create an intelligent medication management solution.

Its primary innovation is the integration of automatic dispensing, tablet-removal confirmation, scheduled reminders and caretaker communication in a compact three-slot system.

---

 👨‍💻 Project Information

**Project Name:** PILLGUARD X

**Domain:** IoT | Embedded Systems | Healthcare Automation

**Controller:** ESP32

**Mobile Application:** MIT App Inventor

**Communication:** Bluetooth

**Programming:** MicroPython / Embedded C++

**Project Type:** Engineering / Innovation Project

---

## 🤝 Contributions

Suggestions, improvements and innovative ideas are welcome!

Feel free to explore this repository and contribute to making medication management smarter and safer.

---

## ⭐ Support

If you find this project interesting, consider giving this repository a ⭐ on GitHub!

### Making Medication Smarter. Making Healthcare Safer. 🚀

**PILLGUARD X – Your Smart Medication Guardian.**




    

