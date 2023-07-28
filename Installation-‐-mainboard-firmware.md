## Check Printer Chip
On the motherboard, there will be a square chip that reads something like; ARMz STM32F401 or ARM STM32F103
If the letters contain F4, you have an F4 chip. If the letters contain F1, you have an F1 chip.

Alternatively, you can visit the printer's About page where you should see either F1 or F4 on the F/W VER.


## SD Card
To update the board firmware, you will need to insert an SD card into the card reader on the front panel of the printer.
To update the screen firmware, you will need a microSD card which is inserted into a slot on the screen's board. Some disassembly is required.
Note: You can use a microSD and a microSD to SD card adapter so you only need one card to perform this task.

It is advisable to use an SD card that has a total capacity of less than 64GB. It is best to use a card smaller than 32GB.
If the capacity of the card is larger than 8GB, create a partition on your SD card. 2GB partitions work well.
The card should be formatted as FAT32 with a 4096 unit size.

## Preparing the card(s);
### Windows Users;
Open Disk Management, if your card has no partitions it may look something like this.

![image](https://github.com/ThomasToka/MarlinFirmware/assets/65873121/e8d63cee-0af9-4e3a-940b-cb9fbad72165)

Delete the existing volume

![image](https://github.com/ThomasToka/MarlinFirmware/assets/65873121/453cb7f7-aeb7-428b-b6f5-bf923823bc2b)

On the now unallocated space, create a new simple volume

![image](https://github.com/ThomasToka/MarlinFirmware/assets/65873121/ec507566-62ee-4538-b578-0bbc92f8af9d)

In the wizard, set the volume size to 2048, assign the drive a letter and format with the following settings;

File System: FAT32

Allocation Unit Size: 4096

Volume Label: Set your own name, or leave as default 'New Volume'

Perform a quick format: Yes

![image](https://github.com/ThomasToka/MarlinFirmware/assets/65873121/8ee95952-f579-4811-9cf3-51571f46e4a0)


You should now have a 2GB partition on your card which is visible in File Explorer

![image](https://github.com/ThomasToka/MarlinFirmware/assets/65873121/f24b4c2b-5df4-4f0e-90e2-0c0a57dfa655)


## Mainboard Firmware;
Download the bin file relevant to the chip you have and the release you wish to install, from Git.
The firmware is named according to the release e.g. abl5x5 or ubl
e.g. firmware-{date}-{time}-E3S1Pro-abl7x7-v004-F1.bin 

https://github.com/ThomasToka/MarlinFirmware/releases

If you cannot find the file, click 'Show all <N> assetts>

If you have an F4 printer, create a new folder on the card called STM32F4_UPDATE and place the bin file inside.

![image](https://github.com/ThomasToka/MarlinFirmware/assets/65873121/445c55be-2be9-4533-9f50-2b2de4e49102)


If you have an F1 printer, place the bin file on the root.

![image](https://github.com/ThomasToka/MarlinFirmware/assets/65873121/fec65540-0350-4aaf-933e-4945ab293e04)

* Turn your printer off
* Insert the SD card into the card reader on the front panel of the printer
* Turn your printer on
* The firmware will be installed, there is no progress screen - it will simply boot after the firmware has been installed.

To confirm the successful installation, visit the printer's About page. You will see the version number as well as "-byTT".
