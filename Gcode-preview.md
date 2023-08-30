As of v008 E3S1PROFORKBYTT supports gcode preview with 200 x 200 px.

THIS SITE IS IN PROGRESS!! I WILL UPDATE IT ON RELEASE DAY WITH THE LAST DEVELOPMENTS!!!

This is how you make it work:

### Prusaslicer:

- "YOURUSER" is a placeholder for your real Windows User in the following. Change it to your user.

- install python 3 over the Windows App Store

- open a cmd with admin rights and install "pillow" with "pip install Pillow"

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/afe10689-b161-4e84-b2a8-bc7605d8a29b)


- download the gcode manipulation script and put it in "C:\Users\YOURUSER\AppData\Roaming\PrusaSlicer\scripts"
  
  the script is here: https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/E3S1PROFORKBYTT_prusa_thumbnail.py

- in Printer Settings -> General set the following:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/bc05f2a1-61f2-4fbc-a53c-f5aaac95ad49)

- under Print Settings -> Output settings set the following:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/ec382517-9752-4c5b-8d11-0cd87030df3c)


- under 



### Cura 5.4:

- add the new thumbnail script to your scripts folder under C:\Users\YOURUSER\AppData\Roaming\cura\5.4\scripts.

  the script is here: https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/E3S1PROFORKBYTT_Thumbnail.py

- add the new thumbnail generating script to your postprocessing of your gcode file:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/2f5903c6-56e2-4b50-ba77-c4d2ff23e89d)


### Creality Slicer 4.8.x

- open the generating script of the thumbnails under C:\Program Files\Creality Slicer 4.8.2\plugins\CrealityThumbnail\CrealityOutputDevice.py with your favorite editor with administrator rights.

- change the order of generating thumbnails from 48 then 200 to 200 then 48 in line 145

Before:
```
                    ssnapshot = Snapshot.snapshot(48, 48)
                    bsnapshot = Snapshot.snapshot(200, 200)
```
After
```
                    bsnapshot = Snapshot.snapshot(200, 200)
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
                save_file.write(self.add_screenshot(ssnapshot, 200, 200, 'jpg'))
                save_file.write('\n')
                save_file.write(self.add_screenshot(bsnapshot, 48, 48, 'jpg'))
```
Picture out of a text editor:

![grafik](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/7ad5a438-cc0e-4ff7-ae87-51a358a6862c)

