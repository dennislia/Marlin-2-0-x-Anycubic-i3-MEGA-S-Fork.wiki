Slicer Start Gcode:

Load Last Saved Mesh Levels and Enable Use:

> G90                    ;Absolute positioning

> M82                    ;Set extruder to absolute mode

> M107                   ;Fan off

> G28                    ;Home

> G1 Z5 F{speed_travel}  ;Move the Nozzle to safe level and set speed

> M501                   ;Load Saved Mesh Levels

> M420 S1                ;Enable Mesh Leveling

> G1 X-5 Y60             ;Wipe Nozzle across Brush

> G1 X-5 Y5

> G1 X-5 Y60

> G1 X-5 Y5

> G92 E0                 ;Zero the extruded length

> G1 F200 E3             ;Extrude 3mm of filament

> G92 E0                 ;Zero the extruded length again

> G1 F{speed_travel}     ;Set move speed

> M117 Printing...       ;LCD prompt

> G5                     ;Not sure why 4MAXP2 needs this. It was in manual.



Perform Mesh Leveling before this Print: