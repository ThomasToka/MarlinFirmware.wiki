Assisted Bed Leveling (Tramming) (4 point)


1. With the machine off. Move all the wheels on the bed to compress the springs fully, until you cannot turn them anymore, but do not force them or you can break them
![IMG_20240128_131732334](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/cbad615f-ef64-4185-a337-d12141c8343c)

2. Back each out 1.5 - 2 turns

3. Turn on machine. You can start here if you have leveled / trammed while doing 1 and 2 before.

4. Warm the bed to the temp you are using or 60 C
5. Warm the nozzle to the temp you are using or 200 C. You can click on the blue numbers on the home screen to set the temps.
![IMG_20240128_131848860](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/6755e7e5-82e5-49e0-8aaf-1afbf101cc40)
![IMG_20240128_132146668](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/049e58a5-c319-4c21-9da2-cf5294bde45b)

6. Wait 10-15 minutes after everything is to temp

7. Home Z (ready > home button between up and down)
![IMG_20240128_133621671](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/c6d8f26f-f52c-4990-86cf-e9711337e19e)
![IMG_20240128_133624153](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/93207d93-866a-48fe-91ee-1564283c6378)
![IMG_20240128_133647374](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/a66acfcc-a164-48fb-865d-f821f7b99c90)

8. Go into manual level (do not go into CR touch)
![IMG_20240128_133710364](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/abdfc476-e0ec-462b-bd44-660e4e96012f)
![IMG_20240128_133719526](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/d379e418-30b8-4cb8-9f9d-831c9a1f49fd)
![IMG_20240128_133734779](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/a8096ce6-1987-4bb7-9ee5-f62829a04dfd)

9. Adjust z offset on point 1 using the paper trick or a feeler gauge of 0.1 mm
![IMG_20240128_133846745](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/9b4417d7-cff0-45c7-a02d-b01f14ce13ed)
Press the up arrow on 0.05 until you can see space between the bed and nozzle. Slide the paper / feeler gauge under the nozzle and press the down on 0.05 or 0.01 while moving the paper / feeler gauge. Adjust the z offset until you feel slight resistance on the paper / feeler gauge as you pull on it while keeping it straight.
![IMG_20240128_133904690](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/512fd488-a3ed-4536-b762-04570753fa7a)

10. Go into manual CR touch level, than "Assisted", and run "autorun". Adjust until the points are all close to each other. Each cornter will tell you an estimated fractions of a turn to bring into level. Keep running "Autorun" and adjusting until the points are close and the "Down/Up" tells you "0 turns & 0 minutes". Spend as much time on this as possible to get the 4 corner points as close as possible. This will pay off when going to print. The adjustments will get smaller and smaller as you go along. (If points 2, 3, and 4 are lower than point 1 but close to each other, then you can lower point 1 to maintain tightness of the springs. Point 1 is what the other three are compared to for the turns/mins listed after an autorun.)
![IMG_20240128_133944878](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/d357cc9e-1e45-451f-bc9a-00b3f2a98ca4)
![IMG_20240128_133951540](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/e0ebaacc-4489-49be-a972-4118d34f0ce7)
![IMG_20240128_133956552](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/529cfd3d-5a8d-4291-a44e-1f64fed4c8f0)
![IMG_20240128_133958432](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/5f669831-7937-4f47-a943-fed8063a3abf)
![IMG_20240128_134115310](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/75a52880-4e9b-4c98-ad64-63ea9cf60005)
![IMG_20240128_193831309](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/ac075737-0f22-45b4-8cdc-585f2b30396e)

11. Run the autorun on the CR touch a few times and watch the numbers. They should stay close to each other and not jump around by large margins. They will change every single time you run the autorun, but as long as they stay close you should be good to go.

12. Home Z (ready > home button between up and down)

13. Go into manual level (do not go into CR touch)

14. Adjust z offset on point 1 using the paper trick or a feeler gauge of 0.1 mm

15. Go into auto level and run it
![IMG_20240128_194210127](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/b91434c6-bbad-4ed3-8a7b-a2ca1d0e3976)
![IMG_20240128_201214339](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/8e31b941-a72a-4ab7-a6e4-d63bed315d22)

16. Go and print what you are printing. Use "M420 S1 Z10" after "G28" in your gcode to use the saved mesh taken in step 15, or use "G29" after "G28" in your gcode to take a new mesh every time you print. I suggest printing 3D Benchy (https://www.thingiverse.com/thing:763622) (at least the first 4 layers) and checking the words on the bottom to verify your z offset. Below is a example of the z offset being perfect. You may see the lines in the first layer. You should be able to catch your finger nail in the lettering. If you are unable to catch your finger nail in the lettering and/or the lettering looks thinner than the given image, then the nozzle is too close to the bed. Adjust the z offset by raising it by 0.05 and print again. If the lines in the very first layer have space between them, then the nozzle is too far from the bed. Adjust the z offset by lowering it by 0.05 and print again. You can use 0.01 to fine tune the z offset to your liking.
![IMG_20230929_175854293](https://github.com/ThomasToka/MarlinFirmware/assets/1350201/6e6e7991-4b34-43d6-9bf1-2ee86125d97d)
(ignore the cat hair...)