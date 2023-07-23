This is a way to check if your files are valid.

Go to your Screen firmware folder.

create md5sums.ps1 with a editor with the follwoing content:

`function Get-MD5Hash($filePath) {`
    `$md5 = New-Object -TypeName System.Security.Cryptography.MD5CryptoServiceProvider`
    `$hashBytes = $md5.ComputeHash([System.IO.File]::ReadAllBytes($filePath))`
    `$md5.Dispose()`

    `$hashString = ""`
    `foreach ($byte in $hashBytes) {`
        `$hashString += $byte.ToString("x2") # Convert each byte to its hexadecimal representation`
    `}`

    `return $hashString`
`}`

`function Get-AllFilesInFolder($folderPath) {`
    `Get-ChildItem -Path $folderPath -File -Recurse | ForEach-Object { $_.FullName }`
`}`

`$currentPath = (Get-Item -Path ".\").FullName`
`$allFiles = Get-AllFilesInFolder $currentPath`

`foreach ($file in $allFiles) {`
    `$md5Sum = Get-MD5Hash $file`
    `Write-Host "File: $file"`
    `Write-Host "MD5: $md5Sum`n"`
`}`

open powershell.

go to your screen firwmare folder and execute the script.
`PS C:\Users\master\Desktop\Test> dir`

    `Directory: C:\Users\master\Desktop\Test`

`Mode                 LastWriteTime         Length Name`
`----                 -------------         ------ ----`
`d----          23.07.2023    14:26                DWIN_SET`
`d----          23.07.2023    14:26                private`
`-a---          23.07.2023    14:23            779 md5sums.ps1`

compare the md5sums with the example:

`PS C:\Users\master\Desktop\Test> .\md5sums.ps1`
`File: C:\Users\master\Desktop\Test\md5sums.ps1`
`MD5: cfbcc0dd5c0202f965e8dae8a25a3a71`

`File: C:\Users\master\Desktop\Test\DWIN_SET\0_DWIN_ASC.HZK`
`MD5: 4676148fb35e9bd4ae0416b17955810d`

`File: C:\Users\master\Desktop\Test\DWIN_SET\0_start.jpg`
`MD5: 3de7fbd9207757ab809ea16e6394c99f`

`File: C:\Users\master\Desktop\Test\DWIN_SET\1_main.jpg`
`MD5: 5692488088073c91fec147842e0c01b1`

`File: C:\Users\master\Desktop\Test\DWIN_SET\10_pause.jpg`
`MD5: c1e148fc421dcc314ee7c85fbe7f1d5a`

`File: C:\Users\master\Desktop\Test\DWIN_SET\11_pause_stop.jpg`
`MD5: cd5032cd89a604ea0e9c36b9ec6d5272`

`File: C:\Users\master\Desktop\Test\DWIN_SET\12_resume.jpg`
`MD5: 02ec740308ee721d01b77256b4b8cd0e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\13_continue_stop.jpg`
`MD5: 5feae617f21f6333e102c0e30f3e2a74`

`File: C:\Users\master\Desktop\Test\DWIN_SET\13TouchFile.bin`
`MD5: 63e67b354fdc4df94417e288ea8cdce3`

`File: C:\Users\master\Desktop\Test\DWIN_SET\14_adjust.jpg`
`MD5: b2bc2afb27cea09ec8eaf416b3491a55`

`File: C:\Users\master\Desktop\Test\DWIN_SET\14ShowFile.bin`
`MD5: 0bea5056758c0050be9b4b77f13f8e52`

`File: C:\Users\master\Desktop\Test\DWIN_SET\15_prepare.jpg`
`MD5: d3d1a6cb42ac4a46d4ff1bf46118cfb6`

`File: C:\Users\master\Desktop\Test\DWIN_SET\16_moveaxis_10.jpg`
`MD5: 769409ff05057da464c5f23dd715a9fd`

`File: C:\Users\master\Desktop\Test\DWIN_SET\16_start_lcd.icl`
`MD5: 0e09036bf892a4fe0cada11fcb54d07b`

`File: C:\Users\master\Desktop\Test\DWIN_SET\17_moveaxis_1.jpg`
`MD5: f65f798000a74413427e57d9d91ac808`

`File: C:\Users\master\Desktop\Test\DWIN_SET\18_moveaxis_01.jpg`
`MD5: c27a8f161b0de4f1873c7c88a4ad7984`

`File: C:\Users\master\Desktop\Test\DWIN_SET\19_feedreturn.jpg`
`MD5: 4e4a1ca864b6596453de330e874b6ab4`

`File: C:\Users\master\Desktop\Test\DWIN_SET\19_home.icl`
`MD5: 6650355e7823529f7d2805ee8eca229a`

