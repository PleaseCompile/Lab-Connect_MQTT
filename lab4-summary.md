# Lab 4: MQTT Connect - Ultrasonic Sensor (Week 9)

## 📋 วัตถุประสงค์ (Objectives)

- เข้าใจหลักการทำงานของ **Ultrasonic Sensor (HC-SR04)** - เซนเซอร์วัดระยะทางด้วยคลื่นเสียงอัลตราโซนิก
- ประยุกต์ใช้หลักการจาก **Lab 1-3** มาพัฒนาร่วมกับ Ultrasonic Sensor
- เชื่อมต่อ HC-SR04 กับ ESP32 ผ่าน **MQTT Protocol**
- แสดงผลระยะทาง (cm) บน **LED (ESP32)** และ **App มือถือ**
- อาจใช้ **AI** มาช่วยให้คำแนะนำในการพัฒนา

---

## 🔧 อุปกรณ์ที่ต้องใช้ (Hardware)

| อุปกรณ์ | รายละเอียด |
|---------|-----------|
| ESP32 Development Board | ไมโครคอนโทรลเลอร์หลัก |
| **HC-SR04 Ultrasonic Sensor** | เซนเซอร์วัดระยะทางด้วยคลื่นอัลตราโซนิก |
| LED | ไฟ LED แสดงสถานะ (เปิด/ปิดตามระยะทาง) |
| Breadboard | แผงต่อวงจร |
| Jumper Wires | สายไฟเชื่อมต่อ |

## 💻 ซอฟต์แวร์ที่ต้องใช้ (Software)

- **Thonny IDE** - สำหรับเขียนโค้ด MicroPython
- **IoT MQTT Panel** - แอปมือถือสำหรับแสดงผล (Subscriber)
- **MQTT Broker** - `broker.hivemq.com` (พอร์ต 1883)

---

## 📡 HC-SR04 Ultrasonic Sensor คืออะไร?

### ⚡ ข้อมูลทั่วไป
**HC-SR04** เป็นโมดูลสำหรับ **วัดระยะห่างของวัตถุ** กับตัวเซนเซอร์ โดยอาศัยการทำงานของ **คลื่นเสียงที่ความถี่ 40kHz (40,000Hz)** ซึ่งจัดอยู่ในย่าน **Ultrasonic** (ความถี่สูงกว่าที่หูมนุษย์จะสามารถได้ยิน) เป็นโมดูลยอดนิยมอีกตัวที่นำไปใช้ในโปรเจคหาระยะห่างของวัตถุ

### 🔬 หลักการทำงาน (How It Works)

**HC-SR04 ทำงานแบบ "Echo Location" (การสะท้อนคลื่น)**

```
┌─────────────┐                              ┌──────────┐
│  TRANSMITTER │  ──→ Original Signal ──→     │          │
│  (ตัวส่ง T)  │       (คลื่นเสียง 40kHz)     │  Object  │
│             │                              │  (วัตถุ)  │
│  RECEIVER   │  ←── Reflected Signal ←──    │          │
│  (ตัวรับ R)  │       (คลื่นสะท้อนกลับ)       │          │
└─────────────┘                              └──────────┘
       ←──────────── Distance (s) ────────────→
```

#### ขั้นตอนการวัดระยะทาง:
1. **ESP32 ส่งพัลส์ HIGH ไปที่ขา TRIG** (ระยะเวลาสั้นๆ ~10µs)
2. **HC-SR04 ปล่อยคลื่นเสียง 40kHz** ออกจากตัวส่ง (Transmitter / T)
3. **คลื่นเสียงเดินทางไปกระทบวัตถุ** แล้ว **สะท้อนกลับ** มายังตัวรับ (Receiver / R)
4. **ขา ECHO จะเป็น HIGH** ในช่วงเวลาที่คลื่นเดินทางไป-กลับ
5. **ESP32 วัดเวลาของ ECHO pulse** แล้วคำนวณระยะทาง

#### Timing Diagram:

```
TRIG  _____|‾‾‾‾|___________________________________________
              ↑
          t ≈ 10µs (พัลส์ Trigger)

ECHO  _______________|‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾|_____________
                      ←── t (เวลาไป-กลับ) ──→
```

---

## 📐 สูตรการคำนวณระยะทาง

