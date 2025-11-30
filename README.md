# 🔢 FPGA-Based Multi-Base Number System Converter

## 📘 Project Overview
The **FPGA-Based Multi-Base Number System Converter** is a digital hardware project designed to convert numbers between multiple bases such as **Binary, Decimal, Octal, and Hexadecimal**.  
Implemented using **Verilog HDL** on an FPGA board, this system performs real-time conversions using pure hardware logic, making it significantly faster than software-based approaches.

The project demonstrates the use of **combinational & sequential logic**, modular hardware design, and FPGA implementation skills—ideal for students in **ECE / VLSI / Digital Electronics**.

---

## 🎯 Key Features
- ✔ Converts numbers between **Binary ↔ Decimal ↔ Octal ↔ Hexadecimal**  
- ✔ Designed using **Verilog HDL**  
- ✔ Real-time hardware-based conversion  
- ✔ Modular architecture with separate conversion units  
- ✔ Output displayed on **7-Segment Display / LEDs / UART**  
- ✔ FPGA implementation using Vivado/Quartus  
- ✔ Easy to scale and integrate into larger digital systems  

---

## 🧠 System Architecture

pgsql
Copy code
    ┌──────────────────────────────┐
    │   User Input (Switches/Keypad)│
    └──────────────┬───────────────┘
                   │ Base Selection
                   ▼
     ┌────────────────────────────┐
     │    Base Conversion Unit    │
     │  (Binary, Decimal, Octal,  │
     │       Hexadecimal)         │
     └──────────────┬─────────────┘
                    │
                    ▼
     ┌────────────────────────────┐
     │ Output Display (7-Seg/LEDs)│
     └────────────────────────────┘
yaml
Copy code

---

## 🛠 Technologies Used

### **Hardware**
- FPGA Board (Basys 3 / Spartan-6 / Cyclone II / DE0-Nano)
- Seven Segment Displays / LEDs
- Switches / Keypad for User Input

### **Software**
- **Verilog HDL**
- **Xilinx Vivado** / **ModelSim** / **Quartus Prime**
- Simulation & waveform analysis tools

---

## 📂 Project Structure

FPGA-MultiBase-Converter/
│── src/
│ ├── top_module.v
│ ├── bin_to_dec.v
│ ├── dec_to_bin.v
│ ├── bin_to_oct.v
│ ├── bin_to_hex.v
│ ├── display_driver.v
│
│── simulation/
│ ├── testbench.v
│ ├── waveforms.do
│
│── docs/
│ ├── block_diagram.png
│ ├── architecture_explanation.pdf
│
│── README.md

pgsql
Copy code

---

## 🔧 How It Works
1. User enters a number using switches or UART input.  
2. User selects the input base (Binary, Decimal, Octal, Hex).  
3. FPGA routes the number to the appropriate conversion module.  
4. Converted values are sent to the output logic unit.  
5. Values are displayed on **7-segment displays** or sent via UART.  

This conversion is done entirely using hardware—no microcontroller or processor is used.

---

## 📸 Outputs (Expected)
- Binary → Decimal conversion displayed on 7-seg  
- Decimal → Binary LED output  
- Octal → Hexadecimal conversion  
- Real-time waveform output from ModelSim/Vivado  

---

## 🚀 Applications
- Digital logic design learning  
- FPGA-based arithmetic units  
- Hardware accelerators  
- Data encoding/decoding systems  
- Real-time embedded systems  

---

## 🎓 Learning Outcomes
- Understanding of multi-base number systems  
- Verilog-based hardware design  
- Hierarchical module design in FPGA  
- Simulation, synthesis, and implementation  
- Hardware display interfacing  
- Optimization of FPGA resources  

---

## 💼 Resume Highlights
- Designed an **FPGA-based real-time number system converter** using Verilog HDL.  
- Implemented hardware modules for **binary, decimal, octal, and hexadecimal** conversions.  
- Developed a modular architecture synthesized on a **Basys 3 / Spartan / Cyclone FPGA**.  
- Verified functionality through **ModelSim/Vivado simulations** and waveform analysis.  
- Integrated output with **7-segment displays/LEDs** for real-time results.

---

## 🤝 Contributions
Improvement suggestions and pull requests are welcome!

---

## 📧 Contact
If you have questions or want the full Verilog code, feel free to ask.