`File: C:\Users\master\Desktop\Test\DWIN_SET\2_file1.jpg`
`MD5: 40830b9794c9a70ffff635ef0b564584`

`File: C:\Users\master\Desktop\Test\DWIN_SET\20_control.jpg`
`MD5: 03b81670eaa920a3a29371311caf6f4a`

`File: C:\Users\master\Desktop\Test\DWIN_SET\21_level.icl`
`MD5: a3a25a99ae0ed7ba8819e5c569c7cb2b`

`File: C:\Users\master\Desktop\Test\DWIN_SET\21_temp.jpg`
`MD5: d1d282d1ed32881de7c425bd1bb37bd0`

`File: C:\Users\master\Desktop\Test\DWIN_SET\22_Config.bin`
`MD5: d01f229fdd7ed460ad24c83fd30c417e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\22_PLA_temp.jpg`
`MD5: 9cf8bdb8193cca183b1612b2cd27b177`

`File: C:\Users\master\Desktop\Test\DWIN_SET\23_ABS_temp.jpg`
`MD5: 9cf8bdb8193cca183b1612b2cd27b177`

`File: C:\Users\master\Desktop\Test\DWIN_SET\23_setting.icl`
`MD5: c50999d576de868b203ff1b13cea5c1b`

`File: C:\Users\master\Desktop\Test\DWIN_SET\24_infomation.jpg`
`MD5: 62edbad7c4b6fd28e97ad51a8fb5937f`

`File: C:\Users\master\Desktop\Test\DWIN_SET\25_levelingmode.jpg`
`MD5: 66872e31919debd3a95f768807a8891f`

`File: C:\Users\master\Desktop\Test\DWIN_SET\26_Leveling.jpg`
`MD5: 932633f53dd1f179db12c2d1206e41d0`

`File: C:\Users\master\Desktop\Test\DWIN_SET\26_progress.icl`
`MD5: f9e6eaa5a49d7e6b20f2fa43cb6f4829`

`File: C:\Users\master\Desktop\Test\DWIN_SET\27_powercontinue.jpg`
`MD5: 89c7b9796400fba233a6bdf9155eecea`

`File: C:\Users\master\Desktop\Test\DWIN_SET\28_language.jpg`
`MD5: 2951f7f462e2b1afb75cf5f5806e542f`

`File: C:\Users\master\Desktop\Test\DWIN_SET\28_screen.icl`
`MD5: 71964535837c5aaef10735df130d1a9e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\29_Keyboard.jpg`
`MD5: a0a7dc4abf0bc0ee11cf69e6809ef41e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\3_file2.jpg`
`MD5: df93d237ffa0e4a546483554e526424b`

`File: C:\Users\master\Desktop\Test\DWIN_SET\30_Keyboard_confirm.jpg`
`MD5: 583ddfc974919e53ba02193e7b2fea3f`

`File: C:\Users\master\Desktop\Test\DWIN_SET\31_thermal_runaway.jpg`
`MD5: ac2ee291808bfe7ff66a1b8ec4da8f1c`

`File: C:\Users\master\Desktop\Test\DWIN_SET\32_level_offest.jpg`
`MD5: d3d1a6cb42ac4a46d4ff1bf46118cfb6`

`File: C:\Users\master\Desktop\Test\DWIN_SET\33_control_device.jpg`
`MD5: f5ec6f02ac189aa8d64d7d11ad4ac809`

`File: C:\Users\master\Desktop\Test\DWIN_SET\34_motion.jpg`
`MD5: eba59a33100d85cd1c687e865c22acb5`

`File: C:\Users\master\Desktop\Test\DWIN_SET\35_max_feedrate.jpg`
`MD5: fcce45d5c51ecf8d1ce7ca3d5ce56695`

`File: C:\Users\master\Desktop\Test\DWIN_SET\36_acceleration.jpg`
`MD5: 4384eb4491876674a20b4e2526ef823c`

`File: C:\Users\master\Desktop\Test\DWIN_SET\37_jerk.jpg`
`MD5: fcce45d5c51ecf8d1ce7ca3d5ce56695`

`File: C:\Users\master\Desktop\Test\DWIN_SET\38_prepare.icl`
`MD5: 8248f00c90b087369f82a322d054a1eb`

`File: C:\Users\master\Desktop\Test\DWIN_SET\38_stepsmm.jpg`
`MD5: e11a5157ab07fa0b42cfe814bdd3bff1`

`File: C:\Users\master\Desktop\Test\DWIN_SET\39_PIDcontrol.jpg`
`MD5: 94a91c50a338cc5d61ab93ac4ba0ac1c`

`File: C:\Users\master\Desktop\Test\DWIN_SET\4_file3.jpg`
`MD5: 922d8d7617444f19b8b79ef3390a9693`

