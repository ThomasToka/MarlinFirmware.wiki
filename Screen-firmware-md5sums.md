This is a way to check if your files are valid.

Go to your Screen firmware folder.

Download the m5sums.ps1 script and the acutal md5sums.txt to your screen firmware micro sd from here:

https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/md5sums_compare.ps1<br>
https://github.com/ThomasToka/MarlinFirmware/blob/Firmware-Binaries/md5sums.txt

open powershell.

go to your screen firwmare folder and execute the script.
`PS F:\> dir`<br>
`    Directory: F:`<br>

`Mode                 LastWriteTime         Length Name`<br>
`----                 -------------         ------ ----`<br>
`d----          20.07.2023    11:54                DWIN_SET`<br>
`d----          20.07.2023    11:54                private`<br>
`-a---          23.07.2023    16:53           3894 md5sums_compare.ps1`<br>
`-a---          23.07.2023    16:57          17108 md5sums.txt`<br>

execute the script:

`PS F:> .\md5sums_compare.ps1`<br>
`No changes detected in file MD5 sums.`<br>

in case of a faulty file you will receive a corresponding hint which file is demaged.
