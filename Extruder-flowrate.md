I did some tests as the question came up if the Extruder Flowrate will be set on the adjust page if
- the page was entered and left
- what happens if a flow change is in the gcode of the printed file and changed on the adjust page

i did the following:

- set 85% flow in gcode right after purge line:

`G1 X3.4 Y20 Z0.28 F1500.0 E30 ;Draw the second line`<br>
`G92 E0 ;Reset Extruder`<br>
`M221 S85`<br>

- started print and waited till the gcode was through
- went to adjust menu it showed 100% as gcode does not transfer this to the display
- left the adjust menu without changing the 100% or changing anything.
- a save was forced what is intended:

`Recv: echo:Settings Stored (944 bytes; crc 564)`<br>
`Recv: //action:notification Settings Stored`<br>
`Recv: //action:notification Settings Stored`<br>
`Recv:  T:180.02 /180.00 (623.75) B:30.03 /30.00 (3862.94) @:29 B@:0`<br>
`Recv: SD printing byte 28955/1909433`<br>

- then i stopped the print and looked which value the printer has:

`Send: M221`<br>
`Recv: echo:E0 Flow: 85%`<br>
`Recv: ok P15 B7`<br>
`Send: M27`<br>

- after printer reboot the value is resetted:

`Send: M221`<br>
`Recv: echo:E0 Flow: 100%`<br>

Secondly it tested if the set flowrate will survive a reboot

- 85% in gcode after purge line
- let the code go through
- change value to 95%
- stop print
- check what value before reboot is visible
- check what value after reboot is visible

before reboot 95%<br>
after reboot 100%<br>

