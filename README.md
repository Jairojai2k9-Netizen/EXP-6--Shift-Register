
# EXP-6-Shift-Register

## EXPERIMENT 6
### DESIGN AND VERIFICATION OF A 4-BIT SERIAL-IN PARALLEL-OUT (SIPO) SHIFT REGISTER

## Aim

To implement a 4-bit Serial-In Parallel-Out shift register using Verilog HDL and study its operation through simulation and waveform verification.

## Theory / Overview

A shift register is a sequential digital circuit consisting of multiple flip-flops connected together. It is used to store and transfer binary data from one stage to another with the help of a common clock signal.

In a Serial-In Parallel-Out (SIPO) shift register, data enters the circuit one bit at a time through a serial input. After successive clock pulses, the stored bits become available together through the parallel output.

In this experiment, a 4-bit register is designed to perform a left-shift operation. At every rising edge of the clock, the existing bits move one position towards the MSB, while the newly received serial bit is inserted into the LSB position.

The most significant bit is available at the serial output. An active-HIGH asynchronous reset is also included to clear all four register bits to zero.

## Functional Description

The register performs the following operations:

**On every rising edge of the clock:**

- If reset is HIGH, all register bits are cleared.
- If reset is LOW, the register shifts left by one position.
- The incoming serial bit is stored in Q[0].
- The previous MSB is available through the serial output.

**Shift Operation:**

```verilog
Q <= {Q[2:0], sin};
```

**Serial Output:**

```verilog
sout = Q[3];
```

## Files Used

| File Name | Description |
|---|---|
| shift_reg.v | Contains the 4-bit SIPO shift register design |
| tb.v | Generates clock and serial input test sequences |
| shift_reg.vcd | Stores the simulation waveform data |

## Design / RTL Program

## Testbench Program

## Operation / Truth Table

The following example demonstrates how the register contents change when the serial input sequence is 1, 0, 1, 1.

<img width="406" height="181" alt="SIPO Operation Table" src="https://github.com/user-attachments/assets/7a5c1c67-a5d5-4160-938b-3647f8630dd7" />

The register stores each incoming bit and shifts the previously stored bits towards the most significant position.

## Simulation Procedure

### STEP 1 – Open Terminal

Launch the Linux terminal and navigate to the folder containing the Verilog files.

### STEP 2 – Initialize Synopsys Environment

Execute the following command:

```bash
source /synopsys/start.sh
```

This prepares the environment required for simulation.

### STEP 3 – Compile the Verilog Files

Use the VCS compiler:

```bash
vcs shift_reg.v tb.v -full64
```

After successful compilation, the executable file `simv` will be generated.

### STEP 4 – Execute Simulation

Run the compiled simulation:

```bash
./simv
```

The terminal displays the reset condition, clock state, serial input, parallel register output Q and serial output sout.

The simulation waveform is saved in:

`shift_reg.vcd`

### STEP 5 – Open DVE

Launch the waveform viewer using:

```bash
dve -full64 &
```

The Synopsys DVE graphical interface will open.

## DVE Waveform Verification

Carry out the following checks in DVE:

1. Expand the testbench hierarchy.
2. Identify the signals clk, rst, sin, Q[3:0] and sout.
3. Add the required signals to the waveform window.
4. Run the simulation and examine the waveform transitions.
5. Verify that the register shifts its contents left at every rising clock edge when reset is inactive.
6. Check that the new serial input bit enters the least significant position Q[0].
7. Confirm that sout represents the most significant register bit Q[3].
8. Activate reset and ensure that all register bits become zero immediately, irrespective of the clock.

Compare the waveform with the expected register operation table.

## Expected Result

The 4-bit SIPO shift register is implemented using Verilog HDL with the following shifting operation:

**Q(next) = {Q[2:0], sin}**

The circuit should correctly receive serial data and make the accumulated data available through its parallel outputs. Its operation is verified using Synopsys VCS simulation and DVE waveform analysis.

## OUTPUT

## Viva-Voce Questions

1. Why are multiple flip-flops connected together in a shift register?
2. What is the role of the common clock in a shift register?
3. What does the term serial data transmission mean?
4. Why is the parallel output useful in a SIPO circuit?
5. What is the function of the least significant bit in this design?
6. What happens to the previous contents of the MSB during a shift operation?
7. What is the difference between a register and a counter?
8. How does the number of flip-flops determine the storage capacity of a shift register?
9. What is meant by data propagation in sequential circuits?
10. Why is an asynchronous reset preferred for clearing the register immediately?
11. What happens if the serial input remains LOW for several clock cycles?
12. What is the purpose of non-blocking assignment (`<=`) in sequential Verilog code?
13. How is parallel data obtained from serial input in a SIPO circuit?
14. Mention two practical applications of shift registers.

## Result

Thus, the 4-bit Serial-In Parallel-Out shift register was successfully designed and implemented using Verilog HDL. Its shifting operation was simulated using Synopsys VCS and verified through waveform analysis in Synopsys DVE.

