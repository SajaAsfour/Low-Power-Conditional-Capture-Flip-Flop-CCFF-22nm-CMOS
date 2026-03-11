# ⚡ Low-Power Conditional Capture Flip-Flop (CCFF) – 22nm CMOS

## 📌 Project Overview

This project presents the **design, simulation, and analysis of a Low-Power Conditional Capture Flip-Flop (CCFF)** implemented using **22nm CMOS technology**.
The goal of this design is to **reduce unnecessary clock switching activity** in synchronous digital systems, which is one of the major sources of power consumption.

The proposed CCFF uses **data-dependent clock gating** to enable the clock only when the input data changes, significantly reducing dynamic and clock power consumption while maintaining correct flip-flop behavior. 

---

## 🎯 Motivation

In conventional **master–slave flip-flops**, the clock signal propagates internally every clock cycle even if the data does not change.
This results in **unnecessary switching activity and wasted power**.

The proposed **Conditional Capture Flip-Flop (CCFF)** solves this issue by enabling the clock **only when a data update is required**. 

---

## 🏗️ CCFF Architecture

The CCFF is composed of several functional blocks working together to enable conditional data capture:

1. **XOR Comparator**
   Compares the input data **D** with the stored output **Q**.

2. **Enable Latch**
   Stabilizes the enable signal to prevent glitches.

3. **Clock Gating Logic (AND Gate)**
   Allows the clock to pass only when an update is needed.

4. **Clock Inverter Chain**
   Generates the gated clock signals.

5. **Master–Slave Latch Structure**
   Stores the data and ensures edge-triggered flip-flop operation. 

---

## ⚙️ Design Methodology

The design and evaluation were performed using the following steps:

* Transistor-level design of CCFF.
* Layout implementation using **Electric VLSI design system**.
* **Pre-layout simulation** for functionality and power evaluation.
* **Post-layout simulation** including parasitic extraction.
* Comparison against a **conventional master–slave flip-flop**.

---

## 🧪 Experimental Setup

To evaluate the performance realistically, a **32-bit register bank** was constructed for both designs:

* Conventional Flip-Flop (FF)
* Proposed CCFF

Both designs were simulated under identical conditions:

* Same **clock frequency**
* Same **supply voltage**
* Same **load capacitance**
* Same **data activity patterns**

This ensures a **fair comparison of power and timing performance**. 

---

## 📊 Key Results

### ⚡ Power Reduction

The proposed CCFF achieves approximately:

**~45% reduction in clock power consumption**

compared to a conventional flip-flop design. 

### ⏱ Timing

Timing parameters evaluated include:

* Setup Time (tsetup)
* Hold Time (thold)
* Clock-to-Q Delay (tclk→Q)

Results show **acceptable timing overhead** while maintaining correct functionality.

### 📐 Area

The CCFF introduces an **area overhead (~27–30%)** due to the added control logic such as XOR, enable latch, and clock gating circuitry. 

---

## 🧾 Tools Used

* Electric VLSI Design System
* SPICE Simulation
* 22nm CMOS Technology Model
* Transistor-Level Circuit Design

---

## 📂 Repository Contents

```
paper         → Research paper
presentation  → Project presentation
```

---

## 📈 Advantages of CCFF

✔ Significant reduction in clock power
✔ Reduced internal switching activity
✔ Maintains correct edge-triggered behavior
✔ Suitable for low-power digital systems

---

## ⚠️ Limitations

* Increased circuit area due to additional control logic
* Slight increase in clock-to-Q delay

---

## 👩‍💻 Authors

* **Saja Asfour**
* **Miassar Shamla**
* **Talin Bayatnah**

Department of Electrical and Computer Engineering
Birzeit University – Palestine

---

## 📚 References

* Kang et al., *Conditional Capture Flip-Flop for Statistical Power Reduction*, IEEE VLSI Systems.
* Mahmood et al., *High Performance and Low Power Conditional Discharge Flip-Flop*, IEEE VLSI Systems.

---

## ⭐ Acknowledgment/

This project was developed as part of a **IC course**, focusing on low-power sequential circuit design and layout implementation.

---

💡 *If you found this project useful, consider giving the repository a star.*
