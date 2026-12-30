# SWYNEX VLSI Design Internship
## Task 3: Simulate Testbench

### 1. Project Introduction
This project implements and simulates a digital controller using Verilog HDL.

The objective is to verify the functionality of the digital controller using a testbench in Xilinx Vivado.

### 2. Tools Used
- Xilinx Vivado
- Verilog HDL
- Behavioral Simulation

### 3. Design Description
The digital controller uses the following signals:

- Clock (clk)
- Reset (reset)
- Enable (enable)
- Input A (input_a)
- Input B (input_b)
- Controller Output (controller_out)

The output becomes HIGH when reset is inactive, enable is active, and both inputs are HIGH.

Otherwise, the output remains LOW.

### 4. Testbench Description
A Verilog testbench was created to verify the digital controller.

The testbench generates a clock signal and applies different input combinations.

### 5. Test Cases

| Test | Condition | Expected Output |
|---|---|---|
| T1 | Reset active | 0 |
| T2 | Enable disabled | 0 |
| T3 | Input A = 0 | 0 |
| T4 | Input B = 0 | 0 |
| T5 | Both inputs = 1 | 1 |
| T6 | Both inputs = 0 | 0 |

### 6. Simulation Results
The design was tested using behavioral simulation in Xilinx Vivado.

The observed output was compared with the expected output for each test case.

Actual simulation results and waveform screenshots are included in the screenshots folder.

### 7. Clock and Reset Assumptions
- The design uses a positive-edge-triggered clock.
- The clock period is 10 ns.
- Reset is active HIGH and synchronous.
- Output is updated at the rising edge of the clock.

### 8. Conclusion
The digital controller was verified using a Verilog testbench.

The simulation checks different reset, enable, and input conditions to verify the expected output behavior.