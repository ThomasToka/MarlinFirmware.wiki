As of v008 E3S1PROFORKBYTT supports gcode preview with 250 x 250 px.

This is how you make it work:

### Prusaslicer:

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

### Cura 5.4:

- "YOURUSER" is a placeholder for your real Windows User in the following. Change it to your user.

- add the new thumbnail script to your scripts folder under C:\Users\YOURUSER\AppData\Roaming\cura\5.4\scripts.

  the script is here: https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/E3S1PROFORKBYTT_Thumbnail.py

- add the new thumbnail generating script to your postprocessing of your gcode file:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/e4834c3c-342e-400c-a660-e93c1ce1f15f)



### Creality Slicer 4.8.x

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


