# Answers: EE6304 Embedded System Design - January 2022

Source PDF: `embedded 2022.pdf`

Note: this scan contains handwritten marks and one degraded/missing code figure. The stepper-motor answers use the variable and line descriptions given in the question.

## Q1

### a) Embedded-system design steps

i. Flowchart:

```text
Start
  -> collect requirements and specifications
  -> define hardware architecture
  -> define software architecture
  -> implement hardware and software
  -> test, validate, and verify
  -> if requirements are not met, return to design/implementation
  -> final product
```

Theory:

1. Requirements describe what the system must do.
2. Architecture describes how the system will be built.
3. Implementation converts the architecture into hardware and code.
4. Testing and validation check whether the result actually satisfies the requirements.

ii. Efficient testing and validation should be supported from the design stage because embedded systems are harder to inspect after deployment. Good design includes debug pins, serial logs, LEDs/test points, modular firmware, simulation support, and in-circuit programming/debugging. These make faults easier to isolate without redesigning the whole product.

### b) Requirements

i. A real-time requirement means the system output must be correct and produced before a deadline. In a real-time embedded system, a late response can be considered wrong even if the calculation itself is correct.

ii. Examples:

```text
Functional requirement: read temperature every 1 second.
Quality requirement: battery must last at least 24 hours.
```

Functional requirements say what the system does. Quality requirements say how well it must do it.

### c) Microcontroller basics

i. Three key microcontroller components:

1. CPU/ALU and registers.
2. Memory: Flash, RAM, EEPROM.
3. Peripherals: I/O ports, timers, ADC, UART, SPI, I2C.

ii. Architecture is the CPU/peripheral design and instruction model. Platform is the complete environment used to build and run the product: MCU, board, libraries, compiler, programmer, and sometimes OS.

iii. Main program, interrupt vector, and ISR:

```text
Main program running
   -> interrupt occurs
   -> CPU jumps to interrupt vector
   -> vector jumps to ISR
   -> ISR handles event
   -> return from interrupt
   -> main program continues
```

### d) Resource sharing using a semaphore

A semaphore is a controlled key for a shared resource. Before a task uses the resource, it must take the semaphore. If another task already owns it, the task waits. After using the resource, the task releases the semaphore.

Example:

```c
take(lcdSemaphore);
writeToLCD();
give(lcdSemaphore);
```

This prevents two tasks from writing to the LCD at the same time.

## Q2

### a) PIC16F877A assembly code

Readable part of Figure Q2.1:

```asm
1   ; LEDS CONTROLLED BY SWITCH
2   #INCLUDE <P16F877A.INC>
4   RES_VECT  CODE 0x0000
5       GOTO START
8   INT_VECT  CODE 0x0004
9       GOTO ISR
11  MAIN_PROG CODE
13  START
14      BSF STATUS, RP0
15      CLRF TRISB
16      CLRF TRISD
17      BSF TRISB, 0
18      BCF STATUS, RP0
19      CLRF INTCON
20      BSF INTCON, INTE
21      BSF INTCON, GIE
22      BSF STATUS, RP0
23      BSF OPTION_REG, INTEDG
24      BCF STATUS, RP0
25      CLRF PORTB
26      CLRF PORTD
27      BSF PORTB, 1
29  LOOP
30      GOTO LOOP
31  ISR
32      CLRW
33      INCF PORTD
34      BCF INTCON, INTE
35      RETFIE
36  END
```

i. Register addresses:

```text
Line 20: INTCON     -> 0x0B in Bank 0, mirrored at 0x8B in Bank 1
Line 23: OPTION_REG -> 0x81 in Bank 1
```

ii. Functionalities of line 20 and line 21:

```text
Line 20: BSF INTCON, INTE
         Enables the external interrupt on RB0/INT.

Line 21: BSF INTCON, GIE
         Enables global interrupts.
```

Both are needed. `INTE` enables the specific interrupt source, while `GIE` allows the CPU to accept unmasked interrupts globally.

iii. Functionality of the ISR:

```text
CLRW              -> clear W register
INCF PORTD        -> increment PORTD output value, so LED pattern changes
BCF INTCON, INTE  -> disable further RB0 external interrupts
RETFIE            -> return from interrupt and re-enable global interrupt state
```

In simple words, each external interrupt changes the LED pattern once, then disables the external interrupt.

iv. Functionality of line 2:

```asm
#INCLUDE <P16F877A.INC>
```

