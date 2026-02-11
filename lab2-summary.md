# Lab 2: Connect MQTT - IR Sensor (Week 9)

## 📋 วัตถุประสงค์ (Objectives)

- เข้าใจการทำงานของ IR Sensor (เซนเซอร์อินฟราเรดตรวจจับวัตถุ)
- เชื่อมต่อ IR Sensor กับ ESP32 ผ่าน MQTT Protocol
- แสดงสถานะการตรวจจับวัตถุบน IoT MQTT Panel (แอปมือถือ)

---

## 🔧 อุปกรณ์ที่ต้องใช้ (Hardware)

| อุปกรณ์ | รายละเอียด |
|---------|-----------|
| ESP32 Development Board | ไมโครคอนโทรลเลอร์หลัก |
| IR Sensor Module | เซนเซอร์อินฟราเรดตรวจจับวัตถุ (มี 3 ขา: VCC, GND, OUT) |
| Breadboard | แผงต่อวงจร |
| Jumper Wires | สายไฟเชื่อมต่อ |

## 💻 ซอฟต์แวร์ที่ต้องใช้ (Software)

- **Thonny IDE** - สำหรับเขียนโค้ด MicroPython
- **IoT MQTT Panel** - แอปมือถือสำหรับแสดงผล (Subscriber)
- **MQTT Broker** - `broker.hivemq.com` (พอร์ต 1883)

---

## 📡 หลักการ IR Sensor

IR Sensor (Infrared Sensor) ทำงานโดย:
- **IR Emitter** ส่งแสงอินฟราเรดออกไป
- **IR Receiver** รับแสงที่สะท้อนกลับจากวัตถุ
- เมื่อมีวัตถุอยู่ในระยะ → สัญญาณ OUT จะเปลี่ยนสถานะ (HIGH/LOW)
- มี **Potentiometer** บนโมดูลสำหรับ**ปรับระยะตรวจจับ**

### พินของ IR Sensor Module:
| พิน | หน้าที่ |
|-----|---------|
| VCC | ไฟเลี้ยง 3.3V หรือ 5V |
| GND | กราวด์ |
| OUT | สัญญาณ Digital Output (HIGH/LOW) |

---

## 🔌 การต่อวงจร (Wiring)

| IR Sensor Pin | ESP32 Pin |
|--------------|-----------|
| VCC | 3V3 (3.3V) |
| GND | GND |
| OUT | **GPIO 23** |

> **หมายเหตุ:** สามารถใช้ GPIO ขาอื่นได้ โดยต้องเปลี่ยนในโค้ดให้ตรงกัน

---

## ⚙️ หลักการทำงาน (Flow)

```
IR Sensor เจอวัตถุ → ESP32 อ่านค่า → ส่ง MQTT "ON" → แอปมือถือแสดงไฟติด
IR Sensor ไม่เจอวัตถุ → ESP32 อ่านค่า → ส่ง MQTT "OFF" → แอปมือถือแสดงไฟดับ
```

### สถาปัตยกรรม MQTT:
```
[IR Sensor] → [ESP32 (Publisher)] → [MQTT Broker] → [IoT MQTT Panel App (Subscriber)]
                                         ↑
                                   broker.hivemq.com:1883
```

---

## 🖥️ โค้ด Arduino (C++) - อ้างอิง

```cpp
#include <WiFi.h>
#include <PubSubClient.h>

// WiFi Credentials
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";

// MQTT Broker Details
const char* mqtt_server = "broker.hivemq.com";
const int mqtt_port = 1883;

// MQTT Topics
const char* ir_data_topic = "myhouse/sensor/ir_check";

// IR Sensor Pin
const int irPin = 23; // GPIO 23

WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  delay(10);
  Serial.println();
  Serial.print("Connecting to ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("WiFi connected");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
}

void callback(char* topic, byte* payload, unsigned int length) {
  Serial.print("Message arrived [");
  Serial.print(topic);
  Serial.print("] ");
  for (int i = 0; i < length; i++) {
    Serial.print((char)payload[i]);
  }
  Serial.println();
}

void reconnect() {
  while (!client.connected()) {
    Serial.print("Attempting MQTT connection...");
    if (client.connect("ESP32IRClient")) {
      Serial.println("connected");
    } else {
      Serial.print("failed, rc=");
      Serial.print(client.state());
      Serial.println(" try again in 5 seconds");
      delay(5000);
    }
  }
}

void setup() {
  Serial.begin(115200);
  pinMode(irPin, INPUT);
  setup_wifi();
  client.setServer(mqtt_server, mqtt_port);
  client.setCallback(callback);
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  client.loop();

  int irValue = digitalRead(irPin);
  String irData = String(irValue);
  client.publish(ir_data_topic, irData.c_str());
  Serial.print("Published IR value: ");
  Serial.println(irValue);

  delay(2000);
}
```

