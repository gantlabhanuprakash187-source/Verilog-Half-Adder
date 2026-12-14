HALF ADDER DESIGN USING VERILOG HDL 
## Project Overview

Designed and implemented a Half Adder circuit using Verilog HDL in Xilinx Vivado.

## Design Specifications
Inputs:
- A
- B

Outputs:
- Sum
- Carry

## Logic Equations

- Sum = A XOR B
- Carry = A AND B

## Truth Table

| A | B | Sum | Carry |
| 0 | 0 | 0   | 0     |
| 0 | 1 | 1   | 0     |
| 1 | 0 | 1   | 0     |
| 1 | 1 | 0   | 1     |

## Tools Used

- Xilinx Vivado
- Verilog HDL

## Verification

Testbench created to verify all four possible input combinations.

## Project Files

- `half_adder.v` – Design source code
- `tb_half_adder.v` – Testbench
- `half_adder_waveform.png` – Simulation waveform (after successful simulation)

## Author

Bhanu Prakash
