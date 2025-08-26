[[Português](./Índice-de-Programas)]
> [[**← Previous Page**](./Running-the-Simulation) | [**Next Page →**](./Creating-Modifications)]

# Program Index

This list provides a comprehensive overview of the functionality of each program available for the simulations.

---

## Absolute Jump

A simple program that runs in an infinite loop using the `ja` (Jump Absolute) instruction.

#### Expected Result

The program counter (PC) continuously loops back to address `4`, and register `x1` increments indefinitely.

---

## Add Upper Immediate to PC

This program tests the `AUIPC` instruction.

#### Expected Result

The first three digits of the first register (`ra`) should correspond to `0x004`, and the remaining digits should reflect the immediate value added (`0xf`). Each subsequent register increments the value by `4` and modifies the immediate, resulting in the following values:

<p align="center">
 <img width="100" alt="AUIPC result" src="https://github.com/user-attachments/assets/1d4fde11-9474-44b5-8cf4-b61e1402b906" />
</p>

---

## Branch

This program tests all branch instruction conditions. It first checks when the jump should be taken, then verifies when it should not.

#### Expected Result

All registers from `ra` to `a2` should contain the value `0xffffffff`. If any of them contain `0`, the condition is not functioning correctly.

---

## Call and Return

A program that tests the `call` and `ret` pseudo-instructions.

---

## CSR Operations

This program requires the CSR Controller to be enabled. It tests all available CSRs to verify proper functionality and ends with an `mret` instruction, which should change the privilege bit.

#### Expected Result

Register values may vary between Logisim and the SystemVerilog simulation due to differences in how the Real-Time Device is implemented.

<img height="500" alt="CSR Logisim" src="https://github.com/user-attachments/assets/42c06ae9-b890-4a7e-b734-3a1410f605b9" />
<img height="500" alt="CSR SV" src="https://github.com/user-attachments/assets/b15b83d0-7896-4014-b84c-a1529cf73178" />

---

## Hazard Test

This program checks for register or memory access hazards in the architecture. If the architecture is hazard-free, only registers `tp` and `t0` should contain the value `0xffffffff`.

---

## Load and Store

This program tests whether the Load and Store instructions work correctly by loading different portions of the word `0xfafbfcfd` and storing values at various memory addresses with different offsets. The program ends with a `LUI` instruction using the immediate `0xfffff`. A variant called `load` skips the store instructions.

#### Expected Result

The load instructions should result in the following register values:

<p align="center">
 <img width="100" alt="Load result" src="https://github.com/user-attachments/assets/b12f8212-dd8b-4185-aad5-c20dd82276cb"/>
</p>

The store instructions should result in the following memory values:

<p align="center">
 <img width="300" alt="Store result" src="https://github.com/user-attachments/assets/89b6730a-16ec-4777-bc01-0c974920714d" />
</p>

---

## Operations Test

This program tests all ALU operations.

#### Expected Result

It should produce the following register values. Note that in the current version of DRISC-V, division operations result in `0` and do not trigger an illegal instruction exception.

<p align="center">
 <img width="100" alt="ALU result" src="https://github.com/user-attachments/assets/434eb9a8-1c8f-4580-b718-6653fac17178" />
</p>

---

## Quicksort

This program runs the QuickSort algorithm to sort an array of 16 bytes located immediately after the program.

#### Expected Result

The 16 bytes will be sorted. In Logisim, the result will be:  
`88 99 aa bb cc dd ee ff 00 11 22 33 44 55 66 77`

<p align="center">
 <img width="200" alt="Quicksort Logisim" src="https://github.com/user-attachments/assets/2965071b-8c69-405d-9fd3-e049d62e227a" />
</p>

In the SystemVerilog simulation, the array is different to demonstrate correct ASCII sorting. The result should be:  
`0123456789abcdef`

<p align="center">
 <img width="500" alt="Quicksort SV" src="https://github.com/user-attachments/assets/0e86c3bd-b961-4412-bad1-9213a009d4de" />
</p>

---

## Insertion Sort

This program runs the Insertion Sort algorithm to sort an array of 16 bytes located immediately after the program.

#### Expected Result

Same as the Quicksort program.

---

## Registers Test

This program uses `addi` to set every register to `1`.

---

## Screen

This program copies a picture of a cat from RAM to the screen. It is larger than other programs, and in the SystemVerilog simulation, the program size must be increased for it to work.

#### Expected Result

<p align="center">
  <img width="600" alt="Cat screen" src="https://github.com/user-attachments/assets/a5c9b791-ae44-417a-b6e8-9ad370ef3367" />
</p>

---

## Terminal

This program tests terminal functionality.

#### Expected Result

The terminal should print:  
`This is a test string !@$%¨&*()_{}[]`

---

## Trap Caller and Trap Handler

The trap handler manages exceptions during program execution. When triggered, it prints the reason for the exception. Interrupts are not yet handled but can be implemented by adding a program after the interrupt labels in the assembly code. After printing the exception, the handler returns to the calling program.

Unlike other programs, the trap handler should be placed in its designated memory at address `0x80000000`.

The trap caller generates exceptions to invoke the trap handler. It is user-controlled via keyboard input. When the program starts, typing `0`, `2`, `3`, `4`, `6`, `8`, or `b` will generate specific messages. Any other input will trigger an "unknown exception" error.

A separate program, `Trap Handler Test`, allows testing the trap handler without a CSR Controller. It should be used like a normal program to verify message output.

---

## User IO

This program tests both the screen and keyboard input. It uses macros and assembler features to minimize code size.

#### Expected Behavior

A dot appears at the center of the screen and begins moving. The user can control its direction using the `W`, `A`, `S`, and `D` keys. Pressing `Q` stops the program.

<p align="center">
 <img width="300" alt="User IO" src="https://github.com/user-attachments/assets/0a4c3ec0-f8c9-4e18-9abb-d554f3642971" />
</p>
