# FPGA-Based Deep Neural Network Implementation using Verilog (Vivado)

This project presents the implementation of Deep Neural Networks (DNNs) on FPGA using Verilog HDL and Xilinx Vivado. The work focuses on hardware-efficient neural network design, including fixed-point computation, LUT-based activation functions, and dataset integration using MNIST.

This project was developed as part of a research internship at the Centre for Nanoelectronics and VLSI Design (CNVD), VIT Chennai.

---

## Key Features

- Multi-layer Deep Neural Network implemented in Verilog HDL  
- FPGA-compatible design using Xilinx Vivado  
- Fixed-point arithmetic for efficient hardware utilization  
- LUT-based Sigmoid activation function  
- MNIST dataset integration using memory initialization files (.mem)  
- Hardware-software co-design using TensorFlow  
- Simulation and synthesis validation for FPGA deployment  

---

## System Architecture

The implemented system follows a feedforward neural network architecture:

- **Input Layer:** 784 neurons (28×28 MNIST images)  
- **Hidden Layers:** 30 → 30 → 10 neurons  
- **Output Layer:** 10 neurons with hardmax classification  

### Design Flow

1. Neural network trained using TensorFlow  
2. Weights and biases exported and converted into `.mem` files  
3. Data loaded into Verilog using `$readmemb`  
4. Feedforward propagation implemented in hardware  
5. Activation applied using LUT-based sigmoid  
6. Output classification generated  

---

## Implementation Details

- **HDL:** Verilog  
- **Tool:** Xilinx Vivado  
- **Dataset:** MNIST  
- **Training Framework:** TensorFlow  
- **Activation Function:** Sigmoid (LUT-based implementation)  
- **Arithmetic:** Fixed-point representation  

---

## 👥 Team

This project was carried out as part of a research internship at CNVD, VIT Chennai.

- Savitha Devi V P  
- Joshittha K  
- Akhilesh Bharadhwaj S

---

## Team Contributions

- Integrated MNIST dataset into FPGA workflow using `.mem` files  
- Implemented fixed-point arithmetic for efficient hardware inference  
- Designed LUT-based sigmoid activation function  
- Tuned sigmoid parameter (λ) and analyzed its impact on accuracy  
- Performed simulation, synthesis, and validation in Vivado  
- Mapped TensorFlow-trained weights into hardware modules  
- Extended tutorial-based implementation into dataset-driven architecture  

---

## Results

- Achieved ~96% accuracy on MNIST dataset  
- Simulation and synthesis confirmed FPGA compatibility  
- Sigmoid parameter (λ ≈ 5) provided optimal performance  
- Accuracy approached ~99–100% under tuned conditions  

---

## Key Observations

- Sigmoid parameter (λ) is highly sensitive:
  - Low values (<1) → poor normalization, low accuracy  
  - High values → saturation, reduced learning range  
  - Optimal value (~5) → best trade-off  

- Fixed-point design significantly reduces hardware cost with minimal accuracy loss  

- FPGA-based implementation offers:
  - Lower latency  
  - Reduced power consumption  
  - Parallel computation advantages over CPU/GPU  

---

## Challenges Faced

- File path issues with `$readmemb` in Verilog  
- Compile hierarchy errors in Vivado  
- Dataset preprocessing and `.mem` conversion  
- Mapping trained weights correctly into hardware  
- Debugging waveform mismatches  
- Sensitivity of sigmoid function tuning  
- Differences between software and hardware outputs  

---

## Project Structure
fpga-dnn-verilog-vivado/
│
├── verilog/ # Verilog HDL modules (neurons, layers, network)
├── testbench/ # Simulation testbenches
├── data/ # MNIST .mem files
├── python/ # TensorFlow training scripts
├── results/ # Waveforms, outputs, screenshots
├── README.md
├── LICENSE

---

## Research Context

This work builds upon concepts from FPGA-based neural network acceleration and hardware-software co-design.

It is inspired by:

- ZyNet: Automating DNN Implementation on FPGA (IEEE ICFPT 2019)

The project forms a foundation for:
- Edge AI systems  
- FPGA-based inference acceleration  
- Future ASIC-based neural network accelerators  

---

## Acknowledgment

This project includes and extends work from:

https://github.com/vipinkmenon/neuralNetwork (MIT License)

The original implementation was adapted and modified for:
- FPGA-based simulation in Vivado  
- Dataset integration (MNIST)  
- Fixed-point optimization  
- Multi-layer DNN architecture  

---

## Future Work

- Deployment on physical FPGA (ZedBoard)  
- Integration with ADAS datasets  
- Optimization for latency and power  
- Transition to ASIC-based implementation  
- Hardware acceleration for real-time applications  

---

## Author

Savitha Devi V P  
B.Tech Electronics Engineering - VLSI Design and Technology
VIT Chennai  

---

## If you found this useful

Give this repo a ⭐ to support the work!

---

⚠️ Note: This repository is currently being structured. Code and additional files will be uploaded soon.
