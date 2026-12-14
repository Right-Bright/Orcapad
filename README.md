# Orcapad
### NOTE: Current functionality limited to keycodes and LEDs, OLED functionality is in the process of being debugged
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
1. On the XIAO RP2040, hold the BOOTSEL (B) button while plugging it in OR double-tap the RESET (R) button.
2. Wait for OS to detect the device.
3. Drop the firmware.uf2 file (such as [orcapad_default.uf2](production/orcapad_default.uf2)) onto the RPI-RP2 drive.
4. Wait for Orcapad to become available.

For more help consult the QMK Docs [here](https://docs.qmk.fm/flashing#raspberry-pi-rp2040-uf2) \
For macros & mapping checkout the [Firmware section](https://github.com/Right-Bright/Orcapad/edit/main/README.md#default-layer-macros)

## Troubleshooting
If certain setting changes don't seem to be updating, you may have to nuke your RP2040. I recommend using Gadgetoid's [pico-universal-flash-nuke](https://github.com/Gadgetoid/pico-universal-flash-nuke.git)). Use it by flashing the same way as in [the section above](https://github.com/Right-Bright/Orcapad/tree/debug#how-to-use)

---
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
   - When on layers 1-3: the "home screen" shows:<img width="800" height="195" alt="orcapad_orca_spin_hm_screen_demo" src="assets/orcapad_orca_spin_hm_screen_demo.gif" />
   (Real resolution:<img width="128" height="32" alt="orcapad_orca_spin_hm_screen_demo" src="assets/orcapad_orca_spin_hm_screen_demo.gif" />)
   - When on layer 4: the "rgb screen" shows:<img width="930" height="232" alt="orcapad_orca_spin_rgb_screen_demo" src="assets/orcapad_orca_spin_rgb_screen_demo.gif" />
     (Real resolution:<img width="128" height="32" alt="orcapad_orca_spin_rgb_screen_demo" src="assets/orcapad_orca_spin_rgb_screen_demo.gif" />)

I'm planning to add RAW Hid support so that the volume slider actually shows system volume level, and VIM support for easier customization.

## CAD
It is held together with M3 screws & heatset inserts. It uses 3 3D-Printed pieces: one as the bottom , one as the top, and one thin layer in the middle to act as a diffusion layer for the LEDs. \
\
<img width="510" height="350" alt="Orcapad" src="assets/Orcapad.png" />


## PCB
### Schematic:
<img width="479" height="330" alt="Orcapad_schematic" src="assets/Orcapad_schematic.png" />


### PCB:
<img width="496" height="329" alt="Orcapad_PCB" src="assets/Orcapad_PCB.png" /> <img width="494" height="330" alt="Orcapad_PCB_no_fill" src="assets/Orcapad_PCB_no_fill.png" />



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
<img width="427" height="800" alt="Orcapad_exploded" src="assets/Orcapad_exploded.png" />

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
