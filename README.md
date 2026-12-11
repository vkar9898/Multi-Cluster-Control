# Multi-Cluster-Control
One PCB that controls 4 real car instrument clusters independently, from 1980s analogue gauges requiring AC, to modern CAN-bus dashboards, all running independently from a single ESP32.

# Why I made this
I made this project mostly because I had a lot of car dashboards around, and wanted to use them independently! This would include things such as simply showing time, CPU/GPU temp, HDD write speed, and other things that traditionally take up a spot on the screen. However, it will not be limited to this, as I am also planning on connecting them to racing games like Trackmania Nations Forever, BeamNG (not a racing game), and others. Other than that, I suppose this would just be a fun project. It includes PCB making and a lot of wiring (each cluster has around 20 wires), so I thought it'd be cool, and so far it has been.

# Pictures

<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/render_1.png" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/raytraced_top.png" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/PCB.png" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/raytraced_angle.png" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/render_2.png" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/SHELF.jpg" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/Wiring/Wiring.svg" width="400">

# How it works

The board takes 12V in via 2 barrel jacks, each 4A, makes the other voltages it needs, and uses an ESP32-S3 to recreate every signal the four clusters need to function, such as CAN messages, square, sine AC waves, and warning lights. Each numbered zone below matches the image

<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/labelled pcb.png" width="400">

### 1. Power in + protection
Power comes in through two 12V barrel jacks (DC1, DC2), and each one feeds its own rail:
DC1: F10, X-90, and the 24V boost
DC2: W126, GT86 and the 5V supply

Splitting it is necessary, as the clusters draw roughly 1-2A depending on the amount of functions operating, and an 8A PSU would be more difficult to pursue.

Each input has:
 - a replaceable 5 A fuse (FH1, FH2)
 - a TVS diode (D2, D4)
 - A P-MOSFET (Q1, Q2)
 - A 470uF capacitor (C1, C2)
 - An INA226 (U6, U7) that measured voltage and current on the rail
  
### 2. 5V / 3.3V regulators
An AP63205 buck (U1) steps 12V down to 5V, and an AP2112K LDO (U2) then steps 5V down to 3.3V for the ESP32 and logic chips. The red LED's are there to show power is present

### 3. 24V boost
An MT3608 boost converter (U3) steps 12V up to roughly 24V. The X-90's tachometer expects a signal higher than 12V, and in practice, 24V was the most consistent. 

### 4. ESP32-S3 + USB C
The ESP32-S3-WROOM-1 is the main brain of the board. It receives telemetry data from the PC over USB or Wi-Fi and works out what every needle and light should show. The USB-C port is for programming and serial data, with an ESD protection chip (D8 on the data lines).

### 5. CAN bus 1: GT86
The GT86 cluster gets most of its telemetry over CAN. An MCP25625 (U19) is a CAN controller and transceiver, it talks to the ESP32 over SPI and runs from its own crystal (X1). An NUP2105 (D15) protects the bus lines, and a slide switch (SW4) turns the split 120 ohm termination (R77, R78) on or off.

### 6. CAN bus 2: F10
The BMW F10 cluster runs entirely on CAN. This bus uses the ESP32's built in CAN controller with an SN65HVD230 transceiver (U17) plus an NUP2105 for proection (D14) and its own termination switch (SW3, with R75 and R76).

### 7. Gauge + warning-light drivers
The X-90 and W126 clusters need individual wires switched for every warning light. Four TPIC68595 power shift registers (U12-U15) are chained together, giving 32 outputs from 4 ESP32 pins. Each output sinks a lamp directly, such as indicators, oil, brake, etc.

Other signals are generated separately:
 - W126 illumination + indicators are switched high by SS8550 transistors (Q19-22)
 - Tacho and speed pulses are made by transistors Q17 and Q18 pulled up to the right voltage. The W126 speed signal is AC coupled to mimic a real sensor
 - Temperature, fuel and oil gauges on the W126 and X90 are driven by A03400A MOSFETS (Q11-Q15) with PWM, which imitates the resistance of the car's sender units
 - The X-90 speedometer is an X27.168 stepper motor, driven by a DRV8833 (U18)

### 8. Cluster power switched + current sense
Every cluster has its own 12V feed that the ESP32 can turn on or off. 
Each feed has:
 - An AO4407a P-MOSFET switch with a small transistor to drive it
 - A 10 milliohm shunt resistor
 - an INA226 current monitor

The ESP32 can see how much each cluster draws, and an overcurrent alert (the TRIP line) lets it cut power to a single cluster if something goes wrong.

### 9. PWM controller + 5V logic
A PCA9635 (U16) PWM chip on the I2C bus generates the gauge PWM signals and also drives the cluster power-switch enable and the boost enable, a 74AHCT125 (U5) converts the shift register signals from 3.3V to 5V so they work reliably

