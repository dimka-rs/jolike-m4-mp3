# Jolike M4 MP3 Player

PCB marking: T90262-S15-V2A

## Components

|Type| Name | Package |
|:---|:---|:---|
| MCU       | Jointbees MP3 R14I81B6A0 | QFN52   |
| Touch     | CST816D                  | QFN20   |
| Audio amp | NS4150B 2525D2           | SOP8    |
| LDO       | S2XI                     | SOT23-5 |
| OVP       | P14C13                   | SOT23   |
| FM Recvr  | 5807M TN567              | SOP10   |

## Touch conn

|Pin | Name|
|---:|:---:|
| 1 | TCIRQ |
| 2 | TCRST |
| 3 | SDA |
| 4 | SCL |
| 5 | VBL |
| 6 | GND |

## LCD conn

|Pin | Name|
|---:|:---:|
|  1 | ?   |
|  2 | ?   |
|  3 | ?   |
|  4 | NC? |
|  5 | NC? |
|  6 | NC? |
|  7 | ?   |
|  8 | NC? |
|  9 | ?   |
| 10 | NC? |
| 11 | NC? |
| 12 | NC? |
| 13 | ?   |
| 14 | VCC |
| 15 | GND |
| 16 | VBL |


## MCU pinout

|Pin | Name                 |Pin | Name     |Pin | Name        |Pin | Name |
|---:|:---                  |---:|:---      |---:|:---         |---:|:---  |
|  1 | BT Ant               | 14 | VCC3?    | 27 | cap - gnd   | 40 | via  |
|  2 | VCC1?                | 15 | via      | 28 | cap - gnd   | 41 | via  |
|  3 | GND                  | 16 | via      | 29 | GND         | 42 | SD?  |
|  4 | XTAL1                | 17 | RDA ROUT | 30 | HP Tip (L)  | 43 | SD?  |
|  5 | XTAL2                | 18 | RDA LOUT | 31 | HP Sleeve   | 44 | ? |
|  6 | cap                  | 19 | via      | 32 | HP Ring (R) | 45 | ? |
|  7 | cap                  | 20 | via      | 33 | TCRST       | 46 | ? |
|  8 | cap                  | 21 | via      | 34 | via         | 47 | ? |
|  9 | via                  | 22 | MIC1     | 35 | cap - gnd   | 48 | ? |
| 10 | dnp                  | 23 | MIC2     | 36 | via         | 49 | ? |
| 11 | cap - res 1.3M - gnd | 24 | SCL      | 37 | via         | 50 | ? |
| 12 | VCC2?                | 25 | SDA      | 38 | via         | 51 | ADC buttons |
| 13 | AVCC?                | 26 | via      | 39 | via         | 52 | ? |


