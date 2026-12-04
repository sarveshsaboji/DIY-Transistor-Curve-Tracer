# DIY Transistor Curve Tracer

An Arduino-based DIY project to study and measure the electrical characteristics of transistors.

## 1. Project Overview

The objective of this project is to develop a low-cost transistor curve tracer capable of plotting the electrical characteristics of semiconductor devices.

The initial focus is on measuring the output characteristics of an NPN BJT in Common Emitter (CE) configuration.

The main characteristic to be plotted is:

- Collector current (\(I_C\)) versus collector-emitter voltage (\(V_{CE}\))
- For different base-current (\(I_B\)) values

The project will initially use a BC547B transistor and Arduino Uno.

## 2. Project Goals

- Generate adjustable control voltages using Arduino PWM.
- Convert PWM signals into smoother DC control signals using RC filters.
- Develop transistor control and measurement circuits.
- Measure transistor electrical characteristics.
- Plot and analyse the measured characteristics.
- Eventually extend the design to other semiconductor devices.

## 3. Hardware

| Component | Purpose |
|---|---|
| Arduino Uno | PWM generation and measurement |
| BC547B | NPN transistor under test |
| BD139 | Driver-stage development |
| LM358 | Op-amp experiments |
| 10 kΩ resistor | RC filter |
| 1 µF capacitor | RC filter |
| 10 Ω, 1 W resistor | Current-sensing experiments |
| Multimeter | Voltage measurements |
| Breadboard and jumper wires | Prototyping |

## 4. Development Progress

### Experiment 01 — Arduino PWM Generation

**Objective:** Understand Arduino PWM output and measure its average voltage.

- PWM pin: D9
- PWM values tested: 0, 64, 128, 192, 255
- Measurement instrument: Digital multimeter

**Observation:** The multimeter displayed approximately the expected average voltage for each PWM setting.

This established the basic PWM generation technique.

### Experiment 02 — RC Low-Pass Filter

**Objective:** Convert the PWM signal into a smoother voltage.

Circuit parameters:

- Resistance: 10 kΩ
- Capacitance: 1 µF

Time constant:


RC = 10\,000 \times 1\mu F = 10ms


Approximate settling time: 50ms



**Observation:** The RC circuit smoothed the PWM output. The measured output was approximately 4.94–4.95 V at maximum PWM.

The output voltage also dropped when an external load was connected, demonstrating that the RC output is a control signal rather than a power supply.

### Experiment 03 — RC Transient Response

**Objective:** Observe the charging and discharging behaviour of the RC filter.

- Arduino PWM output: D9
- Analog measurement input: A0
- PWM values: 0 and 128
- Measurement software: Arduino Serial Plotter

**Observation:** The output voltage increased and decreased gradually when the PWM value changed.

Measured values showed some deviation from the theoretical values. Further calibration may be required.

### Experiment 04 — Adjustable DC Control Voltage

**Objective:** Control the filtered output voltage through the Arduino Serial Monitor.

The PWM value was entered manually without uploading new code for every change.

**Experimental results:**

| PWM value | Measured voltage |
|---:|---:|
| 155 | 3.270 V |
| 65 | 1.623 V |
| 62 | 1.486 V |
| 60 | 1.417 V |
| 56 | 1.281 V |
| 54 | 1.251 V |
| 98 | 2.121 V |
| 125 | 2.742 V |
| 191 | 3.998 V |
| 24 | 0.733 V |
| 240 | 4.941 V |
| 255 | 5.000 V |

**Observation:** The output voltage increased with the PWM value. The measurements were not perfectly proportional to the theoretical values, indicating that measurement calibration and settling time need further investigation.

## 5. Current Project Status

Completed:
- Arduino PWM generation
- RC low-pass filter implementation
- RC transient response observation
- Serial-based adjustable voltage control

In progress:
- Transistor driver circuit
- Base-current control
- Collector-emitter voltage control
- Current measurement circuit

## 6. Future Work

1. Design and test the transistor driver stage.
2. Develop adjustable base-current control.
3. Develop collector-emitter voltage control.
4. Measure collector current.
5. Generate transistor output characteristic curves.
6. Compare experimental results with LTspice simulations.

## 7. Tools and Software

- Arduino IDE
- LTspice
- Digital multimeter
- GitHub
- Python (planned for plotting and data analysis)

---

**Project status:** Under development

**Author:** Sarvesh Saboji
