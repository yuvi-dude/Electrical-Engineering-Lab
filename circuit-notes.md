# Circuit Design Notes ⚡

## Introduction

This document contains important formulas, design principles, and circuit analysis notes used in electrical engineering projects within this repository.

These notes serve as a quick reference for circuit design, analysis, and troubleshooting.

---

# Ohm's Law

Ohm's Law describes the relationship between voltage, current, and resistance in an electrical circuit.

genui{"math_block_widget_always_prefetch_v2":{"content":"V = IR"}}

Where:

* **V** = Voltage (Volts)
* **I** = Current (Amperes)
* **R** = Resistance (Ohms)

## Basic Circuit Representation

```mermaid
flowchart LR
Voltage_Source --> Resistor
Resistor --> Ground
```

---

# Voltage Divider

Voltage divider circuits are used to obtain a desired voltage level from a larger voltage source.

V_{out} = V_{in} \frac{R_2}{R_1 + R_2}

## Voltage Divider Circuit

```mermaid
flowchart LR
Vin --> R1
R1 --> Vout
Vout --> R2
R2 --> Ground
```

---

# RC Filter Circuit

RC circuits are commonly used to filter signals in analog electronics.

## Low Pass Filter Block Diagram

```mermaid
flowchart LR
Input_Signal --> Resistor
Resistor --> Capacitor
Capacitor --> Ground
Resistor --> Output
```

## Applications

* Signal filtering
* Noise reduction
* Audio processing

---

# Power Dissipation in Resistors

Electrical components dissipate power in the form of heat.

P = VI

Where:

* **P** = Power (Watts)
* **V** = Voltage (Volts)
* **I** = Current (Amperes)

---

# Future Notes

Future additions to this document may include:

* Transistor amplifier calculations
* Power electronics design equations
* Filter design equations
* Control system formulas
