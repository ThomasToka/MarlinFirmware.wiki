Mainboard firmware:
- check your chip inside your printer or what is easier: look at the about page, usually you will see F4 or F1 in the number FW/Ver field
- format your sd card as fat32 with 4096 unit size with max. 8GB partition size (i use 2gb partitions for my flash cards..)
- for F4 printer create a folder STM32F4_UPDATE on your SD card and put the firmware bin file inside.
- for F1 printer it is sufficient to put the firmware bin file inside the root of your SD card
- turn your printer off
- put the sd card in the cardreader of the printer
- turn your printer on
- the mainboard firmware installation is very fast and has no indicator.
- go to the "about" page of your printer. you should see "-byTT" attached to the version number if it installed correctly