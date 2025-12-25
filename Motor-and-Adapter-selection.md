# 🛠️ Motor and Adapter Selection – Mini CNC Plotter

This document explains the motor and power adapter selection for a mini CNC plotter using an **ESP32 controller** and stepper motors for precise motion.

---

## ✅ Assumptions

- Controller: **ESP32**
- Drive: **GT2 belt + pulley**
- Pulley teeth = 20, pitch = 2 mm  
- Efficiency ≈ 0.9  
- Coefficient of friction ≈ 0.2  
- Factor of Safety (FOS) = 1.5  
- g = 9.81 m/s²  

---

## 🔵 X-AXIS MOTOR CALCULATIONS

### Mass of moving parts

| Component | Mass (g) |
|----------|----------|
| Base plate | 120 |
| Side plates | 80 |
| Motor mount | 70 |
| Carriage + bearings | 150 |
| Pen holder | 50 |
| **Total** | **470 g = 0.47 kg** |

### Force
F = m × g = 0.47 × 9.81 = 4.61 N
F_net = 4.61 × 0.2 = 0.92 N


### Pulley radius
r = (20 × 2) / (2π) = 6.37 mm = 0.00637 m


### Torque
T = F_net × r = 0.92 × 0.00637 = 0.00586 N·m
T_required = 0.00586 × 1.5 ≈ 0.009 N·m


### ✅ Motor Selected (X-Axis)
**NEMA 17 Stepper Motor**  
Torque ≈ 0.4 N·m (4 kg·cm), Current ≈ 1.5–2 A

---

## 🟢 Y-AXIS MOTOR CALCULATIONS

Assuming similar load as X-axis:
T_required ≈ 0.009 N·m


### ✅ Motor Selected (Y-Axis)
**NEMA 17 Stepper Motor** (same as X-axis)

---

## 🟣 Z-AXIS MOTOR CALCULATIONS (Pen Lift)

### Mass to be lifted
| Component | Mass (g) |
|----------|----------|
| Pen + holder | 50 |
| Mount & guides | 70 |
| **Total** | **120 g = 0.12 kg** |

### Force & Torque
F = 0.12 × 9.81 = 1.18 N
r = 4 mm = 0.004 m
T = 1.18 × 0.004 = 0.0047 N·m
T_required = 0.0047 × 1.5 ≈ 0.007 N·m


### ✅ Motor Selected (Z-Axis)
**28BYJ-48 Stepper Motor**  
Torque ≈ 0.03 N·m, Current ≈ 0.5 A

---

## ⚙️ DRIVER SELECTION

For NEMA 17 motors:
- **A4988** or **DRV8825** stepper drivers  
- Up to 2 A, microstepping supported  
✔ Compatible with ESP32

---

## 🔌 POWER ADAPTER CALCULATIONS

### Current requirement

| Load | Current (A) |
|------|-------------|
| X-axis motor | 1.5 |
| Y-axis motor | 1.5 |
| Z-axis motor | 0.5 |
| ESP32 & logic | 0.3 |
| **Total** | **3.8 A** |

V = 12 V
P = V × I = 12 × 3.8 ≈ 45.6 W


With safety margin → ~60 W

### ✅ Adapter Selected
**12V, 5A DC Power Adapter**

---

## 📌 FINAL SUMMARY

| Axis | Motor | Torque | Current |
|------|--------|--------|----------|
| X | NEMA 17 | 0.4 N·m | 1.5–2 A |
| Y | NEMA 17 | 0.4 N·m | 1.5–2 A |
| Z | 28BYJ-48 | 0.03 N·m | 0.5 A |

**Drivers:** A4988 / DRV8825  
**Controller:** ESP32  
**Adapter:** 12V – 5A DC  

---

## 🧾 Conclusion

The selected motors and power adapter provide sufficient torque, current, and safety margin for reliable operation of the mini CNC plotter with ESP32-based control.

---