This includes the device header file. It defines symbolic names such as `STATUS`, `PORTD`, `TRISB`, `INTCON`, `RP0`, and `GIE`, so the programmer does not need to write raw register addresses everywhere.

v. Technique to identify whether the program is running in debug mode:

Add a heartbeat output, such as toggling an LED or a spare GPIO pin inside the main loop. If the LED toggles or the pin waveform appears on an oscilloscope, the program is running.

vi. Testing interrupt functionality before uploading:

1. Run the program in MPLAB simulator or Proteus.
2. Apply a simulated rising edge to RB0/INT.
3. Check that PC jumps to address `0x0004`.
4. Check that `PORTD` increments inside the ISR.
5. Check `INTCON` bits such as `INTE`, `GIE`, and `INTF`.
6. Single-step through `RETFIE` and confirm execution returns to the main loop.

### b) ATmega328P and IDE/debugging

i. The property is the bootloader or in-system programming support. A bootloader lets the MCU receive a new program through a serial/USB path without removing the chip.

ii. The watchdog timer should normally be disabled or carefully serviced during debugging. Otherwise, when execution stops at a breakpoint, the watchdog can reset the MCU and make debugging confusing.

iii. Advantage of using an IDE:

An IDE integrates editing, compiling, debugging, simulation, register viewing, and uploading. It reduces manual errors and makes embedded development faster than using only a text editor.

## Q3

### a) Stepper motor C program

Assumed structure from the question:

```c
struct Motor {
    int phaseA;
    int phaseB;
    int currentStepIndex;
    int nextStepTime;
};
```

i. Function prototype at line 16:

```c
void generateNextPattern(struct Motor *motor);
```

Theory: passing by reference in C means passing a pointer.

ii. Function definition at line 39:

```c
void generateNextPattern(struct Motor *this_motor)
{
    /* update phase pattern and timing here */
}
```

iii. Line 24, reading current time:

```c
currentTime = getTime();
```

iv. Line 25 condition:

```c
if (currentTime > motor.nextStepTime)
```

If the code uses a pointer:

```c
if (currentTime > this_motor->nextStepTime)
```

v. Line 27, call function to drive motor:

```c
driveMotor(motor);
```

If `motor` is a pointer but `driveMotor()` expects the structure by value:

```c
driveMotor(*this_motor);
```

vi. Lines 40 and 41, invert two phases:

```c
this_motor->phaseA = !this_motor->phaseA;
this_motor->phaseB = !this_motor->phaseB;
```

vii. Lines 42 and 43, update next-step time and step index:

```c
this_motor->nextStepTime = getTime() + STEP_INTERVAL;
this_motor->currentStepIndex++;
```

If there is a fixed number of step patterns:

```c
this_motor->currentStepIndex =
    (this_motor->currentStepIndex + 1) % NUMBER_OF_STEPS;
```

### b) Timer interval between 1 second and 4 seconds

Given:

```text
Clock = 16 MHz
Timers = 8-bit and 16-bit
Prescalers = 1, 8, 64, 256, 1024
```

8-bit maximum time:

```text
Tmax = 256 * 1024 / 16,000,000
     = 0.016384 s
```

The 8-bit timer cannot produce 1 to 4 seconds directly.

16-bit maximum time with prescaler 1024:

```text
Tmax = 65536 * 1024 / 16,000,000
     = 4.194304 s
```

Therefore:

```text
Use 16-bit timer with prescaler 1024.
```

This can cover any interval from 1 s to 4 s by selecting the correct compare value.

ii. Choose compare mode.

Reason: in compare mode, the interrupt occurs when the timer equals the programmed compare value. That lets us choose the required interval accurately. Overflow mode is fixed to the timer maximum unless preload logic is added.

## Q4

### a) Vehicle fleet monitoring system

i. Block diagram:

```text
GPS module -> ATmega328P -> communication module -> central server
                  |
                  +-> interval input controls
                  |
                  +-> display
                  |
                  +-> memory/buffer
                  |
                  +-> power supply
```

ii. Flowchart:

```text
Start
  -> initialize GPS, communication, display, timers, inputs
  -> read selected GPS interval and transmission interval
  -> if GPS interval elapsed
        -> read GPS location
        -> store in buffer
  -> if transmission interval elapsed
        -> send buffered GPS locations to server
        -> clear sent buffer
  -> update display with current intervals
  -> repeat
```

iii. Components/modules:

```text
GPS location        -> GPS receiver module
Server link         -> GSM/LTE, Wi-Fi, or LoRa communication module
Manual adjustment   -> push buttons, rotary encoder, DIP switches, or potentiometers
Display             -> LCD/OLED
Buffer storage      -> EEPROM, SD card, or external flash
Controller          -> ATmega328P
```

iv. If GPS uses UART, possible interfaces for other modules:

```text
Display: I2C LCD or SPI OLED
External memory: I2C EEPROM or SPI flash/SD card
Interval controls: GPIO buttons/encoder or ADC potentiometers
Communication module: SPI module, I2C module, or software UART if needed
```

### b) Different technique for requirement 3

If part (a) used buttons or an encoder, use potentiometers instead:

1. Connect one potentiometer to an ADC channel for GPS interval.
2. Connect another potentiometer to an ADC channel for server transmission interval.
3. Convert ADC value to a time range, for example 1 s to 60 s.
4. Display the selected intervals on the LCD.
5. Store the latest settings in EEPROM if they must survive reset.

### c) Digital input and sleep button

i. Active-low input connection:

```text
VCC
 |
[pull-up resistor]
 |
MCU input pin ---- push button ---- GND
```

When the button is not pressed, the pull-up makes the input HIGH. When the button is pressed, the input is connected to ground and becomes LOW. This prevents the pin from floating.

ii. Sleep button held for a duration:

1. Use active-low input with pull-up.
2. Debounce the button by waiting 10 to 20 ms after a change.
3. When the button becomes LOW, start a timer.
4. If it remains LOW for the required duration, enter sleep mode.
5. If it is released early, cancel the sleep request.
6. Configure the same button or another external interrupt source to wake the MCU.

Example logic:

```c
if (button_is_low()) {
    startHoldTimer();
    while (button_is_low()) {
        if (holdTimeExceeded()) {
            enterSleepMode();
        }
    }
}
```

## Detailed Explanation Addendum

### Verification vs validation

These two words are often confused:

```text
Verification: did we build the system correctly according to the design?
Validation: did we build the correct system for the real user need?
```

Example: if the design says "sample temperature every 1 second" and the firmware really samples every 1 second, that is verification. If the customer actually needed faster sampling for safety, validation would fail even if verification passed.

### Real-time requirement explained

A real-time system is judged by time correctness and logical correctness. A correct value that arrives too late may be useless.

Example:

```text
Airbag trigger after 1 second -> logically correct but too late
Motor stop command after the motor crashes -> too late
```

This is why embedded real-time answers should mention deadlines.

### Semaphore explanation with a shared LCD

Suppose two tasks try to display text at the same time:

```text
Task A writes "Temp=28"
Task B writes "GPS OK"
```

Without a semaphore, the display may show mixed text such as `TeGPS=OK`. With a semaphore:

```text
Task A takes LCD semaphore
Task A writes complete message
Task A releases semaphore
Task B takes semaphore
Task B writes complete message
```

The semaphore protects the shared resource.

### PIC interrupt setup in Q2

Three things are normally needed for an external interrupt:

```text
configure the interrupt pin as input
select the interrupt edge
enable the specific interrupt and global interrupt
```

In the scanned code:

```asm
BSF INTCON, INTE       ; enable RB0 external interrupt
BSF INTCON, GIE        ; enable all unmasked interrupts
BSF OPTION_REG, INTEDG ; rising-edge trigger
```

If `GIE` is not set, no interrupt runs even if `INTE` is set. If `INTE` is not set, the RB0 interrupt source is masked even if `GIE` is set.

### Why the ISR should clear or manage interrupt flags

Interrupt flags remember that an event happened. If a flag is not cleared when required, the MCU may immediately enter the ISR again after returning. In many PIC programs, the ISR checks and clears flags such as `INTF` or `T0IF`.

The scanned code disables `INTE`, which prevents repeated external interrupts. A more typical approach is:

```asm
BCF INTCON, INTF
RETFIE
```

### Stepper motor pointer notation

When the variable is a structure:

```c
motor.phaseA
```

When the variable is a pointer to a structure:

```c
this_motor->phaseA
```

The arrow operator means "go to the structure pointed to, then access this field." This is why the answer uses `this_motor->phaseA` inside `generateNextPattern(struct Motor *this_motor)`.

### Long-press sleep button logic

A normal button press should not instantly put a device to sleep because accidental touches are common. A long-press algorithm checks duration:

```text
button pressed -> start timing
if released early -> cancel
if still pressed after threshold -> enter sleep
```

This is common in portable embedded products because it avoids accidental power-off or sleep activation.