`File: C:\Users\master\Desktop\Test\DWIN_SET\40_Autohome.jpg`
`MD5: 3de7fbd9207757ab809ea16e6394c99f`

`File: C:\Users\master\Desktop\Test\DWIN_SET\40_autopid.icl`
`MD5: 5abb38c6915bec150aab08c250b87605`

`File: C:\Users\master\Desktop\Test\DWIN_SET\41_abnormal.jpg`
`MD5: aa10c44409a252d8b0b644cac3a76f4d`

`File: C:\Users\master\Desktop\Test\DWIN_SET\42_adjust.icl`
`MD5: 94d59a105a6149d8b3f26245aab0742e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\42_wifi_confirm.jpg`
`MD5: 89c7b9796400fba233a6bdf9155eecea`

`File: C:\Users\master\Desktop\Test\DWIN_SET\43_factoryreset_confirm.jpg`
`MD5: 89c7b9796400fba233a6bdf9155eecea`

`File: C:\Users\master\Desktop\Test\DWIN_SET\44_shutdown.jpg`
`MD5: 89c7b9796400fba233a6bdf9155eecea`

`File: C:\Users\master\Desktop\Test\DWIN_SET\45_information.icl`
`MD5: 498295271beedb214fbb96a6656d3c72`

`File: C:\Users\master\Desktop\Test\DWIN_SET\46_filamentcheck.jpg`
`MD5: 89c7b9796400fba233a6bdf9155eecea`

`File: C:\Users\master\Desktop\Test\DWIN_SET\47_adv_info.icl`
`MD5: 2f257f0d4e20e81f3c8700e1977e7b3f`

`File: C:\Users\master\Desktop\Test\DWIN_SET\47_sdcardcheck.jpg`
`MD5: 89c7b9796400fba233a6bdf9155eecea`

`File: C:\Users\master\Desktop\Test\DWIN_SET\49_motion.icl`
`MD5: ffcb611db8c4f10f2a5db8410fb4c3e5`

`File: C:\Users\master\Desktop\Test\DWIN_SET\5_file4.jpg`
`MD5: 2b8ce0432f293e3f44a830ed9aa6fe4e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\50_laser_fdm.jpg`
`MD5: f3d67fe07d19a45c7feeff728679fb78`

`File: C:\Users\master\Desktop\Test\DWIN_SET\51_jerk.icl`
`MD5: 3ab6132ac3cbc616c6514ffe9ef979cd`

`File: C:\Users\master\Desktop\Test\DWIN_SET\51_main_laser.jpg`
`MD5: 3b7f22485e660f23c93390ac558c6bb0`

`File: C:\Users\master\Desktop\Test\DWIN_SET\52_file1.jpg`
`MD5: 40830b9794c9a70ffff635ef0b564584`

`File: C:\Users\master\Desktop\Test\DWIN_SET\53_file2.jpg`
`MD5: df93d237ffa0e4a546483554e526424b`

`File: C:\Users\master\Desktop\Test\DWIN_SET\53_status_title.icl`
`MD5: 380dc2cc806ad728ce5eb7b96e535425`

`File: C:\Users\master\Desktop\Test\DWIN_SET\54_file3.jpg`
`MD5: 922d8d7617444f19b8b79ef3390a9693`

`File: C:\Users\master\Desktop\Test\DWIN_SET\55_file4.jpg`
`MD5: 2b8ce0432f293e3f44a830ed9aa6fe4e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\56_sw_laser_tips.jpg`
`MD5: e3c4e817570e05742c507d3c1e3be048`

`File: C:\Users\master\Desktop\Test\DWIN_SET\57_sw_fdm_tips.jpg`
`MD5: e3c4e817570e05742c507d3c1e3be048`

`File: C:\Users\master\Desktop\Test\DWIN_SET\58_stop_confirm.jpg`
`MD5: 89c7b9796400fba233a6bdf9155eecea`

`File: C:\Users\master\Desktop\Test\DWIN_SET\59_pause_laser.jpg`
`MD5: 3dcb153cc8fdae627c5531a53974853e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\6_file5.jpg`
`MD5: 374d7c32f008c69b2586cf496bbadb8e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\60_finish_laser.jpg`
`MD5: 6f6af88085d566ab3c6c7ba01b867221`

`File: C:\Users\master\Desktop\Test\DWIN_SET\61_resume_laser.jpg`
`MD5: d19b9f9f47c49f5c23557b02642b3341`

`File: C:\Users\master\Desktop\Test\DWIN_SET\61_temp_title.icl`
`MD5: b0a80c06f976f26a4ad437c62d60f52a`

`File: C:\Users\master\Desktop\Test\DWIN_SET\62_pause_confirm.jpg`
`MD5: 89c7b9796400fba233a6bdf9155eecea`

