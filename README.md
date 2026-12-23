# Assignment 2: Register Analyzer

## A. Project Overview
Develop an x86-64 assembly program ("register_analyzer.asm") that demonstrates register manipulation, memory addressing modes, processor flags, and bitwise operations. The main purpose of the assignment is to understand how different register sizes share the same physical register, how arrays are accessed in RAM, how arithmetic operations affect CPU flags, and how bit-level instructions work in SASM.

The program loads initialized variables into registers, modifies sub-registers ("AL", "AX", "EAX") inside "RAX", accesses an array using multiple addressing modes, tests processor flags ("ZF", "CF", "SF", "OF"), and runs bitwise operations ("AND", "OR", "XOR", "NOT"), saving results in ".bss".

## B. Environment and Program Structure
Environment: SASM IDE configured for the x86-64 architecture using the NASM assembler on Windows, with "default rel" enabled for RIP-relative addressing.
"section .data": Stores initialized variables and the integer array in RAM before program execution begins.
"section .bss": Reserves uninitialized memory space at runtime for addressing and bitwise operation results.
"section .text": Contains the executable machine instructions of the program.
Entry Point: Defined using "global main" and the "main:" label, where CPU execution starts.

## C. Data Representation
### Declared Variables
"value_a", "value_b", "value_c": Initialized integer values used in register assignment and manipulation experiments.
"byte_data" ("db"): 1-byte (8-bit) variable.
"word_data" ("dw"): 2-byte (16-bit) variable.
"numbers" ("dq"): Array of five 64-bit integers with values "10, 20, 30, 40, 50".
"bit_a" ("db"): 1-byte value "0x3C" (0011 1100 in binary, 60 in decimal).
"bit_b" ("db"): 1-byte value "0x0F" (0000 1111 in binary, 15 in decimal).

### Results Reserved in ".bss"
Addressing mode results: "res_direct", "res_indirect", "res_based_idx", "res_elem_1", "res_elem_2", "res_elem_4".
Bitwise operation results: "res_and", "res_or", "res_xor", "res_not".

## D. Implementation and Results
### Part 1: Register Operations
Loads initial values into registers and tests modifying parts of "RAX":
- Changing "AL" (lowest 8 bits) modifies only the bottom byte of "RAX" without clearing upper bits.
- Changing "AX" (lowest 16 bits) modifies only the bottom 2 bytes of "RAX" without clearing upper bits.
- Changing "EAX" (lowest 32 bits) writes the 32-bit value and automatically zeros the upper 32 bits of "RAX".

### Part 2: Memory Addressing Modes
Accesses elements of the "numbers" array ("10, 20, 30, 40, 50") using different addressing techniques:
- "res_direct": Expected "10", Actual "10"
- "res_indirect": Expected "10", Actual "10"
- "res_based_idx": Expected "30", Actual "30"
- "res_elem_1": Expected "20", Actual "20"
- "res_elem_2": Expected "30", Actual "30"
- "res_elem_4": Expected "50", Actual "50"

### Part 3: Processor Flags ("RFLAGS" / "eflags")
Tests how arithmetic instructions update CPU status flags:
- "25 - 25" ("sub rax, 25"): Result "RAX = 0x0" (0). Flags: "[ PF ZF IF ]". "ZF" is set because the result is zero.
- "3 - 5" ("sub ax, 5", 16-bit): Result "RAX = 0xfffe" (65534 unsigned / -2 signed). Flags: "[ CF AF SF IF ]". "CF" is set due to borrow, and "SF" is set because the most significant bit is 1.
- "127 + 1" ("add al, 1", 8-bit): Result "RAX = 0x80" (128 unsigned / -128 signed). Flags: "[ AF SF IF OF ]". "OF" is set due to signed overflow (two positives yielding a negative), and "SF" is set because bit 7 is 1.

### Part 4: Bitwise Operations
Performed on "bit_a" ("0x3C", 0011 1100) and "bit_b" ("0x0F", 0000 1111):
- "AND" ("and al, [bit_b]"): Expected "0x0C" (12)
- "OR" ("or al, [bit_b]"): Expected "0x3F" (63), Actual "0x3f" (63)
- "XOR" ("xor al, [bit_b]"): Expected "0x33" (51), Actual "0x33" (51)
- "NOT" ("not al" on "0x3C"): Expected "0xC3" (195), Actual "0xc3" (195)

### SASM Screenshots
1. Registers (Part 1) - register_1.jpeg to register_4.jpeg
2. Memory Addressing (Part 2) - memory screenshot
3. Processor Flags (Part 3) - register_5.jpeg (ZF), register_6.jpeg (CF/SF), register_7.jpeg (OF/SF)
4. Bitwise Operations (Part 4) - register_8.jpeg (OR), register_9.jpeg (XOR), register_10.jpeg (NOT)

## E. Instructions to Assemble and Run
1. Open SASM IDE.
2. Go to Settings > Settings > Build and set:
   Mode: x64
   Assembler: NASM
3. Open "register_analyzer.asm".
4. Set breakpoints on lines 71, 74, 78, 82, 85, 90, 95, and 100 (before SASM inserts its debug line) and press F5 to step through memory, flag, and bitwise results.

## F. Reflection
Working on this assignment made it much clearer how x86-64 registers overlap ("AL", "AX", "EAX", "RAX") and why 32-bit writes zero-extend to 64 bits while 8-bit and 16-bit writes leave upper bits untouched. It also showed how processor flags react differently to unsigned borrows ("CF") versus signed overflow ("OF"), and how bitwise operations like "NOT" do not modify flags at all.

The main challenge during debugging was making sure breakpoints were placed after the target instruction so that the updated register values (such as "AL" after "AND", "OR", "XOR", and "NOT") were visible before taking screenshots.
