# Triforium: Mini-ITX NAS case

Triforium is an open-source hardware project: a compact DIY NAS case for a Mini-ITX motherboard and two 3.5-inch hard drives, with a volume of 10.1 L. It combines two 3D-printed PETG arches, laser-cut clear acrylic panels and a removable front panel with an open gyroid infill. The parametric FreeCAD model, STL and DXF files, bill of materials and illustrated build guide are all included.

It is designed around the ASRock N100DC-ITX (Intel N100), for a small home server or homelab, and every printed part fits a 180 × 180 mm bed such as the Bambu Lab A1 mini. A triforium is the arched gallery above the nave of a church.

![Triforium, a 3D-printed Mini-ITX NAS case with clear acrylic panels, front view](images/front.jpg)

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
| ![Triforium NAS case with its gyroid front panel removed, showing the 120 mm fan grille](images/front_open.jpg) | ![Rear of the Triforium NAS case, with the clear grille and the motherboard ports](images/rear.jpg) |

- The front panel and the rear grille come off without tools.
- The front panel is held by two tabs and two magnets, the grille by a printed flexible hook.
- Three printed springs hold the side and top panels in place.

![Exploded view of the Triforium NAS case: arches, bulkhead, drives, motherboard and acrylic panels](images/exploded.jpg)

**[Watch the assembly video](video/Triforium_assembly_720p.mp4)** (1 min 41 s, 720p, 9 MB): 15 captioned steps, animated from the CAD model. Magnets and springs are shown in red to make them visible. Wiring is not shown.

## Build it

1. Read the [online build guide](https://arnvalen.github.io/triforium-nas/), also available as a [PDF](Manufacturing/Build_guide_Triforium_E7.pdf): materials, tests, settings and assembly in 18 illustrated steps.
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

## Questions and answers

**Which motherboard fits?** The case is modelled for the ASRock N100DC-ITX. Other Mini-ITX boards have not been checked: compare the I/O window, the cooler height and the power input first.

**Is there room for a power supply?** No space is planned for an internal one. The N100DC-ITX runs from an external 19 V DC adapter.

**How many drives does it hold?** Two 3.5-inch SATA drives, on edge in printed cradles, resting on silicone pads.

**Which 3D printer do I need?** Any printer with a bed of at least 180 × 180 mm that prints PETG. No part needs supports.

**Do I need a laser cutter?** You need the ten panels cut from one 600 × 500 × 4 mm acrylic sheet. The DXF files can also be sent to a cutting service.

**Can I change the dimensions?** Yes. The FreeCAD model is parametric: clearances, acrylic thickness and case height are in one spreadsheet.

**Has it been built?** Not yet. It is an untested prototype, checked on a computer only.

## License

[Creative Commons Attribution-ShareAlike 4.0 International](LICENSE) (CC BY-SA 4.0). You may share and adapt this design, including commercially, if you credit the author, link to the license, indicate your changes and keep the same license.
