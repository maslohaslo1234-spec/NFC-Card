## Flappy Santa NFC Business Card

<img width="1566" height="848" alt="image" src="https://github.com/user-attachments/assets/820a62b2-f696-49de-b2b7-b07e32a1ad6f" />

### Description
This is a custom NFC business card PCB that opens [my Flappy Santa game on itch.io](https://maslohaslo.itch.io/flappy-santa) when tapped with a smartphone. I designed it for Day 3 of the Hack Club Advent Calendar.

During the design process, I kept all SMD components outside the antenna loop on the front side so nothing interferes with the magnetic field and the board supports single-sided assembly. I used the inside of the 25x48 mm NFC antenna as a "game screen" with custom silkscreen pixel art of Santa, icicles, and snowflakes, paired with a dark solder mask to match the ice-cave theme of my game, plus a QR code on `B.Silkscreen` as a backup way to open the link.

### Bill of Materials (BOM) & Cost
| Designator | Component | Part | Footprint | Qty |
| --- | --- | --- | --- | --- |
| U1 | NFC Chip | NT3H2111W0FHKH | NFC:NXP_SOT902-3_XQFN-8_1.6x1.6mm_P0.5mm | 1 |
| D1 | LED | ~2V Red LED (C2296) | LED_0805_2012Metric | 1 |
| R1 | Resistor | 47 Ohm | R_0603_1608Metric | 1 |
| C1 | Capacitor | 220nF | C_0603_1608Metric | 1 |

**JLCPCB Quote (5 pcs, 2-layer, blue soldermask):**
* **PCB only:** ~$2.00 (+ ~$4–7 shipping)
* **With Economic PCBA (single-sided assembly):** $18.00–$24.00 (+ ~$4–7 shipping)

### Screenshots

#### 3D Back / PCB 2D / Schematic 
<img width="1669" height="754" alt="image" src="https://github.com/user-attachments/assets/2794abf1-61f6-436d-b452-bc7278e30b8f" />
<img width="1146" height="853" alt="image" src="https://github.com/user-attachments/assets/6d3a9f4e-e9aa-42dd-87be-cbd888f05a6e" />
<img width="1203" height="897" alt="image" src="https://github.com/user-attachments/assets/fda063c4-21a4-4290-90bd-cee7be6880ef" />
