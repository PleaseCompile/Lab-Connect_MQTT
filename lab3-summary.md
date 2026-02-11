# Lab 3: MQTT Connect - PIR Sensor (Week 9)

## 📋 วัตถุประสงค์ (Objectives)

- เข้าใจหลักการทำงานของ **PIR Sensor** (Passive Infrared Motion Sensor)
- ประยุกต์ใช้หลักการจาก Lab 2 (IR Sensor) มาใช้กับ PIR Sensor
- เชื่อมต่อ PIR Sensor กับ ESP32 ผ่าน MQTT Protocol
- แสดงผลทั้งบน **LED (ESP32)**, **App มือถือ** และ **Buzzer (เสียงเตือน)**

---

## 🔧 อุปกรณ์ที่ต้องใช้ (Hardware)

| อุปกรณ์ | รายละเอียด |
|---------|-----------|
| ESP32 Development Board | ไมโครคอนโทรลเลอร์หลัก |
| **HC-SR501 PIR Motion Sensor** | เซนเซอร์ตรวจจับการเคลื่อนไหว (อินฟราเรดแบบ Passive) |
| LED | ไฟ LED แสดงสถานะ (ON/OFF) |
| Buzzer | ส่งเสียงเตือนเมื่อตรวจจับการเคลื่อนไหว |
| Breadboard | แผงต่อวงจร |
| Jumper Wires | สายไฟเชื่อมต่อ |

## 💻 ซอฟต์แวร์ที่ต้องใช้ (Software)

- **Thonny IDE** - สำหรับเขียนโค้ด MicroPython
- **IoT MQTT Panel** - แอปมือถือสำหรับแสดงผล (Subscriber)
- **MQTT Broker** - `broker.hivemq.com` (พอร์ต 1883)

---

## 📡 PIR Sensor คืออะไร?

### ⚡ ข้อมูลทั่วไป
**HC-SR501 PIR Motion Sensor** คือโมดูลเซนเซอร์ตรวจจับการเคลื่อนไหวแบบ **Passive Infrared (อินฟราเรดเชิงรับ)**

### 🔬 หลักการทำงาน
- **ตรวจจับการเปลี่ยนแปลงของรังสีอินฟราเรด (ความร้อน)** จากร่างกายมนุษย์หรือสัตว์
- ไม่ได้ยิงแสงออกไปเหมือน IR Sensor → เป็นแบบ **"Passive"** (รับอย่างเดียว)
- ใช้ **Fresnel Lens** (เลนส์เฟรสเนล) รวมแสง IR จากพื้นที่กว้างลงสู่ตัวเซนเซอร์
- เมื่อมี **แหล่งความร้อนเคลื่อนที่** (Heat Source Movement) ผ่านหน้าเซนเซอร์ → สร้างสัญญาณ Output

### 📊 สเปคสำคัญ HC-SR501

| คุณสมบัติ | ค่า |
|----------|-----|
| **ระยะตรวจจับ** | ปรับได้ 3 - 7 เมตร |
| **มุมตรวจจับ** | < 140° (รัศมีกว้าง) |
| **เวลาหน่วง (Delay Time)** | ปรับได้ 3 วินาที ถึง 5 นาที |
| **เอาต์พุต** | สัญญาณดิจิทัล 3.3V (**HIGH** เมื่อตรวจพบ, **LOW** เมื่อไม่พบ) |
| **แรงดันไฟเลี้ยง** | DC 4.5V - 20V (นิยมใช้ **5V**) |
| **ประเภท** | Passive Infrared (ไม่ปล่อยแสง) |

> ⚠️ **ข้อสังเกตสำคัญ:** PIR Sensor เป็น **Active HIGH** (ส่ง HIGH เมื่อเจอการเคลื่อนไหว) — ต่างจาก IR Sensor ที่เป็น Active LOW

---

## 🔩 ส่วนประกอบของ HC-SR501

