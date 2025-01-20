Press "Tools" | "Info" on the LCD display to show the Firmware Version as "KW-1.5.4 DSL2.5"

![INFO](https://github.com/user-attachments/assets/10b55efd-8aeb-4ff4-9f01-1c99d57c2391)

Press "Print" to get to select the "SPECIAL MENU"

![PRINT_MENU](https://github.com/user-attachments/assets/8e9e8eaa-90e0-4879-8e8b-7db18ede2b06)

Press "SPECIAL MENU" to proceed. 

![SPECIAL_MENU_RED](https://github.com/user-attachments/assets/0a4ed270-87bb-4025-8c73-de72d9ea27db)

Press each MENU selection in order to begin 1) 4 Point Level Calibration, 2) Probe Z-Offset Calibration, 3) Auto Mesh Level Calibration and 4) Test.  Each selection brings up a new menu to perform that task.  Subsequently you only need to perform the Menu tasks that have not been Saved or that need to be updated.
 
![SPEC_1](https://github.com/user-attachments/assets/a5253316-5957-46a2-8934-3fe27aaf9545)

When done with these MENUs move down to the next group of Special Menu selections.

Next you have the option to 1) Restore memory to the Factory Default EEPROM values, 2) Restore memory to the Last saved EEPROM values or 3) Save the current memory values to EEPROM.

_**Note: None of the newly calibrated values are save to EEPROM until Save to EEPROM is selected.  If not saved to EEPROM the values will be lost if the printer is turned off.**_

From here move down to the next group of EEPROM related selections.  After making your preferred EEPROM selections you may Exit the Special Menu or move down to the next group of additional Utility Special Menu selections.

_EEPROM RELATED SELECTIONS GCODE:_

1) M502

2) M501

3) M500

4) Exit Special Menu


![SPEC_2](https://github.com/user-attachments/assets/33e1fe5e-105b-4e2f-aa2e-d52004a1e4f6)

_UTILITY SPECIAL MENU GCODE:_

1) Goto Flow Rate Menu

2) M140 S60

3) M600

4) Press LCD Resume ... I think

![SPEC_3](https://github.com/user-attachments/assets/51fb1a7e-0bf3-4725-b01c-c220190e6e26)

The PID controller (proportional-integral-derivative controller) reliably controls the heating of bed and nozzle. "Tuning" overwrites the values set in firmware and the heating is recalibrated. This is important when printing significantly higher temperatures and this may result in fluctuations.  The standard PID tuning takes several minutes. A beep confirms successful tuning.  However, it is important to know that under certain circumstances (very high or very low ambient temperature) the PID tuning even worsens the heating behavior. Here it is then necessary to reload the default / standard values.

_UTILITY SPECIAL MENU GCODE:_

1) M412 H0 S0

2) M412 H0 S1

3) G28\nG90\nG1 Z20\nG1 X105 Y135 F4000\nG1 Z5\nM106 S172\nG4 P500\nM303 E0 S215 C15 U1\nG4 P500\nM107\nG28\nG1 Z10\nM84

4) M303 E-1 S60 C6 U1

![SPEC_4](https://github.com/user-attachments/assets/59a1ea4f-b291-4ab8-8fa2-6eb22fb7e83c)

