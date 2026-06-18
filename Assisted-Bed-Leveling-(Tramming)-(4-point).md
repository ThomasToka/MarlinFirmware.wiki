Step 1. Compress springs
---
 With the machine off, move all the wheels on the bed to compress the springs fully, until you cannot turn them anymore, but do not force them or you can break them

![1_springs](https://github.com/user-attachments/assets/06fcfdb3-9c3d-4a84-8942-fdad9ec1d067)

Step 2. Back out springs

---
Back each out 1.5 - 2 turns

Step 3. Power on
---
Turn on machine. You can start here if you have leveled / trammed while doing 1 and 2 before.

Step 4. Warm Bed
---
Warm the bed to the temp you are using or 60 C

Step 5. Warm Nozzle
---
Warm the nozzle to the temp you are using or 200 C. You can click on the blue numbers on the home screen to set the temps.

![main_screen_5a](https://github.com/user-attachments/assets/fa523f69-9284-48e9-bd84-88013286b454)

![main_screen_5b](https://github.com/user-attachments/assets/2d08433e-6281-44ab-8538-e7a554687fb0)

Step 6. Wait
---
Wait 10-15 minutes after everything is to temp

Step 7. Home Z
---
 Home Z 

> [!TIP]
> **Ready -> Home Button**
>
> ***Bottom to the right***

![7a_main_screen_ready](https://github.com/user-attachments/assets/a9957665-80f7-40ff-9b86-6f9426d0898c)

![7b_auto_home](https://github.com/user-attachments/assets/37a75b66-e0c1-46b1-a1c5-6d07c9c45951)

![7c_ready_axis_move_home](https://github.com/user-attachments/assets/d3b74cf9-c4a9-4c41-b68d-533ce84ae7c7)

Step 8. Manual Menu
---
Go into manual level. (AUX. LVL.)

> [!IMPORTANT]
> ***do not go into CR touch***

![8a_main_screen_settings](https://github.com/user-attachments/assets/3bf47d1c-7d5c-4602-a83e-053968299c44)

![8b_settings_screen_level](https://github.com/user-attachments/assets/61c7e491-9d13-4ec9-b56a-a5750f9144a6)

![8c_leveling_screen_manual](https://github.com/user-attachments/assets/526e9c44-1567-4b51-ad58-62a2c5d25c02)

Step 9. Adjust Z Offset
---
Adjust z offset on point 1 using the paper trick or a feeler gauge of 0.1 mm

![9a_manual_leveling](https://github.com/user-attachments/assets/c91943cd-2efe-4f80-b0b0-495d730a4f7d)

Press the up arrow on 0.05 until you can see space between the bed and nozzle. Slide the paper / feeler gauge under the nozzle and press the down on 0.05 or 0.01 while moving the paper / feeler gauge. Adjust the z offset until you feel slight resistance on the paper / feeler gauge as you pull on it while keeping it straight.

![9b_paper_trick_extruder](https://github.com/user-attachments/assets/ebde57af-e510-4140-833b-20fd111b83c9)

Step 10. Autorun
---
Go into Manual CR-Touch level, then ***"Assisted"***, and run ***"Autorun"***. Adjust until the points are all close to each other. Each corner will tell you an estimated fractions of a turn to bring into level. These will be given in turns and minutes. Think of the minutes as you would the movement of the minute hand on a clock face. (e.g., 15 minutes = 1/4 turn)

Keep running ***"Autorun"*** and adjusting until the points are close and the "Down/Up" tells you "0 turns & 0 minutes". 

> [!TIP]
> Spend as much time on this as possible to get the 4 corner points as close as possible. This will pay off when going to print. The adjustments will get smaller and smaller as you go along. 
>
> If points 2, 3, and 4 are lower than point 1 but close to each other, then you can lower point 1 to maintain tightness of the springs. Point 1 is what the other three are compared to for the turns/mins listed after an autorun.

![10a_manual_cr_touch](https://github.com/user-attachments/assets/dd6094a5-d9f9-46e1-975f-df2ff9370426)

![10b_cr_touch_assisted](https://github.com/user-attachments/assets/a1e59e64-2ddd-4b7c-9ea4-4b04534d8c55)

![10c_assisted_feedback](https://github.com/user-attachments/assets/c584472a-a422-4fab-ba50-b1064df885e9)

![10d_0_turns_needed](https://github.com/user-attachments/assets/7c6e1ff2-edac-4eea-aa73-ba1a0b3079fe)

Step 11. Repeat Autorun
---
Run the autorun on the CR touch a few times and watch the numbers. They should stay close to each other and not jump around by large margins. They will change every single time you run the autorun, but as long as they stay close you should be good to go.

Step 12. Home Z
---
Home Z 

> [!TIP]
> **Ready -> Home Button**
>
> ***Bottom to the right***

Step 13. Manual Menu
---
Go into manual level. (AUX. LVL.)

> [!IMPORTANT]
> ***do not go into CR touch***

Step 14. Adjust Z Offset
---
Adjust z offset on point 1 using the paper trick or a feeler gauge of 0.1 mm

Step 15. Run auto level
---
Go into auto level and run it

![15a_auto_level](https://github.com/user-attachments/assets/fc12f223-a96f-4e04-acee-1e4913f3c022)

![15b_auto_level_start](https://github.com/user-attachments/assets/db1e8848-7be8-4863-a8d0-599fcb4ff1c7)

STEP 16. Test print
---
Go and print what you are printing. Use `M420 S1 Z10` after `G28` in your gcode to use the saved mesh taken in step 15, or use `G29` after `G28` in your gcode to take a new mesh every time you print (time wasted taking new mesh every print and not recommended). I suggest printing [3D Benchy](https://www.thingiverse.com/thing:763622) (at least the [first 4 layers](https://discord.com/channels/1094923236673855560/1114828451048853535/1227659198829957213)) and checking the words on the bottom to verify your Z offset. Below is a example of the Z offset being perfect. You may see the lines in the first layer. You should be able to catch your finger nail in the lettering. If you are unable to catch your finger nail in the lettering and/or the lettering looks thinner than the given image, then the nozzle is too close to the bed. Adjust the Z offset by raising it by 0.05 and print again. If the lines in the very first layer have space between them, then the nozzle is too far from the bed. Adjust the Z offset by lowering it by 0.05 and print again. You can use 0.01 to fine tune the Z offset to your liking.

![16a_benchy_test](https://github.com/user-attachments/assets/a93395a7-9820-40a7-9bb2-826f5d284f5d)

> [!NOTE]
> *ignore the cat hair...*