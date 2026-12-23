# CAD parameters

This page explains every entry of the `Dimensions` spreadsheet in [Triforium_E7.FCStd](Triforium_E7.FCStd). Values are in millimetres. Values marked *calculated* come from a formula: typing a number breaks the link.

Axes: X runs left to right seen from the front, Y front to rear, Z upwards. "Per side" clearances apply on each side.

## Parts tree

| Group | Contents |
|---|---|
| 01 Shared front | Front frames shared by both front cores, and the button bracket |
| 02 Front arch | Front arch |
| 03 Chassis | Bulkhead, drive tray, retaining plate, motherboard rail and drive cradles |
| 04 Rear arch | Rear arch |
| 04b Feet and pads | Feet and pads |
| 05 Core B | Alternative front core, no manufacturing files |
| 06 Core C, front panel | Front panel used here, I9 |
| 07 Panels | Side, top and bottom panels, rear grille and panel springs |
| 08 Components | Simplified motherboard, drives, fan, filter and button |
| 09 Fasteners | Fasteners |
| 10 Library · fasteners and spring | Source shapes for fasteners and springs |

## Case

| Name | Value | Meaning |
|---|---|---|
| `Width` | 176 | Overall width |
| `Height` | 220 | Overall height without feet, at least 219 |
| `Outer_radius` | 14 | Corner radius of the arches |
| `Arch` | 12 | Visible width of the front arch |
| `Front_Y` | -6 | Front face of the front arch |
| `Front_end_Y` | 26 | Back of the front arch |
| `Rear_Y` | 238 | Inner face of the rear arch |
| `Rear_end_Y` | 252 | Back of the rear arch |
| `Joint_Z` | 58 | Split height of the arches, below the drives |
| `Bulkhead_split_Z` | 91 | Split height of the bulkhead |
| `Grille_inset` | 2 | How far the rear grille sits below the back of the arch |
| `Chamfer` | 0.6 | Outer edge chamfer of the arches |

## Front

| Name | Value | Meaning |
|---|---|---|
| `Outer_frame` | 8 | Visible width of the outer front frame, at least 7 |
| `Inner_frame` | 7 | Visible width of the inner front frame |
| `Front_panel_Y` | 6 | Back of the inner front frame |
| `Opening_radius` | 8 | Radius of the arch opening |
| `Core_radius` | 9 | Corner radius of the front core |
| `Shoulder` | 9 | Inner shoulder, 45° slope |
| `Button_Z` | 170 *calculated* | Button axis, follows the height. No more than 1 lower, otherwise the button ring of the front panel detaches from the border |
| `Air_Z` | 91 | Fan axis |
| `Gyroid_B` | 104 | Side of the gyroid in core B |
| `Border_C` | 6 | Solid border of the front panel, and of the button ring. At least 5.5 |
| `Front_panel_t` | 4 | Front panel thickness |
| `Support_t` | 2.6 | Core B support thickness |
| `Notch` | 26 | Width of the finger notch |
| `Tab_H` | 2.5 | Length of the core tabs |
| `Frame_grip` | 2.3 | Upper engagement of the frames |
| `Frame_lift` | 2 | Lift needed to take the frames out |

## Clearances, to adjust after the tests

