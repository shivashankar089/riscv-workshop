# Week 01 - RISC-V Compilation and Simulation

This week covers writing a C program to sum the first 10 natural numbers, cross-compiling and running programs on RISC-V with Spike, inspecting RISC-V disassembly and execution, checking signed and unsigned 64-bit integer limits, and linking C code with a custom RISC-V assembly routine (`load.S`) to compute the sum from 1 to 9. The screenshots in this folder document each exercise.

## Workflow and screenshots

### 1. Write a C program to sum the first 10 natural numbers

The program initializes `sum = 0` and iterates from `1` through `10` using a `for` loop (`sum += i`), then prints the final total (`55`) using `printf`.

![C source code for summing the first 10 natural numbers](01_c_code_sum1to10.png)

### 2. Compile and run the program natively

The C program is compiled natively with `gcc sum1to10.c` and executed via `./a.out` to verify the logic on the host machine before cross-compiling, printing `Sum of first 10 natural numbers is 55`.

![Native compilation and output for the sum program](02_c_compilation_process_and_result.png)

### 3. Cross-compile and run with Spike

The program is cross-compiled for 64-bit RISC-V using `riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1to10.o sum1to10.c` and simulated on Spike using `spike pk sum1to10.o`, producing the exact same output (`55`).

![RISC-V compilation and Spike output for the sum program](03_riscv_compilation_and_result.png)

### 4. Inspect the RISC-V disassembly

`riscv64-unknown-elf-objdump -d sum1to10.o` displays the generated machine code alongside instruction addresses and assembly mnemonics. Inspecting `<main>` reveals how compiler optimizations (`-Ofast`) translate the loop and `printf` call into RV64I instructions.

![RISC-V disassembly of the sum program](04_sum1to10_riscv_disassembly.png)

### 5. Step through execution in Spike

Running Spike in interactive debug mode (`spike -d pk sum1to10.o`) lets you single-step instructions, advance execution to specific program counter (`pc`) addresses, and inspect register contents (`reg 0 a0`, etc.) in real time.

![Spike debug trace for the sum program](05_sum1to10_spike_debugging_output.png)

### 6. Check signed 64-bit integer limits

The signed-integer program uses `long long int` (64-bit two's complement) to evaluate and display the signed bounds in both decimal and hexadecimal (`%lld` and `%llx`).

![C source code for signed 64-bit integer limits](06_signedHighestLowest_c_code.png)

Cross-compiling with `-march=rv64i -mabi=lp64` and running on Spike confirms that `-1` corresponds to all 64 bits set (`0xffffffffffffffff`) and the minimum signed value `-2^63` (`-9223372036854775808`) corresponds to only the sign bit set (`0x8000000000000000`).

![RISC-V compilation and results for signed 64-bit integer limits](07_signedHighestLowest_riscv_compilation_result.png)

### 7. Check unsigned 64-bit integer limits

The unsigned-integer program uses `unsigned long long int` to compute and display the minimum unsigned value (`0`) and maximum unsigned value (`2^64 - 1`) in decimal and hexadecimal (`%llu` and `%llx`).

![C source code for unsigned 64-bit integer limits](08_unsignedHighestLowest_c_code.png)

Cross-compiling for RV64I and simulating in Spike confirms a minimum value of `0` (`0x0`) and a maximum value of `18446744073709551615` (`0xffffffffffffffff`).

![RISC-V compilation and results for unsigned 64-bit integer limits](09_unsignedHighestLowest_riscv_compilation_result.png)

### 8. Link C with custom RISC-V assembly (`1to9_custom.c` and `load.S`)

This exercise combines a C driver (`1to9_custom.c`) with a hand-written RISC-V assembly function (`load.S`). `main()` declares `extern int load(int x, int y);`, sets `count = 9`, and calls `load(0x0, count + 1)` to compute the sum of numbers from `1` to `9`[span_0](start_span)[span_0](end_span).

![C source code for 1to9_custom calling external load function](10_1to9_custom_c_code.png)

Both `1to9_custom.c` and `load.S` are compiled and linked together with `riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S` and executed via `spike pk 1to9_custom.o`, printing `Sum of number from 1 to 9 is 45`[span_1](start_span)[span_1](end_span).

![RISC-V compilation and Spike output for 1to9_custom](11_1to9_custom_riscv_compilation_result.png)

Disassembling `1to9_custom.o` with `riscv64-unknown-elf-objdump -d` shows `<main>` passing `0` in `a0` and `10` (`count + 1`) in `a1` before jumping (`jal`) to `<load>`, as well as the custom `<load>` and `<loop>` assembly instructions (`add`, `addi`, `blt`, and `ret`)[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span).

![RISC-V disassembly of 1to9_custom showing main and load](12_1to9_custom_riscv_disassembly.png)

## Tools used

- **C & RISC-V Assembly (`.S`)** for application logic and custom subroutines
- **RISC-V GNU toolchain** (`riscv64-unknown-elf-gcc` and `riscv64-unknown-elf-objdump`) for cross-compilation, linking, and disassembly
- **Spike** with the proxy kernel (`pk`) for RV64I simulation and instruction-level debugging

## Author

- **Name:** Nukala Shiva Shankar
- **Roll No.:** 24EG104E28
- **College:** Anurag University
