# 🗳️ Smart Voting Machine using Verilog HDL

A modular **Smart Voting Machine** designed using **Verilog HDL** to demonstrate hierarchical RTL design and IP integration. This project simulates a simple electronic voting system using fundamental digital design building blocks such as a Multiplexer, Decoder, D Flip-Flops, and Counter.

---

## 📌 Project Overview

This project was developed as a learning exercise to understand:

- Modular RTL Design
- Hierarchical Module Instantiation
- Combinational & Sequential Logic
- Clock and Reset Handling
- Digital System Integration
- Functional Simulation using Xilinx Vivado

The system allows a user to select one of four candidates, register the vote, and count the total number of valid votes.

---

## 🏗️ Architecture

```
              +-------------+
              |   4:1 MUX   |
              +-------------+
                     |
                     ▼
             +----------------+
             | 2-to-4 Decoder |
             +----------------+
                     |
                     ▼
             +----------------+
             | Vote Register  |
             | (D Flip-Flops) |
             +----------------+
                     |
                     ▼
             +----------------+
             | Vote Counter   |
             +----------------+

---

## ⚙️ Modules Implemented

| Module | Description |
|---------|-------------|
| `mux_4_to_1.v` | 4:1 Multiplexer with 2-bit output |
| `decoder_2to4.v` | 2-to-4 Decoder generating one-hot output |
| `d_ff.v` | Positive-edge triggered D Flip-Flop with asynchronous reset |
| `vote_reg.v` | Four D Flip-Flops instantiated to register votes |
| `up_counter_1.v` | 2-bit synchronous up counter with vote enable |
| `smart_voting_machine.v` | Top module integrating all IP blocks |
| `smart_voting_machine_tb.v` | Functional testbench |

---

## 🔄 Working Principle

1. Select a candidate using the **2-bit selection input**.
2. The **4:1 Multiplexer** forwards the selected candidate.
3. The **2-to-4 Decoder** converts the selection into a one-hot output.
4. The **Vote Register** stores the selected vote using D Flip-Flops.
5. A **Vote Button** generates a pulse to validate the vote.
6. The **Vote Counter** increments once for every valid vote.

---

## 🧪 Simulation

Simulation was performed using:

- Xilinx Vivado Simulator

The following operations were verified:

- System Reset
- Candidate Selection
- Decoder Functionality
- Vote Registration
- Vote Counting
- Counter Reset

---

## 📂 Project Structure

```
Smart-Voting-Machine/
│
├── mux_4_to_1.v
├── decoder_2to4.v
├── d_ff.v
├── vote_reg.v
├── up_counter_1.v
├── smart_voting_machine.v
├── smart_voting_machine_tb.v
├── waveform.png
└── README.md
```

---

## 🖥️ Simulation Result

The simulation verifies:

- ✔ Correct candidate selection
- ✔ One-hot decoder output
- ✔ Vote registration
- ✔ Single vote counting using vote button
- ✔ Reset functionality

---

## 💻 Tools Used


- Xilinx Vivado Design Suite

---

## 📚 Concepts Covered

- RTL Design
- Hierarchical Design
- Module Instantiation
- Combinational Logic
- Sequential Logic
- D Flip-Flops
- Multiplexers
- Decoders
- Counters
- Functional Simulation


## 👨‍💻 Author

**Ravi Veera Venkata Ramana**

Electronics and Communication Engineering (ECE)

Interested in:
- Digital Design
- RTL Design
- VLSI
- FPGA
- Hardware Security

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.
