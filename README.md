# APB-Verification
Developed and verified an APB interface using Verilog. Tested read/write operations, validated protocol timing and control signals, and analyzed waveforms to ensure correct data transfer and protocol compliance.
APB Protocol Verification using Verilog

Project Overview:

This project implements and verifies an APB (Advanced Peripheral Bus) slave module using Verilog. The design supports basic read and write transactions through APB protocol signals and includes a testbench for functional verification.

Features:

- APB slave implementation
- Read and write transaction support
- Memory-mapped data storage
- Reset functionality
- Waveform generation using VCD
- Functional verification through simulation

Files:

- "Design.sv" – APB slave design module
- "TESTBENCH.sv" – Verification testbench
- "apb.vcd" – Simulation waveform output

Verification Scenarios:

1. Reset verification
2. APB write transaction
3. APB read transaction
4. Data integrity checking
5. Protocol timing validation

Tools Used:

- Verilog HDL
- EDA Playground
- EPWave / GTKWave

Learning Outcomes:

- Understanding of APB protocol operation
- RTL design using Verilog
- Testbench development and verification
- Waveform analysis and debugging
- Bus interface verification concepts

Result

Successfully verified APB read and write operations, ensuring correct protocol behavior and accurate data transfer between the APB master and slave interface.