### ข้อมูลพื้นฐาน:
- **ความเร็วเสียงในอากาศ:** v_sound = **340 m/s** = **0.034 cm/µs**
- เวลา `t` ที่วัดได้คือเวลาที่คลื่นเดินทาง **ไป-กลับ** (2 เท่าของระยะทางจริง)

### สูตร:

```
                     2s
          t  =  ─────────
                  v_sound

          ⟹  s [cm]  =  v_sound × t  =  0.017 × t [µs]
                              2
```

| สัญลักษณ์ | ความหมาย | หน่วย |
|-----------|---------|------|
| **s** | ระยะทางจากเซนเซอร์ถึงวัตถุ | cm |
| **t** | เวลาที่ขา ECHO เป็น HIGH (ไป-กลับ) | µs (ไมโครวินาที) |
| **v_sound** | ความเร็วเสียง (340 m/s) | m/s |
| **0.017** | ค่าคงที่สำหรับแปลงเป็น cm | cm/µs |

### ตัวอย่างการคำนวณ:
```
ถ้า ECHO pulse = 1000 µs
→ ระยะทาง = 0.017 × 1000 = 17 cm

ถ้า ECHO pulse = 2941 µs
→ ระยะทาง = 0.017 × 2941 ≈ 50 cm
```

---

## 🔩 ส่วนประกอบฮาร์ดแวร์

### HC-SR04 (4 ขา - แบบมาตรฐาน)

```
            ┌────────────────────────────────┐
            │     ┌──────┐  ┌──────┐         │
            │     │  T   │  │  R   │         │
            │     │(ส่ง) │  │(รับ) │         │
            │     └──────┘  └──────┘         │
            │                                │
            │   VCC  TRIG  ECHO  GND         │
            └──┬──────┬──────┬──────┬────────┘
               │      │      │      │
              5V    Output  Input   GND
```

| พิน | หน้าที่ | รายละเอียด |
|-----|---------|-----------|
| **VCC** | จ่ายไฟ | 5V DC (Power) |
| **TRIG** | สัญญาณ Trigger (Output จาก ESP32) | ส่งพัลส์ HIGH 10µs เพื่อเริ่มวัด |
| **ECHO** | สัญญาณ Echo (Input เข้า ESP32) | ระยะเวลา HIGH = เวลาคลื่นไป-กลับ |
| **GND** | กราวด์ | Ground |

### ขนาดทางกายภาพ:

| มิติ | ค่า |
|------|-----|
| ความกว้าง | 1.8" (45.7 mm) |
| ความสูง | 0.84" (21.3 mm) |
| ระหว่าง Transducer | 1.7" (43.2 mm) |
| ขนาดรูยึด | Ø 0.125" (3.1 mm) |

### Parallax PING))) Sensor (3 ขา - อีกรุ่นหนึ่ง)

> ⚠️ **หมายเหตุ:** Parallax PING))) เป็นอีกรุ่นหนึ่งที่มี **3 ขา** (ใช้ขาเดียวทั้ง Trig+Echo)

| พิน | หน้าที่ |
|-----|---------|
| **GND** | Ground (Vss) |
| **5V** | 5 VDC (Vdd) |
| **SIG** | Signal (I/O pin) - ใช้ขาเดียวทั้งส่งและรับ |

---

## 📊 สเปคสำคัญ HC-SR04

| คุณสมบัติ | ค่า |
|----------|-----|
| **ความถี่คลื่นเสียง** | 40 kHz (Ultrasonic) |
| **ระยะวัดได้** | 2 cm ถึง 400 cm (4 เมตร) |
| **ความแม่นยำ** | ±3 mm |
| **มุมวัด (Measuring Angle)** | < 15° |
| **แรงดันไฟเลี้ยง** | DC 5V |
| **กระแสที่ใช้** | < 15 mA |
| **Trigger Pulse Width** | 10 µs (HIGH) |
| **จำนวนพิน** | 4 พิน (VCC, TRIG, ECHO, GND) |
| **ประเภท** | Active (ส่งคลื่นเสียงออกไปเอง) |

> ⚠️ **ข้อแตกต่างจาก PIR Sensor:** Ultrasonic เป็น **Active Sensor** (ส่งคลื่นออกไปแล้ววัดการสะท้อน) ส่วน PIR เป็น **Passive Sensor** (รับอย่างเดียว)

---

