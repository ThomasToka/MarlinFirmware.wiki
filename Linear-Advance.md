Linear Advance is activated in the firmware with a K value of 0.03.

The range is very small so you need to configure the pattern with 0.01 offset.

You can do your own tests and optimize it by using the gcode from the offical pattern generator:

https://marlinfw.org/tools/lin_advance/k-factor.html

Here are example settings for a basic calibration:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/bd061f94-e129-4b18-a365-6a7a6dd57f7e)

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/5eacfb34-e9b1-4cb5-ae07-81b42d957eb8)

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/56000b19-ef3a-469a-833b-bc8662efdc20)

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/0ca38560-5b02-4155-8133-f076fe79ab55)

The generated pattern is here:

https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/LinearAdvance_Ender3S1Pro_E3S1PROFORKBYTT_kfactor.gcode
