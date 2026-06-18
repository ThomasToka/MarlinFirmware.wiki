Step 1. Compress springs
---
With the machine off, move all the wheels on the bed to compress the springs fully, until you cannot turn them anymore, but do not force them or you can break them.

![1_springs](https://github.com/user-attachments/assets/06fcfdb3-9c3d-4a84-8942-fdad9ec1d067)

Step 2. Back out springs
---
Back each out 1.5 - 2 turns.

Step 3. Power on
---
Turn on machine. You can start here if you have leveled / trammed while doing 1 and 2 before.

Step 4. Warm Bed
---
Warm the bed to the temp you are using or 60º C.

Step 5. Warm Nozzle
---
Warm the nozzle to the temp you are using or 200º C. You can click on the blue numbers on the home screen to set the temps.

![main_screen_5a](https://github.com/user-attachments/assets/fa523f69-9284-48e9-bd84-88013286b454)

![main_screen_5b](https://github.com/user-attachments/assets/2d08433e-6281-44ab-8538-e7a554687fb0)

Step 6. Wait
---
Wait 10-15 minutes after everything is to temp.

Step 7. Home Z
---
Home Z.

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
Adjust Z offset on point 1 using the paper trick or a feeler gauge of 0.1 mm.

![9a_manual_leveling](https://github.com/user-attachments/assets/c91943cd-2efe-4f80-b0b0-495d730a4f7d)


Press the up arrow on 0.05 until you can see space between the bed and nozzle. Slide the paper / feeler gauge under the nozzle and press the down on 0.05 or 0.01 while moving the paper / feeler gauge. Adjust the Z offset until you feel slight resistance on the paper / feeler gauge as you pull on it while keeping it straight.

![9b_paper_trick_extruder](https://github.com/user-attachments/assets/ebde57af-e510-4140-833b-20fd111b83c9)

Step 10. Autorun
---
Go into manual CR touch level and run "***autorun***". Adjust until the points (there should only be 5) are all close to each other (ignore the center). You can click each corner point as you turn the wheels to check. Start with the highest or lowest corner. Spend as much time on this as possible to get the 4 corner points as close as possible.

> [!TIP]
> This will pay off when going to print. Click one corner, adjust it as needed, and click it again to check. You might want to click the corner again before any changes if the number it reads is far off of what it was before you clicked the corner. Go to the next corner and next in clockwise or counter clockwise fashion until you make it back to the last corner you turned a wheel on without turning the other three. The adjustments will get smaller and smaller as you go along.

![10a_manual_cr_touch](https://github.com/user-attachments/assets/61dd935c-addc-4a22-b047-5bebd5c07ec2)

![10b_cr_touch_autorun](https://github.com/user-attachments/assets/bb39f64a-8f75-4562-b129-6bfbc4a3b2fd)

![10c_cr_touch_autorun_adjust](https://github.com/user-attachments/assets/2b667e3f-2aca-4dc3-bab5-e3b4175ef7ee)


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
Go into manual level.

> [!IMPORTANT]
> ***do not go into CR touch***

Step 14. Adjust Z Offset
---
Adjust Z offset on point 1 using the paper trick or a feeler gauge of 0.1 mm

Step 15. Run auto level
---
Go into auto level and run it.

![15a_auto_level](https://github.com/user-attachments/assets/2ad19b4a-8a29-4d93-a755-6a504f8d3034)

![15b_auto_level_start](https://github.com/user-attachments/assets/aa8dad3b-83c6-4fca-a728-ff92f55f7add)


STEP 16. Test print
---
Go and print what you are printing. Use `M420 S1 Z10` after `G28` in your gcode to use the saved mesh taken in step 15, or use `G29` after `G28` in your gcode to take a new mesh every time you print (time wasted taking new mesh every print and not recommended). I suggest printing [3D Benchy](https://www.thingiverse.com/thing:763622) (at least the first 4 layers) and checking the words on the bottom to verify your Z offset. Below is a example of the Z offset being perfect. You may see the lines in the first layer. You should be able to catch your finger nail in the lettering. If you are unable to catch your finger nail in the lettering and/or the lettering looks thinner than the given image, then the nozzle is too close to the bed. Adjust the Z offset by raising it by 0.05 and print again. If the lines in the very first layer have space between them, then the nozzle is too far from the bed. Adjust the Z offset by lowering it by 0.05 and print again. You can use 0.01 to fine tune the Z offset to your liking.

![16a_benchy_test](https://github.com/user-attachments/assets/a93395a7-9820-40a7-9bb2-826f5d284f5d)

> [!NOTE]
> *ignore the cat hair...*