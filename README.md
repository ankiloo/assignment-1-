# Assignment 1

## A. Project Overview

This assignment is an introduction to x86-64 assembly programming with NASM (Intel syntax) in the SASM IDE. The Numeric Data Inspector is a small program that shows how integers of different sizes are stored in memory, how data is moved between memory and registers, and how the CPU does basic arithmetic. It calculates addition, subtraction, multiplication, unsigned division (quotient and remainder) and one signed addition. All results are stored in memory and were checked with the SASM debugger. 

## B. Environment and Program Structure

**Environment:** SASM IDE, NASM assembler, x86-64 mode, Intel syntax. SASM was run on Ubuntu Linux inside a UTM virtual machine on a Mac.

**Sections of the program:**
- `section .data` holds variables with initial values (`byte_value`, `word_value`, `dword_value`, `qword_value`, `first_number`, `second_number`, `signed_number`) and the constant `MULTIPLIER`.
- `section .bss` holds uninitialized variables reserved with `resq 1`. They store the copies of loaded values and the results of the calculations.
- `section .text` holds the instructions.

**Entry point:** `global main` makes the label `main` visible to the linker, and `main:` marks the first instruction that runs. The program ends with `xor rax, rax` and `ret`, which returns 0.

**Registers and memory:** Registers are small, very fast storage places inside the CPU. The CPU calculates only on registers, so a value from memory must first be loaded into a register. Memory is much larger but slower, and keeps the variables. Instructions connect them: they read values from memory into registers, calculate, and write the results back.

## C. Data Representation

| Variable | Directive | Size (bytes) | Value (hex) | Value (binary) |
|---|---|---|---|---|
| byte_value | db | 1 | 0x2A | 0010 1010 |
| word_value | dw | 2 | 0x1234 | 0001 0010 0011 0100 |
| dword_value | dd | 4 | 0x12345678 | 0001 0010 0011 0100 0101 0110 0111 1000 |
| qword_value | dq | 8 | 0x1122334455667788 | 0001 0001 0010 0010 0011 0011 0100 0100 0101 0101 0110 0110 0111 0111 1000 1000 |
| first_number | dq | 8 | 0x7D (125) | 0111 1101 |
| second_number | dq | 8 | 0x08 (8) | 0000 1000 |
| signed_number | dq | 8 | 0xFFFFFFFFFFFFFFDB (-37) | 1111 ... 1101 1011 |

`MULTIPLIER equ 3` is a constant. It is replaced by the number 3 when the program is assembled and does not use any memory.

**Signed integers.** Negative numbers are stored in two's complement. For -37: 37 is `0010 0101`, inverting all bits gives `1101 1010`, and adding 1 gives `1101 1011` (`0xDB`). In 64 bits the upper bits are all 1, so -37 is `0xFFFFFFFFFFFFFFDB`. In the same way, the result -29 is stored as `0xFFFFFFFFFFFFFFE3`.

**Little-endian representation of `qword_value`.** The value is `0x1122334455667788`. In memory the least significant byte is stored at the lowest address, so the bytes appear in this order:

| Address offset | +0 | +1 | +2 | +3 | +4 | +5 | +6 | +7 |
|---|---|---|---|---|---|---|---|---|
| Byte | 88 | 77 | 66 | 55 | 44 | 33 | 22 | 11 |

This order was confirmed in the debugger with the GDB command `x/8xb &qword_value` (see screenshot 2).

## D. Implementation and Results

**Data transfer instructions**
- `movzx rax, byte [byte_value]` and `movzx rbx, word [word_value]` load a smaller value and fill the remaining upper bits of the 64-bit register with zeros.
- `mov ecx, [dword_value]` loads 32 bits. Writing to a 32-bit register automatically clears the upper half of `rcx`.
- `mov rdx, [qword_value]`, `mov rsi, [first_number]` and `mov rdi, [second_number]` load full 64-bit values.
- `mov [byte_copy], rax` and similar instructions store registers into memory in `.bss`. This shows the difference between a register operand (`rax`) and a memory operand (`[byte_copy]`).

**Arithmetic instructions**
- `add` for addition and `sub` for subtraction.
- `imul rax, rdi` for multiplication.
- `div rdi` for unsigned division. Before it, `rax` holds the dividend and `rdx` is set to 0 with `xor rdx, rdx`, because `div` divides the 128-bit value `rdx:rax`. The quotient goes to `rax` and the remainder to `rdx`.
- For the signed operation, `second_number` is added to `signed_number` with `add`, which gives -37 + 8 = -29.

**Expected and actual results**

| Operation | Expected | Actual |
|---|---|---|
| Addition (125 + 8) | 133 | 133 |
| Subtraction (125 - 8) | 117 | 117 |
| Multiplication (125 * 8) | 1000 | 1000 |
| Division, quotient | 15 | 15 |
| Division, remainder | 5 | 5 |
| Signed addition (-37 + 8) | -29 | -29 |

