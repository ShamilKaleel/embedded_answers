# Answers: EE6304 Embedded System Design - November 2024

Source PDF: `Embedded 2024.pdf`

Note: the scan is partly low contrast. The assembly and ADC answers follow the readable code in Figures Q1(a) and Q3(b).

## Q1

### a) Title for Figure Q1(a)

A suitable title:

```text
LED Array Control Using Push Buttons on PIC16F877
```

The program reads input states from `PORTA` and writes them to `PORTD`, so LEDs connected to `PORTD` follow the push-button states.

### b) Flowchart for the assembly program

```text
Start
  -> jump to START
  -> call INITP
       -> switch to Bank 1
       -> configure ADCON1 so pins act as digital I/O
       -> configure PORTA as input
       -> configure PORTD as output
       -> switch back to Bank 0
       -> return
  -> REPEAT loop
       -> read PORTA into W
       -> write W to PORTD
       -> repeat forever
```

Theory: `PORTA` is used as input because switches/push buttons are connected there. `PORTD` is used as output because LEDs are connected there.

### c) Comments and blanks in the program

Readable filled program idea:

```asm
        TITLE   "LED Array Control Using Push Buttons"
        list    p=16f877
        include <p16f877.inc>

BANK0   macro
        bcf     STATUS, RP0
        bcf     STATUS, RP1
        endm

BANK1   macro
        bsf     STATUS, RP0
        bcf     STATUS, RP1
        endm

BANK2   macro
        bcf     STATUS, RP0
        bsf     STATUS, RP1
        endm

BANK3   macro
        bsf     STATUS, RP0
        bsf     STATUS, RP1
        endm

        ORG     0
        NOP
        GOTO    START

        ORG     0x20
START   CALL    INITP       ; initialize ports

REPEAT  MOVF    PORTA, W    ; (2) read switch states from PORTA into W
        MOVWF   PORTD       ; (3) copy switch states to LED port PORTD
        GOTO    REPEAT      ; repeat forever

INITP   BANK1               ; select Bank 1 for TRIS and ADCON1
        MOVLW   0x06        ; (4) make analog pins work as digital I/O
        MOVWF   ADCON1
        MOVLW   0xFF
        MOVWF   TRISA       ; (5) configure PORTA pins as inputs
        CLRF    TRISD       ; (6) configure PORTD pins as outputs
        BANK0               ; (7) return to Bank 0 for normal port access
        RETURN              ; (8) return from initialization routine
        END
```

Key idea: in PIC TRIS registers, `1` means input and `0` means output.

### d) Hardware circuit

Text circuit:

```text
Push buttons:
VCC -- pull-up resistor -- RA input pin -- switch -- GND

LED outputs:
RD output pin -- current limiting resistor -- LED -- GND

PIC16F877:
VDD -> +5 V
VSS -> GND
MCLR -> reset circuit / pull-up
OSC1/OSC2 -> 10 MHz resonator/crystal circuit
```

If active-high switches are required, connect the switch to VCC and use a pull-down resistor to GND. The important point is that `PORTA` pins receive clean logic levels and `PORTD` drives LEDs through resistors.

## Q2

### a) Similarities and differences between PIC16F84A and PIC16F877

Similarities:

1. Both are 8-bit mid-range PIC microcontrollers.
2. Both use Harvard architecture and PIC assembly instruction style.
3. Both have Flash program memory, RAM, I/O ports, timers, and interrupt support.

Differences:

1. PIC16F877 has more pins and more I/O ports.
2. PIC16F877 has more peripherals such as ADC, USART, SPI/I2C support, and more timers.
3. PIC16F84A is smaller and simpler, with fewer peripherals.

### b) Advantages of in-circuit programming and debugging

The MCU can be programmed and debugged while it remains on the final circuit board. This saves time because the chip does not need to be removed. It also lets the developer test the firmware with the real hardware, sensors, power supply, and I/O connections.

### c) Advantages of Flash ROM

Flash ROM is nonvolatile, electrically erasable, and reprogrammable many times. It is faster and easier to update than older EPROM methods, and it allows firmware upgrades without replacing the chip.

### d) Meaning of "PIC16FXX are 8-bit microcontrollers"

It means the CPU mainly processes data in 8-bit units. The working register, data memory operations, and ALU operations are 8-bit wide. This does not mean the instruction word is 8 bits; PIC mid-range instructions are commonly 14-bit wide.

