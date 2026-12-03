# Figure guidelines

Rules for photos, renders, schematics and block diagrams in this documentation. They are based on
the newest figures (MD200 section, `MD/images/MD200/`), which are the reference style. Older figures
(MD80 `Adnotations_*`, brake `functional_diagram.png`, MD200 thermal `schemes/`) do not follow them
and should not be copied.

Written for both people and agents. An agent generating a figure must follow every rule below and
look at the exported PNG before finishing.

## 1. Files

| Kind | Format | Name |
| ---- | ------ | ---- |
| Diagram, schematic, annotated photo or render made in draw.io | `.drawio.png` with the diagram embedded | `<product>_<subject>.drawio.png` |
| Plain photo | `.jpg` (or `.webp`) | `<product>_<subject>.jpg` |
| Plain render / CAD drawing | `.png` | `<product>_<subject>.png` |

- Lowercase `snake_case`, product first: `md200_can_pinout.drawio.png`, `pds_ctrl_sto.drawio.png`.
- Place in `<section>/images/<PRODUCT>/`, for example `MD/images/MD200/`.
- Every draw.io figure must carry its source: export with *Include a copy of my diagram*
  (`-e` in the CLI). Never commit a draw.io export that cannot be reopened for editing.
- Never edit the base photo or render itself; annotations live only in the draw.io layer on top.

## 2. Embedding in Markdown

Use the `figure` directive in this exact form:

````md
```{figure} ./images/MD200/md200_can_pinout.drawio.png
:alt: MD200 CAN FD connector pinout
:class: bg-primary mb-1
:align: center
:class: no-scaled-link

CAN FD connector pinout (both connectors are identical)
```
````

- `:alt:` describes the figure. Do not use `candle` (an old copy-paste value).
- Caption: one line, sentence case, no trailing period. Every new figure has a caption.
- `:width:` only when the figure is too large; use pixels (photos usually `600px`). No `:scale:`.
- Put the `(label)=` anchor before the section heading, not before the figure.
- Do not use `![]()` Markdown images or raw `<img>` tags.

## 3. Colours

Two palettes, chosen by figure type. In both, colour says what a line, block or callout **is**.

### 3a. Hardware palette

For annotated photos and renders, pinouts, wiring/block diagrams of devices and mechanical drawings.

| Meaning | Colour |
| ------- | ------ |
| Signals, communication (CAN FD, SPI, RS422, GPIO), connectors, generic callouts, MAB devices | `#3333FF` |
| Positive supply (VCC, power input), current annotations on supply lines | `#CC0000` |
| Ground (GND, 0V) | `#000000` |
| USB, motor phases, mechanical links, other secondary lines | `#666666` |
| Fill of external devices (host PC, power source, CANdle) | `#F2F2F2` |
| Fill of the documented device | `#FFFFFF` |

- Pinouts use the **real wire colours** of the supplied cable instead (for example CAN_L
  `#E6B800`, GND `#000000`, CAN_H `#666666`). Label text has the same colour as its wire.
- Do not use draw.io default theme colours (`#006EAF`, `#990000`, green or orange fills) in these
  figures.
- Text inside boxes is black `#000000`.

### 3b. Logic palette

For control loops, state machines, flowcharts and other firmware logic diagrams. Reference:
`MD/images/state_machine_CIA402.png`, `MD/images/motion/motion_position_pid.drawio.png`. These are
the draw.io default pastel colours: a light fill with a matching thin outline.

| Meaning | Fill | Outline |
| ------- | ---- | ------- |
| User-tuned controllers, processing steps | `#dae8fc` | `#6c8ebf` |
| Limits, clamps, faults | `#f8cecc` | `#b85450` |
| Internal / fixed blocks (current loop, motor, encoder) | `#ffe6cc` | `#d79b00` |
| Normal / enabled state | `#d5e8d4` | `#82b366` |
| Disabled / waiting state | `#fff2cc` | `#d6b656` |
| Summing node, neutral block | `#FFFFFF` | `#000000` |

- Group areas (for example "Power enabled") use the same pair at `opacity=40`.
- Arrows and all text black `#000000`.

## 4. Lines and text

- Font: Helvetica, **bold** for every label. Logic diagrams: block text 13-14 px, outline stroke 1,
  arrows stroke 2.
- Hardware figures: callout labels 12-16 px, block titles 16-18 px,
  net and legend labels 14 px.
- Hardware figures: callout rectangles and power/signal lines stroke width 4.
- Leader lines (pinouts, callouts placed away from the feature): stroke width 2-3, with a filled dot
  (`endArrow=oval`) on the feature end.
- Block diagram wires: orthogonal routing only (`edgeStyle=orthogonalEdgeStyle`), no diagonal
  wires, no arrows unless the direction of flow matters.
- Labels in callouts are short and UPPERCASE (`POWER INPUT VCC`, `AUX 1 SPI`, `PHASE A`).
  Signal names keep their own spelling (`CAN_L`, `RS422 A`, `+5V OUT`).
- Values with units: space between number and unit, `120 Ω`, `24 V`. Mechanical dimensions are in mm
  without the unit.

## 5. Figure types

### Annotated photo / render (connector overview)

