Welcome to the D9_marlin.2.0.5.3 wiki!

Checklist for new printer

1. Test temperature sensors
     M105 - Report Temperatures 
     Make sure its plugged in correctly
2. Check Endstops
     M119 -  Endstop States
3. Test XYZ drivers


    G28 – Home all
    G29 – Start auto bed leveling
    M119 – Checks endstops and reports open/triggered
    M122 –  Spits out TMC stepper diagnostics, this is super helpful
    M280 P0 S10 – BLTouch probe down
    M280 P0 S90 – BLTouch probe up
    M280 P0 S160 – clear BLTouch alarm (flashing red)
    M290 Z# – Replace # with a value, for example 0.25 would move up 0.25mm on the Z axis
    M420 – Displays on/off for ABL and fade height
    M420 Z# – Replace # with a positive value, sets the fade height.
    M420 V – Displays mesh details
    M500 – Store settings in eeprom
    M501 – Load settings from eeprom
    M502 – Restores board defaults (from firmware)
    M851 – Will display current Z offset
    M851 Z# – Replace # with a negative number, this is how you set your Z offset
    M906 – Reports the current on the steppers
    M907 – Sets the current on the steppers

 