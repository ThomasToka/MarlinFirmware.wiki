As of v012 E3S1PROFORKBYTT is cablable of independant dynamic margins.

This means that you can set the margins to the maximum value that your hardware allows under accounting of the probe offsets.

These constants are given by the basic hardware configuration for the Ender 3 S1 Pro:
```
X_MAX_POS = 242
Y_MAX_POS = 235
X_BED_SIZE = 235
Y_BED_SIZE = 235
```
To account a min margin the following maths is used:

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

## Stock Cr-Touch position:

![home_offset_stock_position](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/b64f05ee-d533-4239-b32d-5a23bade25dd)


- Stock x margin:

![home_offset_x_stock](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/b0445e65-0bf6-4a74-81c7-7b2c72c6db6e)

- Stock y margin:

![home_offset_y_stock](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/8a799510-2add-44c9-b9b6-6afe17fc269a)

- minimum possible stock margins:

![home_offset_min_margin_stock](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/20903698-58b4-4f0a-b319-d3dfb8bfb17f)


## 0 y offset margin:

![home_offset_center_0yoffset](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/e79051f9-3391-4d5a-8ea0-b4f07d4eeb44)

- 0 y offset x margin:

![home_offset_x_0yoffset](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/eae25cec-2607-49fc-8122-b3090cd535e7)

- o y offset y margin:

![home_offset_y_0yoffset](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/3597abd5-ce33-48bb-908d-83aa35a5e1b4)

- minimum possible 0 y offset margins:

![home_offset_min_offsets_0yoffset](https://github.com/ThomasToka/MarlinFirmware/assets/117008525/6277e641-1808-433f-a339-6afcc3b5548c)
