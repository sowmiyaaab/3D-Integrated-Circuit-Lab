# 3D-Integrated-Circuit-Lab
Verilog-based modeling and simulation of inter-layer data communication in a simplified 3D Integrated Circuit using TSV connections.

# 3D Integrated Circuit Architecture Modeling Using Verilog HDL

## Project Overview
This project demonstrates a simplified model of 3D Integrated Circuit (3D IC) architecture using Verilog HDL.

It simulates data communication between two vertically stacked chip layers using a modeled Through-Silicon Via (TSV) connection.

## Project Objectives
- Understand 3D IC architecture.
- Model communication between two chip layers.
- Understand the role of TSV connections.
- Simulate data transfer using Verilog HDL.

## Modules Implemented

### 1. Layer 1 – Transmitter
Generates 4-bit input data and transfers it to the interconnection module.

### 2. TSV Interconnection Model
Represents a 4-bit vertical communication path between the two chip layers.

### 3. Layer 2 – Receiver
Receives and stores the transferred data using a clock signal.

### 4. Top-Level Module
Connects all three modules to form the complete 3D IC communication model.

## Tools and Technologies
- Verilog HDL
- EDA Playground
- Icarus Verilog Simulator

## Project Files
- `3d_ic_design.v` – Main Verilog design.
- `testbench.v` – Testbench for simulation.
- `simulation_results.png` – Simulation output screenshot.

## Working Principle
Layer 1 generates 4-bit data. The TSV interconnection model transfers the data to Layer 2. Layer 2 stores the received data at the positive edge of the clock signal.

## Simulation Results
The design was tested with different 4-bit input patterns. The received output was verified against the transmitted input data.

## Learning Outcomes
- Understanding 3D IC architecture.
- Learning inter-layer communication.
- Understanding TSV-based interconnections.
- Implementing modular Verilog designs.
- Performing digital circuit simulation.

## Conclusion
This project demonstrates a simplified digital model of inter-layer communication in a 3D Integrated Circuit using Verilog HDL.

**Note:** The TSV is represented as a logical connection in this simulation, not as a physical semiconductor structure.
