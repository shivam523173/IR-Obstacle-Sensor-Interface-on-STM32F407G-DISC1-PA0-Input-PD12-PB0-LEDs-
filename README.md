# IR Obstacle Sensor Interface with STM32F407G-DISC1

This experiment interfaces a **digital IR obstacle sensor** with the STM32F407G-DISC1. The sensor output on **PA0** is polled; when LOW (object detected), the **onboard LED (PD12)** and an **external LED (PB0)** are turned ON. Otherwise both LEDs remain OFF.

---

## 🔧 Hardware Connections
- IR Sensor **VCC → 5V**, **GND → GND**, **OUT → PA0**
- Onboard LED: **PD12** (on DISC1)
- External LED: **PB0** (series **220 Ω** resistor to GND)

| Signal            | STM32 Pin      |
|-------------------|----------------|
| Sensor OUT        | **PA0 (Input)**|
| Onboard LED       | **PD12 (Output)** |
| External LED      | **PB0 (Output)** |
| Power             | 5V / GND       |

> Ensure the sensor’s logic is **LOW when object detected** (typical for many IR obstacle modules). Adjust the module potentiometer for range.

---

## 🛠 STM32CubeIDE Setup
1. New Project → Board: **STM32F407G-DISC1**  
2. Pinout & Config:
   - `PA0` → **GPIO_Input**
   - `PD12` → **GPIO_Output**
   - `PB0` → **GPIO_Output**
3. Generate code and open `Core/Src/main.c`.
4. **Replace** the file contents with the provided code (unchanged).

---

## ▶️ Build & Run
1. Power the board via USB.
2. Flash using **ST-Link** from CubeIDE.
3. Move an object near the IR sensor:
   - Sensor LED on module turns on
   - **PD12 & PB0** turn **ON**
4. Remove the object → both LEDs turn **OFF**.

---

## 🧪 Observation Table

| Test Step             | Expected Outcome                 |
|-----------------------|----------------------------------|
| No object             | Sensor OUT = 1, LEDs OFF         |
| Object detected       | Sensor OUT = 0, LEDs ON          |
| Move object close     | LEDs turn ON quickly             |
| Move object away      | LEDs turn OFF smoothly           |

---

## 📝 Notes
- Keep VCC/GND correct; share common ground.
- Avoid direct sunlight on the sensor during tests.
- Tweak the onboard potentiometer for best detection distance.

---

## 📄 Conclusion
This lab demonstrates basic **GPIO input-output** on the STM32F407G-DISC1 using a digital IR sensor, enabling real-time obstacle detection and LED indication.

