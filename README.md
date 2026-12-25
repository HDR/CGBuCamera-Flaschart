# CGBuCamera-Flaschart
Game Boy Camera Flashcart using Froggo's uCart standard


A tiny Game Boy Camera for [Froggo's](https://github.com/leggomyfroggo) [EBC](https://github.com/leggomyfroggo/EBC)

## [Embedded Sensor Version](https://github.com/HDR/CGBuCamera-Flaschart/tree/main/KiCad/Embedded%20Sensor%20Version)

### BOM:

| Reference             | Quantity | Value                       | Footprint        |
|-----------------------|----------|-----------------------------|------------------|
| C1,C2,C10,C13,C15,C16 | 6        | 100nF                       | 0603             |
| C3,C4,C5,C6,C7,C8,C9  | 7        | 100nF                       | 0402             |
| C11,C12               | 2        | 22pF                        | 0603             |
| C14                   | 1        | 22uF                        | 0603             |
| D1                    | 1        | Harvest D1 from donor board | SOD-123          |
| L1                    | 1        | 220Ω Ferrite Bead           | 1206             |
| R1                    | 1        | 1KΩ                         | 0603             |
| U1                    | 1        | AM29F016                    |                  |
| U2                    | 1        | MAC-GBD                     | LQFP-100 14x14   |
| U3                    | 1        | RT9013-33GB                 | SOT-23-5         |
| U4                    | 1        | FM28V100                    | TSOP-I-32 11.8x8 |
| U5                    | 1        | M64282FP/M64283FP           |                  |


## [External Sensor Version](https://github.com/HDR/CGBuCamera-Flaschart/tree/main/KiCad/External%20Sensor%20Version)

### BOM:

| Reference             | Quantity | Value                       | Footprint        |
|-----------------------|----------|-----------------------------|------------------|
| C1,C2,C10,C13,C15,C16 | 6        | 100nF                       | 0603             |
| C3,C4,C5,C6,C7,C8,C9  | 7        | 100nF                       | 0402             |
| C11,C12               | 2        | 22pF                        | 0603             |
| C14                   | 1        | 22uF                        | 0603             |
| D1                    | 1        | Harvest D1 from donor board | SOD-123          |
| L1                    | 1        | 220Ω Ferrite Bead           | 1206             |
| R1                    | 1        | 1KΩ                         | 0603             |
| U1                    | 1        | AM29F016                    |                  |
| U2                    | 1        | MAC-GBD                     | LQFP-100 14x14   |
| U3                    | 1        | RT9013-33GB                 | SOT-23-5         |
| U4                    | 1        | FM28V100                    | TSOP-I-32 11.8x8 |

Camera Sensor Pinout:

<img width="234" height="342" alt="image" src="https://github.com/user-attachments/assets/af8947d7-7551-447d-8fd0-7c8c5d13b37d" />


## Images (Courtesy of Froggo)

<img width="1438" height="2163" alt="bilde" src="https://github.com/user-attachments/assets/4d1aa534-8cf4-4a45-8c98-f311d01d6fc8" />

<img width="905" height="1158" alt="bilde" src="https://github.com/user-attachments/assets/31fbd8b8-cbf0-4895-9bbe-d1508ea0bf6a" />

<img width="930" height="1126" alt="bilde" src="https://github.com/user-attachments/assets/431e42a0-599c-4922-90bf-407c2c36c702" />



### Notes:
- The shells for each variant are currently unfinished, but these should work without shells.