**Screenshots**

Screenshot 1: registers at the breakpoint on `xor rax, rax`. `rbx = 0x1234`, `rcx = 0x12345678`, `rdx = 0x5` (the remainder from the division), `rsi = 0x7d` (125), `rdi = 0x8`. `rax` still holds the signed result -29, which is why it shows `0xfffff...`.

![Registers](docs/screenshots/01_registers.png)

Screenshot 2: the bytes of `qword_value` in memory, in little-endian order: 88 77 66 55 44 33 22 11.

![qword_value in memory](docs/screenshots/02_memory_qword.png)

Screenshot 3: the copies stored in `.bss`: `0x2a`, `0x1234`, `0x12345678`, `0x1122334455667788`, `0x7d`, `0x8`. They match the original values.

![Copies in .bss](docs/screenshots/03_memory_copies.png)

Screenshot 4: results of the calculations in memory: 133, 117, 1000, 15 (quotient), 5 (remainder) and -29 (signed result).

![Results in memory](docs/screenshots/04_memory_results.png)

## E. Instructions to Assemble and Run

1. Open SASM.
2. In the settings choose the assembler **NASM**, the mode **x86-64**, and the **Intel** syntax.
3. Open the source file `src/numeric_inspector.asm` (File -> Open).
4. Press **Build -> Build & Run** to check that it assembles without errors.
5. To inspect the values, put a breakpoint on the last instruction (`xor rax, rax`), press **Build -> Debug**, and open **Debug -> Show registers** and **Debug -> Show memory**. Variables can also be inspected with GDB commands in the GDB command field, for example `x/8xb &qword_value`.
6. Step through the program with F10 and look at the registers and the variables in memory.

## F. Reflection

In this assignment I learned how a program works at a very low level. A value must be loaded from memory into a register before the CPU can work with it, and the result must be written back to memory with a separate instruction. I also learned that operand sizes matter: the same number takes 1, 2, 4 or 8 bytes depending on the directive, and instructions such as `movzx` are needed to move small values into a 64-bit register correctly. Seeing the bytes of `qword_value` in reverse order in the debugger helped me understand little-endian. For division, I had to remember to prepare `rdx` before `div`, otherwise the result would be wrong. Another challenge was the environment: I work on a Mac, so I had to install Ubuntu in a UTM virtual machine to run SASM and the debugger.

Compared to a high-level language, assembly is much less convenient. There are no types or variables in the usual sense, the programmer has to choose registers and sizes manually, and one line like `c = a / b` becomes several instructions. On the other hand, it shows exactly what the processor does, so I understand better what a high-level language hides.

## Data Representation Analysis

1. **Binary, decimal and hexadecimal.** They are the same numbers written in different bases: decimal uses 10 digits (0-9), binary uses 2 digits (0 and 1), and hexadecimal uses 16 digits (0-9 and A-F). Computers work in binary, and hexadecimal is a shorter way to write it, because one hex digit equals four bits.
2. **42 in binary and hex.** 42 = 32 + 8 + 2, so it is `101010` in binary and `0x2A` in hexadecimal.
3. **Sizes.** A byte has 8 bits, a word 16 bits, a doubleword 32 bits, and a quadword 64 bits.
4. **Signed and unsigned.** Unsigned integers use all bits for the value, so they can only be 0 or positive. Signed integers use the highest bit as the sign, so they can be negative or positive but their maximum value is about half as large. For example, a byte holds 0 to 255 unsigned or -128 to 127 signed.
5. **Two's complement.** To write a negative number, take the positive value, invert all bits, and add 1. For example, 37 is `0010 0101`, inverted is `1101 1010`, plus 1 is `1101 1011`, which is -37 in 8 bits.
6. **Little-endian.** In little-endian order the least significant byte is stored at the lowest address. It is a design choice of x86. For `qword_value = 0x1122334455667788` the bytes in memory are `88 77 66 55 44 33 22 11`.
7. **Register vs memory.** A register is a small, very fast storage place inside the CPU, and there are only a few of them. Memory (RAM) is much larger but slower, and each location has an address. The CPU calculates on registers and keeps the long-term data in memory.
8. **MOVZX into a 64-bit register.** The smaller source value is copied into the lowest bits of the register, and all remaining upper bits are filled with zeros. For example, `movzx rax, byte [byte_value]` gives `rax = 0x2A`.
9. **MOV vs MOVZX.** `MOV` copies data between operands of the same size. `MOVZX` copies a smaller value into a larger register and extends it with zeros.
10. **Instruction pointer and general-purpose registers.** The instruction pointer (`RIP`) holds the address of the next instruction to execute, and the CPU moves it forward as the program runs. General-purpose registers (`RAX`, `RBX`, `RCX`, `RDX`, `RSI`, `RDI`, etc.) hold the operands, intermediate values, results and addresses that the instructions work with.
