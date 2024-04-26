Linear Advance is activated in the firmware with a K value of 0.035.

The range is very small so you need to configure the pattern with 0.01 offset.

You can do your own tests and optimize it by using the gcode from the offical pattern generator:

https://marlinfw.org/tools/lin_advance/k-factor.html

Here are example settings for a basic calibration:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/562ee1ab-4bcf-4e1e-aa54-e52318fbfb5d)

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/4d43915b-8d2a-46db-959b-5da58019e241)

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/7b1aa029-b74c-4405-8147-143b9e533e98)

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/0ca38560-5b02-4155-8133-f076fe79ab55)

The generated pattern is here:

https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/LinearAdvance_Ender3S1Pro_E3S1PROFORKBYTT_kfactor.gcode
