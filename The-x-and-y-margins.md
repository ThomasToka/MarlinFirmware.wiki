E3S1PROFORKBYTT is cabable of independant dynamic margins for abl and ubl probing.

This means that you can set the margins to the maximum value that your hardware allows under accounting of the probe offsets.

To get the lowest possible margins simply set to both of them "0". The firmware will account the lowest possible margins and bounce it to you back and set it. On the S1 Pro with the stock probe position the expected bounce back is x=25 and y=42.

How the firmware accounts the margins is documented right below.

These constants are given by the basic hardware configuration for the Ender 3 S1 Pro:
```
X_MAX_POS = 242
Y_MAX_POS = 235
X_BED_SIZE = 235
Y_BED_SIZE = 235
```
To calculate a min margin the following maths is used:

## x margin
X_MAX_POS - probe_offset_x = max_reachable_point_x -> X_BED_SIZE - max_reachable_point_x = min_x_margin

Examples x margin:
- in case of stock: 242-31.5=210 -> 235-210=25
- in case of 0 y offset: 242-44=198 -> 235-198=37 

## y margin
Y_MAX_POS - probe_offset_y = max_reachable_point_y -> Y_BED_SIZE - max_reachable_point_y = min_y_margin

Examples y margin:
- in case of stock: 235-41.8=193 -> 235-193=42
- in case of 0 y offset: 235-0=235 -> 235-235=0 -> but here i lifted it to min 10 so we have a little bit safety.

## Stock Cr-Touch home position:

![home_offset_home_position_stock](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/945155a9-7896-475e-a648-683275ac1dca)

- Stock x margin:

![home_offset_y_margin_stock](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/38d666e8-8160-4524-ac81-08d4e6722b3c)

- Stock y margin:

![home_offset_x_margin_stock](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/6aa5f7dc-cabe-4f9e-ae1d-ee60e7bff308)


- minimum possible stock margins:

![home_offset_min_margin_stock](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/f2dfcb98-b1ad-4641-9410-55ac500c0b11)


## 0 y offset CR-Touch home position:

![home_offset_0yoffset_position](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/d4dde220-684d-46fa-b919-cd0ab21164f5)


- 0 y offset x margin:

![home_offset_x_margin_0yoffset](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/04ae26d1-45ba-4242-aeec-4bf840967a82)


- 0 y offset y margin:

![home_offset_y_margin_0yoffset](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/ba970c33-901d-49f1-9972-acb4103dec76)


- minimum possible 0 y offset margins:

![home_offset_min_offsets_0yoffset](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/0e84e25f-bdcb-4de9-9a8d-d066430c4318)

