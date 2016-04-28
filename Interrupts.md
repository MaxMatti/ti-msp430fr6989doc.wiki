The TI-MSP430FR6989 Launchpad has a rich set of interrupt sources. To excessively use all these features provided by the interrupts it is very important to understand the basic concept of interrupts and how to implement them on this particular processor.

## Content
 - [Basic Concept](#basic-concept)
 - [General Interrupts](#general-interrupts)
  - [Reset](#reset)
  - [WDT](#wdt)
 - [Usage](#usage)

## Basic Concept

The intention behind an interrupt is to process signals immediately after their occurrence. This is commonly used to process incoming data from the pins of the processor, communicate with other sections of the processor asynchronously or to execute timing critical statements.
After being enabled interrupts will interrupt a normal program work flow and call a user defined routine at a specific memory address. This routine processes the newly arrived data and exits with a special return command to signalize the processor to continue at the interrupted position. 
At some times it can be unwanted to let an interrupt occur, for example while changing settings for other interrupts. This can cause faulty behaviour if the settings are not completely written and the said interrupt gets executed. To prevent this it is sometimes necessary to disable interrupts for specific tasks.

Some interrupts may not be maskable because they are too important (e.g. the reset interrupt). These may always interrupt the program flow and also may not return to the position where they occurred.

Following features of the processor can be accessed via an interrupt:
 * AES256 encryption module
 * RTC (Real-Time Clock) module
 * LCD driver
 * USCI (communication) module
 * ESCAN (Extended Scan If) module
 * WDT (Watchdog timer) module
 * comparator module
 * all ADC (Analogue to digital converter) modules
 * all Timers
 * all Port/Pin Interrupts
 * non-maskable interrupts
 * non-maskable system interrupts
 * reset

## General Interrupts

There are two very important interrupts which the programmer must take care of in order to produce working code.
The first one is the **reset** interrupt and the second one is the **WDT**.

**Important:** in most cases nothing needs to be done because it has already taken care of by the IDE!

### Reset

The reset interrupt should always point at the start address of the program and may never return. 
This can simply be achieved by creating a `RESET` label and adding following code to the end of the program:

    .sect ".reset" ; MSP430 RESET VECTOR
    .short RESET

### WDT

The easiest way to deal with the WDT is to disable it.
This can be achieved by putting  following code at the beginning of the program:

    mov.w #WDTPW|WDTHOLD,&WDTCTL  ; Stop watchdog timer

**TODO:** show how to handle the watchdog timer properly.

## Usage

To use (maskable) interrupts they need to be enabled first. 
This can be achieved with the `eint` (enable interrupt) command which will enable global interrupts.
**Note:** To ensure proper function it is advised to place this command between two `nop` (no operation) commands.

Example:

    nop
    eint ; enable global interrupts
    nop

This alone will do not much because all individually desired interrupts have to be configured and enabled separately.
This may be achieved by adding a new subroutine label (e.g. `TIMER`) and binding the label to the interrupt. This requires adding following lines to the end of the program (right next to the reset binding):

    .sect ".int44" ; binding the timer interrupt
    .short TIMER

(Note: In this example the timer overflow interrupt is used.)

The next step is to place a routine at the defined label which exits with the `reti` (return from interrupt) command.

Most interrupts must also be configured before they can be used. The timer for example has to be individually enabled, the compare value (if the compare interrupt is used) has to be set and various settings like clock speed and mode of the timer also have to be set.

The following example shows the timer 0 in compare mode with an upper count limit of 0x40, the clock source `TASSEL_2`, the timer mode `MC_2` (continuous counting), timer interrupt enable (`TAIE`) and a clock input divider of 1:4 (`ID_2`).

    ; note: other things may already be done before this step (e.g. WDT handling)
    ...
    mov.w #CCIE, &TA0CCTL0 ; CCR0 enabled
    mov.w #0x40, &TA0CCR0 ; timer compare value
    mov.w #(TASSEL_2 | MC_2 | ID_2 | TAIE), &TA0CTL#
                           ; clock source: TASSEL_2 (1MHz)
                           ; mode: MC_2 (continuous)
                           ; clock divider: ID_2 (1:4)
    nop
    eint ; enable global interrupts
    nop
    ...
    TIMER: ; timer interrupt routine
    ...
    reti
    ...
    .sect ".int44" ; bind timer interrupt
    .short TIMER

**Note:** For further information on timer see [non-existant-timer-page]
**TODO:** link timer page when its ready