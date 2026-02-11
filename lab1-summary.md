# 📘 Lab Week 9: Connect MQTT ON/OFF LED (MicroPython + ESP32)

## 🎯 โจทย์ทดลอง

ควบคุม **Built-in LED** ของ **ESP32** ด้วยแอป **IoT MQTT Panel** ผ่านโปรโตคอล MQTT (ON/OFF)

---

## 1. สิ่งที่ต้องเตรียม (Prerequisites)

| # | รายการ | หมายเหตุ |
|---|--------|----------|
| 1 | บอร์ด **ESP32** | ติดตั้ง Firmware **MicroPython** แล้ว |
| 2 | โปรแกรม **Thonny IDE** | สำหรับเขียนโค้ดและอัปโหลด |
| 3 | แอป **IoT MQTT Panel** | หรือ MQTT Dash อื่นๆ บนมือถือ |
| 4 | Library **umqtt.simple** | จำเป็นสำหรับการสื่อสาร MQTT |

---

## 2. การติดตั้ง Library MQTT

1. เปิด **Thonny IDE** เชื่อมต่อกับ ESP32
2. ไปที่เมนู **Tools > Manage packages...**
3. พิมพ์ค้นหา `umqtt.simple` หรือ `micropython-umqtt.simple`
4. กด **Install**

> [!NOTE]
> หากติดตั้งไม่ได้ ให้ดาวน์โหลดไฟล์ `simple.py` จาก GitHub ของ MicroPython-lib มาใส่ในโฟลเดอร์ `/lib` ในตัวบอร์ด ESP32 แทน

---

## 3. โค้ด MicroPython (`main.py`)

คัดลอกโค้ดนี้ลงใน Thonny IDE แก้ไขชื่อ WiFi และรหัสผ่าน

> [!IMPORTANT]
> โค้ดจริงเตรียมไว้ให้ใน **Lab Assignment** แยกต่างหาก

```python
from umqtt.simple import MQTTClient
import network
import machine
import time

# =====================
# WiFi Configuration
# =====================
SSID = "YOUR_WIFI_SSID"
PASSWORD = "YOUR_WIFI_PASSWORD"

# =====================
# MQTT Configuration
# =====================
MQTT_BROKER = "broker.hivemq.com"
MQTT_PORT = 1883
MQTT_TOPIC = "myhome/room1/led_control"
CLIENT_ID = "esp32_client"

# =====================
# LED Pin (Built-in LED = GPIO 2)
# =====================
led = machine.Pin(2, machine.Pin.OUT)


def connect_wifi():
    """เชื่อมต่อ WiFi"""
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect(SSID, PASSWORD)
    while not wlan.isconnected():
        time.sleep(1)
    print("WiFi Connected:", wlan.ifconfig())


def on_message(topic, msg):
    """Callback เมื่อรับข้อความจาก MQTT"""
    message = msg.decode("utf-8")  # แปลง bytes เป็น string
    print("Received:", message)
    if message == "ON":
        led.value(1)   # เปิด LED
        print("LED ON")
    elif message == "OFF":
        led.value(0)   # ปิด LED
        print("LED OFF")


def main():
    """ฟังก์ชันหลัก"""
    connect_wifi()

    # สร้าง MQTT Client และเชื่อมต่อ
    client = MQTTClient(CLIENT_ID, MQTT_BROKER, port=MQTT_PORT)
    client.set_callback(on_message)
    client.connect()
    client.subscribe(MQTT_TOPIC)
    print("Connected to MQTT Broker:", MQTT_BROKER)
    print("Subscribed to:", MQTT_TOPIC)

    # วนรับข้อความแบบ Non-blocking
    while True:
        client.check_msg()
        time.sleep(0.1)


main()
```

---

## 4. การตั้งค่าแอป IoT MQTT Panel

### 4.1 ตั้งค่า Connection

| รายการ | ค่า |
|--------|-----|
| **Connection Name** | ตั้งชื่อตามใจชอบ (เช่น `ESP32 MicroPython`) |
| **Broker Address** | `broker.hivemq.com` |
| **Port** | `1883` |
| **Network Protocol** | `TCP` |

