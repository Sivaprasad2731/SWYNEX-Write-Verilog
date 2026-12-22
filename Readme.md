# Task 2: Write Verilog — Digital Controller (Simulated)

## 1. Overview
- **Internship:** Swynex Technologies — VLSI Design Internship (Curriculum V2, Task 02)
- **Project:** Digital Controller (Simulated)
- **Assignment:** Implement a small synthesizable Verilog logic module based on the Task 1 truth table and assumptions.
- **Data Notice:** All inputs from `practice-data.csv` and `data-dictionary.csv` are fictional synthetic practice records. Additional edge cases (`T02`, `T03`) are clearly labeled synthetic examples.

## 2. RTL Design Specification
Starting from the approved Task 1 baseline (`truth_table.csv`), the controller implements:
- **Boolean Equation:** `out = (~reset) & enable & input_a & input_b`
- **Module Name:** `digital_controller` (`outputs/digital_controller.v`)
- **Ports:**
  | Port | Direction | Width | Description |
  | --- | --- | --- | --- |
  | `reset` | `input wire` | 1-bit | Active-high reset (`1` forces `out = 0`) |
  | `enable` | `input wire` | 1-bit | Active-high enable |
  | `input_a` | `input wire` | 1-bit | Data input A |
  | `input_b` | `input wire` | 1-bit | Data input B |
  | `out` | `output wire` | 1-bit | Controller output (matches `expected_output`) |

## 3. Assumptions & Design Decisions
- **Combinational baseline:** Because `practice-data.csv` specifies a 16-row combinational truth table without a clock column, `digital_controller.v` is written as a purely combinational synthesizable module (`assign` statement).
- **Reset behavior:** `reset` is **active-high** (`reset = 1` forces `out = 0` regardless of `enable`, `input_a`, or `input_b`).
- **Input domain:** All ports are strictly 1-bit binary `{0, 1}`. Missing/unknown inputs (`1'bx`) are not silently replaced with `0` or `1`.
- **Reproducibility:** No external IP cores, vendor primitives, or non-synthesizable constructs are used in `digital_controller.v`.

## 4. Tools & How to Reproduce
You can compile and run the quick validation check on Ubuntu Linux using **Icarus Verilog** (or load both `.v` files into **Xilinx Vivado**):

```bash
# Install Icarus Verilog (if not already installed)
sudo apt update && sudo apt install iverilog

# Compile the RTL module and quick validation testbench
iverilog -o sim_check outputs/digital_controller.v outputs/tb_digital_controller_quick.v

# Run the simulation and view results
vvp sim_check
```

## 5. Validation Summary
Three validation cases were executed and recorded in `outputs/validation-completed.csv`:
- **T01 (Normal input):** `reset=0, enable=1, input_a=1, input_b=1` → Expected `1`, Observed `1` (**PASS**, matches `practice-data.csv` row `T08`).
- **T02 (Missing or empty input, synthetic):** `reset=0, enable=1, input_a=1, input_b=1'bx` → Expected `x`, Observed `x` (**PASS**, unknown propagated without silent substitution).
- **T03 (Constraint violation / reset override, synthetic):** `reset=1, enable=1, input_a=1, input_b=1` → Expected `0`, Observed `0` (**PASS**, reset overrides active inputs).

## 6. Folder Structure (Original-to-Output Workflow)
```text
SWYNEX-Write-Verilog/
├── inputs/
│   ├── data-dictionary.csv
│   ├── practice-data.csv
│   ├── validation-template.csv
│   └── truth_table.csv
├── outputs/
│   ├── digital_controller.v
│   ├── tb_digital_controller_quick.v
│   └── validation-completed.csv
└── README.md
```

## 7. Limitations
- **Quick validation only:** A full automated testbench sweeping all 16 combinations and generating VCD waveforms is reserved for **Task 3 (Simulate testbench)**.
- **No timing/synthesis metrics yet:** Gate-level area, power, propagation delay, and FPGA pin constraints are deferred to **Task 4 (Document timing and results)**.