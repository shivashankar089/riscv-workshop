# Week 01 - RISC-V Compilation and Simulation

This week covers writing a C program to sum the first 10 natural numbers, cross-compiling and running programs on RISC-V with Spike, inspecting RISC-V disassembly and execution, and working with the minimum and maximum signed and unsigned 64-bit integer values. The screenshots in this folder document each exercise.

## Workflow and screenshots

### 1. Write a C program to sum the first 10 natural numbers

The program initializes a sum to zero and adds each value from 0 through 10. Its expected result is 55.

![C source code for summing the first 10 natural numbers](01_c_code_sum1to10.png)

### 2. Compile and run the program natively

The C program is compiled with `gcc` and run to verify its logic before cross-compiling. The displayed output is `Sum of first 10 natural numbers is 55`.

![Native compilation and output for the sum program](02_c_compilation_process_and_result.png)

### 3. Cross-compile and run with Spike

The program is compiled with the RISC-V cross-compiler and run using Spike with the proxy kernel (`pk`). The simulated program also prints a sum of 55.

![RISC-V compilation and Spike output for the sum program](03_riscv_compilation_and_result.png)

### 4. Inspect the RISC-V disassembly

`riscv64-unknown-elf-objdump -d` displays the generated machine instructions alongside their addresses and assembly mnemonics. The `main` function shows the loop, arithmetic, and call used by the compiled program.

![RISC-V disassembly of the sum program](04_sum1to10_riscv_disassembly.png)

### 5. Step through execution in Spike

Spike's debug mode exposes the program counter and executed instructions as the program runs. This provides a way to connect the disassembly with the processor's execution.

![Spike debug trace for the sum program](05_sum1to10_spike_debugging_output.png)

### 6. Check signed 64-bit integer limits

The signed-integer program prints the values `-1` (all bits set) and `-2^63` (the minimum signed 64-bit value) in decimal and hexadecimal.

![C source code for signed 64-bit integer limits](06_signedHighestLowest_c_code.png)

The screenshot shows the program cross-compiled for RV64 and run in Spike. Its output confirms `-1` as `0xffffffffffffffff` and `-9223372036854775808` as `0x8000000000000000`.

![RISC-V compilation and results for signed 64-bit integer limits](07_signedHighestLowest_riscv_compilation_result.png)

### 7. Check unsigned 64-bit integer limits

The unsigned-integer program prints the minimum value, zero, and maximum value, `2^64 - 1`, in decimal and hexadecimal.

![C source code for unsigned 64-bit integer limits](08_unsignedHighestLowest_c_code.png)

The screenshot shows cross-compilation and execution in Spike. The output confirms a minimum of `0` and a maximum of `18446744073709551615` (`0xffffffffffffffff`).

![RISC-V compilation and results for unsigned 64-bit integer limits](09_unsignedHighestLowest_riscv_compilation_result.png)

## Tools used

- **C** for the example programs
- **RISC-V GNU toolchain** (`riscv64-unknown-elf-gcc` and `riscv64-unknown-elf-objdump`) for cross-compilation and disassembly
- **Spike** with the proxy kernel (`pk`) for RISC-V simulation and debugging

## Author

- **Name:** Nukala Shiva Shankar
- **Roll No.:** 24EG104E28
- **College:** Anurag University
