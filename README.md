## 3-LED Indicator Board

This project is a simple **LED indicator/test board** designed in **EasyEDA**. The board uses a DC barrel jack input to power three individual LEDs (Red, Blue, Green), each with its own current-limiting resistor.

### Features

* DC barrel jack power input
* Three LEDs: LED1 (Red), LED2 (Blue), LED3 (Green)
* Individual series resistors (R1, R2, R3) for current limiting
* Compact single-sided PCB layout
* Mounting holes for enclosure or panel fixing

### Basic Working

The circuit drives each LED through a dedicated resistor:

```
DC Input → Resistor → LED → Ground
```

All three LED branches are connected in **parallel** across the supply.

### Applications

* Power/status indication
* LED testing module
* Basic electronics learning project
* Visual debugging indicator in DIY projects

### Input Voltage

* Depends on LED forward voltage and resistor values used
* Typical operating range: **5–12 V DC**

