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