## 🔌 การต่อวงจร (Wiring)

### HC-SR04 → ESP32

| HC-SR04 Pin | ESP32 Pin | หมายเหตุ |
|------------|-----------|---------|
| **VCC** | **5V (VIN)** | ⚠️ HC-SR04 ต้องการ 5V |
| **TRIG** | **GPIO 5** | สัญญาณ Output จาก ESP32 (สั่งให้วัด) |
| **ECHO** | **GPIO 18** | สัญญาณ Input เข้า ESP32 (รับค่าเวลา) |
| **GND** | **GND** | กราวด์ |

### LED → ESP32

| LED Pin | ESP32 Pin |
|---------|-----------|
| ขายาว (Anode +) | GPIO 2 (Built-in LED หรือ External) |
| ขาสั้น (Cathode -) | GND (ผ่านตัวต้านทาน 220Ω) |

> 💡 **Tip:** สามารถใช้ LED เพื่อแสดงสถานะ เช่น ติดเมื่อวัตถุเข้ามาใกล้กว่า threshold ที่กำหนด

---

## ⚙️ หลักการทำงานของระบบ (System Flow)

```
ESP32 ส่ง Pulse (10µs) → TRIG pin
                              ↓
                    HC-SR04 ยิงคลื่น 40kHz
                              ↓
                    คลื่นกระทบวัตถุ → สะท้อนกลับ
                              ↓
                    ECHO pin = HIGH (เวลา = t µs)
                              ↓
                    ESP32 คำนวณ: distance = 0.017 × t
                              ↓
                ┌─────────────┼──────────────┐
                ↓             ↓              ↓
          LED แสดงผล    Serial Print    MQTT Publish
          (ติด/ดับ     (แสดงค่า cm)    (ส่งค่า distance)
          ตาม threshold)                    ↓
                                      MQTT Broker
                                           ↓
                                    IoT MQTT Panel App
                                    (แสดงค่า cm บนมือถือ)
```

---

## 🐍 โค้ด MicroPython (main.py)

โค้ดนี้ประยุกต์จากหลักการ Lab 1-3 มาใช้กับ HC-SR04 Ultrasonic Sensor:

```python
from machine import Pin, time_pulse_us
from umqtt.simple import MQTTClient
import network
import time

# ==================== ตั้งค่า WiFi ====================
SSID = "YOUR_WIFI_SSID"
PASSWORD = "YOUR_WIFI_PASSWORD"

# ==================== ตั้งค่า MQTT ====================
MQTT_BROKER = "broker.hivemq.com"
MQTT_PORT = 1883
CLIENT_ID = "esp32_ultrasonic"
MQTT_TOPIC = "myhouse/sensor/ultrasonic_distance"

# ==================== ตั้งค่า Pin ====================
TRIG_PIN = 5     # Trigger - สั่งให้เซนเซอร์ยิงคลื่น
ECHO_PIN = 18    # Echo - รับค่าเวลาคลื่นสะท้อนกลับ
LED_PIN = 2      # LED แสดงสถานะ

# ==================== Threshold ====================
DISTANCE_THRESHOLD = 20  # ระยะ cm ที่จะเปิด LED (ถ้าใกล้กว่านี้ = เปิด)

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

# ==================== วัดระยะทาง ====================
def measure_distance():
    """
    วัดระยะทางด้วย HC-SR04
    
    ขั้นตอน:
    1. ส่ง TRIG pulse HIGH 10µs
    2. วัดเวลา ECHO pulse (ไป-กลับ)
    3. คำนวณระยะทาง: distance = 0.017 × t(µs)
    
    Returns:
        float: ระยะทาง (cm), คืน -1 ถ้า timeout
    """
    # ส่ง Trigger pulse
    trig.value(0)
    time.sleep_us(2)        # ให้ TRIG LOW ก่อน
    trig.value(1)
    time.sleep_us(10)       # ส่ง HIGH 10µs
    trig.value(0)
    
    # วัดเวลา Echo pulse
    # time_pulse_us() จะวัดเวลาที่ pin เป็น HIGH (µs)
    duration = time_pulse_us(echo, 1, 30000)  # timeout 30ms
    
    if duration < 0:
        return -1  # Timeout - ไม่มีวัตถุในระยะ
    
    # คำนวณระยะทาง
    distance = (duration * 0.017)  # 0.017 cm/µs (หาร 2 เพราะไป-กลับ)
    
    return round(distance, 2)

# ==================== Main ====================
connect_wifi()
client = connect_mqtt()

# กำหนด Pin
trig = Pin(TRIG_PIN, Pin.OUT)
echo = Pin(ECHO_PIN, Pin.IN)
led = Pin(LED_PIN, Pin.OUT)

print("Ultrasonic Sensor Ready!")
print(f"LED จะติดเมื่อระยะ < {DISTANCE_THRESHOLD} cm")

while True:
    distance = measure_distance()
    
    if distance > 0 and distance < 400:  # ค่าที่ถูกต้อง (2-400 cm)
        # แสดงผล Serial Monitor
        print(f"Distance: {distance} cm")
        
        # ส่งค่าผ่าน MQTT (หน่วยเป็น cm)
        client.publish(MQTT_TOPIC, str(distance))
        
        # LED: เปิดเมื่อวัตถุเข้ามาใกล้กว่า threshold
        if distance < DISTANCE_THRESHOLD:
            led.value(1)  # เปิด LED
            print(f"⚠️ วัตถุใกล้! ({distance} cm) - LED ON")
        else:
            led.value(0)  # ปิด LED
    else:
        print("❌ Out of range or timeout")
        client.publish(MQTT_TOPIC, "OUT_OF_RANGE")
        led.value(0)
    
    time.sleep(0.5)  # วัดทุก 0.5 วินาที
```

