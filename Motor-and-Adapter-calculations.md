## 10.1 Motor selection






## 10.2 Adapter selection and power calculations
Since we have **5 compartments**, each dispensing **14 g** of food, the total food capacity per full rotation is:

$$5 \times 14 = 70 \text{ g}$$


---

## 10.2.1 Motor Power Calculations

### A. 100 RPM DC Gear Motor (Lead Screw Mechanism)
* **Rated Voltage** = 12 V
* **Typical Operating Current** = 0.5 A

$$P = V \times I = 12 \times 0.5 = 6 \text{ W}$$

### B. 28BYJ-48 Stepper Motor
* **Rated Voltage** = 5 V
* **Typical Current** = 0.24 A

$$P = 5 \times 0.24 = 1.2 \text{ W}$$

### C. MG995 Servo Motor
* **Rated Voltage** = 5 V
* **Design Current** = 1.2 A

$$P = 5 \times 1.2 = 6 \text{ W}$$

### D. ESP32 + HC-SR04 Ultrasonic Sensor
Approximate combined current:
* ESP32 $\approx$ 0.20 A
* HC-SR04 $\approx$ 0.015 A

Combined power:

$$P = 5 \times (0.20 + 0.015) = 1.075 \text{ W}$$

---

## 10.2.2 Total Current Requirement

### 12 V rail
Only the DC motor uses 12 V:

$$I_{12\text{V}} = 0.5 \text{ A}$$

### 5 V rail

$$I_{5\text{V}} = 1.2 + 0.24 + 0.20 + 0.015 = 1.655 \text{ A}$$

---

## 3. Adapter Calculation

Add about **50% safety margin** for motor startup and transient loads.

### 12 V side

$$0.5 \times 1.5 = 0.75 \text{ A}$$

Choose the next standard rating:
* **12 V, 2 A minimum**
* **12 V, 3 A recommended** (provides extra headroom)

### 5 V side

$$1.655 \times 1.5 \approx 2.48 \text{ A}$$

Choose:
* **5 V, 3 A regulated supply** (or a 5 V buck converter rated for 3 A or more)

---

## Report-ready summary

| Component | Voltage | Current | Power |
| :--- | :---: | :---: | :---: |
| 100 RPM DC Motor | 12 V | 0.50 A | 6.0 W |
| 28BYJ-48 Stepper | 5 V | 0.24 A | 1.2 W |
| MG995 Servo | 5 V | 1.20 A | 6.0 W |
| ESP32 + HC-SR04 | 5 V | 0.215 A | 1.075 W |
| **Total** | — | — | **$\approx$ 14.3 W** |

---

## Final recommendation

For your pet feeder with **5 compartments (14 g each)**, a practical and robust power solution is:
* **One 12 V, 3 A DC adapter**
* **One 5 V buck converter** rated for at least 3 A to power the MG995 servo, 28BYJ-48 stepper, ESP32, and ultrasonic sensor.