```
┌─────────────────────────────────────────┐
│           Fresnel Lens (โดมขาว)          │  ← รวมแสง IR จากพื้นที่กว้าง
├─────────────────────────────────────────┤
│  ┌──────────┐        ┌──────────┐       │
│  │ Time Delay│       │Sensitivity│      │  ← Potentiometer 2 ตัว
│  │  Adjust   │       │  Adjust   │      │
│  │ (3s-5min) │       │ (3-7m)    │      │
│  └──────────┘        └──────────┘       │
│                                         │
│         [Signal Processing IC]          │  ← ชิปประมวลผลสัญญาณ
│                                         │
│    VCC        Output        GND         │  ← พินเชื่อมต่อ 3 ขา
└─────────────────────────────────────────┘
```

### Potentiometer (ตัวต้านทานปรับค่าได้) 2 ตัว:

| Potentiometer | หน้าที่ | ช่วงปรับ |
|--------------|---------|---------|
| **Time Delay Adjust** | ปรับเวลาที่ Output ค้าง HIGH หลังตรวจจับ | 3 วินาที ถึง 5 นาที |
| **Sensitivity Adjust** | ปรับระยะตรวจจับ | 3 เมตร ถึง 7 เมตร |

---

## 🔌 การต่อวงจร (Wiring)

### PIR Sensor → ESP32

| PIR Sensor Pin | ESP32 Pin | หมายเหตุ |
|---------------|-----------|---------|
| **VCC** | **5V (VIN)** | ⚠️ PIR ต้องการ 5V (ไม่เหมือน IR ที่ใช้ 3.3V ได้) |
| **GND** | **GND** | กราวด์ |
| **OUT** | **GPIO 23** | สัญญาณ Digital Output |

### LED → ESP32

| LED Pin | ESP32 Pin |
|---------|-----------|
| ขายาว (Anode +) | GPIO (เลือกขาที่ต้องการ เช่น GPIO 2) |
| ขาสั้น (Cathode -) | GND (ผ่านตัวต้านทาน 220Ω) |

### Buzzer → ESP32

| Buzzer Pin | ESP32 Pin |
|-----------|-----------|
| + (ขายาว) | GPIO (เลือกขาที่ต้องการ เช่น GPIO 4) |
| - (ขาสั้น) | GND |

---

## ⚙️ หลักการทำงาน (Flow)

```
คนเดินผ่าน → PIR ตรวจจับความร้อน → Output HIGH
                                        ↓
                            ESP32 อ่านค่า GPIO 23
                                        ↓
                        ┌───────────────┼───────────────┐
                        ↓               ↓               ↓
                  LED สว่าง      Buzzer ดัง      MQTT Publish "ON"
                                                        ↓
                                                  MQTT Broker
                                                        ↓
                                              IoT MQTT Panel App
                                              (แสดงผลบนมือถือ)
```

---

## 🐍 โค้ด MicroPython (main.py) - ประยุกต์จาก Lab 2

Lab 3 ใช้หลักการเดียวกับ Lab 2 แต่เปลี่ยนจาก **IR Sensor → PIR Sensor** และเพิ่ม **LED + Buzzer**