`File: C:\Users\master\Desktop\Test\DWIN_SET\63_focus.jpg`
`MD5: 65efbb861ae13a7dea99b9452110d0d6`

`File: C:\Users\master\Desktop\Test\DWIN_SET\63_PID.icl`
`MD5: e7366b210979346d148d53a839bbf0b9`

`File: C:\Users\master\Desktop\Test\DWIN_SET\64_device_laser.jpg`
`MD5: d0d67987a30757c4577a6dfcb34c5078`

`File: C:\Users\master\Desktop\Test\DWIN_SET\65_lange.jpg`
`MD5: 3043da159c9159e811780c5f20d0a839`

`File: C:\Users\master\Desktop\Test\DWIN_SET\66_infomation_laser.jpg`
`MD5: 62edbad7c4b6fd28e97ad51a8fb5937f`

`File: C:\Users\master\Desktop\Test\DWIN_SET\67_accel_laser.jpg`
`MD5: 935efed55312ed8318b7441c29bfdfe8`

`File: C:\Users\master\Desktop\Test\DWIN_SET\68_jerk_speed_laser.jpg`
`MD5: ed6ad931ac3b4922c7c6bb044b60dc5b`

`File: C:\Users\master\Desktop\Test\DWIN_SET\69_max_speed_laser.jpg`
`MD5: eaff9cf60aeea5182778272ce3ac98bf`

`File: C:\Users\master\Desktop\Test\DWIN_SET\7_filamentuseup.jpg`
`MD5: a01088014a754ee55f486692eae8418e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\70_axis_move_10_.jpg`
`MD5: 760d7996d35e23473f8d8f82b9f6c6c6`

`File: C:\Users\master\Desktop\Test\DWIN_SET\71_axis_move_1_.jpg`
`MD5: 2e9d032740821956a90b2cc8f9d80216`

`File: C:\Users\master\Desktop\Test\DWIN_SET\72_axis_move_01_.jpg`
`MD5: d1f09da292d762f5234f02b6c453bb6d`

`File: C:\Users\master\Desktop\Test\DWIN_SET\73_run_range.jpg`
`MD5: 8763e8164b2dfd6c7f9fa6892e69a8d6`

`File: C:\Users\master\Desktop\Test\DWIN_SET\74_adjust_laser.jpg`
`MD5: f80cd526f6686da56b43003b4c146e8d`

`File: C:\Users\master\Desktop\Test\DWIN_SET\75_engrave_tips.jpg`
`MD5: 98e57c9f0d605ed5f3dacfc542858c59`

`File: C:\Users\master\Desktop\Test\DWIN_SET\76_ratio.jpg`
`MD5: a7a96f42020197312e9e57904a707a12`

`File: C:\Users\master\Desktop\Test\DWIN_SET\77_sw_focus.jpg`
`MD5: 01838b2c96fc3e9f82e881d3710b83a0`

`File: C:\Users\master\Desktop\Test\DWIN_SET\78_axis_adjust_10.jpg`
`MD5: 44028d7488332a8e4c83adcb6709c6a2`

`File: C:\Users\master\Desktop\Test\DWIN_SET\79_axis_adjust_1.jpg`
`MD5: dc152f95b5929897fbd1a6a1cb6c7a48`

`File: C:\Users\master\Desktop\Test\DWIN_SET\8_filamentload.jpg`
`MD5: a01088014a754ee55f486692eae8418e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\80_axis_adjust_01.jpg`
`MD5: 7ef5f679a106c5ea4cbe8d6d74cfe626`

`File: C:\Users\master\Desktop\Test\DWIN_SET\81_mesh.jpg`
`MD5: 2ba9eb4ce9f2640df185a78cae1bb34e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\82_meshedit.jpg`
`MD5: 3de7fbd9207757ab809ea16e6394c99f`

`File: C:\Users\master\Desktop\Test\DWIN_SET\83_autohotendpid.jpg`
`MD5: c616505e6b951106237551a96f125dfc`

`File: C:\Users\master\Desktop\Test\DWIN_SET\84_autobedpid.jpg`
`MD5: 5dea686fa56f2f265c1be83de2d9a50b`

`File: C:\Users\master\Desktop\Test\DWIN_SET\85_pidrouting.jpg`
`MD5: 46c398956eae484acb375345b4b3414f`

`File: C:\Users\master\Desktop\Test\DWIN_SET\86_hotendoffset_10.jpg`
`MD5: 5dca637126fe54ddc232fc85f2c48a24`

`File: C:\Users\master\Desktop\Test\DWIN_SET\87_hotendoffset_1.jpg`
`MD5: dd4e474689fad2841cc88fc479b72aae`

