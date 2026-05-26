# Answers: EE6352 Embedded System Design - April 2025

Source PDF: `EE 6352 - Embedded April 2025-41-52.pdf`

Note: answers are based on the scanned question paper and readable figures. All calculations show assumptions.

## Q1

### a) Purpose of the Stack block in PIC16F84A

The stack stores return addresses. When the program executes `CALL` or an interrupt occurs, the current program-counter value is pushed to the stack. When `RETURN` or `RETFIE` executes, the saved address is popped so the program can continue from where it stopped.

Theory: the stack is not mainly for local variables in this PIC. It is a hardware return-address stack.

### b) Size of each Program Memory location

Figure Q1 shows:

```text
Flash program memory = 1K x 14
```

Therefore each program-memory location is 14 bits wide. Each location stores one 14-bit PIC instruction word.

### c) Purpose of the 1-bit dashed wire

The 1-bit dashed wire represents a bank-selection/control bit from the `STATUS` register to the address selection logic. In PIC data memory, the same 7-bit register address can refer to different banks. The bank select bit chooses which bank is being addressed.

In simple words: it extends the address selection so the MCU can access more than one RAM/register bank.

### d) Why Program Counter is connected to the Data Bus

The Program Counter must sometimes be changed by software. In PIC MCUs, the lower part of the program counter is accessible through `PCL`. When code writes to `PCL`, the PC changes and the program jumps to a new address.

This supports:

1. Computed jumps.
2. Lookup tables.
3. Branching by modifying `PCL`.

### e) Conditional jumps in a PIC MCU

Mid-range PICs often implement conditional jumps using "skip" instructions:

```asm
BTFSS STATUS, Z   ; skip next instruction if Z bit is set
GOTO  NOT_ZERO
```

The condition decides whether the next instruction is skipped. Usually the next instruction is a `GOTO`, so skipping or executing that `GOTO` creates a conditional branch.

Other examples:

```asm
BTFSC f,b     ; skip if bit is clear
BTFSS f,b     ; skip if bit is set
DECFSZ f,d    ; decrement and skip if zero
INCFSZ f,d    ; increment and skip if zero
```

### f) Function of the `EQU` directive

`EQU` defines a symbolic constant in assembly language.

Example:

```asm
LED_PIN EQU 3
```

After that, the programmer can use `LED_PIN` instead of writing the number `3`. It improves readability and avoids repeated magic numbers.

## Q2

The question describes a glucose-control embedded system. This is an exam design answer, not medical implementation advice.

### a) General layout

```text
4-bit glucose sensor -> input interface -> microcontroller -> PWM driver -> insulin pump
                                            |
                                            +-> LCD display
                                            +-> alarm speaker driver
                                            +-> ON/OFF switch input
                                            +-> RESET switch input
                                            +-> power supply and safety circuit
```

### b) Detailed hardware design of each unit

1. Glucose sensor input:
   - Sensor provides a 4-bit digital signal.
   - Connect the 4 bits to MCU digital input pins.
   - Add pull-up/pull-down resistors if the sensor output can float.
   - Add input protection if the sensor is external.

2. Microcontroller:
   - Reads 4-bit glucose value.
   - Runs the control algorithm.
   - Generates PWM for pump speed/dose control.
   - Drives alarm and LCD.
   - Reads ON/OFF and RESET switches.

3. Insulin pump driver:
   - MCU PWM pin cannot directly drive a pump motor/actuator.
   - Use a transistor/MOSFET driver or motor-driver IC.
   - Add flyback diode if the pump is inductive.
   - Use current limiting and independent safety cutoff.

4. Alarm speaker:
   - Use a GPIO or PWM output through a transistor driver.
   - Speaker/buzzer alerts when glucose is too high, too low, sensor fails, or pump fails.

5. LCD:
   - Use 4-bit parallel LCD, I2C LCD backpack, SPI shift register, or UART LCD.
   - Displays glucose value, status, alarm, and pump state.

6. Switches:
   - ON/OFF switch enables operation.
   - RESET switch resets fault state or restarts the controller.
   - Use debounce hardware or software.

7. Power and safety:
   - Regulated supply for MCU and sensor.
   - Separate protected supply for pump.
   - Watchdog, brown-out reset, and fail-safe shutdown output.

