## 10.1 Motor selection

## 10.1.1 Physical Parameter & Capacity Calculations

### A. Hopper Volume & Mass Capacity (Gate Control: MG995 Servo)
The hopper is geometrically modeled as a combination of a upper conical **frustum** and a lower **cylindrical neck**.

* **Top Radius ($R$):** $65 \text{ mm}$
* **Bottom Neck Radius ($r$):** $23 \text{ mm}$
* **Neck Height ($h_{\text{neck}}$):** $15 \text{ mm}$
* **Sloped Frustum Height ($h_{\text{frustum}}$):** $82 \text{ mm}$
* **Dry Food Bulk Density ($\rho$):** $0.45 \text{ g/cm}^3$

#### Cylinder Neck Volume ($V_{\text{cyl}}$)
$$V_{\text{cyl}} = \pi \times r^2 \times h_{\text{neck}} = \pi \times 23^2 \times 15 \approx 24,929 \text{ mm}^3$$

#### Conical Frustum Volume ($V_{\text{frustum}}$)
$$V_{\text{frustum}} = \frac{1}{3} \pi \times h_{\text{frustum}} \times (R^2 + Rr + r^2)$$

$$V_{\text{frustum}} = \frac{1}{3} \pi \times 82 \times (65^2 + (65 \times 23) + 23^2) \approx 536,331 \text{ mm}^3$$

#### Total Hopper Volume ($V_{\text{total}}$)
$$V_{\text{total}} = V_{\text{cyl}} + V_{\text{frustum}} = 24,929 + 536,331 = 561,260 \text{ mm}^3 \approx 561 \text{ cm}^3$$

#### Total Food Mass in Hopper
$$\text{Mass Capacity} = V_{\text{total}} \times \rho = 561 \text{ cm}^3 \times 0.45 \text{ g/cm}^3 \approx 252.45 \text{ g} \approx \mathbf{250 \text{ g}}$$

---

### B. Rotatory Shaft Compartment Volume (Dispenser Control: 28BYJ-48 Stepper)
The internal volume of a single food compartment is derived using a **trapezoidal cross-section** extended across the length of the rotary shaft.

* **Parallel Sides ($a, b$):** $12.433 \text{ mm}$ and $45.847 \text{ mm}$
* **Trapezoid Height ($h_{\text{trap}}$):** $21.29 \text{ mm}$
* **Shaft Length ($L$):** $50 \text{ mm}$

#### Cross-Sectional Area ($A$)
$$A = \frac{a + b}{2} \times h_{\text{trap}} = \frac{12.433 + 45.847}{2} \times 21.29 \approx 619.95 \text{ mm}^2$$

#### Individual Compartment Volume ($V_{\text{comp}}$)
$$V_{\text{comp}} = A \times L = 619.95 \times 50 = 30,997.5 \text{ mm}^3 \approx 31 \text{ cm}^3$$

#### Food Mass Per Serving (Single Core Rotation Index)
$$\text{Mass per Serving} = V_{\text{comp}} \times \rho = 31 \text{ cm}^3 \times 0.45 \text{ g/cm}^3 = 13.95 \text{ g} \approx \mathbf{14 \text{ g}}$$

Since the rotary dispenser features **5 identical compartments**, each indexing sequence dispenses exactly $14 \text{ g}$. The total food capacity output per full rotation ($360^\circ$) is:

$$5 \times 14 \text{ g} = 70 \text{ g}$$

---

## 10.1.2 Motor Selection & Sizing Justification

### 1. Rotatory Dispenser: 28BYJ-48 Stepper Motor
* **Function:** Indexes the compartmentalized shaft to drop exactly **14 g** of dry food per step.
* **Torque Profile:** The 28BYJ-48 incorporates an internal 1:64 reduction gear-train, delivering a holding/pull-out torque of roughly **$0.3\text{–}0.4 \text{ kg}\cdot\text{cm}$** at 5V.
* **Engineering Evaluation:** Because the dry food payload per single compartment is small ($14\text{ g}$), the internal friction of the kibble against the walls is the primary structural load. The 1:64 geartrain provides sufficient mechanical advantage to rotate smoothly without losing steps, provided mechanical assembly clearances minimize binding.

### 2. Hopper Gate / Flap Mechanism: MG995 Servo Motor
* **Function:** Operates the primary throat valve/flap to regulate food delivery into the lower assembly.
* **Torque Profile:** High stall torque configuration providing up to **$10 \text{ kg}\cdot\text{cm}$ at 4.8V** (stretching to $12 \text{ kg}\cdot\text{cm}$ if driven at 6V).
* **Engineering Evaluation:** With a maximum static column weight of $\approx 250\text{ g}$ ($0.25\text{ kg}$) above the flap, the MG995 offers an exceptionally high safety factor. This ensures that even under rapid dynamic sorting or unexpected kibble jamming at the gate, the servo provides enough torque to clear blockages.