`File: C:\Users\master\Desktop\Test\DWIN_SET\88_hotendoffset_01.jpg`
`MD5: 8fd59f734b9e09109b73d10425b11d14`

`File: C:\Users\master\Desktop\Test\DWIN_SET\89_crtouchtramming.jpg`
`MD5: f745756e574bc72096fbc22f213ef1ba`

`File: C:\Users\master\Desktop\Test\DWIN_SET\9_finish.jpg`
`MD5: be733cd8111fcc186f33ab00d3a5bfdf`

`File: C:\Users\master\Desktop\Test\DWIN_SET\90_PETG_temp.jpg`
`MD5: 9117ff3e6f1601d16061cc46cc2ec864`

`File: C:\Users\master\Desktop\Test\DWIN_SET\91_CUS_temp.jpg`
`MD5: 9117ff3e6f1601d16061cc46cc2ec864`

`File: C:\Users\master\Desktop\Test\DWIN_SET\92_offsetrouting.jpg`
`MD5: 7093d8a77ec8e58d4a06364f0b8519f4`

`File: C:\Users\master\Desktop\Test\DWIN_SET\93_homeoffset.jpg`
`MD5: 21a19f886116a8c886f8cfd24387c183`

`File: C:\Users\master\Desktop\Test\DWIN_SET\94_mesh_7.jpg`
`MD5: 2ba9eb4ce9f2640df185a78cae1bb34e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\95_mesh_10.jpg`
`MD5: 2ba9eb4ce9f2640df185a78cae1bb34e`

`File: C:\Users\master\Desktop\Test\DWIN_SET\DWINOS_page_change.bin`
`MD5: 3afa43cb1414bfa1d465591cdb366678`

`File: C:\Users\master\Desktop\Test\DWIN_SET\T5LCFG_CRZ2.CFG`
`MD5: 3920814cbf84c10c3d7f8924651f35e4`

`File: C:\Users\master\Desktop\Test\private\config.txt`
`MD5: 8fa347799939f0fea96b4b74ce9593a0`

`File: C:\Users\master\Desktop\Test\private\md5sums.ps1`
`MD5: cfbcc0dd5c0202f965e8dae8a25a3a71`

`File: C:\Users\master\Desktop\Test\private\bin\13.bin`
`MD5: 63e67b354fdc4df94417e288ea8cdce3`

`File: C:\Users\master\Desktop\Test\private\bin\14.bin`
`MD5: 0bea5056758c0050be9b4b77f13f8e52`

`File: C:\Users\master\Desktop\Test\private\bin\22.bin`
`MD5: d01f229fdd7ed460ad24c83fd30c417e`

`File: C:\Users\master\Desktop\Test\private\bin\pinyin.bin`
`MD5: f1270d618cab5c5060014ce55d9a405a`

`File: C:\Users\master\Desktop\Test\private\icon\16.zico`
`MD5: fc710b977036c3e02f6890a7ba49f809`

`File: C:\Users\master\Desktop\Test\private\icon\19.zico`
`MD5: 6f928a89e19e49230ada8d7b0064cd76`

`File: C:\Users\master\Desktop\Test\private\icon\21.zico`
`MD5: 14ea8ccf1d713ece131e991479e4f852`

`File: C:\Users\master\Desktop\Test\private\icon\23.zico`
`MD5: e2b2b467d54a935f58e8af259c07ce09`

`File: C:\Users\master\Desktop\Test\private\icon\26.zico`
`MD5: ee15468d13de839965653eaeb5351c50`

`File: C:\Users\master\Desktop\Test\private\icon\38.zico`
`MD5: afdf5d03b92329c22ef89a1d20a2516c`

`File: C:\Users\master\Desktop\Test\private\icon\40.zico`
`MD5: 0dc40f85fc7eecfe2e34659245276539`

`File: C:\Users\master\Desktop\Test\private\icon\42.zico`
`MD5: 7ad62c66480a82fe693c0584bfc67cdf`

`File: C:\Users\master\Desktop\Test\private\icon\45.zico`
`MD5: b0423a42ec78f029afe9ea75a4f1ef57`

`File: C:\Users\master\Desktop\Test\private\icon\47.zico`
`MD5: 98f6f301b6e3b7d821f8c5a2669632f2`

`File: C:\Users\master\Desktop\Test\private\icon\49.zico`
`MD5: e224c56ec94b688354aad1505ee12f5b`

`File: C:\Users\master\Desktop\Test\private\icon\51.zico`
`MD5: 546a7d5567688ca854bf5e664dfa4b15`

`File: C:\Users\master\Desktop\Test\private\icon\53.zico`
`MD5: f53a50bdc5a8891b5f8e1cc83f643efe`

`File: C:\Users\master\Desktop\Test\private\icon\61.zico`
`MD5: 1c20b5698d09e116d30787304267ad6e`