### c) Flowchart

```text
Start
  -> initialize I/O, PWM, LCD, alarm, watchdog
  -> wait until ON/OFF switch is ON
  -> read glucose sensor
  -> validate sensor reading
       -> if invalid: stop pump, alarm ON, show fault
  -> compare glucose with safe limits
       -> if too low: pump OFF, alarm ON
       -> if normal: pump OFF or minimum control, alarm OFF
       -> if high: calculate insulin dose/PWM duty
  -> output PWM to pump driver
  -> update LCD
  -> check RESET switch
  -> repeat
```

Theory: the control loop must be fail-safe. If the sensor reading is missing or impossible, the pump should not blindly deliver insulin.

### d) Serially interfacing LCD when I/O lines are insufficient

Use an I2C LCD backpack such as PCF8574:

```text
MCU SDA -> LCD backpack SDA
MCU SCL -> LCD backpack SCL
VCC     -> VCC
GND     -> GND
```

Only two MCU lines are needed. SPI shift-register LCD or UART LCD modules are also acceptable.

## Q3

### a) Indoor air-quality monitor with ATmega328P

#### i) Polling and where it is used

Polling means repeatedly checking a flag or register until a condition becomes true.

Disadvantage: the CPU wastes time waiting and cannot do other useful work unless the code is carefully structured.

Polling in the given code:

1. ADC conversion wait:

```c
while (ADCSRA & (1 << ADSC));
```

This waits until ADC conversion finishes.

2. UART transmit-buffer wait:

```c
while (!(UCSR0A & (1 << UDRE0)));
```

This waits until the UART data register is empty.

#### ii) Timer1 prescaler and line 49

Required interrupt period:

```text
T = 2 s
F_CPU = 16 MHz
Timer1 = 16-bit
```

Try prescaler 1024:

```text
Timer clock = 16,000,000 / 1024 = 15,625 Hz
Counts for 2 s = 15,625 * 2 = 31,250
```

This fits in 16 bits because `31,250 < 65,536`.

Use prescaler 1024. From Table Q3.1:

```text
CS12 = 1, CS11 = 0, CS10 = 1
```

Line 49:

```c
TCCR1B = (1 << WGM12) | (1 << CS12) | (1 << CS10);
```

`WGM12` selects CTC mode. `CS12` and `CS10` select prescaler 1024.

#### iii) OCR1A high and low bytes

In CTC mode, if counting starts from zero:

```text
OCR1A = counts - 1
      = 31,250 - 1
      = 31,249
```

Convert to hex:

```text
31,249 decimal = 0x7A11
```

So:

```c
OCR1AH = 0x7A;
OCR1AL = 0x11;
```

#### iv) Baud rate

The code calls:

```c
USART_init(51);
```

For asynchronous normal mode:

```text
Baud = F_CPU / (16 * (UBRR + 1))
Baud = 16,000,000 / (16 * (51 + 1))
Baud = 16,000,000 / 832
Baud approx 19,230.77 baud
```

This is close to the standard `19200` baud rate.

#### v) Four reasons for junk characters

1. Baud rate mismatch between MCU and virtual terminal.
2. Wrong CPU clock value or wrong oscillator setting.
3. Wrong UART frame format: data bits, parity, stop bits.
4. TX and RX wiring incorrect or no common ground.
5. UBRR value loaded incorrectly.
6. Terminal configured for the wrong COM port or baud.

Any four are enough.

#### vi) Minimum theoretical baud rate

`UBRR` is 12-bit, so maximum value is:

```text
UBRRmax = 4095
```

In asynchronous normal mode:

```text
Baudmin = 16,000,000 / (16 * (4095 + 1))
        = 16,000,000 / 65,536
        = 244.14 baud
```

Modify main:

```c
USART_init(4095);
```

This sets the lowest theoretical baud rate using the normal-mode formula.

#### vii) RTOS definition

A Real-Time Operating System is an operating system for embedded systems that schedules tasks so that time deadlines can be met predictably.

Important point: real-time does not simply mean "fast". It means predictable and deadline-aware.

#### viii) Four basic real-time kernel functions