Reference: `MD/images/MD200/md200_connectors.drawio.png`.

- Base image as a locked image cell, original aspect ratio.
- A rectangle tightly around each feature (`fillColor=none`, colour by meaning from section 3,
  e.g. VCC terminals red, GND terminals black, everything else blue).
- The label sits in a second rectangle of the same style right next to it, outside the board
  outline where possible, so it does not cover components.
- Rotate the rectangle with the feature if the feature is rotated.

### Pinout

Reference: `MD/images/MD200/md200_can_pinout.drawio.png`.

- Close-up render of the connector.
- One leader line per pin: dot on the pin, orthogonal or 45° segment, then horizontal to the label.
- Labels in one aligned column, in the physical pin order, coloured like the wire.
- Also list the pins in a table under the figure (pin number, signal, wire colour).

### Block / wiring diagram

Reference: `MD/images/MD200/md200_electrical_integration.drawio.png`.

- Rounded rectangles (`rounded=1`, stroke 4) coloured by section 3: device being documented white
  fill with blue outline, external devices `#F2F2F2` fill with grey or red outline.
- Line labels (`USB`, `CAN FD`, `I1+I2+I3`) above the line, same colour as the line.
- Multiple identical devices are numbered `MD200 #1`, `MD200 #2`; the last one on a bus marked
  `(last node)`.
- Termination shown as a box `120 Ω TERM`; motor as a circle with `M`.
- Legend at bottom left: each line type as coloured bold text (`VCC  GND  CAN FD  USB`).

### Control diagram

Reference: `MD/images/motion/motion_position_pid.drawio.png`. Sources in `~/mab_pedia/MD/Motion/`.

- Logic palette (section 3b), rounded blocks.
- Signal flow left to right, black arrows (stroke 2), feedback paths below the main line.
- User-tuned controllers blue, limits and clamps red (labelled `clamp ±<register>`), internal blocks
  (current loop, motor, encoder) orange.
- User inputs (targets) as black bold text with the register name (`targetVelocity`).
- Summing nodes as `shape=sumEllipse` with a `−` next to the subtracted input.
- State the loop rate in the block (`Velocity PID<br>5 kHz`).

### Mechanical drawing

Reference: `MD/images/MD200/md200_drawing_top.png`,
`MD/images/MD200/radiator/md200_radiator_mounting_holes.drawio.png`.

- CAD export, black lines on white, ISO dimensioning, section lines `A-A`.
- Extra highlights are blue `#3333FF` circles around the feature plus one blue label box with thin
  blue leader lines (`RADIATOR MOUNTING HOLES (4x)`).

## 6. Export

- PNG, scale 2 (`-s 2`), border 10 px, **white (non-transparent) background**. Black text on a
  transparent background disappears in dark mode.
- Keep the result under ~2000 px wide and ~500 KB.

## 7. Agent workflow

1. Read this file and open the reference figure for the figure type in section 5.
2. Write an uncompressed `.drawio` XML file into `~/mab_pedia` (next to the other sources of the same product or topic) - this is the human-editable master. Use only these style strings:

   ```text
   callout box:  rounded=0;whiteSpace=wrap;html=1;fillColor=none;strokeColor=#3333FF;strokeWidth=4;fontStyle=1;fontSize=14;fontFamily=Helvetica;fontColor=#000000;
   VCC callout:  same as callout box with strokeColor=#CC0000;
   GND callout:  same as callout box with strokeColor=#000000;
   device block: rounded=1;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#3333FF;strokeWidth=4;fontStyle=1;fontSize=16;fontFamily=Helvetica;fontColor=#000000;
   external blk: rounded=1;whiteSpace=wrap;html=1;fillColor=#F2F2F2;strokeColor=#666666;strokeWidth=4;fontStyle=1;fontSize=16;fontFamily=Helvetica;fontColor=#000000;
   wire:         edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=none;strokeWidth=4;strokeColor=#3333FF;
   leader line:  rounded=0;html=1;endArrow=oval;endFill=1;strokeWidth=3;strokeColor=<wire colour>;
   net label:    text;html=1;fontStyle=1;fontSize=14;fontFamily=Helvetica;fontColor=<line colour>;
   base image:   shape=image;imageAspect=0;aspect=fixed;movable=0;resizable=0;image=data:image/png,<base64>;

   logic block:  rounded=1;whiteSpace=wrap;html=1;strokeWidth=1;fontSize=14;fontFamily=Helvetica;fontStyle=1;fontColor=#000000;fillColor=<3b fill>;strokeColor=<3b outline>;
   logic arrow:  edgeStyle=orthogonalEdgeStyle;rounded=0;html=1;endArrow=block;endFill=1;strokeWidth=2;strokeColor=#000000;
   summing node: shape=sumEllipse;perimeter=ellipsePerimeter;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;strokeWidth=1;
   ```

3. Export with draw.io desktop (`drawio-desktop` package):
   `drawio -x -f png -e -s 2 -b 10 -o <out>.drawio.png <in>.drawio`
4. Open the PNG and check: nothing overlaps, labels readable, colours match the palette for the figure type (section 3), nothing
   covers the feature it labels. Fix and re-export until it passes.
5. Copy the PNG into the images folder and embed it as in section 2.
