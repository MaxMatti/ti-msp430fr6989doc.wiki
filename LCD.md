# FH-11138P Segmented LCD

The TI-MSP430FR6989 Launchpad features the FH-11138P segmented LCD.

Please make sure you set `LCDON` **AFTER THE INITIALIZATION**!

## Content

- [Initialization](#initialization)
- [Segment Mapping](#segment-mapping)
  - [General Characters](#general-characters)
  - [Special Characters](#special-characters)
  - [Top Row](#top-row)
- [Blinking](#blinking)
  - [Masking Segments](#masking-segments)
- [Interrupts](#interrupts)

## Initialization
The following MSP430 settings are used by the default program the launchpad is shipped with.

### LCD_C Control Register 0 (LCDCCTL0)

- LCD frequency divider: divide by 1 (`LCDDIV_0`)
- LCD frequency pre-scaler: divide by 16 (`LCDPRE_4`)
- Clock source select: ACLK (30 kHz to 40 kHz) (0x0) [default]
- LCD mux rate: 4-mux (`LCDMX1 | LCDMX0`)
- LCD segments on: all LCD segments are enabled (`LCDSON`)
- LCD low-power waveform: low-power LCD waveforms on segment and common lines selected (`LCDLP`)
- LCD on: true (`LCDON`)

### LDC_C Voltage Control Register (LCDCVCTL)

- Charge pump voltage select: 1000b (`VLCD3 == VLCD_8`)
- V2 to V4 voltage on external Rx3 pins: false (0x0) [default]
- V5 voltage select: V5 is VSS (0x0) [default]
- V2 to V4 voltage select: generated internally (0x0) [default]
- VLCD source select: generated internally (0x0) [default]
- Charge pump enable: true (`LCDCPEN`)
- Charge pump reference select: internal reference voltage (`VLCDREF_0`) [default]
- Bias select: 1/3 bias (0x0) [default]

### LCD_C Port Control Register 0 (LCDCPCTL0)

Pins S0-S15 are LCD functions.

`LCDCPCTL0 = 0xFFFF`

### LCD_C Port Control Register 1 (LCDCPCTL1)

All pins S16-S31 except S22-S25 are LCD functions.

`LCDCPCTL1 = 0xFC3F`

### LCD_C Port Control Register 2 (LCDCPCTL2)

Pins S32-S43 are LCD functions, S44-S47 are not.

`LCDCPCTL2 = 0x0FFF`

### LCD_C Charge Pump Control Register (LCDCCPCTL)

- LCD charge pump clock synchronization: true (`LCDCPCLKSYNC`)
- LCD charge pump disable: connected function cannot disable charge pump (0x0) [default]

## Segment mapping

### General Characters

![digit scheme](https://github.com/MaxMatti/ti-msp430fr6989doc/blob/master/doc/lcd/img/lcd.png)

The LCD features 6 blocks A1-A6 to display numbers or text. These blocks map to the MSP430 memory registers as follows.

| Segment Block | Memory Register D | Memory Register E  |
| :----: | :----: | :----: |
| A1 | LCDM10 | LCDM11 |
| A2 | LCDM6  | LCDM7 |
| A3 | LCDM4  | LCDM5 |
| A4 | LCDM19 | LCDM20 |
| A5 | LCDM15 | LCDM16 |
| A6 | LCDM8  | LCDM9  |

Each segment is mapped to a specific memory register value. To display multiple segments, add up the values.

| Segment | Value | Segment | Value |
| :----: | :----: | :----: | :----: |
| D1 | 0x01 | E1 | 0x01 |
| D2 | 0x02 | E2 | 0x02 |
| D3 | 0x04 | E3 | 0x08 |
| D4 | 0x08 | E4 | 0x10 |
| D5 | 0x10 | E5 | 0x20 |
| D6 | 0x20 | E6 | 0x40 |
| D7 | 0x40 | E7 | 0x80 |
| D8 | 0x80 |    |      |

### Special Characters

Each segment block A1-A6 has a special character mapped to `0x04` in the memory register E.

| Segment block | Special character (`0x04` in E) |
| :---: | :---: |
| A1 | Minus sign |
| A2 | Colon |
| A3 | Antenna |
| A4 | Colon |
| A5 | Degree |
| A6 | TX |

E1 of A6 is also a special character. It maps to **RX**.

### Top Row

The top row features 6 indicators. The antenna indicator is the only special character in this row. You can find its mapping here ([Special Characters](#special-characters)).

![LCD top row indicators](https://github.com/MaxMatti/ti-msp430fr6989doc/blob/master/doc/lcd/img/lcd_top_row.png)

| Memory Register| Indicator | Value | Memory Register| Indicator | Value |
| :---: | :---: | :---: | :---: | :---: | :---: |
| LCDM3 | Exclamation Mark | 0x01 | LCDM18 | B0 | 0x10 | 
| LCDM3 | Recording Symbol | 0x02 | LCDM18 | B1 | 0x20 |
| LCDM3 | Heart | 0x04 | LCDM14 | B2 | 0x20 |
| LCDM3 | Timer | 0x08 | LCDM18 | B3 | 0x40 |
|||| LCDM14 | B4 | 0x40 |
|||| LCDM18 | B5 | 0x80 |
|||| LCDM14 | B6 | 0x80 |
|||| LCDM14 | B7 | 0x10 |

## Blinking

The display driver supports LCD segment blinking. To use this feature, we need to set up the MSP registers as follows.

### LCD_C Blink Control Register (LCDCBLKCTL)
- Clock divider for blinking frequency: 1..8 (`LCDBLKDIVx, x -> 0..7`)
- Clock pre-scaler for blinking frequency: 512..65536 (`LCDBLKPREx, x -> 0..7`)
- Blinking mode `LCDBLKMODx` 
  - `0`: Blinking disabled
  - `1`: Blinking of masked segments
  - `2`: Blinking of all segments
  - `3`: Switching between display contents in LCDMx and LCDBMx 

### Masking Segments

To mask a segment it has to be active in the first place. To mask an active segment, enable it in the corresponding blinking memory register.
- Example
  - `mov 0xFC, LCDM10` to display the character '0' in A1
  - `mov 0xFC, LCDBM10` to mask all segments of '0' for blinking

## Interrupts

**TODO:** Add int IDs.

LCD events can trigger several interrupts.
- No capacitance connected (charge pump enabled but no capacitance is connected to LCDCAP pin)
- Blinking interrupt - segments switched on
- Blinking interrupt - segments switched off
- LCD frame interrupt