กด **Connect**

### 4.2 เพิ่ม Switch Panel

เมื่อเชื่อมต่อสำเร็จ ให้เพิ่ม **Switch Panel** ด้วยค่าดังนี้:

| รายการ | ค่า | หมายเหตุ |
|--------|-----|----------|
| **Topic** | `myhome/room1/led_control` | ต้องตรงกับ `MQTT_TOPIC` ในโค้ด |
| **Payload On** | `ON` | ตัวพิมพ์ใหญ่ตามโค้ด |
| **Payload Off** | `OFF` | ตัวพิมพ์ใหญ่ตามโค้ด |
| **Retain** | ไม่ต้องติ๊ก | หรือติ๊กก็ได้ถ้าอยากให้จำสถานะล่าสุด |

---

## 5. ข้อควรระวังใน MicroPython (สำคัญมาก!)

> [!CAUTION]
> **1. ข้อมูลเป็น Bytes**
> ข้อความที่รับมาจาก MQTT (msg) จะอยู่ในรูปแบบ **Bytes** (เช่น `b'ON'`) ไม่ใช่ String ปกติ
> ในโค้ดต้องใช้ `msg.decode("utf-8")` เพื่อแปลงเป็น String ก่อนเปรียบเทียบ

> [!WARNING]
> **2. ชื่อ Topic**
> ห้ามใช้ Topic ทั่วไป เช่น `test`, `led` เพราะเป็น **Public Broker** คนอื่นอาจจะส่งข้อมูลมารบกวนได้
> ให้ตั้งชื่อยาวๆ หรือใส่ชื่อของตัวเองเข้าไป เช่น `myhome/room1/led_control`

> [!TIP]
> **3. Blocking Loop**
> คำสั่ง `client.wait_msg()` จะหยุดรอข้อความตลอดเวลา (blocking)
> ถ้าต้องการให้ ESP32 ทำงานอื่นร่วมด้วย ให้ใช้ `client.check_msg()` วนใน Loop แทน (non-blocking)

---

## 6. ผลที่เกิดขึ้น

- ✅ LED **ติด/ดับ** ตามการควบคุมจากแอป IoT MQTT Panel
- ✅ สามารถนำไปประยุกต์ใช้ ควบคุมอุปกรณ์ไฟฟ้าต่างๆ ผ่าน **relay**
- ✅ นำสัญญาณ output ไปประยุกต์ใช้งานตามต้องการ

---

## 7. Architecture Flow

```
┌─────────────────┐     MQTT Publish      ┌─────────────────┐     Subscribe     ┌─────────────┐
│   IoT MQTT      │ ──────────────────►   │   MQTT Broker   │ ──────────────►  │    ESP32     │
│   Panel (App)   │   Topic: myhome/      │  broker.hivemq  │   Topic: myhome/ │  MicroPython │
│   📱            │   room1/led_control   │  .com:1883      │   room1/led_ctrl │              │
└─────────────────┘   Payload: ON/OFF     └─────────────────┘                  └──────┬───────┘
                                                                                      │
                                                                          ┌───────────┼───────────┐
                                                                          │           │           │
                                                                     ┌────▼───┐  ┌────▼───┐  ┌───▼────┐
                                                                     │  LED   │  │ Relay  │  │   ?    │
                                                                     │ ON/OFF │  │ ไฟฟ้า  │  │ ขยายผล │
                                                                     └────────┘  └────────┘  └────────┘
```

---

## 8. สรุปค่าสำคัญ (Quick Reference)

| Parameter | Value |
|-----------|-------|
| **MQTT Broker** | `broker.hivemq.com` |
| **Port** | `1883` |
| **Topic** | `myhome/room1/led_control` |
| **Payload ON** | `ON` |
| **Payload OFF** | `OFF` |
| **LED Pin** | GPIO 2 (Built-in LED) |
| **Library** | `umqtt.simple` |
| **IDE** | Thonny IDE |
| **Language** | MicroPython |
