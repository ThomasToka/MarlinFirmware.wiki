Touchscreen firmware:
DWIN (DWIN_SET folder) and Dacai (private folder) displays are supported.

To update the touchscreen you need to have a micro sd card.

- format your micro sd card as fat32 with 4096 unit size with max. 8GB partition size (i use 2gb partitions for my flash cards..)
- unpack the delivered zip file on the micro sd card
- you will have two folders in the root directory of your sd card. "DWIN_SET" and "private", for simplicity we copy both versions on the sd card
- only one is needed depending on your display. DWIN or Dacai.. But they dont interfere and the display picks the right one for the flash
- so you dont even need to know which display exactly you have
- turn your printer off
- take the display off
- unscrew the four screws at the back of the display
- take the display out of the frame
- put the micro sd card into the small cardreader slot on the back of the display
- connect the display with the cable
- important: during flashing please dont turn your printer off!
- turn your printer on
- the flash process will start on the display. "SD Card Process" is visible or simply the "Version of the display".
- your screen will be upside down during the upgrade.
- you will see that the files are loaded.. it takes a while
- after flashing it depends on your display, some displays start directly, but fail, later more.. read on..
- some display stay in the blue screen (no death screen like windows, the flashing process is just blue..)
- some start directly even with the micro sd in the display. dont forget to take this out. otherwise your printer will start flashing again on next boot.

- on dwin you will see "END !" at the top where "SD Card Process" is shown
- it shows the files flashed. with rc1 we have: 1 .cfg, 1 code file, 3 .bin, 1 .hzk, 17 .icl
- turn printer off, take the micro sd card out, start printer testwise, if it works, turn printer off, close the display, you are ready.
- never pull the display while printer is on!

- on dacai you see blue background and red scrolling files that are loaded.. there are a bunch so i wont list..
- every file is loaded and shows 100% if the file is uploaded correctly.
- at the end you will se "update finished"
- most dacais cant start directly, but the try to. so you will see the usual "bricked creality" logo
- dont hasitate all went good
- turn printer off, take the micro sd card out, start printer testwise, if it works, turn printer off, close the display, you are ready.
- if your dacai started correctly directly. turn printer off, take the micro sd card out, start printer testwise, if it works, turn printer off, close the display, you are ready.
- never pull the display while printer is on!

In case of a black screen.
- you probably not downloded the right files
- you can verify your screen firmeware files md5sums with this https://github.com/ThomasToka/MarlinFirmware/wiki/Screen-firmware-md5sums