---

## 🐍 โค้ด MicroPython (main.py) - ใช้ในการทดลอง

โค้ด MicroPython ใช้หลักการ **"State Change Detection"** (ส่งข้อมูลเฉพาะเมื่อสถานะเปลี่ยน) เพื่อป้องกันไม่ให้ ESP32 ส่งข้อมูลซ้ำๆ รัวๆ จน Broker ตัดการเชื่อมต่อ

```python
from machine import Pin
from umqtt.simple import MQTTClient
import network
import time

# ตั้งค่า WiFi
SSID = "YOUR_WIFI_SSID"
PASSWORD = "YOUR_WIFI_PASSWORD"

# ตั้งค่า MQTT
MQTT_BROKER = "broker.hivemq.com"
MQTT_PORT = 1883
CLIENT_ID = "esp32_ir_sensor"
MQTT_TOPIC = "myhouse/sensor/ir_check"

# ตั้งค่า IR Sensor Pin
IR_PIN = 23

# เชื่อมต่อ WiFi
def connect_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    if not wlan.isconnected():
        print("Connecting to WiFi...")
        wlan.connect(SSID, PASSWORD)
        while not wlan.isconnected():
            time.sleep(1)
    print("WiFi Connected:", wlan.ifconfig())

# เชื่อมต่อ MQTT
def connect_mqtt():
    client = MQTTClient(CLIENT_ID, MQTT_BROKER, port=MQTT_PORT)
    client.connect()
    print("Connected to MQTT Broker")
    return client

# Main
connect_wifi()
client = connect_mqtt()

ir_sensor = Pin(IR_PIN, Pin.IN)
last_state = -1  # สถานะก่อนหน้า (เริ่มต้น -1 เพื่อให้ส่งค่าครั้งแรกแน่นอน)

while True:
    current_state = ir_sensor.value()
    
    # ส่งข้อมูลเฉพาะเมื่อสถานะเปลี่ยน (State Change Detection)
    if current_state != last_state:
        if current_state == 0:  # เจอวัตถุ (Active LOW)
            client.publish(MQTT_TOPIC, "ON")
            print("Object Detected! Sending ON")
        else:  # ไม่เจอวัตถุ
            client.publish(MQTT_TOPIC, "OFF")
            print("No Object. Sending OFF")
        last_state = current_state
    
    time.sleep(0.1)
```

### จุดสำคัญของโค้ด MicroPython:
- ใช้ **State Change Detection** → ส่ง MQTT เฉพาะเมื่อสถานะเปลี่ยนเท่านั้น
- ป้องกัน ESP32 ส่งข้อมูลซ้ำรัว → อาจทำให้ Broker ตัดการเชื่อมต่อ
- `current_state == 0` → เจอวัตถุ (IR Sensor ส่วนใหญ่เป็น **Active LOW**)
- `last_state = -1` เริ่มต้น → รับประกันว่าจะส่งค่าครั้งแรกเสมอ

---

## 📱 ตั้งค่าแอป IoT MQTT Panel

### ขั้นตอน:
1. เปิดแอป IoT MQTT Panel
2. เข้า Connection เดิมที่ตั้งค่าไว้ (Broker: `broker.hivemq.com`)
3. กดเพิ่ม Panel → เลือกชนิด **LED** (หรือ **Bulb/Light**)
4. ตั้งค่าดังนี้:

| ค่า | รายละเอียด |
|-----|-----------|
| **Name** | IR Status (ตั้งชื่ออะไรก็ได้) |
| **Topic** | `myhouse/sensor/ir_check` (ต้องตรงกับ `MQTT_TOPIC` ในโค้ด) |
| **Payload On** | `ON` (ข้อความที่จะทำให้ไฟติด - ตรงกับในโค้ด) |
| **Payload Off** | `OFF` (ข้อความที่จะทำให้ไฟดับ - ตรงกับในโค้ด) |

5. กด **Create / Save**

---

## 🧪 การทดสอบ (Testing)

### ขั้นตอนทดสอบ:
1. รันโค้ดบน ESP32 และดู **Serial Monitor (Shell)**
2. เอามือปัด/หรือใช้วัตถุ ผ่านหน้า IR Sensor

### ผลลัพธ์ที่คาดหวัง:

| ตำแหน่ง | ผลลัพธ์ |
|---------|---------|
| **ESP32 Shell** | แสดง `Object Detected! Sending ON` (เมื่อเจอวัตถุ) |
| **มือถือ (App)** | ไฟ LED บนหน้าจอแอปสว่างขึ้นทันที เมื่อบังเซนเซอร์ / ดับลงเมื่อเอามือออก |

---

## 🔧 การแก้ปัญหา (Troubleshooting)

### ปัญหาที่ 1: ไฟติดสลับกัน (เอามือบังแล้วดับ เอามือออกแล้วติด)
- **สาเหตุ:** เซนเซอร์บางรุ่นส่งค่า `1` เมื่อเจอวัตถุ (แทนที่จะเป็น `0`)
- **วิธีแก้:**
  - สลับ logic ในโค้ดตรง `if current_state == 0:` → เปลี่ยนเป็น `if current_state == 1:`
  - หรือสลับ Payload ในแอป (Payload On เป็น `OFF` แทน)

### ปัญหาที่ 2: เซนเซอร์ไวเกินไป
- **วิธีแก้:** ที่ตัวโมดูล IR Sensor จะมี**ตัวต้านทานปรับค่าได้ (Potentiometer)** ให้ใช้ไขควงหมุนปรับระยะตรวจจับให้เหมาะสม

---

## 🚀 การนำไปประยุกต์ใช้

สามารถนำระบบนี้ไปต่อยอด:
- **ควบคุมอุปกรณ์ไฟฟ้า** ผ่าน **Relay** (เช่น เปิด/ปิดไฟ, พัดลม)
- **นำสัญญาณ Output** ไปประยุกต์ใช้งานตามต้องการ
- **ระบบ Smart Home** ตรวจจับการเคลื่อนไหว

### ตัวอย่างสถาปัตยกรรมประยุกต์:
```
[IoT MQTT Panel] → [ESP32] → [Relay] → [อุปกรณ์ไฟฟ้า (ไฟ, พัดลม ฯลฯ)]
                           ↘ [Output อื่นๆ ตามต้องการ]
```

---

## 📝 Assignment / ส่งงาน

- **บันทึก Clip** แสดงผลการทำงาน:
  - IR Sensor เจอวัตถุ → ESP32 อ่านค่า → ส่ง MQTT "ON" → แอปมือถือแสดงไฟติด/ดับตามการตรวจจับ
- **อธิบายการนำไปประยุกต์** ลงในคลิปด้วย

---

## 📊 สรุปเปรียบเทียบ Lab 1 vs Lab 2

| รายการ | Lab 1 | Lab 2 |
|--------|-------|-------|
| **ทิศทาง** | App → ESP32 (ควบคุม) | ESP32 → App (แสดงผล) |
| **ESP32 ทำหน้าที่** | Subscriber (รับคำสั่ง) | Publisher (ส่งข้อมูล) |
| **อุปกรณ์** | LED | IR Sensor |
| **MQTT Topic** | `myhome/room1/led_control` | `myhouse/sensor/ir_check` |
| **Payload** | "ON" / "OFF" | "ON" / "OFF" |
| **หลักการสำคัญ** | Message Callback | State Change Detection |