---

## 🔑 รายละเอียดฟังก์ชันสำคัญ

### `time_pulse_us(pin, pulse_level, timeout_us)`

| พารามิเตอร์ | ค่า | ความหมาย |
|------------|-----|---------|
| `pin` | `echo` | ขาที่จะวัด pulse |
| `pulse_level` | `1` | วัดเวลาที่ pin เป็น HIGH |
| `timeout_us` | `30000` | timeout 30ms (≈ 500cm) |
| **คืนค่า** | `µs` | ระยะเวลาที่ pin เป็น HIGH หรือ `-1` ถ้า timeout |

### `measure_distance()` - Flow ทีละขั้นตอน

```python
# Step 1: เคลียร์ TRIG (ให้ LOW ก่อน)
trig.value(0)
time.sleep_us(2)

# Step 2: ส่ง Trigger Pulse (HIGH 10µs)
trig.value(1)
time.sleep_us(10)
trig.value(0)

# Step 3: วัดเวลา ECHO (HIGH pulse duration)
duration = time_pulse_us(echo, 1, 30000)

# Step 4: คำนวณระยะทาง
distance = duration * 0.017  # cm
```

---

## 📱 ตั้งค่าแอป IoT MQTT Panel

### ขั้นตอน:
1. เปิดแอป IoT MQTT Panel
2. เข้า Connection (Broker: `broker.hivemq.com`)
3. กดเพิ่ม Panel → เลือกชนิด **Gauge** หรือ **Text Log** (แสดงค่าตัวเลข)
4. ตั้งค่า:

| ค่า | รายละเอียด |
|-----|-----------|
| **Name** | Distance (cm) |
| **Topic** | `myhouse/sensor/ultrasonic_distance` |
| **Min** | 0 |
| **Max** | 400 |
| **Unit** | cm |

> 💡 **แนะนำ:** ใช้ **Gauge panel** เพื่อแสดงผลเป็นมาตรวัดที่เห็นระยะทางได้ชัดเจน

---

## 🧪 การทดสอบ (Testing)

### ขั้นตอน:
1. รันโค้ดบน ESP32 ดู Serial Monitor (Shell)
2. เอามือหรือวัตถุเข้ามาใกล้/ไกลจากเซนเซอร์
3. สังเกตค่าระยะทางเปลี่ยนแปลง

### ผลลัพธ์ที่คาดหวัง:

| สถานการณ์ | Serial Monitor | LED | App มือถือ |
|----------|----------------|-----|-----------|
| วัตถุอยู่ 10 cm | `Distance: 10.0 cm` `⚠️ วัตถุใกล้!` | 💡 สว่าง | Gauge ชี้ 10 |
| วัตถุอยู่ 50 cm | `Distance: 50.0 cm` | ดับ | Gauge ชี้ 50 |
| วัตถุอยู่ 200 cm | `Distance: 200.0 cm` | ดับ | Gauge ชี้ 200 |
| ไม่มีวัตถุ | `❌ Out of range or timeout` | ดับ | "OUT_OF_RANGE" |

