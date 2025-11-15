# UAL
Universal Assembly Language is an open-source programming language designed to run on any architectures and systems.

# How does it work ?
This assembly language uses its own instruction set inspired by x86 assembly.

# The Compiler
This repo hosts the UAL Compiler.

# Why ?
The main goal is to easily write low-level programs and to convert any machine code to UAL and back to any system-dependent machine code (I.E. x86 -> UAL -> ARM, or, ARM -> UAL -> x86, or even any C -> UAL -> any machine code).

# How is it possible ?
To achieve this level of compatibility, the UAL compiler takes up the input code (C, ASM, any...) and compiles it to UAL then to the system dependent machine code specified using:

- instruction set database
- conventions (syscalls, calling conventions, argument parsing, etc...)
- executable file architecture


## Examples:
C code -> UAL -> Machine Code

ASM x86 -> UAL -> Machine Code

Input Machine Code (I.E. x86 assembly) -> UAL -> Output Machine Code (I.E. ARM assembly)

As long as the source and destination systems use assembly-like (usage of: registers, stack, heap, opcodes, memory) binary code as machine code, UAL must work.

