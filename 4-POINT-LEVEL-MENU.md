4 Point Level Menu:

Before selecting on the Special Menu:

1) you may need to adjust the Z Adjustment Screw, so that the bed's Z limit switch doesn't prohibit the bed from being manually raised with the leveling screws during 4 Point Leveling or automatically raised under program control during Probe Z-Offset calibration.  To do this, first loosen the Butterfly Nut and lower the Adjustable Screw, so that the limit switch won't be tripped when the bed is raised to it's maximum height.  Then raise the bed to its maximum height by adjusting the bed leveling knobs.  Next programmatically move the Nozzle down to touch a piece of paper on the bed, using the Z height controls on the TOOLS | XYZ LCD display.  At this point raise the Adjustable Screw to almost trip the limit switch, and tighten the Butterfly Nut.

<img width="694" alt="Z_SW_LOCATION" src="https://github.com/user-attachments/assets/4d1cfe71-d0c2-497c-a8bb-0869caa9c3c8" />

Lower the Adjustable Screw (allow the bed to go higher):

<img width="727" alt="Z_SW_LOWER" src="https://github.com/user-attachments/assets/7d105caf-d91a-4da1-81eb-10f5d823ead8" />

Raise the Adjustable Screw (limit the height the bed can go):

<img width="745" alt="Z_SW_RAISE" src="https://github.com/user-attachments/assets/23549175-0d58-4d8d-89ef-4ecc04ac3057" />

 
2) next, you may need to adjust the bed to it's lowest level, using the bed leveling knobs, so that you have room to make subsequent programmatic nozzle adjustments when calibrating Probe Z-Offset.  

NOTE: The maximum Z adjustment range of the bed is about 6.5mm and the worst case BLTouch probe Z-Offset could be as much as 6.6mm, which is more than the bed can move to compensate.  Fortunately the probe Z-Offset is typically 2 to 4mm.  However, a complicating factor is that each time the probe is homed Marlin re-defines the probe trigger point to be at zero height (Z=0).  From there the bed must be moved up by the probe Z-Offset so that the nozzle touches a piece of paper on the bed.  If, for example, the bed has been previously adjusted up 3mm and the probe Z-Offset is 2mm, the bed will need to be adjusted up to a total of 5mm (which is ok because it is less than the 6.5mm range).  But next time, if the bed isn't adjusted down, the bed is at 5mm and the bed will again need to be adjusted up 2mm to 7mm (which is outside of the maximum bed adjustment range). So be aware.

<img width="640" alt="BED_NUT_ADJUST" src="https://github.com/user-attachments/assets/1512d4c3-d4a8-467a-8f82-367ae7cae7e7" />

From the Special Menu select 4 Point Level Menu:

![4PNT_0_RED](https://github.com/user-attachments/assets/ac8e53ba-75be-4513-bbde-f3a37b315ed5)

Select each point A to D and adjust the Bed Leveling Screws so that the nozzle just brushes the paper.

![4PNT_1](https://github.com/user-attachments/assets/20c50859-d1c6-455a-bd28-c422b79ebd9f)

![4PNT_2](https://github.com/user-attachments/assets/145e38ea-f1a0-478d-8226-1b19e3f6f62a)

