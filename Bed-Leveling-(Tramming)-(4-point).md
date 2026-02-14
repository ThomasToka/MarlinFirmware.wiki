## Step 1. 
With the machine off, move all the wheels on the bed to compress the springs fully, until you cannot turn them anymore, but do not force them or you can break them.

![IMG_20230929_162947918](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/216ae6c6-c16a-4c50-8c37-ba90df2a9df4)

## Step 2. 
Back each out 1.5 - 2 turns.

## Step 3. 
Turn on machine. You can start here if you have leveled / trammed while doing 1 and 2 before.

## Step 4.
Warm the bed to the temp you are using or 60º C.

## Step 5. 
Warm the nozzle to the temp you are using or 200º C. You can click on the blue numbers on the home screen to set the temps.

![IMG_20230929_163048995](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/63e9f6c6-47f5-4194-ae28-014ff01fc216)

![IMG_20230929_163244563](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/7a542323-2eda-4651-9823-2fd0da4a23c6)

## Step 6. 
Wait 10-15 minutes after everything is to temp.

## Step 7. 
Home Z.

> [!TIP]
> **Ready -> Home Button**
>
> ***between the up and down arrows***

![IMG_20230929_164555421](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/fd675fd6-5514-4d03-98b9-9d06d83d5470)

![IMG_20230929_164600264](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/2f932399-c63e-47cf-8d10-034548c64e2e)

![IMG_20230929_164621714](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/0788df70-87bf-41af-8026-258d20f038fa)

## Step 8.
Go into manual level .

> [!IMPORTANT]
> ***do not go into CR touch***

![IMG_20230929_164705497](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/81dbfcce-d4de-4778-9395-103d38dbf971)

![IMG_20230929_164709074](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/1df1926f-40ea-4fc4-9976-c2dd1a5dee68)

![IMG_20230929_164712362](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/66d702d7-cfa7-406e-bde7-2c57f8b8d131)

## Step 9.
Adjust Z offset on point 1 using the paper trick or a feeler gauge of 0.1 mm.

![IMG_20230929_164721540](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/ddbf41e5-5fb7-48c8-a6bc-b9ead0b1b450)
Press the up arrow on 0.05 until you can see space between the bed and nozzle. Slide the paper / feeler gauge under the nozzle and press the down on 0.05 or 0.01 while moving the paper / feeler gauge. Adjust the Z offset until you feel slight resistance on the paper / feeler gauge as you pull on it while keeping it straight.
![IMG_20230929_164744690](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/d91bb3ca-4e6e-4a3f-9c5f-ea9b94631127)

## Step 10.
Go into manual CR touch level and run "***autorun***". Adjust until the points (there should only be 5) are all close to each other (ignore the center). You can click each corner point as you turn the wheels to check. Start with the highest or lowest corner. Spend as much time on this as possible to get the 4 corner points as close as possible. This will pay off when going to print. Click one corner, adjust it as needed, and click it again to check. You might want to click the corner again before any changes if the number it reads is far off of what it was before you clicked the corner. Go to the next corner and next in clockwise or counter clockwise fashion until you make it back to the last corner you turned a wheel on without turning the other three. The adjustments will get smaller and smaller as you go along.

![IMG_20230929_164857613](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/957a2d3f-ecda-4a66-800c-b525ce9767f0)

![IMG_20230929_164901798](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/e202c9c1-c841-4b9b-93f3-ebe15e9859c1)

![IMG_20230929_165008290](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/0402648b-3214-4045-9958-ba82ce7c7e54)

![IMG_20230929_171548868](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/41c359ef-577f-4e69-9524-d0893d91fb89) 

## Step 11.
Run the autorun on the CR touch a few times and watch the numbers. They should stay close to each other and not jump around by large margins. They will change every single time you run the autorun, but as long as they stay close you should be good to go.

## Step 12.
Home Z 

> [!TIP]
> **Ready -> Home Button**
>
> ***between the up and down arrows***

## Step 13.
Go into manual level.

> [!IMPORTANT]
> ***do not go into CR touch***

## Step 14.
Adjust Z offset on point 1 using the paper trick or a feeler gauge of 0.1 mm

## Step 15.
Go into auto level and run it.

![IMG_20230929_172638856](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/cb0fcfbf-a257-4141-a1b4-a027d4dc5d33)

![IMG_20230929_172643745](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/fcac98ae-efcf-41c5-a67e-a1715959a9c8)

![IMG_20230929_173402541](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/c5405a08-fc20-4a05-a071-4c4ba1b35538)

## Step 16.
Go and print what you are printing. Use `M420 S1 Z10` after `G28` in your gcode to use the saved mesh taken in step 15, or use `G29` after `G28` in your gcode to take a new mesh every time you print. I suggest printing [3D Benchy](https://www.thingiverse.com/thing:763622) (at least the first 4 layers) and checking the words on the bottom to verify your Z offset. Below is a example of the Z offset being perfect. You may see the lines in the first layer. You should be able to catch your finger nail in the lettering. If you are unable to catch your finger nail in the lettering and/or the lettering looks thinner than the given image, then the nozzle is too close to the bed. Adjust the Z offset by raising it by 0.05 and print again. If the lines in the very first layer have space between them, then the nozzle is too far from the bed. Adjust the Z offset by lowering it by 0.05 and print again. You can use 0.01 to fine tune the Z offset to your liking.

![IMG_20230929_175854293](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/6e6e7991-4b34-43d6-9bf1-2ee86125d97d)

> [!NOTE]
> *ignore the cat hair...*