| Name | Value | Meaning |
|---|---|---|
| `Gap_core` | 0.5 | Front core in the inner frame, per side |
| `Gap_frame` | 0.3 | Acrylic frame tabs in the arch |
| `Gap_frame_side` | 1 | Acrylic frames, per side |
| `Gap_bulkhead` | 0.3 | Bulkhead in the front arch, per side |
| `Gap_tenon` | 0.22 | Front arch tenon |
| `Gap_dovetail` | 0.22 | Rear arch dovetails |
| `Gap_fan` | 0.4 | Fan in the bulkhead |
| `Gap_filter` | 0.4 | Filter in front of the bulkhead |
| `Gap_peg` | 0.3 | Filter pegs, on the radius |
| `Gap_gyroid_B` | 0.5 | Core B gyroid in its plate, per side |
| `Gap_stud` | 0.1 | Core B gyroid studs, on the radius |
| `Gap_side_panel` | 0.6 | Side panels in their grooves, per face |
| `Gap_top_panel` | 0.8 | Top panel in its groove, vertically |
| `Gap_bottom_panel` | 0.4 | Sliding bottom panel |
| `Gap_rear_grille` | 0.5 | Rear grille in the arch, per side |
| `Gap_nut` | 0.4 | Nut pockets |
| `Gap_magnet` | 0.2 | Magnet pockets |
| `Gap_button` | 0.5 | Button bore |
| `Gap_button_front` | 1 | Front panel around the button head, per side. At least 0.2 more than `Gap_core` |
| `Hole_M4` | 4.6 | M4 clearance hole diameter |
| `Hole_M3` | 3.4 | M3 clearance hole diameter |

## Materials and fasteners

| Name | Value | Meaning |
|---|---|---|
| `Acrylic` | 4 | Acrylic thickness |
| `Nut_M4` | 6.5 | M4 nut across flats |
| `Nut_M4_H` | 3 | M4 nut thickness |
| `Nut_M3` | 5.5 | M3 nut across flats |
| `Nut_M3_H` | 2.4 | M3 nut thickness |
| `Washer_H` | 0.8 | M4 washer thickness |
| `Magnet_D` | 6 | Magnet diameter |
| `Magnet_H` | 3 | Magnet thickness |
| `Pad_H` | 3.5 | Silicone drive pad, in place |
| `Foot_D` | 12 | Adhesive foot diameter, to be measured (13 at most at the rear) |
| `Foot_H` | 3.5 | Adhesive foot thickness, to be measured |

## Components

| Name | Value | Meaning |
|---|---|---|
| `Fan_side` | 120 | Fan side |
| `Fan_t` | 25 | Fan thickness |
| `Fan_holes` | 105 | Fan hole spacing |
| `Filter_side` | 120 | Filter side |
| `Filter_t` | 4 | Filter thickness |
| `Filter_hole` | 5 | Filter holes |
| `Filter_Y` | 16.6 | Front face of the filter |
| `Button_D` | 19 | Button body |
| `Button_head` | 22 | Button head |
| `Button_body` | 25.3 | Length below the head, terminals included |
| `Button_Y` | 1.5 | Front face of the button |
| `Button_head_H` | 3.6 | Head thickness |
| `Button_thread` | 12.4 | Threaded length below the head, scaled from a drawing: to be measured |
| `Button_wall` | 4 | Wall clamped between head and nut, 8 at most |
| `Button_lip` | 2.2 | Front panel thickness around the button head. At most `Button_head_H` - 1 |
| `Button_nut` | 23.2 | Largest button nut across flats. To be measured; 21 to 23.2 fits |
| `Button_nut_H` | 3.6 | Button nut thickness, scaled from a drawing: to be measured |
| `Board_X` | 60 | Back of the circuit board |
| `Board_front_Y` | 76.9 | Front holes of the board |
| `Board_rear_low_Y` | 231.84 | Lower rear hole |
| `Board_rear_high_Y` | 208.98 | Upper rear hole |
| `Board_low_Z` | 27.17 | Lower holes |
| `Board_high_Z` | 184.65 | Upper holes |
| `IO_lip` | 1.2 | Lip the I/O shield clips onto |

## Chassis