```python
from machine import Pin
from umqtt.simple import MQTTClient
import network
import time

# ==================== ตั้งค่า WiFi ====================
SSID = "YOUR_WIFI_SSID"
PASSWORD = "YOUR_WIFI_PASSWORD"

# ==================== ตั้งค่า MQTT ====================
MQTT_BROKER = "broker.hivemq.com"
MQTT_PORT = 1883
CLIENT_ID = "esp32_pir_sensor"
MQTT_TOPIC = "myhouse/sensor/pir_check"

# ==================== ตั้งค่า Pin ====================
PIR_PIN = 23    # PIR Sensor Output
LED_PIN = 2     # LED แสดงสถานะ (Built-in LED หรือ External)
BUZZER_PIN = 4  # Buzzer เสียงเตือน

# ==================== เชื่อมต่อ WiFi ====================
def connect_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print("Connecting to WiFi...")
        wlan.connect(SSID, PASSWORD)
        while not wlan.isconnected():
            time.sleep(1)
    print("WiFi Connected:", wlan.ifconfig())

# ==================== เชื่อมต่อ MQTT ====================
def connect_mqtt():
    client = MQTTClient(CLIENT_ID, MQTT_BROKER, port=MQTT_PORT)
    client.connect()
    print("Connected to MQTT Broker")
    return client

# ==================== Main ====================
connect_wifi()
client = connect_mqtt()

# กำหนด Pin
pir_sensor = Pin(PIR_PIN, Pin.IN)
led = Pin(LED_PIN, Pin.OUT)
buzzer = Pin(BUZZER_PIN, Pin.OUT)

last_state = -1  # สถานะก่อนหน้า

print("PIR Sensor Ready! Waiting for motion...")

while True:
    current_state = pir_sensor.value()
    
    # ส่งข้อมูลเฉพาะเมื่อสถานะเปลี่ยน (State Change Detection)
    if current_state != last_state:
        if current_state == 1:  # ⚠️ PIR = Active HIGH (1 = เจอการเคลื่อนไหว)
            led.value(1)        # เปิด LED
            buzzer.value(1)     # เปิด Buzzer
            client.publish(MQTT_TOPIC, "ON")
            print("🚨 Motion Detected! LED ON, Buzzer ON, MQTT: ON")
        else:                   # 0 = ไม่เจอการเคลื่อนไหว
            led.value(0)        # ปิด LED
            buzzer.value(0)     # ปิด Buzzer
            client.publish(MQTT_TOPIC, "OFF")
            print("✅ No Motion. LED OFF, Buzzer OFF, MQTT: OFF")
        last_state = current_state
    
    time.sleep(0.1)  # ตรวจสอบทุก 0.1 วินาที
```

### 🔑 จุดสำคัญที่ต่างจาก Lab 2:

| รายการ | Lab 2 (IR Sensor) | Lab 3 (PIR Sensor) |
|--------|-------------------|---------------------|
| **Logic** | Active **LOW** (`0` = เจอ) | Active **HIGH** (`1` = เจอ) |
| **ไฟเลี้ยง** | 3.3V | **5V** (VIN) |
| **Output เพิ่ม** | ไม่มี | **LED + Buzzer** |
| **ตรวจจับ** | วัตถุทุกชนิด (สะท้อน IR) | **ความร้อน/การเคลื่อนไหว** (คน/สัตว์) |
| **Topic** | `myhouse/sensor/ir_check` | `myhouse/sensor/pir_check` |
| **ระยะ** | ใกล้มาก (cm) | **3-7 เมตร** |

---

## 📱 ตั้งค่าแอป IoT MQTT Panel

### ขั้นตอน:
1. เปิดแอป IoT MQTT Panel
2. เข้า Connection เดิม (Broker: `broker.hivemq.com`)
3. กดเพิ่ม Panel → เลือกชนิด **LED / Bulb / Light**
4. ตั้งค่า:

| ค่า | รายละเอียด |
|-----|-----------|
| **Name** | PIR Status (ตั้งชื่อตามต้องการ) |
| **Topic** | `myhouse/sensor/pir_check` (ต้องตรงกับ `MQTT_TOPIC` ในโค้ด) |
| **Payload On** | `ON` |
| **Payload Off** | `OFF` |

---

## 🧪 การทดสอบ (Testing)

### ขั้นตอน:
1. รันโค้ดบน ESP32 ดู Serial Monitor (Shell)
2. เดินผ่านหน้า PIR Sensor / โบกมือผ่าน

### ผลลัพธ์ที่คาดหวัง:

| ตำแหน่ง | เมื่อตรวจจับการเคลื่อนไหว | เมื่อไม่มีการเคลื่อนไหว |
|---------|--------------------------|------------------------|
| **ESP32 Shell** | `🚨 Motion Detected! LED ON, Buzzer ON, MQTT: ON` | `✅ No Motion. LED OFF, Buzzer OFF, MQTT: OFF` |
| **LED บน ESP32** | สว่าง 💡 | ดับ |
| **Buzzer** | ส่งเสียง 🔔 | เงียบ |
| **App มือถือ** | ไฟ LED สว่างขึ้น | ไฟ LED ดับ |

---

## 🔧 การแก้ปัญหา (Troubleshooting)