1. Task scheduling.
2. Context switching.
3. Inter-task communication such as queues/mailboxes.
4. Synchronization such as semaphores/mutexes.
5. Timer and delay management.
6. Interrupt handling support.

Any four are enough.

#### ix) Watchdog timer and bootloader

Watchdog timer:

1. Resets the MCU when firmware hangs.
2. Recovers from deadlocks and infinite loops.
3. Improves unattended reliability.
4. Helps place the system into a safe state after fault recovery.

Bootloader:

1. Allows firmware update without external programmer.
2. Supports field upgrade.
3. Can verify or select application image.
4. Can recover from failed application firmware.

## Q4

### a) Interfacing I/O and interrupt I/O

Interfacing I/O means connecting external devices to the microcontroller so the MCU can read inputs or drive outputs. Examples: switches, LEDs, sensors, motors, LCDs.

Interrupt I/O means the external device or peripheral signals the CPU only when attention is needed. The CPU then runs an interrupt service routine. This avoids constantly polling the device.

### b) Digital I/O / parallel interface

Digital I/O is the use of MCU pins as logic-level inputs or outputs. A parallel interface uses multiple pins at the same time to transfer multiple bits together.

Pros:

1. Simple to understand and program.
2. Fast because several bits can be transferred at once.

Cons:

1. Uses many MCU pins.
2. Not suitable for long distances because many parallel wires are noisy and bulky.

### c) LCD in 4-bit mode and code to display `DEIE`

Typical 4-bit LCD wiring:

```text
Arduino/MCU D7 -> LCD D7
Arduino/MCU D6 -> LCD D6
Arduino/MCU D5 -> LCD D5
Arduino/MCU D4 -> LCD D4
Arduino/MCU pin -> LCD RS
Arduino/MCU pin -> LCD EN
LCD RW -> GND
LCD VSS -> GND
LCD VDD -> +5 V
LCD VO -> potentiometer contrast
```

Arduino-style code:

```c
#include <LiquidCrystal.h>

LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

void setup() {
    lcd.begin(16, 2);
}

void loop() {
    lcd.clear();
    lcd.setCursor(3, 0);   // 4th column in first row, zero-based index
    lcd.print("DEIE");
    delay(1000);
}
```

Theory: in zero-based indexing, column 0 is the first column, so column 3 is the fourth column.

### d) I2C communication

I2C is a synchronous serial bus using two lines:

```text
SDA -> serial data
SCL -> serial clock
```

Both lines are open-drain/open-collector and need pull-up resistors.

Basic I2C message:

```text
START
  -> 7-bit or 10-bit slave address
  -> R/W bit
  -> ACK/NACK
  -> data byte(s)
  -> ACK/NACK after each byte
STOP
```

Pros:

1. Uses only two wires for many devices.
2. Supports addressing, so multiple slaves can share the same bus.

Cons:

1. Slower than SPI in many applications.
2. Needs pull-up resistors and is not ideal for long distances or high noise.

### e) SPI operation step by step

1. Master sets the clock mode and speed.
2. Master pulls the selected slave's SS/CS line low.
3. Master produces clock pulses on SCK.
4. On each clock edge, master shifts a bit out on MOSI.
5. At the same time, slave shifts a bit out on MISO.
6. After the byte/frame is transferred, master releases SS/CS high.

SPI is usually full duplex because sending and receiving can occur during the same clock pulses.

### f) CPOL and CPHA

`CPOL` means clock polarity:

```text
CPOL = 0 -> idle clock is LOW
CPOL = 1 -> idle clock is HIGH
```

`CPHA` means clock phase:

```text
CPHA = 0 -> data sampled on first clock edge
CPHA = 1 -> data sampled on second clock edge
```

Master and slave must use the same CPOL and CPHA, otherwise bits may be sampled at the wrong time.

### g) Reliability calculation

Given:

```text
lambda = 0.002
t = 100 hours
```

For constant failure rate:

```text
R(t) = e^(-lambda * t)
R(100) = e^(-0.002 * 100)
       = e^(-0.2)
       approx 0.8187
```

Reliability is approximately:

```text
81.87%
```

### h) Dependability of Figure Q4

From the figure, the top path has:

```text
Parallel group A: 0.8, 0.9, 0.7
Parallel group B: 0.9, 0.85, 0.8
Series component: 0.8
```

