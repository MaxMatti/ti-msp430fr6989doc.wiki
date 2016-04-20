# FH-11138P Segmented LCD

The TI-MSP430FR6989 Launchpad features the FH-11138P segmented LCD.

Please make sure you set `LCDON` **AFTER THE INITIALIZATION**!

## Content

- [Initialization](#initialization)
- [Segment Mapping](#segment-mapping)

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

## Example Code

    LCD_INIT:   
            mov        #(VLCD_8 | LCDCPEN | VLCDREF_0), LCDCVCTL
            mov        #0xFFFF, LCDCPCTL0
            mov        #0xFC3F, LCDCPCTL1
            mov        #0x0FFF, LCDCPCTL2
            mov        #LCDCPCLKSYNC, LCDCCPCTL
            mov        #LCDCLRM, LCDCMEMCTL
            mov        #(LCDDIV_0 | LCDPRE_4 | LCDMX1 | LCDMX0 | LCDSON | LCDLP | LCDON), LCDCCTL0

    SAY_HI:     
            mov.b      #0x6F, LCDM10 ; put letter "H" in A1
            mov.b      #0x0, LCDM11 ; make sure other segments are cleared
            mov.b      #0x9F, LCDM6 ; put letter "E" in A2
            mov.b      #0x0, LCDM7 ; make sure other segments are cleared
            mov.b      #0x1c, LCDM4 ; put letter "L" in A3
            mov.b      #0x0, LCDM5 ; make sure other segments are cleared
            mov.b      #0x1c, LCDM19 ; put letter "L" in A4
            mov.b      #0x0, LCDM20 ; make sure other segments are cleared
            mov.b      #0xFC, LCDM15 ; put letter "O" in A5
            mov.b      #0x0, LCDM16 ; make sure other segments are cleared