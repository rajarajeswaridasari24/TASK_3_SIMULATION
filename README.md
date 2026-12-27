SWYNEX VLSI DESIGN INTERNSHIP
TASK 3: TESTBENCH SIMULATION

1. Objective
The objective of this task is to simulate the Verilog testbench and compare the expected outputs with the observed outputs.

2. Tools Used
- EDA Playground
- Icarus Verilog Simulator
- GitHub

3. Project Files
- `digital_controller.v` – Verilog design code.
- `testbench.v` – Testbench for simulation.
- `simulation-evidence.png` – Simulation output screenshot.
- `practice-data.csv` – Practice input data.
- `data-dictionary.csv` – Description of input fields.
- `validation-template.csv` – Validation template.

4. Design Logic
The output is generated using the following Boolean expression:

`output_y = ~reset & enable & input_a & input_b`

5. Simulation Results

The following three test cases were simulated successfully.

| Test Case | Expected Output | Observed Output | Status |
|---|---|---|---|
| T08 | 1 | 1 | PASS |
| T16 | 0 | 0 | PASS |
| T04 | 0 | 0 | PASS |

6. Simulation Procedure
 1. Open EDA Playground.
 2. Select Verilog as the design and testbench language.
 3. Select Icarus Verilog simulator.
 4. Enter the design code and testbench code.
 5. Click the Run button.
 6. Compare expected and observed outputs.
 7. Save the simulation evidence.

7. Assumptions
The design follows the implemented Boolean expression. The selected test cases are used to verify the output for different input conditions.

8. Limitations
Only three test cases were simulated. Further testing with additional input combinations is recommended.

9. Conclusion
The Verilog testbench was simulated successfully using Icarus Verilog. All three tested cases produced outputs matching their expected values.