`File: C:\Users\master\Desktop\Test\private\icon\63.zico`
`MD5: 351130667f0e4598d00933d4f02a4a7f`

`File: C:\Users\master\Desktop\Test\private\image\0.zbmp`
`MD5: 890c5cafd75913c1827b037f8716cd40`

`File: C:\Users\master\Desktop\Test\private\image\1.zbmp`
`MD5: 864e494a91c0abff63e4c5893a885a33`

`File: C:\Users\master\Desktop\Test\private\image\10.zbmp`
`MD5: 29498d878bccf2674fc08d7275cd303b`

`File: C:\Users\master\Desktop\Test\private\image\11.zbmp`
`MD5: 1506915fe01b00791157e6b572e1a523`

`File: C:\Users\master\Desktop\Test\private\image\12.zbmp`
`MD5: 2bb631926f31db00ed585cd21a43da42`

`File: C:\Users\master\Desktop\Test\private\image\13.zbmp`
`MD5: c3644489be8b270263650ec04e959eb8`

`File: C:\Users\master\Desktop\Test\private\image\14.zbmp`
`MD5: bfea8145961daa38f3a1a11e3e28a1a3`

`File: C:\Users\master\Desktop\Test\private\image\15.zbmp`
`MD5: 48cccc49394232c45c124e290f2b707a`

`File: C:\Users\master\Desktop\Test\private\image\16.zbmp`
`MD5: 9c6e0156b6f839bbf54c159753c9b875`

`File: C:\Users\master\Desktop\Test\private\image\17.zbmp`
`MD5: 28330644ef4973ac9b51043760c9a790`

`File: C:\Users\master\Desktop\Test\private\image\18.zbmp`
`MD5: 2a5b2fa459f9a7b77242ca51864c32f8`

`File: C:\Users\master\Desktop\Test\private\image\19.zbmp`
`MD5: 3406a7754119b3df9d2e8c2efd48d3d7`

`File: C:\Users\master\Desktop\Test\private\image\2.zbmp`
`MD5: b61a9f90171b8ca4401e6c6ca90bb493`

`File: C:\Users\master\Desktop\Test\private\image\20.zbmp`
`MD5: 7b1f540290f6d9c6e8f7a5f4c57dd6c4`

`File: C:\Users\master\Desktop\Test\private\image\21.zbmp`
`MD5: fe242c64e7046661f9a80477726f28b7`

`File: C:\Users\master\Desktop\Test\private\image\22.zbmp`
`MD5: 58a1fb03c377db984c039a68a27d0dfa`

`File: C:\Users\master\Desktop\Test\private\image\23.zbmp`
`MD5: 58a1fb03c377db984c039a68a27d0dfa`

`File: C:\Users\master\Desktop\Test\private\image\24.zbmp`
`MD5: 8d5bd4079bdf40a06568dbf9fe580512`

`File: C:\Users\master\Desktop\Test\private\image\25.zbmp`
`MD5: a9dc097ab50971b5888f9259186832b2`

`File: C:\Users\master\Desktop\Test\private\image\26.zbmp`
`MD5: 090391abf3e853b2e2c6d45af022e9fb`

`File: C:\Users\master\Desktop\Test\private\image\27.zbmp`
`MD5: a2121b6d71af8967a228eb038cc7033a`

`File: C:\Users\master\Desktop\Test\private\image\28.zbmp`
`MD5: 7e9362813ed0e907d9186a61d6108476`

`File: C:\Users\master\Desktop\Test\private\image\29.zbmp`
`MD5: 43fdb247890a192bfcb5b9a1cd4e0847`

`File: C:\Users\master\Desktop\Test\private\image\3.zbmp`
`MD5: 8e4e06d4cee5cd2186daa544833d9523`

`File: C:\Users\master\Desktop\Test\private\image\30.zbmp`
`MD5: 075cf0415f4e5918afd66bd2261f0c9a`

`File: C:\Users\master\Desktop\Test\private\image\31.zbmp`
`MD5: 7df1054b66d789020a716cc60775a503`

`File: C:\Users\master\Desktop\Test\private\image\32.zbmp`
`MD5: 82d826889f1af2f2abacc901931bbb7a`

`File: C:\Users\master\Desktop\Test\private\image\33.zbmp`
`MD5: 165df3073e4f732790b6b6216a2730cb`

`File: C:\Users\master\Desktop\Test\private\image\34.zbmp`
`MD5: 1974196ae1d3a5080d0f6aae3d62b42e`

`File: C:\Users\master\Desktop\Test\private\image\35.zbmp`
`MD5: 21bf82016e8474cfdc1b0b787095c5d6`

`File: C:\Users\master\Desktop\Test\private\image\36.zbmp`
`MD5: 012d3f4b9d41605faaf910f145d4bf6f`

