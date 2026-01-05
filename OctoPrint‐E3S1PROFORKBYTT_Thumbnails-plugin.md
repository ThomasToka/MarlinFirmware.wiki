As of v024 MARLIN-E3S1PROFORKBYTT with its OctoPrint-E3S1PROFORKBYTT_Thumbnails plugin is able to stream thumbnails of gcode files loaded in OctoPrint to the display of the printer.

As of v037 OctoPrint-E3S1PROFORKBYTT_Thumbnails version 2.2.0 is compatible with OctoApp.

To accomplish this you need the following:
- MARLIN-E3S1PROFORKBYTT v024 (or newer) mainboard and screen firmware installed
- OctoPrint 
- OctoPrint-E3S1PROFORKBYTT_Thumbnails plugin
- with one of the printdata postprocessing scripts sliced gcode
- printer connected to OctoPrint
- sd card in the printer for temporary file storage of the thumbnail.

### Installation:

1) Install OctoPrint and disable all M73 sending Plugins like (Print time genius, Display progress on display)

2) Download the OctoPrint Plugin here: https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/OctoPrint-E3S1PROFORKBYTT_Thumbnails.zip

2a) As of Pip 25 it is needed to add "--no-build-isolation" to the Plugin Manager config:
<img width="880" height="716" alt="grafik" src="https://github.com/user-attachments/assets/1c7aa20d-4ae4-43ad-95eb-c1554013c996" />


<img width="557" height="871" alt="grafik" src="https://github.com/user-attachments/assets/3aebd6d7-d5d8-4682-9c93-d54cf3e0dd6a" />

3) Install the Plugin over the OctoPrint "Get more" function through "Upload"

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/dff6ea1f-fc6c-456c-be7d-985283ce4af5)

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/b7c9b1dd-6548-41a5-af01-ce7583b9525b)

4) restart your OctoPrint like purposed by the installation process and login again

5) go to api and copy your Master API key: 

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/895af334-fdb3-4d7d-a48f-2f4582642b91)

6) Got to the plugin configuration and enter your API Key, leave all other presets as they are and save.

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/e0d12957-cf83-4a4d-80ca-7e69a0984798)

7) connect your printer, dont forget that you need a inserted sd card in the printer and load a file.

If everything is correct you will see short this loading status:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/b55d0a5b-25e8-40df-9201-7c87f3fac5b7)

After this thumbnail should appear in OctoPrint and on the printer display:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/6cf48ccb-a1e3-475a-a20c-58bfbee9a472)

### Appendix 1: Printing from Slicer

It is only possible that the thumbnail is transferred if you dont start the print from your slicer directly. You can transfer it to the printer over the slicer but need to load and start the print manually. 

1.) if your slicer transfers it only it is ok. then you select it and press print.

2.) if your slicer transfers it and selects it is ok. then you press print.

3.) if your slicer transfers it, selects it and starts the print it is not ok and won´t work. 

### Appendix 2: Temporary files that are created during thumbnail upload

Two files are created on the sdcard and directly deleted after the thumbnail transfer to the display.
So dont have files on the card that are called "OCTODGUS.GCO" or "TEMP.GCO". 
Both will be overwritten and deleted.

### Appendix 3: Pillow fails to install during installation with Octoprint 1.11.5

I had to login to my pi and install Pillow manually in the octopi env:

```
source /home/pi/oprint/bin/activate
pip install --upgrade pip
pip install Pillow
```