### 10. Sensor sockets
Two plug-in sockets on the edge of the board, them being:
 - J1, for an ambient light sensor. It sees through the F10-shaped window in the lid and dims the clusters when the room is dark.
 - J2, for an LD2410C 24GHz radar, it detects when someone is in the room so the clusters can wake up r go to seep, and it works through the plastic case

### Connectors
CN1 - W126, 12V, tach, speed, gauges, lamps
CN2 - X-90, 12V, tach, gauges, X27 speedo, lamps
CN3 - GT86, 12V, CAN, fuel, lamps
CN4 - F10, 12V, CAN



# How it goes together

The assembly is pretty simple
1. Print the case and lid
2. Solder ESP32, DC jacks and headers
3. Put the board on the four cylinders and screw it down from underneath into the 35mm standoffs
4. Plug in the light sensor and the radar
5. Screw the lid on into the tops of the standoffs.

Print settings: PLA, 0.2mm layer height, 20% infill.

Supports: on, tree supports

###Firmware
The firmware is a PlatformIO project

Currently its still test/bench firmware, not the final, some commands:
 - status: shows what is on
 - 'w126', 'x90', 'gt86', 'f10': selects a cluster
 - 'tpic', 'pca', 'can1', 'can2', 'i2cscan': low-level tests for the shift registers, PWM chip, etc
 - 'off': turns everything off
 - 'help': litss the commands

# BOM

| Section | Item | Supplier | Qty | Price | Total |
|---|---|---|---:|---:|---:|
| JLCPCB | [Multi-Cluster-Control PCB (2-layer, 100×120 mm, HASL, green)](https://jlcpcb.com) | JLCPCB | 5 | 1.96 | 9.80 |
| JLCPCB | [Economic PCBA, top side (all parts except U4, DC1/DC2, J1/J2)](https://jlcpcb.com) | JLCPCB | 2 | 70.69 | 141.37 |
| JLCPCB | [Keystone 3568 mini blade fuse holder (C5249699, idle-parts stock)](https://jlcpcb.com/partdetail/C5249699) | JLCPCB | 4 | 1.21 | 4.84 |
| JLCPCB | Shipping (DHL) and remaining fees | JLCPCB | 1 | 11.99 | 11.99 |
| AliExpress | [ESP32-S3-WROOM-1-N8 module (variant N8 / ESP32-S3-WROOM-1)](https://www.aliexpress.com/item/1005009821177670.html) | AliExpress | 1 | 3.83 | 3.83 |
| AliExpress | [DC-005 5.5×2.1 mm DC jack, 10 pcs](https://www.aliexpress.com/item/4001206395694.html) | AliExpress | 1 | 1.15 | 1.15 |
| AliExpress | [KF2EDGK 3.81 mm 10-pin plug, 3 pcs (CN1–CN3)](https://www.aliexpress.com/item/1005003772335286.html) | AliExpress | 2 | 3.27 | 6.54 |
| AliExpress | [KF2EDGK 3.81 mm 4-pin plug, 3 pcs (CN4)](https://www.aliexpress.com/item/1005003772335286.html) | AliExpress | 1 | 1.90 | 1.90 |
| AliExpress | [Mini (ATM) blade fuse 5 A, 10 pcs (FH1/FH2)](https://www.aliexpress.com/item/1005004416658481.html) | AliExpress | 1 | 3.16 | 3.16 |
| AliExpress | [12 V 4 A power adapter, AU plug (DC1, DC2)](https://www.aliexpress.com/item/1005013235953303.html) | AliExpress | 2 | 3.79 | 7.58 |
| AliExpress | [X27.168 stepper motor (X-90 speedo)](https://www.aliexpress.com/item/1005012487110852.html) | AliExpress | 1 | 3.23 | 3.23 |
| AliExpress | [20-core 20 AWG cable, 1 m (W126, X-90)](https://www.aliexpress.com/item/1005005392972521.html) | AliExpress | 2 | 8.20 | 16.40 |
| AliExpress | [14-core 22 AWG cable, 1 m (GT86)](https://www.aliexpress.com/item/1005005392972521.html) | AliExpress | 1 | 4.85 | 4.85 |
| AliExpress | [10-core 22 AWG cable, 1 m (F10)](https://www.aliexpress.com/item/1005005392972521.html) | AliExpress | 1 | 3.94 | 3.94 |
| AliExpress | [M3 × 35 mm female-female brass standoff, 10 pcs (case)](https://www.aliexpress.com/item/32911727788.html) | AliExpress | 1 | 1.56 | 1.56 |
| AliExpress | [M3 × 12 mm button-head screw, 50 pcs (case)](https://www.aliexpress.com/item/1005002357962115.html) | AliExpress | 1 | 2.08 | 2.08 |
| AliExpress | Shipping | AliExpress | 1 | 16.31 | 16.31 |
| AliExpress | Coupon | AliExpress | 1 | -3.50 | -3.50 |
| AliExpress | GST (10%) | AliExpress | 1 | 7.25 | 7.25 |
| **TOTAL** | | | | | **244.28** |

Bought later: LD2410C for the radar detection, second ESP32
