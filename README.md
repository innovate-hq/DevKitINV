# DevKitINV

An experimental C compiler that translates C source code into Assembly language.

devkitINV is an educational compiler development project focused on understanding how compilers work internally. Written in C, it aims to translate a subset of the C programming language into assembly instructions.

The project is being developed step by step, starting with lexical analysis and gradually expanding into parsing, syntax trees, and assembly code generation.

Project Goals

- Learn compiler architecture and implementation.
- Build a C compiler from scratch.
- Translate C source code into Assembly.
- Implement lexical and syntactic analysis.
- Generate machine-oriented assembly instructions.
- Gradually expand support for the C language.

Compiler Architecture

The planned compilation pipeline:

C Source Code
     |
     v
   Lexer
     |
     v
   Parser
     |
     v
 Abstract Syntax Tree
     |
     v
 Code Generator
     |
     v
 Assembly (.s)
     |
     v
 Assembler / Linker
     |
     v
 Executable

Project Structure

devkitINV/
├── compiler/
│   ├── lexer.h
│   ├── lexer.c
│   ├── lexer_demo.c
│   ├── parser.c
│   ├── ast.c
│   └── codegen.c
│
├── include/
├── lib/
├── examples/
└── Makefile

The structure will evolve as development progresses.

Development Status

Current stage: Lexer implementation

Component| Status
Token definitions| Completed
Lexer initialization| Completed
Keyword recognition| Completed
Identifier recognition| Completed
Integer recognition| Completed
Parser| Planned
Abstract Syntax Tree| Planned
Assembly generation| Planned
Variables and expressions| Planned
Functions and control flow| Planned

Technologies

- Implementation language: C
- Target assembly: x86-64 (initial target)
- Compiler: Clang / GCC
- Development environment: Linux / Termux
- Build system: Make

Example

Input C code:

int main() {
    return 42;
}

Expected assembly output:

.text
.globl main

main:
    movl $42, %eax
    ret

Learning Approach

devkitINV is developed incrementally. Each compiler component is implemented and tested before moving to the next stage.

The initial objective is to support a small subset of C, with the possibility of expanding the language and supporting additional assembly targets in the future.

License

License not yet specified.

---

devkitINV
Learning how programming languages become machine instructions.
