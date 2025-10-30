# Skill-assessment-2

2.Write an assembly language program in 8051 to generate a 2 second delay using Timer 0 in Mode 1 and blink an LED connected to Port 3.7.

Aim:

To write an assembly language program using 8051 microcontroller to blink an LED connected to Port 3.7 with a 2-second delay using Timer 0 in Mode 1.

Algorithm:

1.Start the program at address 0000H.

2.Configure Port 3.7 as output for LED connection.

3.Load TMOD register with 01H to select Timer 0, Mode 1 (16-bit timer).

4.Load Timer registers (TH0, TL0) with suitable values for a 1-second delay.

   For a 12 MHz crystal → 1 machine cycle = 1 µs

   Required count for 1 s = 1,000,000 µs → 65,536 - 1,000,000 = F0BDC0 (approx 4 counts)

   But timer overflows at 65,536, so we break 2 seconds into smaller loops.

5.Start Timer 0 (SETB TR0).

6.Wait until Timer overflow flag (TF0) becomes 1.

7.Stop the timer and clear TF0 for the next cycle.

8.Toggle LED on Port 3.7 (CPL P3.7).

9.Repeat the process to continuously blink the LED with 2-second delay.

Program:
```
ORG 0000H

MAIN:
    MOV TMOD, #01H      ; Timer 0, Mode 1 (16-bit)
AGAIN:
    CPL P3.7             ; Toggle LED
    ACALL DELAY
    SJMP AGAIN

DELAY:
    MOV R7, #20          ; 20 × 100 ms = 2 seconds
SearchDELAY_LOOP:
    MOV TH0, #0B1H
    MOV TL0, #0E0H
    SETB TR0
WAIT:
    JNB TF0, WAIT
    CLR TR0
    CLR TF0
    DJNZ R7, DELAY_LOOP
    RET

END
```
Output:

<img width="640" height="929" alt="image" src="https://github.com/user-attachments/assets/5f4d2c32-38cf-42b5-9c68-d6158e8afc6a" />

Result:

The program successfully generates a 2-second delay using Timer 0 in Mode 1 and blinks an LED connected to Port 3.7 continuously.