### 3. Lead Screw Auxiliary Mechanism: 100 RPM DC Gear Motor
* **Function:** Drives an auxiliary linear actuator or agitator paddle to keep food loose and moving.
* **Torque Profile:** Operating at 12V with a 100 RPM output, this motor class safely delivers between **$1.5\text{–}3.0 \text{ kg}\cdot\text{cm}$** depending on precise gearbox selection.
* **Engineering Evaluation:** The low rotational speed (100 RPM) prevents structural crushing or powdering of the dry pet food while providing high, continuous linear driving force through the lead screw mechanism.

---

## 10.1.3 Electrical & Power Calculations

While mechanical payload capacities dictate physical dimensions, system power requirements are computed explicitly from the electrical consumption parameters of the selected components.

### A. Power Consumption Per Component

* **100 RPM DC Gear Motor (12 V Rail)**
  * Rated Voltage = $12 \text{ V}$
  * Typical Operating Current = $0.5 \text{ A}$
  $$P = V \times I = 12 \times 0.5 = 6.0 \text{ W}$$

* **28BYJ-48 Stepper Motor (5 V Rail)**
  * Rated Voltage = $5 \text{ V}$
  * Typical Operating Current = $0.24 \text{ A}$
  $$P = 5 \times 0.24 = 1.2 \text{ W}$$

* **MG995 Servo Motor (5 V Rail)**
  * Rated Voltage = $5 \text{ V}$
  * Design Current Limit = $1.2 \text{ A}$
  $$P = 5 \times 1.2 = 6.0 \text{ W}$$

* **ESP32 Microcontroller + HC-SR04 Ultrasonic Sensor (5 V Rail)**
  * ESP32 Operating Current $\approx 0.20 \text{ A}$
  * HC-SR04 Operating Current $\approx 0.015 \text{ A}$
  $$P = 5 \times (0.20 + 0.015) = 1.075 \text{ W}$$

---

### B. Total Continuous Current Requirements

* **12 V Bus Requirement:**
  Only the main DC gear motor operates directly on the raw 12V supply.
  $$I_{12\text{V}} = 0.5 \text{ A}$$

* **5 V Bus Requirement:**
  Sum of all downstream microelectronics, sensor logic, and 5V dynamic actuator loads:
  $$I_{5\text{V}} = 1.2 \text{ A} + 0.24 \text{ A} + 0.20 \text{ A} + 0.015 \text{ A} = 1.655 \text{ A}$$

---

### C. Adapter Selection & Power Over-Provisioning
To account for transient inductive spikes, inrush startup currents, and motor-stall conditions, a **50% safety headroom margin** ($1.5\times$ scaling factor) is enforced.

#### 12 V Rail Requirements
$$I_{\text{design\_12V}} = 0.5 \text{ A} \times 1.5 = 0.75 \text{ A}$$
* *Standard Rating Choice:* **12 V, 2 A Minimum** (**12 V, 3 A Recommended** for complete thermal headroom).

#### 5 V Rail Requirements
$$I_{\text{design\_5V}} = 1.655 \text{ A} \times 1.5 \approx 2.48 \text{ A}$$
* *Standard Rating Choice:* **5 V, 3 A Regulated Step-Down Converter**.

---

## 10.1.4 Power System Summary

| Component Component | Nominal Voltage | Design Operating Current | Total Peak Power Allocation |
| :--- | :---: | :---: | :---: |
| 100 RPM DC Motor | 12 V | 0.50 A | 6.0 W |
| 28BYJ-48 Stepper Motor | 5 V | 0.24 A | 1.2 W |
| MG995 High-Torque Servo | 5 V | 1.20 A | 6.0 W |
| ESP32 Logic + HC-SR04 | 5 V | 0.215 A | 1.075 W |
| **System Total** | — | — | **$\approx$ 14.3 W** |

---

## 5. Deployment Recommendation

For a robust and resilient implementation, configure your power distribution network around the following hardware specifications:

1. **Main Wall Power Adapter:** A single **12 V, 3 A DC barrel-jack adapter** supplying the primary high-voltage bus.
2. **Downstream Voltage Regulation:** A high-efficiency **5 V, 3 A synchronous Buck Converter** tied directly to the 12V bus to smoothly drive the ESP32, HC-SR04 sensor, 28BYJ-48 stepper, and the high-transient MG995 servo motor.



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