---

## 🔧 การแก้ปัญหา (Troubleshooting)

### ปัญหาที่ 1: วัดค่าได้ 0 cm หรือ -1 ตลอด
- **ตรวจสอบการต่อสาย:** TRIG กับ ECHO สลับขากันหรือไม่
- **ตรวจสอบ VCC:** HC-SR04 ต้องใช้ **5V** (ไม่ใช่ 3.3V)
- **ตรวจสอบ GND:** ต้องต่อ GND ร่วมกันระหว่าง ESP32 และ HC-SR04

### ปัญหาที่ 2: ค่าที่วัดได้กระโดดไปมา (ไม่เสถียร)
- เพิ่ม **การหาค่าเฉลี่ย** (Moving Average):
```python
def measure_average(samples=5):
    total = 0
    valid = 0
    for _ in range(samples):
        d = measure_distance()
        if d > 0:
            total += d
            valid += 1
        time.sleep_ms(50)
    return round(total / valid, 2) if valid > 0 else -1
```

### ปัญหาที่ 3: วัดระยะใกล้มากไม่ได้ (< 2 cm)
- HC-SR04 มี **Dead Zone** อยู่ที่ **ต่ำกว่า 2 cm** — เป็นข้อจำกัดของฮาร์ดแวร์
- ถ้าต้องวัดระยะใกล้มาก ให้ใช้เซนเซอร์รุ่นอื่น เช่น **VL53L0X** (Laser ToF)

### ปัญหาที่ 4: ECHO pin ของ HC-SR04 ส่ง 5V กลับมา
- ⚠️ ESP32 GPIO รองรับแค่ **3.3V** → อาจเสียหายได้
- **วิธีแก้:** ใช้ **Voltage Divider** (ตัวต้านทาน 2 ตัว) ลดแรงดันจาก 5V เป็น 3.3V:
```
ECHO (5V) ──[1kΩ]──┬──→ GPIO 18 (ESP32)
                    │
                 [2kΩ]
                    │
                   GND
```

> 💡 **เมื่อใช้ Voltage Divider:**
> - V_out = 5V × (2kΩ / (1kΩ + 2kΩ)) = **3.33V** ✅ ปลอดภัยสำหรับ ESP32

---

## 📊 เปรียบเทียบ Sensor ทั้ง 4 Lab

| รายการ | Lab 1 (LED) | Lab 2 (IR) | Lab 3 (PIR) | Lab 4 (Ultrasonic) |
|--------|-------------|------------|-------------|---------------------|
| **Sensor** | ไม่มี | IR Sensor | PIR (HC-SR501) | **HC-SR04 Ultrasonic** |
| **ทิศทาง** | App→ESP32 | ESP32→App | ESP32→App+Output | **ESP32→App+LED** |
| **ชนิดข้อมูล** | ON/OFF | ON/OFF | ON/OFF | **ค่าระยะทาง (cm)** |
| **ประเภท Sensor** | - | Active (IR) | Passive (ความร้อน) | **Active (คลื่นเสียง)** |
| **ตรวจจับ** | - | วัตถุสะท้อน IR | ความร้อน/คน | **วัตถุทุกชนิด (สะท้อนเสียง)** |
| **ระยะ** | - | ใกล้มาก (cm) | 3-7 เมตร | **2-400 cm (4 เมตร)** |
| **Output** | LED | MQTT | LED+Buzzer+MQTT | **LED+MQTT (ค่า cm)** |
| **Logic** | Callback | Active LOW | Active HIGH | **Pulse Duration → Distance** |
| **ไฟเลี้ยง** | - | 3.3V | 5V | **5V** |
| **จำนวน Pin** | - | 3 | 3 | **4 (VCC, TRIG, ECHO, GND)** |
| **MQTT Topic** | `myhome/room1/led_control` | `myhouse/sensor/ir_check` | `myhouse/sensor/pir_check` | **`myhouse/sensor/ultrasonic_distance`** |
| **หลักการ** | Subscribe+Callback | State Change | State Change | **Continuous Measurement** |

---

## 🚀 การนำไปประยุกต์ใช้

