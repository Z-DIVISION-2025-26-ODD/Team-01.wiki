# 🛠️ Motor and Adapter Selection – Mini CNC Plotter (Using 28BYJ-48)

This document explains the motor and power adapter selection for a mini CNC plotter using an **ESP32 controller** and **28BYJ-48 stepper motors** for all X, Y, and Z motions.

---

## ✅ Assumptions

- Controller: **ESP32**
- Motors: **28BYJ-48 Stepper Motors (5V)**
- Drive: **GT2 belt + pulley for X & Y**
- Z-axis: **Lead screw / linear guide for pen lift**
- Pulley teeth = 20, pitch = 2 mm  
- Coefficient of friction ≈ 0.2  
- Factor of Safety (FOS) = 1.5  
- Gravity, g = 9.81 m/s²  

---

## 🔵 X-AXIS MOTOR CALCULATIONS

### Mass of moving parts

| Component | Mass (g) |
|----------|----------|
| Base plate | 120 |
| Side plates | 80 |
| Carriage + bearings | 150 |
| Pen holder | 50 |
| Motor mount | 70 |
| **Total** | **470 g = 0.47 kg** |

### Force
F = m × g = 0.47 × 9.81 = 4.61 N
F_net = 4.61 × 0.2 = 0.92 N


### Pulley radius
r = (20 × 2) / (2π) = 6.37 mm = 0.00637 m


### Torque
T = F_net × r = 0.92 × 0.00637 = 0.00586 N·m
T_required = 0.00586 × 1.5 ≈ 0.0088 N·m


### ✅ Motor Selected (X-Axis)
**28BYJ-48 Stepper Motor**  
Rated torque ≈ **0.03 N·m**  
✔ Sufficient for required torque.

---

## 🟢 Y-AXIS MOTOR CALCULATIONS

Assuming similar load as X-axis:

T_required ≈ 0.0088 N·m


### ✅ Motor Selected (Y-Axis)
**28BYJ-48 Stepper Motor**  
Rated torque ≈ **0.03 N·m**  
✔ Adequate for Y-axis motion.

---

## 🟣 Z-AXIS MOTOR CALCULATIONS (Pen Lift)

### Mass to be lifted

| Component | Mass (g) |
|----------|----------|
| Pen + holder | 50 |
| Z mount & guides | 70 |
| **Total** | **120 g = 0.12 kg** |

### Force & Torque
F = 0.12 × 9.81 = 1.18 N
r = 4 mm = 0.004 m
T = 1.18 × 0.004 = 0.0047 N·m
T_required = 0.0047 × 1.5 ≈ 0.007 N·m


### ✅ Motor Selected (Z-Axis)
**28BYJ-48 Stepper Motor**  
Rated torque ≈ **0.03 N·m**  
✔ Suitable for pen up/down.

---

## ⚙️ DRIVER SELECTION

For 28BYJ-48 motors:
- **ULN2003 Driver Board**
- Input: 5V logic
- Simple interface with ESP32 GPIO

✔ Compatible with ESP32.

---

## 🔌 POWER ADAPTER CALCULATIONS

### Current Requirement

| Load | Current (A) |
|------|-------------|
| X-axis motor | 0.24 |
| Y-axis motor | 0.24 |
| Z-axis motor | 0.24 |
| ESP32 & logic | 0.30 |
| **Total** | **1.02 A** |

V = 5 V
P = V × I = 5 × 1.02 ≈ 5.1 W




With safety margin → ~8 W

### ✅ Adapter Selected
**5V, 2A DC Power Adapter**

---

## 📌 FINAL SUMMARY

| Axis | Motor | Torque | Current |
|------|--------|--------|----------|
| X | 28BYJ-48 | 0.03 N·m | 0.24 A |
| Y | 28BYJ-48 | 0.03 N·m | 0.24 A |
| Z | 28BYJ-48 | 0.03 N·m | 0.24 A |

**Drivers:** ULN2003  
**Controller:** ESP32  
**Power Adapter:** 5V – 2A DC  

---

## 🧾 Conclusion

Using **28BYJ-48 stepper motors** on all three axes provides a low-cost and simple solution for a mini CNC plotter. The motors meet the torque requirements for lightweight plotting tasks, and a 5V–2A power adapter is sufficient for safe and reliable operation with the ESP32 controller.

---

