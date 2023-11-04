**As of v008 E3S1PROFORKBYTT supports gcode preview with 250 x 250 px.**

**Gcode preview is only possible if you print from SD. It does not work "by design" if you print from a serial sender like Octoprint.**

The dacai displays need once a update with crealities "private" folder of the 2.0.8.28 firmware. Including the **firmware.zlib** file in the root directory of the screen micro sd card. Instructions are:

With this release it is mandatory for dacai users to update once to the creality release 28 cause the delivered firmware.zlib file needs to be installed in order to support gcode preview. With this also the sound toggle will be activated. So a fair deal to do it once.

I have uploaded the file here: https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/Ender-3S1_Pro_HWv24S1_301_SWV2.0.8.28F4_F401_FDM_LASER.zip

Update the screen once (do not forget the firmware.zlib in the root of your sd card, it is important), then proceed with my firmware.




This is how you make the gcode preview work in your slicer so it is persistant in your generated gcode files:

**### Prusaslicer:**

- "YOURUSER" is a placeholder for your real Windows User in the following. Change it to your user.

- install python 3 over the Windows App Store

- download the gcode manipulation script and put it in "C:\Users\YOURUSER\AppData\Roaming\PrusaSlicer\scripts"
  
  the script is here: https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/E3S1PROFORKBYTT_prusa_thumbnail.py

- in Printer Settings -> General set the following:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/b83195c5-6859-41d7-a15a-b6ac2640d71c)


- under Print Settings -> Output settings set the following:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/ec382517-9752-4c5b-8d11-0cd87030df3c)

Example for copy and paste (change accordingly for your user and python3.exe folder):
```
"C:\Users\YOURUSER\AppData\Local\Microsoft\WindowsApps\python3.exe" "C:\Users\YOURUSER\AppData\Roaming\PrusaSlicer\scripts\E3S1PROFORKBYTT_prusa_thumbnail.py"
```

Sometimes Prusa makes the image for the thumbnail too big, file byte size. To help with this you can use a 1x1 pixel image to remove the background bed, which decreases the size of the generated thumbnail by a substantial amount. You can get this 1x1 pixel image here: https://github.com/ThomasToka/MarlinFirmware/blob/553a54ae4e9c2e1b01a47d55a67426968901d2f7/bed.png
See below on how to set the image in Prusa.

![image](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/94e8e1bc-f988-4983-a154-3dbbd1a01695)


**### Cura 5.4:**

- "YOURUSER" is a placeholder for your real Windows User in the following. Change it to your user.

- add the new thumbnail script to your scripts folder under C:\Users\YOURUSER\AppData\Roaming\cura\5.4\scripts.

  the script is here: https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/E3S1PROFORKBYTT_Thumbnail.py

- add the new thumbnail generating script to your postprocessing of your gcode file:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/e4834c3c-342e-400c-a660-e93c1ce1f15f)



**### Creality Slicer 4.8.x**

- open the generating script of the thumbnails under C:\Program Files\Creality Slicer 4.8.2\plugins\CrealityThumbnail\CrealityOutputDevice.py with your favorite editor with administrator rights.

- change the order of generating thumbnails from 48 then 200 to 250 then 48 in line 145

Before:
```
                    ssnapshot = Snapshot.snapshot(48, 48)
                    bsnapshot = Snapshot.snapshot(200, 200)
```
After
```
                    bsnapshot = Snapshot.snapshot(250, 250)
                    ssnapshot = Snapshot.snapshot(48, 48)
```
- the same in line 149

Before:
```
                save_file.write(self.add_screenshot(ssnapshot, 48, 48, 'jpg'))
                save_file.write('\n')
                save_file.write(self.add_screenshot(bsnapshot, 200, 200, 'jpg'))
```
After:
```
                save_file.write(self.add_screenshot(ssnapshot, 250, 250, 'jpg'))
                save_file.write('\n')
                save_file.write(self.add_screenshot(bsnapshot, 48, 48, 'jpg'))
```
Picture out of a text editor:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/b625cc3a-3e3f-45d7-85d5-eb94fd25ca78)

**### Orca Slicer:**

- "YOURUSER" is a placeholder for your real Windows User in the following. Change it to your user.

- install python 3 over the Windows App Store

- install Pillow in your administrative cmd "pip install Pillow"

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/3d63ebc4-aba7-4d10-b93a-9f002db735fc)


- download the gcode manipulation script and put it in "C:\Users\YOURUSER\AppData\Roaming\OrcaSlicer\user\default\process"
  
  OrcaSlicer up to 1.7: https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/E3S1PROFORKBYTT_orcaslicer_thumbnail.py  
  OrcaSlicer as of 1.8: https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/E3S1PROFORKBYTT_orcaslicer_v18_thumbnail.py

- under Printer Settings -> Basic information -> Advanced set the following:

Orca Slicer up to v1.7:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/85f97a68-1c8e-4c92-9e40-ae031e6128c2)

Orca Slicer as of v1.8:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/675bca07-27d2-4330-ba25-db65587d1c42)


- under Others set the postprocessing script:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/ef06d12f-1f23-4fa0-a6ae-3b054da56fe3)



Example for copy and paste (change accordingly for your user and python3.exe folder):
```
"C:\Users\YOURUSER\AppData\Local\Microsoft\WindowsApps\python3.exe" "C:\Users\YOURUSER\AppData\Roaming\OrcaSlicer\user\default\process\E3S1PROFORKBYTT_orcaslicer_thumbnail.py"
```

**### Super Slicer:**

- "YOURUSER" is a placeholder for your real Windows User in the following. Change it to your user.

- install python 3 over the Windows App Store

- download the gcode manipulation script and put it in "C:\Users\YOURUSER\AppData\Roaming\SuperSlicer"
  
  the script is here: https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/E3S1PROFORKBYTT_superslicer_thumbnail.py

- under Printer Settings -> General -> Firmware -> G-code flavor set the following:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/56988ff5-0d3f-4957-9524-854d8be7ff1b)

- under Printer Settings -> General -> Thumbnail set the following:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/9356f8d1-865a-4bed-b101-045320b6c297)


- under Print-Settings -> Output Options -> Post-processing script set the postprocessing script:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/6be80ce2-caaf-4262-93fa-6e24c269498d)


Example for copy and paste (change accordingly for your user and python3.exe folder):
```
"C:\Users\YOURUSER\AppData\Local\Microsoft\WindowsApps\python3.exe" "C:\Users\YOURUSER\AppData\Roaming\SuperSlicer\E3S1PROFORKBYTT_superslicer_thumbnail.py"
```