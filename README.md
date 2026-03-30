# 16-bit Assembly (DOSBOX)

A collection of 16-bit x86 Assembly programs written and run using DOSBox emulator.

## Environment

- **Assembler:** MASM / TASM (16-bit)
- **Emulator:** DOSBox
- **Architecture:** x86 16-bit (8086)

## Concepts Covered

- Registers and memory addressing
- Arithmetic and logic operations
- Loops and conditionals
- Stack operations
- Interrupts (INT 21h for I/O)
- Procedures and macros

## How to Run

1. Open DOSBox
2. Mount your folder:
```
   mount c C:\path\to\this\folder
```
3. Switch to it:
```
   c:
```
4. Assemble and link:
```
   masm filename.asm;
   link filename.obj;
```
5. Run:
```
   filename.exe
```

## Tech

- x86 16-bit Assembly
- DOSBox Emulator