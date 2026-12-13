# Orcapad
### NOTE: This is currently non-functional. A version with functional RGB & keycodes can be found in the debug branch of this repo.

A macropad with 9 keys, a rotary encoder, an OLED screen, and a few LEDs! Made to streamline Onshape CAD development.

## Features:
- 128x32 OLED Display with basic informational UI
- 4 keyboard layers [(see firmware section)](https://github.com/Right-Bright/Orcapad/edit/main/README.md#firmware)
- LED Bar to indicate active keyboard layer
- Underglow through a diffusion layer
- 8 Keys
- 1 Rotary encoder
- Orca theme bc orcas are cool :)

## How To Use
1. Hold the RESET (R) button on the XIAO RP2040 while plugging it in.
2. Wait for OS to detect the device
3. Drop the firmware.uf2 onto the RPI-RP2 drive.
4. Wait for Orcapad to become available

For more help consult the QMK Docs [here](https://docs.qmk.fm/flashing#raspberry-pi-rp2040-uf2) \
For macros & mapping checkout the [Firmware section](https://github.com/Right-Bright/Orcapad/edit/main/README.md#default-layer-macros)

---
## CAD
It is held together with M3 screws & heatset inserts. It uses 3 3D-Printed pieces: one as the bottom , one as the top, and one thin layer in the middle to act as a diffusion layer for the LEDs. \
\
<img width="510" height="350" alt="Orcapad" src="https://github.com/user-attachments/assets/9bebb12c-297d-4938-97e6-006d6d3acb43" />


## PCB
### Schematic:
<img width="479" height="330" alt="Orcapad_schematic" src="https://github.com/user-attachments/assets/87f2680c-f2b5-4ab6-830a-44dd8f181553" />


### PCB:
<img width="496" height="329" alt="Orcapad_PCB" src="https://github.com/user-attachments/assets/fb4df9aa-96d9-408d-b4d8-94e2083282b6" /> <img width="494" height="330" alt="Orcapad_PCB_no_fill" src="https://github.com/user-attachments/assets/fc731123-8d15-4605-b26b-493408d6a1cd" />


## Firmware
Orcapad uses [QMK](https://qmk.fm/) firmware.
- The rotary encoder changes volume (left -> volume down, right -> volume up). Press to cycle layers.
- The 8 keys act as macros for Onshape shortcuts
   - The first layer is for the Assembly Studio, the second for the Part Studio, and the third for editing Sketches
   - On the last layer they change the underglow lighting, and the screen changes to show information on the RGB lights
### Default Layer Macros:
Assembly Studio (1)
| Row | Key 1 | Key 2 | Key 3 |
| :---: | :---: | :---: | :---: |
| Top | Cycle Layers** | Hide Selected (Y) | Make Transparent (Shift+T) | 
| Middle | Replace Instance (Shift+U) | Replicate (Shift+D) | Mate Connector (Ctrl+M) |
| Bottom | Hide/Show Mates (J) | Mate Relation (Shift+M) | Mate (M) | 

Part Studio (2)
| Row | Key 1 | Key 2 | Key 3 |
| :---: | :---: | :---: | :---: |
| Top | Cycle Layers** | (Alt+C) | (N) | 
| Middle | Transform (Ctrl+Shift+Alt+T) | (Shift+M) | (Shift+B) |
| Bottom | Plane (Shift+Alt+P) | Sweep (Shift+Alt+S) | Chamfer (Shfit+Alt+C) |

Sketch Editor (3)
| Row | Key 1 | Key 2 | Key 3 |
| :---: | :---: | :---: | :---: |
| Top | Cycle Layers** | (Alt+P) | Use (U) | 
| Middle | Midpoint (Shift+M) | Section View (X)* | Line (Alt+Q) |
| Bottom | Symmetric (Alt+S) | Concentric (Shift+O) | Perpendicular (Shift+L) |

RGB Layer** (4)
| Row | Key 1 | Key 2 | Key 3 |
| :---: | :---: | :---: | :---: |
| Top | Cycle Layers | Toggle On/Off | Cycle Color |
| Middle | Increase Mode Speed | Prev Mode | Next Mode |
| Bottom | Decrease Mode Speed | Decrease Saturation | Increase Saturation

*I want to add another QMK keymap option that has Shift here instead of Section View (X). This would enable more shortcuts. When I do this I will also add a list of my Onshape Shortcut configurations to make it easier to replicate.\
** These are QMK-specific, so there are no equivalent keys.

- The OLED has two screens
   - When on layers 1-3: the "home screen" shows:<img width="800" height="195" alt="orcapad_orca_spin_hm_screen_demo" src="https://github.com/user-attachments/assets/328fd2dd-225e-4231-9b0e-69ef4be055dc" />
   - When on layer 4: the "rgb screen" shows:<img width="930" height="232" alt="orcapad_orca_spin_rgb_screen_demo" src="https://github.com/user-attachments/assets/eac9277b-dde2-422c-8d2e-b12f547277a6" />

I'm planning to add RAW Hid support so that the volume slider actually shows system volume level, and VIM support for easier customization.

---
## BOM
- 1x SEED XIAO RP2040
- 8x Cherry MX-Style switches
- 8x DSA keycaps
- 9x 1N4148 Diodes
- 1x EC11 Rotary encoder
- 1x 0.91" 128x32 OLED display
- 14x SK6812 MINI-E RGB LEDs
- 6x M3x16mm screws
- 6x M3x5mmx4mm heatset inserts
- 1x Case (3 3D-printed parts)

### Exploded view:
<img width="427" height="800" alt="Orcapad_exploded" src="https://github.com/user-attachments/assets/458762b8-50e9-4614-877f-1cb9302502d2" />

---
## Credits!
### Shout out to [Hack Club](https://hackclub.com/) and their [Stardance Challenge ](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://stardance.hackclub.com/&ved=2ahUKEwj5_-_vlf6VAxWUg2oFHQwQK9oQFnoECA0QAQ&usg=AOvVaw32YblsOus84cRV8vLcz1gf) for inspiring me to make this macropad, and many more things that are to come!
**Designs from carotart on PngTree in my OLED GUI and on my encoder's knob:**\
orca PNG Designed By carotart from https://pngtree.com/freepng/dynamic-black-and-white-killer-whale-designs-portraying-marine-life-strength-with-playful-curvature-in-unique-glyph-compositions-for-branding-suite-vector_23644140.html?sol=downref&id=bef \
\
**I used some hackclub and stardance challenge logos on my PCB:**\
https://pfp.hackclub.com/sources \
\
**3D-Model for DSA keycaps by zim cad:**\
https://grabcad.com/library/dsa-keycap-for-cherry-mx-switches-1 \
\
**Other assets were probably from the following site's "Resource's and Tips" section:**\
https://hackpad.hackclub.com/resources 