`File: C:\Users\master\Desktop\Test\private\image\37.zbmp`
`MD5: 5c7b8166a2b2793f84189083ab521f49`

`File: C:\Users\master\Desktop\Test\private\image\38.zbmp`
`MD5: 66080a4407be027d168248f7fe5ea599`

`File: C:\Users\master\Desktop\Test\private\image\39.zbmp`
`MD5: ccafaf185b808b775ca661fd838fff82`

`File: C:\Users\master\Desktop\Test\private\image\4.zbmp`
`MD5: 524b92293845abae69325e96c13bae00`

`File: C:\Users\master\Desktop\Test\private\image\40.zbmp`
`MD5: 890c5cafd75913c1827b037f8716cd40`

`File: C:\Users\master\Desktop\Test\private\image\41.zbmp`
`MD5: cdb3f598f7bf9d1f2b0990d411fc80e4`

`File: C:\Users\master\Desktop\Test\private\image\42.zbmp`
`MD5: a2121b6d71af8967a228eb038cc7033a`

`File: C:\Users\master\Desktop\Test\private\image\43.zbmp`
`MD5: a2121b6d71af8967a228eb038cc7033a`

`File: C:\Users\master\Desktop\Test\private\image\44.zbmp`
`MD5: a2121b6d71af8967a228eb038cc7033a`

`File: C:\Users\master\Desktop\Test\private\image\46.zbmp`
`MD5: a2121b6d71af8967a228eb038cc7033a`

`File: C:\Users\master\Desktop\Test\private\image\47.zbmp`
`MD5: a2121b6d71af8967a228eb038cc7033a`

`File: C:\Users\master\Desktop\Test\private\image\5.zbmp`
`MD5: aab9e3390099b8090117edda28b3bd9a`

`File: C:\Users\master\Desktop\Test\private\image\50.zbmp`
`MD5: 1f328ffeb32e1618e3eb66fefa13fafd`

`File: C:\Users\master\Desktop\Test\private\image\51.zbmp`
`MD5: 70a8360596bc423a587fe8103d898fb0`

`File: C:\Users\master\Desktop\Test\private\image\52.zbmp`
`MD5: b61a9f90171b8ca4401e6c6ca90bb493`

`File: C:\Users\master\Desktop\Test\private\image\53.zbmp`
`MD5: 8e4e06d4cee5cd2186daa544833d9523`

`File: C:\Users\master\Desktop\Test\private\image\54.zbmp`
`MD5: 524b92293845abae69325e96c13bae00`

`File: C:\Users\master\Desktop\Test\private\image\55.zbmp`
`MD5: aab9e3390099b8090117edda28b3bd9a`

`File: C:\Users\master\Desktop\Test\private\image\56.zbmp`
`MD5: 2f11dc015675773000d6983bc5857028`

`File: C:\Users\master\Desktop\Test\private\image\57.zbmp`
`MD5: 2f11dc015675773000d6983bc5857028`

`File: C:\Users\master\Desktop\Test\private\image\58.zbmp`
`MD5: a2121b6d71af8967a228eb038cc7033a`

`File: C:\Users\master\Desktop\Test\private\image\59.zbmp`
`MD5: 2c9f5de1889c20efe48748c00dfb2a20`

`File: C:\Users\master\Desktop\Test\private\image\60.zbmp`
`MD5: f11d0e7f745fea57fb18e084f6ab6943`

`File: C:\Users\master\Desktop\Test\private\image\61.zbmp`
`MD5: f936c1db5b5280ad999293f13ecc59bd`

`File: C:\Users\master\Desktop\Test\private\image\62.zbmp`
`MD5: a2121b6d71af8967a228eb038cc7033a`

`File: C:\Users\master\Desktop\Test\private\image\63.zbmp`
`MD5: a1a3ba86b05925275f590b4df54bf93d`

`File: C:\Users\master\Desktop\Test\private\image\64.zbmp`
`MD5: 73e9b1ddbfbd530b6fb23bf46eade9c8`

`File: C:\Users\master\Desktop\Test\private\image\65.zbmp`
`MD5: c077aa649071499f2be09c6ba99d90b0`

`File: C:\Users\master\Desktop\Test\private\image\66.zbmp`
`MD5: 8d5bd4079bdf40a06568dbf9fe580512`

`File: C:\Users\master\Desktop\Test\private\image\67.zbmp`
`MD5: 05509db000adf29ce67cd542582daf04`

`File: C:\Users\master\Desktop\Test\private\image\68.zbmp`
`MD5: e03cc002b0f8aa5a9fecdb138a9fd7fa`

`File: C:\Users\master\Desktop\Test\private\image\69.zbmp`
`MD5: d67f4ec42db90c8127bdb9e4025f1e7a`

