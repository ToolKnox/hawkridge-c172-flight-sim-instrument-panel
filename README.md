# C172-Style Desk Flight Sim Instrument Panel

![Desk flight simulator instrument panel with printed bezels, switch panel and avionics replicas](images/cover.jpg)

Build a desk flight simulator panel in the style of a classic single-engine trainer. A monitor behind a painted plywood panel shows the gauges, and 3D-printed bezels frame them and carry the knobs. Next to it sit replicas of a large and a small GPS/NAV/COM unit and a transponder with real push buttons, knobs and small screens. Below the desk line there is a switch panel with a spring-return key switch, toggle switches and pop-out style breakers, plus a throttle/mixture panel with light dimmer knobs. An Arduino Mega running SimVimX connects everything to X-Plane.

Remix of [c172-flight-sim-panel](https://github.com/allanglen/c172-flight-sim-panel) by Allan Glen, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

### What you are building

A desk-mounted panel in the style of a classic steam-gauge single-engine trainer. A 23 to 24 inch monitor sits behind a painted plywood panel; 3D-printed bezels frame the software-drawn gauges and hold the knobs. Beside it sit three avionics replicas: a replica of a large panel-mount GPS/NAV/COM (530-style), a replica of the smaller 430-style unit and a replica of a KT76C-style transponder. Below the desk line there is a switch panel with a spring-return key switch, simulated circuit breakers, and a throttle/mixture panel with light dimmer knobs.

The hardware is a set of switches, encoders and buttons. Software turns them into cockpit controls:

- **X-Plane 11 or 12** (flight simulator).
- **SimVimX 3** (X-Plane plugin plus firmware for an Arduino Mega 2560). It replaces ArdSimX, which the original build used and which is no longer published.
- **Gauge rendering**: Air Manager (Sim Innovations, sold separately) or X-Plane's own pop-out instrument windows.

Not in this build: the flap lever assembly (it needs a salvaged aircraft flap lever) and the rudder pedal adapters (they bolt onto a specific third-party pedal set).

### 1. Install the software and flash the board first

1. Install X-Plane 11 or 12 and load the default Laminar Cessna 172. SimVimX ships predefined mappings for that aircraft.
2. Download SimVimX 3 from simvim.com and unzip `SimVimX.zip` into `X-Plane/Resources/plugins/`. Keep only one SimVimX folder in `plugins`.
3. Start X-Plane and open **Plugins → SimVimX → Configurator**.
4. Flash the Arduino Mega 2560 from the configurator: click **MASTER BOARD** under "SLAVE BOARDS". With the board **unplugged**, click the lower button. Plug the board into USB, click the next button, then click **UPLOAD**. After about 5 seconds the window shows "Upload Successful" and then "The latest firmware is used and active".
5. Linux only: add your user to the `dialout` group if the plugin cannot open the serial port.

From now on the plugin connects to the board each time X-Plane starts and updates the firmware by itself.

### 2. Print the parts

Print in white PLA. The original docs give no print settings; 0.2 mm layers, 3 perimeters and 20 % infill is our suggestion. Buttons, knobs and faceplate parts are painted black and then laser engraved, which leaves white legends. If you have no laser, paint them and letter them by hand, or leave them white. The STL files are in `print-files/`; each file name starts with its part group from the table below (for example `throttle-mixture_throttle_knob.stl`, `gns530-style_knob_inner.stl`).

| Folder | Files | How many |
|---|---|---|
| instrument-panel | bezel_large (gauge without a knob), bezel_large_single_encoder (one knob) | one per large gauge |
| instrument-panel | bezel_large_dual_encoder (heading indicator), bezel_large_attitude | 1 each |
| instrument-panel | bezel_small (two-needle engine and fuel gauges) | one per small gauge, 3 on the original |
| instrument-panel | bezel_small_egt, bezel_small_clock, bezel_annunciator | 1 each |
| instrument-panel | bezel_clock_button | 3 |
| instrument-panel | bezel_large_router_guide (a jig, not a panel part) | 1 |
| switch-panel | fuse_button (one per simulated breaker), fuse_button_guide (laser jig) | as needed, 1 |
| key-switch | key_switch | 1 |
| throttle-mixture-panel | rheostat_knob_inner, rheostat_knob_outer | 2 each |
| throttle-mixture-panel | throttle_knob, mixture_knob, mixture_button, static_air_knob, cable_clamp | optional |
| gns-530-style | display_bezel, display_mounting_clips, display_electronics_mount_block, buttons, knobs | see section 6 |
| gns-430-style | display_bezel, display_clip, frame_mount_bracket, buttons, knobs | see section 6 |
| kt76c-style | bezel, button (one per push button), front_bracket, side_bracket | 1, 11, see photos |

Count the large bezels from your own gauge layout: the original panel has ten large gauges and uses nine encoders in total. The throttle and mixture knobs are dimensioned from the real parts; print them only if you build your own push-pull controls.

### 3. Cut the laser parts

The `laser-files/` folder of this repository holds the laser-cut and engraving drawings (SVG, millimetres) for the switch panel, the throttle/mixture panel and the three avionics replicas. They are cut from 3/16 in (about 4.8 mm) white cast acrylic. Paint the acrylic black, then engrave so the legends show white. Any laser-cutting service can cut them if you do not own a laser.

Each avionics replica is a stack of three layers: the faceplate, a hardware mount that holds the push buttons and the display, and side frame mounts. The transponder adds a spacer layer that holds the 7-segment display.

### 4. Build the instrument panel

1. Cut a 14 x 24 in piece of 1/4 in birch plywood for the panel. Lay out the gauge positions to match where your gauge software draws each instrument on the monitor. Do this with the monitor running and the software open, because every monitor and layout is different.
2. Drill the large (3-1/8 in class) instrument holes with a 3-1/8 in hole saw. For the 2-1/4 in class instruments, size the hole to the back of your printed `bezel_small`; the bezel is 57 mm across.
3. Each large bezel has tabs. Clamp the printed router guide over the hole and cut the tab recesses with a flush-trim bit, so the bezels sit flush.
4. On the back of the plywood, rout shallow channels with a rotary tool to carry the encoder and button wires to one exit point.
5. Paint the panel and the screw heads. The original used a satin granite spray paint.
6. Take the monitor out of its case and mount it in your frame as far to the left as the glareshield curve allows. The panel then screws over it, with the bezels touching the screen.
7. Fit the encoders and the clock buttons into the backs of the bezels. Fix each bezel with 6-32 x 1/4 in pan head screws; the whole panel uses about 55.
8. Fix the panel to the frame with No. 8 x 3/4 in truss head screws (12).

The original frame was built to measure, without drawings. Build a simple plywood box that puts the monitor just above the desk and the switch and throttle panels just below it.

### 5. Switch panel, key switch and throttle/mixture panel

**Switch panel.** Before cutting, edit `switch_panel.svg`: its two rocker cutouts (21.3 x 28.6 mm for the split master, 12.8 x 29.8 mm for the avionics master) were drawn for the original aircraft-style rockers. For the KCD11 rockers in the Bill of Material, replace them with 10 x 15 mm cutouts, two side by side for the master. Mount the seven toggle switches (fuel pump, five lights and pitot heat) in the 11.7 mm holes; open a hole to 12 mm if a bushing does not fit. Glue the nine self-locking push switches for the simulated breakers into the laser-cut mounting strips (7 + 2 square holes), then press the printed fuse caps onto them. Screw the panel to the frame with four No. 8 x 3/4 in truss head screws.

**Key switch.** It is a cam lock turning a 2-pole 5-position rotary switch, with a spring that returns it from START to BOTH.

1. Drill out the screw hole in the cam-lock body so the rotary switch shaft fits snugly. Add a washer if the lock's bar does not sit firmly on its square boss.
2. Drill and tap a hole in the side of the lock body for a set screw that grips the switch shaft. Drill an access hole in the barrel for it.
3. Remove the lock's own rotation stop; the rotary switch's stops take over.
4. Mount the rotary switch in the small hole of the printed key-switch mount. Push the lock through the panel into the large hole. Hook the extension spring so the lock arm meets it only in the START position.

**Throttle/mixture panel.** It carries a friction-lock throttle control and a vernier mixture control (Aircraft Spruce A-820 and A-790 in the original build), the push/pull alternate static air knob and two dual-concentric potentiometers for the panel and radio light dimmers. Press the printed inner and outer rheostat knobs onto the two shafts. Screw the panel to the frame with six No. 8 x 3/4 in truss head screws.

### 6. Avionics replicas

**GPS/NAV/COM replicas (530-style and 430-style).** Each one has 14 push buttons, two dual-concentric encoders and two power/volume potentiometers with switches.

1. Glue the 7 x 7 mm push buttons into the acrylic hardware mount. Using acrylic avoids designing a circuit board.
2. Fit the display behind the hardware mount. The 530-style unit uses a 5 in 640 x 480 panel with an HDMI driver board; the 430-style unit uses a 4 in 800 x 480 HDMI screen (the touch layer is not used).
3. Sandwich the printed display bezel between the layers. It hides the edge of the display and makes up the thickness difference.
4. Drill a shallow 1/8 in hole in the back of the faceplate at each clip position. Hold the display with the printed clips and 6-32 x 1/2 in pan head screws.
5. Fix the frame mount brackets with No. 4 x 1/2 in flat head screws; countersink the acrylic first.
6. On the 530-style unit, two printed blocks hold an acrylic electronics mount for the HDMI driver board and the input multiplexers.
7. Press the printed inner and outer knobs onto the dual-concentric encoders and the volume knobs onto the potentiometers. Engrave the button caps using the drawings in `laser-files`.

The dual-concentric encoders the knobs are designed for come from Desktop Aviator (8 mm dual rotary encoder with mounting PCB); buy four.

Connect each small display to a spare video output of your PC. In X-Plane 11.10 or later, pop the GPS screen out as a screen-only window and drag it onto the matching small display.

**Transponder replica (KT76C-style).** A MAX7219 8-digit 7-segment module shows the squawk code. Stack the faceplate, the spacer (which holds the display) and the hardware mount with the eleven 7 x 7 mm buttons. Mount the 2-pole 5-position switch for the mode knob. The printed bezel holds a small piece of darkened clear plastic in front of the display; the original used a piece of CD case with tint film on the back.

### 7. Wiring

The panel has far more inputs than the Mega has pins, so use CD74HC4067 16-channel multiplexer boards as input extensions (SimVimX supports them):

- Connect the four address pins S0, S1, S2 and S3 of every input multiplexer to the same four Mega pins, 22, 23, 24 and 25.
- Connect each multiplexer's SIG pin to its own Mega pin, and note which pin each board uses.
- Use each board for inputs only. One board takes 16 inputs: a toggle switch or button uses one, a 3-position toggle or a rotary encoder uses two, and a multi-position rotary switch uses one per position (five for the key switch and the transponder mode switch). Add the encoder push switches as buttons. The full build needs about ten boards.
- Potentiometers (volume and dimmer knobs) are analog inputs and do not go through the multiplexers: wire the middle pin to a Mega analog pin and the outer pins to +5 V and GND.
- Group the inputs by panel section (instrument bezels, switch panel, each avionics replica) so each section has its own board and a short wiring bundle.
- Follow the SimVimX wiring guides on simvim.com and simvimx.com for the exact switch-to-ground wiring of each device type and for the MAX7219 display connection.

Use 22 AWG stranded wire. Label both ends of every wire with its multiplexer and channel number before you close the panel.

### 8. Configure the inputs

1. Start X-Plane with the Laminar Cessna 172 and open the SimVimX Configurator.
2. Choose **Create a configuration for this plane from scratch**.
3. In **I/O HARDWARE MODE**, add an Input MUX on the master-board pin that each multiplexer's SIG uses. Open each multiplexer and place each device on its channel with the correct type: B (button), S (toggle), T (3-position toggle), E (encoder), M (multi-position switch).
4. Switch to **DATA ENTRY** mode, select each input and click its function on the predefined map (**THIS AIRCRAFT**). Changes save straight away.
5. Add the MAX7219 display in the same way and assign the transponder code to it.

### 9. First run checklist

- Turn every encoder: the matching gauge knob moves in the sim in both directions. If it runs backwards, swap the two encoder inputs in the configurator.
- Turn the key switch through OFF, R, L, BOTH and START: START springs back to BOTH and the engine starts.
- Flip each switch and press each simulated breaker; the matching cockpit switch follows.
- Enter a squawk code on the transponder replica; the 7-segment display shows it.

### 10. Troubleshooting

- **The board is not detected while flashing**: start the three-step upload again with the board unplugged at step 1. Try another USB cable or port.
- **The configurator finds the board but no inputs react**: check that S0-S3 of every multiplexer go to pins 22-25 and that each SIG pin matches the configurator.
- **One input triggers several functions**: two devices share a multiplexer channel; move one.
- **The panel and the software gauges do not line up**: adjust the gauge positions in the gauge software, not the panel, after the panel is cut.
- **A small GPS display stays black**: check the HDMI driver board power and that the PC output is enabled in the operating system's display settings.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-c172-flight-sim-instrument-panel/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=c172-flight-sim-instrument-panel)
- [Bill of Material (PDF)](docs/C172-Style%20Desk%20Flight%20Sim%20Instrument%20Panel%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/C172-Style%20Desk%20Flight%20Sim%20Instrument%20Panel%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 44 STL files for this build (instrument bezels, switch panel, key switch, throttle/mixture panel and the three avionics replicas), unchanged from the original.
- `laser-files/` - laser-cut and engraving drawings (SVG, millimetres), with the maker logos and names removed.
- `source/upstream/` - the original c172-flight-sim-panel repository at commit `17f9f37c`: FreeCAD sources and STL under `parts/` (also the flap lever and rudder pedal parts that are not part of this build), the original documentation site and photos under `docs/`, README and the Apache 2.0 `LICENSE`. Three manufacturer product photos and the logo-bearing faceplate drawings were left out.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, and the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, models, drawings and photos: Allan Glen, c172-flight-sim-panel - https://github.com/allanglen/c172-flight-sim-panel (commit `17f9f37c`).

Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) - see `LICENSE` (the upstream licence text, also kept at `source/upstream/LICENSE`).

Changes in this repository: a new build guide and Bill of Material, I/O software updated from ArdSimX to SimVimX 3, manufacturer logos and names removed from the laser drawings, the print files collected in `print-files/`, and three manufacturer product photos plus the logo-bearing faceplates left out of the mirror. The STL and FreeCAD files are unchanged.

Aircraft and avionics names are used only to describe what the parts replicate; this project is not affiliated with or endorsed by any aircraft or avionics maker.