### e) Number of bits in 8K MCU program memory

For a PIC16F877-style program memory:

```text
8K instructions = 8192 instruction words
Each instruction word = 14 bits

Total bits = 8192 * 14
           = 114,688 bits
```

### f) Purpose of RC circuit on RESET

The RC circuit creates a power-on reset delay. When power is first applied, the capacitor holds the reset pin low for a short time. This keeps the MCU reset until the supply voltage and clock become stable. It also filters short noise pulses on the reset line.

### g) Effect of instructions

```asm
movlw b'11110000'
movwf trisb
```

`movlw` loads W with `11110000`. `movwf trisb` writes that value to the `TRISB` direction register.

In PIC TRIS registers:

```text
1 = input
0 = output
```

Therefore:

```text
RB7, RB6, RB5, RB4 -> inputs
RB3, RB2, RB1, RB0 -> outputs
```

## Q3

### a) ATmega2560 ADC and 7-segment display

i. Set output pins in lines 23 and 24:

```c
DDRA = 0xFF;
DDRC = 0xFF;
```

Reason: the code later sends digit values to `PORTA` and `PORTC`, so those ports must be outputs.

ii. ADC prescaler:

The ATmega ADC normally works best around 50 kHz to 200 kHz ADC clock.

```text
F_CPU = 16 MHz
Prescaler 128 gives ADC clock = 16 MHz / 128 = 125 kHz
```

This is inside the recommended range, so use prescaler `128`.

iii. Line 28:

```c
ADCSRA = (1 << ADEN) | (1 << ADPS2) | (1 << ADPS1) | (1 << ADPS0);
```

This enables the ADC and selects prescaler 128.

iv. Line 34:

```c
ADCSRA |= (1 << ADSC);
```

This starts the ADC conversion.

v. Line 35:

```c
while (ADCSRA & (1 << ADSC));
```

This waits while the conversion is still running. When `ADSC` becomes 0, conversion is complete.

vi. Lines 45 and 46:

```c
PORTA = (tens << 4) | ones;
PORTC = (thousands << 4) | hundreds;
```

Assumption: each port carries two BCD digits, one in the upper nibble and one in the lower nibble.

vii. 10-bit ADC display values:

```text
ADC range = 0 to 1023
```

For a potentiometer percentage:

```text
ADC value = percentage * 1023
```

```text
21% -> 0.21 * 1023 = 214.83 approx 215
40% -> 0.40 * 1023 = 409.2  approx 409
55% -> 0.55 * 1023 = 562.65 approx 563
74% -> 0.74 * 1023 = 757.02 approx 757
```

### b) UART transmission of 28 C

i. Matching parameters:

1. Baud rate: 9600.
2. Data bits: 8.
3. Start/stop format: 1 start bit and 1 stop bit.
4. Parity: none.
5. Voltage levels and common ground.
6. Same bit order and UART asynchronous mode.

ii. Transmission time:

One UART byte frame contains:

```text
1 start bit + 8 data bits + 1 stop bit = 10 bits
```

If the value `28` is sent as one binary byte:

```text
time = 10 / 9600 = 0.0010417 s = 1.042 ms
```

If it is sent as ASCII characters `'2'` and `'8'`, two frames are needed:

```text
time = 20 / 9600 = 2.083 ms
```

### c) Watchdog timer and bootloader

Watchdog timer roles:

1. Resets the MCU if the program hangs.
2. Recovers from infinite loops or deadlocks.
3. Helps fail-safe operation in unattended devices.
4. Can be used with timeout diagnostics to detect software faults.

Watchdog examples:

1. Resetting a remote weather station if communication firmware freezes.
2. Restarting a motor controller if its control loop stops executing.

Bootloader roles:

1. Allows firmware upload without an external programmer.
2. Supports field firmware updates.
3. Can verify application image before running it.
4. Can recover or reflash the application after a failed update.

Bootloader examples:

1. Arduino uploading sketches through USB serial.
2. A product receiving firmware update over UART, USB, CAN, or wireless link.

## Q4

### a) UART, SPI, and I2C for LCD connection

```text
UART:
  Method: asynchronous serial
  Wires: TX, RX, GND, optional flow-control
  Duplex: full duplex possible
  Distance: longer than I2C/SPI at low baud rates

SPI:
  Method: synchronous serial with clock
  Wires: MOSI, MISO, SCK, SS, GND
  Duplex: full duplex
  Distance: short board-level communication

I2C:
  Method: synchronous address-based bus
  Wires: SDA, SCL, GND, pull-up resistors
  Duplex: half duplex on shared data line
  Distance: short board-level communication
```

