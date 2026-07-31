# Orcapad
A macropad with 9 keys, a rotary encoder, an OLED screen, and a few LEDs! Made to streamline Onshape CAD development.

## Features:
- 128x32 OLED Display with basic informational UI
- 4 keyboard layers (see firmware section)
- LED Bar to indicate active keyboard layer
- Underglow through a diffusion layer
- 8 Keys
- 1 Rotary encoder

## CAD
It is held together with M3 screws & heatset inserts. It uses 3 3D-Printed pieces: one as the bottom , one as the top, and one thin layer in the middle to act as a diffusion layer for the LEDs.
<img width="1650" height="1132" alt="Screenshot 2026-06-18 152912" src="https://github.com/user-attachments/assets/8bc5f5a3-a0e3-4225-9e6e-9f825c12f009" />

## PCB
Schematic:
<img width="1512" height="1041" alt="Screenshot 2026-07-31 163854" src="https://github.com/user-attachments/assets/279ddb61-139d-49de-8925-97785da60b0a" />

PCB:
<img width="1347" height="932" alt="Screenshot 2026-07-31 163948" src="https://github.com/user-attachments/assets/0dcc7ee1-c49d-41a8-9ff0-d28b96050189" />

## Firmware
Orcapad uses [QMK](https://qmk.fm/) firmware.
- The rotary encoder changes volume. Press to cycle layers.
- The 8 keys act as macros for Onshape shortcuts
   - The first layer is for the Assembly Studio, the second for the Part Studio, and the third for editing Sketches
   - On the last layer they change the underglow lighting, and the screen changes to show information on the RGB lights
- The OLED has two screens
   - When on layers 1-3: the "home screen" shows:<img width="800" height="195" alt="orcapad_orca_spin_hm_screen_demo" src="https://github.com/user-attachments/assets/328fd2dd-225e-4231-9b0e-69ef4be055dc" />
   - When on layer 4: the "rgb screen" shows:<img width="930" height="232" alt="orcapad_orca_spin_rgb_screen_demo" src="https://github.com/user-attachments/assets/eac9277b-dde2-422c-8d2e-b12f547277a6" />

I'm planning to add RAW Hid support so that the volume slider actually shows system volume level, and VIM support

## BOM
- 1x SEED XIAO RP2040
- 8x Cherry MX-Style switches
- 8x DSA keycaps
- 9x 1N4148 Diodes
- 1x EC11 Rotary encoder
- 1x 0.91" 128x32 OLED display
- 14x SK6812 MINI-E LEDs
- 6x M3x16mm screws
- 6x M3x5mmx4mm heatset inserts
- 1x Case (3 3D-printed parts)

### Exploded view:
<img width="563" height="1048" alt="Screenshot 2026-06-18 175832" src="https://github.com/user-attachments/assets/1e68025c-04b0-4621-ad42-4d0d616d33b5" />

## Credits!
### Designs from carotart on PngTree in my OLED GUI and on my encoder's knob:
orca PNG Designed By carotart from https://pngtree.com/freepng/dynamic-black-and-white-killer-whale-designs-portraying-marine-life-strength-with-playful-curvature-in-unique-glyph-compositions-for-branding-suite-vector_23644140.html?sol=downref&id=bef
### I used some hackclub and stardance challenge logos on my PCB:
https://pfp.hackclub.com/sources
### 3D-Model for DSA keycaps by zim cad:
https://grabcad.com/library/dsa-keycap-for-cherry-mx-switches-1
### Other assets were probably from the following site's "Resource's and Tips" section:
https://hackpad.hackclub.com/resources