`File: C:\Users\master\Desktop\Test\private\image\7.zbmp`
`MD5: 7cd85b42c57956f4618c8f2016ccd127`

`File: C:\Users\master\Desktop\Test\private\image\70.zbmp`
`MD5: 91e8ce03607bc050918e5f9d58269d79`

`File: C:\Users\master\Desktop\Test\private\image\71.zbmp`
`MD5: e733bbd37bd8b17b88917ad9d22a8523`

`File: C:\Users\master\Desktop\Test\private\image\72.zbmp`
`MD5: dfc7d602b593041f5b08e237f35c9a6f`

`File: C:\Users\master\Desktop\Test\private\image\73.zbmp`
`MD5: 3fece4856ce31373acd41d4ac4bf4cd8`

`File: C:\Users\master\Desktop\Test\private\image\74.zbmp`
`MD5: 0632a3ba6f14636a87391f8320727714`

`File: C:\Users\master\Desktop\Test\private\image\75.zbmp`
`MD5: b77749ce8a502013c4e7b91d9b92eaa2`

`File: C:\Users\master\Desktop\Test\private\image\76.zbmp`
`MD5: 2937145dc8beb85af81f98c7a3bdb605`

`File: C:\Users\master\Desktop\Test\private\image\77.zbmp`
`MD5: 1876eacc48ba0127c5b5cfa1c4bdc384`

`File: C:\Users\master\Desktop\Test\private\image\78.zbmp`
`MD5: e9e1fa1b44ab981b8e09463a46e7f60e`

`File: C:\Users\master\Desktop\Test\private\image\79.zbmp`
`MD5: 311fdabb9daf3f49eb6d2cfd0b662a40`

`File: C:\Users\master\Desktop\Test\private\image\8.zbmp`
`MD5: 7cd85b42c57956f4618c8f2016ccd127`

`File: C:\Users\master\Desktop\Test\private\image\80.zbmp`
`MD5: b8ef556fa3f1e0a018f0fe7256b00705`

`File: C:\Users\master\Desktop\Test\private\image\81.zbmp`
`MD5: 2576b8a8f2b406035e1afee60b672eb9`

`File: C:\Users\master\Desktop\Test\private\image\82.zbmp`
`MD5: 890c5cafd75913c1827b037f8716cd40`

`File: C:\Users\master\Desktop\Test\private\image\83.zbmp`
`MD5: 484005da5cb158e364849916572f1130`

`File: C:\Users\master\Desktop\Test\private\image\84.zbmp`
`MD5: ef1d83c966bba3a27ec46068be7b9694`

`File: C:\Users\master\Desktop\Test\private\image\85.zbmp`
`MD5: f189f85e0fe6756f54c33ef42c1a1a03`

`File: C:\Users\master\Desktop\Test\private\image\86.zbmp`
`MD5: fef438bf99a959d15e9ee537881bffc7`

`File: C:\Users\master\Desktop\Test\private\image\87.zbmp`
`MD5: 3d25b4e13ecf6a5e27dce4005464da37`

`File: C:\Users\master\Desktop\Test\private\image\88.zbmp`
`MD5: a1bbeee0fb16c8063f567057bf6aa1e3`

`File: C:\Users\master\Desktop\Test\private\image\89.zbmp`
`MD5: dd0fa6d52ad61a8a8d1919e2808bac6c`

`File: C:\Users\master\Desktop\Test\private\image\9.zbmp`
`MD5: 4e31c907a0f6f8a488de97a4ba0185ab`

`File: C:\Users\master\Desktop\Test\private\image\90.zbmp`
`MD5: 58a1fb03c377db984c039a68a27d0dfa`

`File: C:\Users\master\Desktop\Test\private\image\91.zbmp`
`MD5: 58a1fb03c377db984c039a68a27d0dfa`

`File: C:\Users\master\Desktop\Test\private\image\92.zbmp`
`MD5: 89d28e70a6d679e8a31ee7ed066fe098`

`File: C:\Users\master\Desktop\Test\private\image\93.zbmp`
`MD5: 3e2051320df773778be2d5be80246c81`

`File: C:\Users\master\Desktop\Test\private\image\94.zbmp`
`MD5: 2576b8a8f2b406035e1afee60b672eb9`

`File: C:\Users\master\Desktop\Test\private\image\95.zbmp`
`MD5: 2576b8a8f2b406035e1afee60b672eb9`

`File: C:\Users\master\Desktop\Test\private\truefont\font.ttf`
`MD5: fbdec06f25535086d50256f050f5f4b1`

`File: C:\Users\master\Desktop\Test\private\truefont\truefont.ini`
`MD5: c8235254fd80a0e09aedffa3dc4292c2`