| แอปพลิเคชัน | รายละเอียด |
|------------|-----------|
| **ระบบจอดรถอัจฉริยะ** | วัดระยะรถเข้าจอด → LED เขียว/เหลือง/แดง ตามระยะ |
| **Smart Trash Bin** | วัดระดับขยะในถัง → แจ้งเตือนผ่าน MQTT เมื่อเต็ม |
| **ระบบวัดระดับน้ำ** | วัดระยะจากเซนเซอร์ถึงผิวน้ำ → คำนวณระดับน้ำ |
| **หุ่นยนต์หลบสิ่งกีดขวาง** | วัดระยะข้างหน้า → ถ้าใกล้เกินไปให้เลี้ยว |
| **ประตูเปิดอัตโนมัติ** | ตรวจจับคนเข้ามาใกล้ → สั่งเปิด Relay/Servo |
| **Digital Ruler** | วัดระยะทางแบบดิจิทัล แสดงผลบนจอ OLED |

---

## 📝 Assignment / ส่งงาน

จากเอกสาร Lab 4:
- **ใช้หลักการจาก Lab 1-3** มาประยุกต์ใช้ (อาจใช้ AI ช่วยให้คำแนะนำ)
- เชื่อมต่อ **HC-SR04 Ultrasonic Sensor**
- **การแสดงผล:**
  - แสดงผลที่ **LED บน ESP32** (เปิด/ปิดตามระยะ)
  - แสดงผลที่ **App มือถือ** (แสดงค่าเป็น **หน่วย cm**)
- **บันทึกผลการทดลอง** + แนวคิดที่จะไปประยุกต์ใช้

---

## 📚 Library ที่ต้องติดตั้ง

| Library | วิธีติดตั้ง | หมายเหตุ |
|---------|-----------|---------|
| `network` | มีในตัว MicroPython | ไม่ต้องติดตั้ง |
| `machine` | มีในตัว MicroPython | `Pin`, `time_pulse_us` |
| `time` | มีในตัว MicroPython | `sleep`, `sleep_us`, `sleep_ms` |
| **`umqtt.simple`** | **Thonny → Tools → Manage Packages → ค้นหา `micropython-umqtt.simple` → Install** | ต้องติดตั้งเอง |

> 💡 **ฟังก์ชันสำคัญจาก `machine`:**
> - `Pin(pin_num, Pin.OUT)` / `Pin(pin_num, Pin.IN)` - กำหนดขาเป็น Output/Input
> - `time_pulse_us(pin, level, timeout)` - วัดเวลา pulse ในหน่วย µs

---

## ⚡ เคล็ดลับเพิ่มเติม

### 1. ป้องกัน GPIO ด้วย Voltage Divider
เนื่องจาก ECHO ของ HC-SR04 ส่งสัญญาณ **5V** แต่ ESP32 รับได้แค่ **3.3V**:
```
HC-SR04 ECHO ──[R1 = 1kΩ]──┬──→ ESP32 GPIO 18
                            │
                         [R2 = 2kΩ]
                            │
                           GND

V_out = 5V × R2/(R1+R2) = 5 × 2/3 ≈ 3.33V ✅
```

### 2. การหาค่าเฉลี่ยเพื่อความเสถียร
```python
def stable_distance(n=10):
    """วัด n ครั้ง แล้วหาค่ามัธยฐาน (median) เพื่อลด noise"""
    readings = []
    for _ in range(n):
        d = measure_distance()
        if d > 0:
            readings.append(d)
        time.sleep_ms(30)
    if not readings:
        return -1
    readings.sort()
    mid = len(readings) // 2
    return readings[mid]
```

### 3. LED แบบ Multi-Level (ระดับความใกล้)
```python
# ตัวอย่าง: 3 LED แสดง 3 ระดับระยะ
led_green = Pin(2, Pin.OUT)   # ไกล (> 30cm)
led_yellow = Pin(4, Pin.OUT)  # กลาง (10-30cm)
led_red = Pin(15, Pin.OUT)    # ใกล้ (< 10cm)

if distance < 10:
    led_red.value(1); led_yellow.value(0); led_green.value(0)
elif distance < 30:
    led_red.value(0); led_yellow.value(1); led_green.value(0)
else:
    led_red.value(0); led_yellow.value(0); led_green.value(1)
```