| Name | Value | Meaning |
|---|---|---|
| `Bulkhead_t` | 8 | Thickness of the bulkhead rim |
| `Web` | 3.6 | Web in front of the fan |
| `Screw_X` | 16.5 | Axis of the bulkhead screws |
| `Tray_Z` | 16.5 | Underside of the drive tray |
| `Pads_front_Y` | 71.5 | Front row of pads |
| `Pads_rear_Y` | 195.1 | Rear row of pads |
| `Pad_left_X` | 103 | Left pads |
| `Pad_right_X` | 138 | Right pads |
| `Peg_X` | 124.35 | Axis of the cradle pegs |
| `Retaining_plate_Z` | 198.5 | Underside of the retaining plate |
| `Bottom_screw_X` | 108 | Axis of the bottom panel screws |
| `Rail_Z` | 199 *calculated* | Motherboard rail axis, follows the height |
| `Side_panel_X` | 7 | Inset of the side panels |
| `Top_panel_Z` | 212 *calculated* | Underside of the top panel, follows the height |
| `Bottom_panel_Z` | 4 | Underside of the bottom panel |

## Rear grille hook

| Name | Value | Meaning |
|---|---|---|
| `Arm_L` | 34 | Flexible arm, from its root to the middle of the hook |
| `Arm_t` | 2.2 | Arm thickness |
| `Arm_travel` | 2.5 | Gap below the arm, acts as a stop |
| `Hook_L` | 9 | Hook width |
| `Hook_H` | 2.6 | Height of the notch in the grille |
| `Hook_grip` | 1.5 | Overlap of the hook on the grille |
| `Gap_hook` | 0.4 | Clearance of the hook in the notch, per side |
| `Gap_grille_top` | 0.4 | Clearance above the upper tabs |
| `Magnet_wall` | 0.6 | Wall in front of the bulkhead magnets |

## Panel springs

| Name | Value | Meaning |
|---|---|---|
| `Spring_wave` | 46 | Length of one wave; three waves per spring |
| `Spring_t` | 0.8 | Spring thickness: two fused 0.42 lines |
| `Spring_free_H` | 6.5 | Free height, as printed |
| `Spring_width` | 4.2 | Width, which is the height on the print bed |
| `Panel_advance` | 1 | Side and top panels pushed towards the front arch, 1 at most |
| `Spring_space` | 6 *calculated* | Space behind a panel |

## Calculated, do not edit

| Name | Value | Meaning |
|---|---|---|
| `Bulkhead_Y` | 21 *calculated* | Front face of the bulkhead |
| `Bulkhead_end_Y` | 29 *calculated* | Back of the bulkhead |
| `Fan_Y` | 24.6 *calculated* | Front face of the fan |
| `Shoulder_Y` | 6.8 *calculated* | Start of the shoulder |
| `Core_margin` | 27.5 *calculated* | Edge of the front core |
| `Slot_M4` | 6.9 *calculated* | M4 slot width |
| `Slot_M4_H` | 3.4 *calculated* | M4 slot height |
| `Tip_M4` | 3.953 *calculated* | Half length of the M4 pocket, tip to tip |
| `Slot_M3` | 5.9 *calculated* | M3 slot width |
| `Slot_M3_H` | 2.8 *calculated* | M3 slot height |
| `Button_ring` | 36 *calculated* | Solid button ring: same width as the border, `Border_C` |
| `Middle` | 88 *calculated* | Plane of symmetry |
| `Grille_end_Y` | 250 *calculated* | Back of the rear grille |
| `Grille_Y` | 246 *calculated* | Front face of the rear grille |
| `IO_X1` | 62.32 *calculated* | I/O window, right |
| `IO_X0` | 17.72 *calculated* | I/O window, left |
| `IO_Z0` | 34.8 *calculated* | I/O window, bottom |
| `IO_Z1` | 193.7 *calculated* | I/O window, top |
| `IO_Y` | 245.25 *calculated* | Outer face of the lip |
| `Frame_Z0` | 12.4 *calculated* | Bottom of the frames |
| `Frame_Z1` | 205.7 *calculated* | Top of the frames |

## Display

| Name | Value | Meaning |
|---|---|---|
| `Explode` | 0 | 0 assembled, 1 exploded view (no unit) |
