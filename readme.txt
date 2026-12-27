Ubicomp KiCad Starter Project – Ubiquitous Computing WS26/27 (TECO / KIT)
=========================================================================

What is inside
- Ubicomp_Starter.kicad_pro / .kicad_sch / .kicad_pcb
  Empty 2-layer board, 40 x 30 mm, with the Seeed XIAO MG24 (Sense) footprint
  (two 1x07 rows, 2.54 mm pitch, rows 15.24 mm apart, USB-C at the top board edge).
  All XIAO pins are already labelled in the schematic (D0_A0 ... D10_MOSI, VBUS = 5V, GND, +3V3).
  GND plane on the bottom layer, copper keep-out at the XIAO antenna end,
  silkscreen field for your name and matriculation number.
- Ubicomp_Starter.kicad_dru  = design rules, loaded automatically by KiCad for this project
- JLCPCB.kicad_dru           = the same rules as a separate file for your own projects
- Ubicomp_Starter.pdf        = schematic as PDF, preview.png = board preview

How to use
1. Unzip, open Ubicomp_Starter.kicad_pro in KiCad (KiCad 7 or newer; newer versions convert the files when saving).
2. Schematic: add your sensors/actuators, connect them to the XIAO with the existing labels
   (e.g. I2C sensor: +3V3, GND, D4_SDA, D5_SCL). Run ERC.
3. PCB: Tools -> Update PCB from Schematic, place the parts, route. Change the board outline (Edge.Cuts)
   to the size you need – max. 90 x 90 mm. Refill the GND plane (key B). Run DRC: it must show 0 errors.
4. Put your name and matriculation number on the silkscreen.
5. Plot Gerbers + drill files, zip them, and upload the zip together with your KiCad source files in ILIAS.

Design rules (lecture + cheapest JLCPCB option, 2 layers, 1.6 mm, HASL)
- track >= 0.25 mm, clearance >= 0.2 mm, power tracks (VBUS/5V, GND, +3V3, battery) >= 0.5 mm
- vias 0.6 mm / 0.3 mm drill (no JLCPCB surcharge), copper to board edge >= 0.3 mm
- silkscreen text >= 1.0 mm high, 0.15 mm stroke
- hand-solderable parts only: THT or SMD 0805 and larger
- XIAO pin rows exactly as in this footprint, USB-C must stay free, keep copper away from the antenna end
- Do NOT connect anything to the XIAO BAT pads (battery: see the optional battery module in ILIAS).

Using the rules in another project: copy JLCPCB.kicad_dru next to your .kicad_pcb and rename it to
<your project name>.kicad_dru (or paste its content in Board Setup -> Design Rules -> Custom Rules).