Parallel reliability formula:

```text
Rparallel = 1 - product(1 - Ri)
```

Top path:

```text
RA = 1 - (1-0.8)(1-0.9)(1-0.7)
   = 1 - (0.2)(0.1)(0.3)
   = 0.994

RB = 1 - (1-0.9)(1-0.85)(1-0.8)
   = 1 - (0.1)(0.15)(0.2)
   = 0.997

Rtop = 0.994 * 0.997 * 0.8
     = 0.7928144
```

The bottom path has:

```text
Series 0.8, series 0.8, parallel group 0.7 and 0.8, series 0.9
```

```text
RC = 1 - (1-0.7)(1-0.8)
   = 1 - (0.3)(0.2)
   = 0.94

Rbottom = 0.8 * 0.8 * 0.94 * 0.9
        = 0.54144
```

Top and bottom paths are in parallel:

```text
Rsystem = 1 - (1 - Rtop)(1 - Rbottom)
        = 1 - (1 - 0.7928144)(1 - 0.54144)
        = 1 - (0.2071856)(0.45856)
        approx 0.9050
```

Dependability is approximately:

```text
90.50%
```

## Detailed Explanation Addendum

### PIC architecture explanation

The PIC16F84A uses separate program and data paths. Program memory stores 14-bit instructions. Data memory stores 8-bit file registers. That is why the diagram has a program bus and a data bus. The Program Counter selects the next instruction, and the Instruction Register holds it while the CPU decodes it.

The stack shown in the diagram is a return-address stack. It is not used like a normal C stack for local variables. It is mainly used for:

```text
CALL -> save return address
interrupt -> save return address
RETURN/RETFIE -> restore return address
```

### Conditional jumps in PIC

PIC assembly often does not use one instruction like "jump if equal." Instead it uses skip instructions. The skip instruction decides whether to skip the next instruction.

Example:

```asm
BTFSC PORTB, 0   ; if bit is clear, skip next instruction
GOTO  BIT_SET
GOTO  BIT_CLEAR
```

This two-instruction pattern implements a conditional branch.

### Medical-control design reasoning

The glucose-control question expects a block-level embedded design. A strong answer includes:

```text
sensor input
MCU decision logic
PWM output
pump driver
LCD
alarm
switches
power and reset
watchdog/fail-safe behavior
```

The pump should be off by default. If the sensor is invalid, the MCU resets, or the power supply becomes unstable, the system should avoid delivering insulin and should alert the user.

### Timer1 compare calculation explained

The timer compare formula is:

```text
OCR = required_time * F_CPU / prescaler - 1
```

For 2 seconds, 16 MHz, prescaler 1024:

```text
OCR = 2 * 16,000,000 / 1024 - 1
    = 31,250 - 1
    = 31,249
```

The value is split into high and low bytes:

```text
31,249 decimal = 0x7A11
OCR1AH = 0x7A
OCR1AL = 0x11
```

The high byte holds the upper 8 bits, and the low byte holds the lower 8 bits.

### UART baud-rate formula explained

For AVR asynchronous normal mode:

```text
Baud = F_CPU / (16 * (UBRR + 1))
```

The `+1` is part of the hardware divider. If `UBRR = 51`:

```text
Baud = 16,000,000 / (16 * 52)
     = 19,230.77
```

This is close to 19200 baud. If the terminal is set to 9600 instead, characters appear corrupted because the receiver samples bits at the wrong time.

### I2C vs SPI vs UART

```text
UART -> asynchronous, TX/RX, no shared clock
SPI  -> synchronous, fast, separate chip-select per slave
I2C  -> synchronous, two-wire shared bus with addresses
```

Use UART for simple point-to-point serial links, SPI for fast short-distance peripheral communication, and I2C when many low-speed devices need to share two wires.

### Reliability block diagram reasoning

For series blocks, every block must work:

```text
Rseries = R1 * R2 * R3
```

For parallel blocks, the group works if at least one branch works:

```text
Rparallel = 1 - probability(all branches fail)
          = 1 - product of each branch failure probability
```

This is why parallel reliability is higher than the reliability of each single branch, while series reliability becomes lower as more required components are added.
