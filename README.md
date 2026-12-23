# Triforium: Mini-ITX NAS case

A DIY NAS case for a Mini-ITX board and two 3.5-inch drives: two 3D-printed arches, clear laser-cut acrylic panels and a removable gyroid front. A triforium is the arched gallery above the nave of a church.

![Front view](images/front.jpg)

> **Untested prototype.** The model has only been checked on a computer. No part has been printed, cut or assembled yet. Start with the two tests on page 5 of the build guide.

## Overview

| | |
|---|---|
| Size | 176 × 262 × 220 mm, without feet |
| Volume | 10.1 L |
| Motherboard | ASRock N100DC-ITX |
| Drives | 2 × 3.5-inch SATA |
| Fan | 120 × 120 × 25 mm, behind a dust filter |
| Printing | 14 PETG parts, about 28 h and 614 g, no supports |
| Print bed | 180 × 180 mm, Bambu Lab A1 mini |
| Laser cutting | 10 panels from one 600 × 500 × 4 mm acrylic sheet |

| Front panel open | Rear |
|---|---|
| ![Front panel open](images/front_open.jpg) | ![Rear view](images/rear.jpg) |

- The front panel and the rear grille come off without tools.
- The front panel is held by two tabs and two magnets, the grille by a printed flexible hook.
- Three printed springs hold the side and top panels in place.

![Exploded view](images/exploded.jpg)

**[Watch the assembly video](video/Triforium_assembly_720p.mp4)** (1 min 41 s, 720p, 9 MB): 15 captioned steps, animated from the CAD model. Magnets and springs are shown in red to make them visible. Wiring is not shown.

## Build it

1. Read the [build guide](Manufacturing/Build_guide_Triforium_E7.pdf): materials, tests, settings and assembly in 18 illustrated steps.
2. Gather the fasteners and components in the [bill of materials](Manufacturing/BOM.csv), also as [XLSX](Manufacturing/BOM.xlsx).
3. Make the two tests: [flexible hook](Manufacturing/STL/Test/Hook_test.stl) and [acrylic cut](Manufacturing/DXF/Acrylic_test.dxf).
4. Print the [STL files](Manufacturing/STL), already oriented. Print I7 twice. For the front panel, open [I9_Front_panel.3mf](Manufacturing/STL/I9_Front_panel.3mf), which includes the gyroid settings.
5. Cut the [full sheet](Manufacturing/DXF/Full_sheet_600x500x4.dxf), or the [separate panels](Manufacturing/DXF/Parts). Cut L3 twice. The paths are not compensated for kerf.

## Modify it

Open [Triforium_E7.FCStd](CAD/Triforium_E7.FCStd) with FreeCAD 26.3. Clearances and dimensions are in the `Dimensions` spreadsheet. The [parameter list](CAD/PARAMETERS.md) explains each one. After a change, recompute with Ctrl+Shift+R, then export the affected parts again.

The file also contains a second front design, core B, without manufacturing files. The motherboard and drives are simplified volumes.

Known limits:

- `Height`: at least 219.
- `Border_C` (front panel border): at least 5.5. `Outer_frame`: at least 7.
- `Button_Z`: no more than 1 mm lower.
- `Button_lip` (front panel lip around the button): at most `Button_head_H` minus 1.

## Check before you start

- **M19 button.** Its nut must measure 21 to 23.2 mm across flats. Otherwise, correct `Button_nut` and export I4 and I8 again.
- **Laser.** Only 6 mm remain at the top and bottom of the 600 × 500 sheet.
- **Feet.** Ø 13 mm at most.
- **Airflow, noise and temperature.** Neither calculated nor measured.
- **Cables.** Not shown in the CAD model.

Test results, measurements and build photos are welcome in the issues.

## License

[Creative Commons Attribution-ShareAlike 4.0 International](LICENSE) (CC BY-SA 4.0). You may share and adapt this design, including commercially, if you credit the author, link to the license, indicate your changes and keep the same license.
