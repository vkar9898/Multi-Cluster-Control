# Multi-Cluster-Control
One PCB that controls 4 real car instrument clusters independently, from 1980s analogue gauges requiring AC, to modern CAN-bus dashboards, all running independently from a single ESP32.

# Why I made this
I made this project mostly because I had a lot of car dashboards around, and wanted to use them independently! This would include things such as simply showing time, CPU/GPU temp, HDD write speed, and other things that traditionally take up a spot on the screen. However, it will not be limited to this, as I am also planning on connecting them to racing games like Trackmania Nations Forever, BeamNG (not a racing game), and others. Other than that, I suppose this would just be a fun project. It includes PCB making and a lot of wiring (each cluster has around 20 wires), so I thought it'd be cool, and so far it has been.

# Pictures

<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/render_1.png" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/raytraced_top.png" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/labelled pcb.png" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/PCB.png" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/raytraced_angle.png" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/render_2.png" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/images/SHELF.jpg" width="400">
<img src="https://github.com/vkar9898/Multi-Cluster-Control/blob/main/Wiring/Wiring.svg" width="400">


# BOM

| Section | Item | Supplier | Qty | Price | Total |
|---|---|---|---:|---:|---:|
| JLCPCB | [Multi-Cluster-Control PCB (2-layer, 100×120 mm, HASL, green)](https://jlcpcb.com) | JLCPCB | 5 | 1.96 | 9.80 |
| JLCPCB | [Economic PCBA, top side (all parts except U4, DC1/DC2, J1/J2)](https://jlcpcb.com) | JLCPCB | 2 | 70.69 | 141.37 |
| JLCPCB | [Keystone 3568 mini blade fuse holder (C5249699, idle-parts stock)](https://jlcpcb.com/partdetail/C5249699) | JLCPCB | 4 | 1.21 | 4.84 |
| JLCPCB | Shipping (DHL) and remaining fees | JLCPCB | 1 | 11.99 | 11.99 |
| AliExpress | [ESP32-S3-WROOM-1-N8 module (variant N8 / ESP32-S3-WROOM-1)](https://www.aliexpress.com/item/1005009821177670.html) | AliExpress | 2 | 3.39 | 6.78 |
| AliExpress | [DC-005 5.5×2.1 mm DC jack, 10 pcs](https://www.aliexpress.com/item/4001206395694.html) | AliExpress | 1 | 1.06 | 1.06 |
| AliExpress | [2.54 mm female header 1×5, 10 pcs (J2; one cut to 3 for J1)](https://www.aliexpress.com/item/1005012221919117.html) | AliExpress | 1 | 1.62 | 1.62 |
| AliExpress | [KF2EDGK 3.81 mm 10-pin plug, 3 pcs (CN1–CN3)](https://www.aliexpress.com/item/1005003772335286.html) | AliExpress | 2 | 2.65 | 5.30 |
| AliExpress | [KF2EDGK 3.81 mm 4-pin plug, 3 pcs (CN4)](https://www.aliexpress.com/item/1005003772335286.html) | AliExpress | 1 | 1.57 | 1.57 |
| AliExpress | [Mini (ATM) blade fuse 5 A, 10 pcs (FH1/FH2)](https://www.aliexpress.com/item/1005004416658481.html) | AliExpress | 1 | 2.94 | 2.94 |
| AliExpress | [12 V 4 A power adapter, AU plug (DC1, DC2)](https://www.aliexpress.com/item/1005013235953303.html) | AliExpress | 2 | 3.36 | 6.72 |
| AliExpress | [X27.168 stepper motor (X-90 speedo)](https://www.aliexpress.com/item/1005012487110852.html) | AliExpress | 1 | 2.68 | 2.68 |
| AliExpress | [20-core 20 AWG cable, 1 m (W126, X-90)](https://www.aliexpress.com/item/1005005392972521.html) | AliExpress | 2 | 8.20 | 16.40 |
| AliExpress | [14-core 22 AWG cable, 1 m (GT86)](https://www.aliexpress.com/item/1005005392972521.html) | AliExpress | 1 | 4.85 | 4.85 |
| AliExpress | [10-core 22 AWG cable, 1 m (F10)](https://www.aliexpress.com/item/1005005392972521.html) | AliExpress | 1 | 3.94 | 3.94 |
| AliExpress | Shipping | AliExpress | 1 | 14.04 | 14.04 |
| AliExpress | Coupon | AliExpress | 1 | -4.20 | -4.20 |
| AliExpress | GST (10%) | AliExpress | 1 | 6.37 | 6.37 |
| **TOTAL** | | | | | **238.07** |

Bought later: X27.168 stepper motor for the X-90 Speedo, LD2410C for the radar detection, second ESP32