### ปัญหาที่ 1: PIR ตรวจจับไม่ได้ / ไม่ตอบสนอง
- **ตรวจสอบ:** ต่อ VCC เข้ากับ **5V (VIN)** ไม่ใช่ 3.3V
- **รอ Warm-up:** PIR Sensor ต้องรอ **30-60 วินาที** หลังเปิดเครื่องก่อนเริ่มใช้งาน

### ปัญหาที่ 2: ตรวจจับไวเกินไป / ไม่ไวพอ
- **ปรับ Sensitivity Potentiometer** บนตัว PIR Module (หมุนเพิ่ม/ลดระยะ)

### ปัญหาที่ 3: Output ค้าง HIGH นานเกินไป
- **ปรับ Time Delay Potentiometer** บนตัว PIR Module (หมุนลดเวลาหน่วง)

### ปัญหาที่ 4: ตรวจจับผิดปกติ (ติดๆ ดับๆ)
- PIR ไวต่อ**แสงแดดจ้า** และ**ลมร้อน/เย็น** → ทดสอบในร่ม
- หลีกเลี่ยงการวางใกล้**พัดลม, เครื่องปรับอากาศ**

---

## 🚀 การนำไปประยุกต์ใช้

| แอปพลิเคชัน | รายละเอียด |
|------------|-----------|
| **ระบบเตือนภัยบ้าน** | PIR ตรวจจับคนเข้ามา → ส่ง MQTT → แจ้งเตือนมือถือ + Buzzer |
| **ไฟเปิดอัตโนมัติ** | PIR ตรวจจับ → เปิด Relay → เปิดไฟ → ปิดอัตโนมัติหลังไม่มีคน |
| **นับจำนวนคน** | จับสัญญาณการเข้า-ออก → นับและส่งข้อมูลผ่าน MQTT |
| **Smart Home** | รวมกับ Node-RED / Home Assistant สำหรับ Automation |

---

## 📊 สรุปเปรียบเทียบ Lab 1 vs Lab 2 vs Lab 3

| รายการ | Lab 1 (LED) | Lab 2 (IR Sensor) | Lab 3 (PIR Sensor) |
|--------|-------------|--------------------|--------------------|
| **ทิศทาง** | App → ESP32 | ESP32 → App | ESP32 → App + LED + Buzzer |
| **ESP32 ทำหน้าที่** | Subscriber (รับ) | Publisher (ส่ง) | Publisher (ส่ง) + Control Output |
| **Sensor** | ไม่มี | IR Sensor | **PIR Motion Sensor (HC-SR501)** |
| **Output** | LED | MQTT เท่านั้น | **LED + Buzzer + MQTT** |
| **ตรวจจับ** | - | วัตถุ (สะท้อน IR) | **ความร้อน/คนเดิน** |
| **Logic** | - | Active LOW | **Active HIGH** |
| **ไฟเลี้ยง Sensor** | - | 3.3V | **5V** |
| **ระยะ** | - | ใกล้มาก (cm) | **3-7 เมตร** |
| **MQTT Topic** | `myhome/room1/led_control` | `myhouse/sensor/ir_check` | `myhouse/sensor/pir_check` |
| **หลักการ** | Callback | State Change Detection | **State Change Detection + Multi-Output** |

---

## 📝 Assignment / ส่งงาน

- **บันทึก Clip** แสดงผลการทำงาน:
  - PIR ตรวจจับการเคลื่อนไหว → LED ติด + Buzzer ดัง + แอปมือถือแสดงสถานะ
- **อธิบายการนำไปประยุกต์ใช้** ลงในคลิปด้วย

---

## 📚 Library ที่ต้องติดตั้ง

| Library | วิธีติดตั้ง | หมายเหตุ |
|---------|-----------|---------|
| `network` | มีในตัว MicroPython | ไม่ต้องติดตั้ง |
| `machine` | มีในตัว MicroPython | ไม่ต้องติดตั้ง |
| `time` | มีในตัว MicroPython | ไม่ต้องติดตั้ง |
| **`umqtt.simple`** | **Thonny → Tools → Manage Packages → ค้นหา `micropython-umqtt.simple` → Install** | ต้องติดตั้งเอง |

> 💡 **วิธีทางเลือก:** ติดตั้งผ่าน REPL: `import mip; mip.install("umqtt.simple")`
