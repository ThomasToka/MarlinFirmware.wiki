Linear Advance is activated in the firmware with a K value of 0.035.

The range is very small so you need to configure the pattern with 0.005 offset.

You can do your own tests and optimize it by using the gcode from the offical pattern generator:

https://marlinfw.org/tools/lin_advance/k-factor.html

Here are example settings for a basic calibration:

![linearadvancepattern_settings](https://github.com/user-attachments/assets/284155c1-1e5c-40d7-8cea-e17ae8ece83b)

![linearadvancepattern_printbed_speed](https://github.com/user-attachments/assets/6ba1488c-2487-46ae-a22c-a66527078158)

![linearadvancepattern_pattern](https://github.com/user-attachments/assets/424a8177-374d-42fb-a630-36f3a8b63359)

![linearadvancepattern_advanced](https://github.com/user-attachments/assets/7b1a2e6f-4352-49d6-94ef-43728222d900)

The generated pattern is here:

https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/LinearAdvance_Ender3S1Pro_E3S1PROFORKBYTT_kfactor_2026.gcode