### b) LCD display code

i. The communication mechanism is a 4-bit parallel LCD interface controlled through the LCD command library. In 4-bit mode, the MCU sends each 8-bit command/data byte as two 4-bit nibbles.

ii. Completed code:

```c
#include <avr/io.h>
#include <util/delay.h>
#include "LCD_Commands.h"

int main(void) {
    LCD_Init();

    LCD_Clear();
    LCD_SetCursor(0, 0);
    LCD_WriteString("Embedded Systems");

    for (int i = 0; i < 16; i++) {
        LCD_ShiftLeft();
        _delay_ms(300);
    }

    for (int i = 0; i < 16; i++) {
        LCD_ShiftRight();
        _delay_ms(300);
    }

    LCD_Clear();
    LCD_SetCursor(1, 0);
    LCD_WriteString("DEIE");

    while (1) {
    }
}
```

If the LCD library uses 1-based row numbering, use `LCD_SetCursor(2, 0)` for the second row.

### c) SPI communication simulation

i. Three settings that must match:

1. Clock polarity and phase: CPOL and CPHA.
2. Clock frequency within slave limit.
3. Data order and frame size, for example MSB-first, 8-bit.

Other valid settings include master/slave role and active-low slave select behavior.

ii. Slave Select operation:

The SS/CS line selects which slave listens to the SPI bus. Usually it is active low:

```text
SS = 0 -> selected
SS = 1 -> not selected
```

Only the selected slave should drive `MISO`. If the master selects more than one slave at the same time, multiple slaves may drive `MISO` together. That can cause bus contention, corrupted data, and possibly hardware stress if two outputs drive opposite logic levels.

### d) Burn-in process

Burn-in means operating hardware for a period of time, often under elevated temperature or load, before final use. It helps expose early-life failures such as weak solder joints, marginal ICs, and unstable components. Removing those weak units improves long-term field reliability.

## Detailed Explanation Addendum

### Reading the LED assembly program

The key instructions are:

```asm
MOVF  PORTA, W
MOVWF PORTD
```

`MOVF PORTA, W` reads the current logic level on PORTA pins and places it in the W register. `MOVWF PORTD` copies W into PORTD output latch. Therefore, the LED outputs follow the push-button inputs.

The initialization part is just preparation:

```text
ADCON1 -> makes analog pins digital
TRISA  -> sets PORTA direction
TRISD  -> sets PORTD direction
```

### ADC percentage calculations

A 10-bit ADC has 1024 possible codes:

```text
0 to 1023
```

If the potentiometer is at 40 percent of full scale, the output code is approximately:

```text
0.40 * 1023 = 409.2
```

The display cannot show a fraction of a code, so the value is rounded or truncated depending on the program. That is why values such as 409 or 410 may both be close, but showing the calculation earns marks.

### Why ADC prescaler matters

The ADC needs time to charge its internal sample capacitor and perform conversion. If the ADC clock is too fast, conversion can become inaccurate. If it is too slow, readings are correct but unnecessarily slow.

For a 16 MHz CPU:

```text
16 MHz / 128 = 125 kHz
```

125 kHz is in the normal ADC operating range, so prescaler 128 is a safe answer.

### UART frame time explanation

UART sends more than just data bits. For an 8-bit data value with 1 start bit and 1 stop bit:

```text
start + 8 data + stop = 10 bits
```

At 9600 baud, each bit takes:

```text
1 / 9600 s
```

So one byte frame takes:

```text
10 / 9600 = 1.0417 ms
```

If a number is sent as text, each character is a separate frame. The value `28` as ASCII needs two frames, one for `'2'` and one for `'8'`.

### SPI Slave Select details

All SPI slaves may share `MOSI`, `MISO`, and `SCK`, but each slave needs its own SS/CS line. The selected slave listens and responds; unselected slaves ignore the clock and keep MISO inactive.

If two slaves are selected together, both may drive MISO. This can corrupt data and may damage outputs if one drives HIGH while another drives LOW.

### Burn-in and reliability

Electronic parts often fail in three stages:

```text
early failures -> random useful-life failures -> wear-out failures
```

Burn-in is intended to catch early failures before the product reaches the user. It does not make a bad design good, but it improves confidence that weak components have been removed.
