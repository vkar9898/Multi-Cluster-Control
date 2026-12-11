---
title: "Multi-Cluster-Control"
github: "https://github.com/vkar9898/Multi-Cluster-Control"
description: "One PCB that controls 4 real car instrument clusters independently, from 1980s analogue gauges requiring AC, to modern CAN-bus dashboards, all running independently from a single ESP32."
created_at: "2026-10-15"
total_time: "24h 6m"
---

# October 23, 2026: Began the schematic
<!-- fabricate:entry 1116 -->

Began making the schematic for the PCB. I plan where each dashboards wire goes before starting, and make the labels along the way. Did all the power stuff (Buck's, fuses, barrel jacks, and a booster). Also wired up the ESP32, as well as the level shifters, and the 4 shift registers. It's going great so far!

![](https://fabricate.hackclub-assets.com/2b6a13975c18aa9d43834aef427fd9b585c933b98fe61feb4113c9012c19a3f5/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/IOb_KaSfofoG

**Total time spent: 1h 30m**

# October 26, 2026: Finished the schematic.
<!-- fabricate:entry 1286 -->

Finished making the schematic. Added connector footprints for the 2 CAN modules, the X27 driver, and added all other essential PCB components (transistors, resistors, and capacitors), as well as some headers.

![](https://fabricate.hackclub-assets.com/004d69aae78ce11bd65e74a40007128d423b9b10b00509ec495fcad7dad89935/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/0e1cLzEHD6jz

**Total time spent: 1h**

# October 26, 2026 (entry 2): Started making the PCB
<!-- fabricate:entry 1293 -->

Started routing the PCB. It's a bit difficult due to there being many resistors, diodes, capacitors and such on almost every wire connected to the clusters, but hopefully I can make it all work. So far I haven't started tracing, to ensure fatal mistakes don't get locked in.

![](https://fabricate.hackclub-assets.com/383641f8bfeb5a434601561879f36e09aefb56d8857dbdd773fd5ef6c4531123/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/egfRrYyQpmj3

**Total time spent: 1h 6m**

# October 27, 2026: Continued placing and routing on PCB
<!-- fabricate:entry 1335 -->

Continued placing and routing on the PCB. Finished connector 1, and the majority of the power stuff. Decided to make the bottom layer a ground pour, which'll ease my life significantly for GND connections. So far it looks a bit cluttered, but there really isn't a much better way of doing it without relying quite heavily on vias.

![](https://fabricate.hackclub-assets.com/0cf751c092585d822afe01ee483999dbee981ed796c0ec3d327dcb795b31bfe0/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/pn_k8kwHLIcg

**Total time spent: 1h 30m**

# October 28, 2026: More PCB routing
<!-- fabricate:entry 1480 -->

Continued routing the PCB, as usual. Started the CN2 connector a fixed up some tracing issues with CN1 (things like not enough clearance, duplicate vias and such).

![](https://fabricate.hackclub-assets.com/d985f08fc1a7cbc2746aab263fe3a675205c27f315618fc1f94d914f42f678f1/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/eUwztKtLVqtG

**Total time spent: 30m**

# October 29, 2026: Almost finished with the PCB
<!-- fabricate:entry 1528 -->

Almost finished with the PCB. Finished off CN2, and did the bulk of CN3, while ensuring that all lines get proper power with a thick enough trace. This was a little bit of a challenge on CN2, but I managed to make it work via the long route along the right of the PCB. It's starting to come together now, and I am becoming increasingly happier as I notice that there are less components to place.

![](https://fabricate.hackclub-assets.com/28104b60f43d8c4b8664d6c0a92a6eb1dd495b9f48a808fb8041637cc828ff54/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/g2Dk5GwVGELh

**Total time spent: 1h 30m**

# October 30, 2026: Finished the PCB
<!-- fabricate:entry 1643 -->

Finally completed the PCB in a long 2.5 hour session. Did CN3, CN4, and the U6-8 modules sitting underneath the ESP32, making sure no traces sit under the antenna. Also added some cool art of the W126 front, Suzuki logo (car is too niche to have any royalty free blueprints), GT86, and the F10. It looks great! The hardest part of this is definitely grounding everything, there were so many islands left that needed grounds...

![](https://fabricate.hackclub-assets.com/42419233b4bb060921c3e2494d8d7820fe90a1f91ea9fca166e71805f94989b3/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/QanxuUaG0hgY

**Total time spent: 2h 30m**

# November 12, 2026: Checked PWM for cluster and began redoing the schematic.
<!-- fabricate:entry 2685 -->

First checked whether 300-1000 Hz PWM would work for the X-90 gauges. It DOES work, however it has quite a loud buzz, so PWM at 18+kHz is preferred.
![](https://fabricate.hackclub-assets.com/0a92f5d1f888b644fddc183411dd5145ad7472a0ef48fadbe5e7b1fab77d9548/image-png/image.png)


Now, onto schematic making. As my project doesn't have enough features, or isn't polished enough it currently sits at T4, and I'd like for it to move up. And also redoing the entire schematic because before it was quite unreadable. Hopefully it is better now.

I considered my options, and decided to do the following:
 - Use the ESP32-S3 chip with USB-C rather than the devboard
 - Incorporate CAN onto my board, with switchable termination (some clusters have 120ohm termination some don't)
 - Add current monitoring and power switches for every cluster
 - Add on board supplies
 - Instead of using X27 driver module, use a DRV8833 and generate the waves required for it myself

In the 2.5 hour schematic session, I wired the power section, which includes the 5V buck, 3.3V regulator, and the 24 boost module, as well as any fuses, jacks, and diodes. 
![](https://fabricate.hackclub-assets.com/554ea80b191307badf356471764475339fe8947838468310903abe1999ce844f/image-png/image.png)
After this, I wired the entire ESP32 section, which includes the USB-C connector, the ESD chip, reset and boot buttons, and pull-ups. Also included a status LED, light sensor header, decoupling and 3.3 -> 5.5V level shifter for the TPIC's. 

![](https://fabricate.hackclub-assets.com/43577c559814d46993217a1b9d57e7a6a9687761e335483f88d48e74a7464f00/image-png/image.png)


Once that finished, I did the current monitoring section, which includes 4 shunts and 4 switched rails, and finally did the lamp drivers (TPIC's that actually ground the lamps on the clusters)

![](https://fabricate.hackclub-assets.com/995cbe886088a1b750a9b8cb716b05304e6bb0885fdec5eadc456534b99f42fb/image-png/image.png)
![](https://fabricate.hackclub-assets.com/9f6cbc1127b803541d39b8fadc503cb836cd95fab4f0d372d0124308f9de9627/image-png/image.png)

![](https://fabricate.hackclub-assets.com/72dc99a2e1d39508f7d9a4383f39a6d1ed7960dfaacb6edde0b5f52b0dd2f81a/image-png/image.png)

I estimate about half of the schematic is done at this point.

Timelapse: https://lapse.hackclub.com/timelapse/aAKH_MSHDM_7

**Total time spent: 3h**

# November 13, 2026: Finished the schematic
<!-- fabricate:entry 2836 -->

Completely finished the schematic, including footprints.

![](https://fabricate.hackclub-assets.com/f240f0ea682d22076867660967866ac534854c671cb2cf48ec25ba64204e9096/image-png/image.png)

What I did:
 - 12V output lamps 

![](https://fabricate.hackclub-assets.com/26f7d46f9e9cd365e0e8bef2af855571b2282a47e5a8d6e83aa116b8605db4c0/image-png/image.png)

 - X27 driver 

![](https://fabricate.hackclub-assets.com/753778b6ba0c581f8005f888594f652319cdf621975066709595ab8cc45740ae/image-png/image.png)

 - CAN (on board, and the ESP's built in CAN) 

![](https://fabricate.hackclub-assets.com/15b7d7cde331d08f25c3eb97f574486b593434e12c4d20df8e0b915a6d41cf14/image-png/image.png)

 - Cluster connectors

![](https://fabricate.hackclub-assets.com/0bdba1419a85c4a252843eb97f94247d255c13ade9e54c2edba277045c1c0476/image-png/image.png)

Hopefully this is more readable than last time, I paid attention to this specifically this time.

Timelapse: https://lapse.hackclub.com/timelapse/O0iZ2H6UUjHh

**Total time spent: 2h**

# November 17, 2026: Started the PCB design
<!-- fabricate:entry 3295 -->

Began the PCB design.

Did the power inputs, with DC1 and its cluster of diodes, resistors, and a fuse, as well as DC2 and its own cluster of components. Also did the 5V and 3.3V supplies, as instead of just using a module, now I'm making them myself for added complexity. They include a bunch of components for the level shifting, and two status LED's. Also started the ESP32 section (not using dev board, but rather just the chip), but midway realised my layout was quite unoptimal so worked on it more. 

![](https://fabricate.hackclub-assets.com/4eabacd90548cd166490f46d921f49c67d3b3c3e46dee2fcb870c50ae88a5039/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/Nxxk9nB40VF5

**Total time spent: 1h 48m**

# November 26, 2026: Routed the USB, ESP32, and placed CN3
<!-- fabricate:entry 3940 -->

Finished routing the ESP32 completely after redoing it, and finished placing components for CN3, however realised closer to the end that the placement was rather unoptimal, and will probably have to redo it.

![uploading…](#upload-1)

Timelapse: https://lapse.hackclub.com/timelapse/Te-lWz2UIvNt

**Total time spent: 1h**

# November 26, 2026 (entry 2): Re-did CN3 (GT86), and added GND connections
<!-- fabricate:entry 3950 -->

When I originally had done CN3, I had messed up some of the component placing that would have made routing incredibly difficult. I rectified this in this timelapse, and alongside it I added a top and bottom layer ground pour, and ensured that all components currently on the board have a proper ground connection, and tried to minimise zones splitting.

![](https://fabricate.hackclub-assets.com/f766ea8ffd3b6d465d133bc8007599fe56b1fda111f82203d004e86e64323bd4/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/rDCA9piXldAs

**Total time spent: 2h**

# November 27, 2026: Began CN1 (W126) and finished CN4 (F10)
<!-- fabricate:entry 4019 -->

Finished the F10 section, which was rather easy, and began the W126 section which is arguably the hardest point in this whole PCB. Silkscreen for 3 transistors could not fit no matter what, so I had to put them onto the backside. I've placed every component for the W126, just haven't routed it fully, which has currently been proving to be incredibly difficult, requiring a lot of vias and such. 

![](https://fabricate.hackclub-assets.com/ea1a3ba85848bb7699b586fc60bf2e1a578f5013c8ea3ab95e467734d51032c4/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/BJo8kywJXcza

**Total time spent: 1h 12m**

# November 27, 2026 (entry 2): Completely finished the PCB
<!-- fabricate:entry 4091 -->

Did CN4, and with it completed the PCB. Main hurdles were all the GND connections, so I added appropriate stitching vias to resolve this, and some GND stubs for things. Also added a rule surrounding the ESP32 antenna, to ensure that no copper fills or any traces can interfere with the antenna. Added a small artwork of the GT86, rounded the edges, and edited 2 3d models (they were slightly off centre).

Now it is almost ready to ship, only editing BOM is required.

![](https://fabricate.hackclub-assets.com/5a39f80906f399569bf15b9b5f0c08250a26e6502bd346547f244374f92ae557/image-png/image.png)
![](https://fabricate.hackclub-assets.com/55c641e8675746ba76c92339ef5e5492373092bc35cbac27532f433660e13057/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/UlKB89tRcIEE

**Total time spent: 2h**

# December 10, 2026: Created a case
<!-- fabricate:entry 5747 -->

As per the reviewers suggestions, I decided to create my own case in Autodesk Fusion. My first time creating a case like this in a CAD like Fusion, so at the start I was a little bit slow. The main CN's, the USBC connector, and the DC jacks were all off centre, so I had to adjust them (and the extrusion for the jacks). I decided to add vents in the form of car logos, although they're mostly unnecessary (it dissipates 1-2W as heat lol). The F10 body cutout in the corner is necessary though, it provides a window of light for the J1 light sensor. Hopefully this case looks good!

I'm planning on using heat-set inserts, as they're strong, easy, and can be screwed and unscrewed plenty of times.

Timelapse: https://lapse.hackclub.com/timelapse/n4dVuRv0gLjL

**Total time spent: 1h 30m**
