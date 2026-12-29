# Integrated Quantum Cryptography for Secure Data and Authentication

## Project Overview

This project presents a simulation-based implementation of selected mechanisms from an integrated quantum cryptography protocol for secure bidirectional data transmission and authentication.

The implementation is based on the research paper:

**Privacy-Preserving Bidirectional Data Transmission of Smart Grid Via Semi-Quantum Computation: On Mutual Identity and Message Authentication**

**Authors:** Xiaoping Lou et al.  
**Journal:** IEEE Transactions on Dependable and Secure Computing, 2025.

## Project Repository

GitHub Repository: [Integrated Quantum Cryptography](https://github.com/Naman-Aggarwal654/Integrated-Quantum-Cryptography)

## Project Objectives

- Study quantum state preparation and Bell states.
- Explore mutual identity authentication.
- Simulate bidirectional quantum data transmission.
- Implement XOR-based message authentication.
- Evaluate selected protocol mechanisms using quantum circuit simulation.

## Repository Structure

```text
Integrated-Quantum-Cryptography/
│
├── src/
│   └── bdt.ipynb
│
├── report/
│
├── results/
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Technologies Used

- Python 3.12
- Qiskit
- Qiskit Aer
- NumPy
- Matplotlib
- Jupyter Notebook

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Naman-Aggarwal654/Integrated-Quantum-Cryptography.git
cd Integrated-Quantum-Cryptography
```

### 2. Create a virtual environment

```bash
python -m venv quantum_env
```

Activate it on Windows:

```bash
quantum_env\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
pip install notebook
jupyter notebook
```

Open `src/bdt.ipynb` and execute the notebook cells in order.

## Implementation Overview

The notebook covers the following stages:

1. Quantum state preparation.
2. Decoy-state generation and eavesdropping checks.
3. Mutual identity authentication.
4. Semi-quantum duplex communication.
5. Mutual message authentication using XOR operations.

A separate BB84-style intercept-and-resend experiment is also included as an additional benchmark.

## Simulation Environment

The project uses Qiskit Aer for ideal quantum circuit simulation and includes selected noisy simulation experiments.

**Note:** The implementation contains simplified simulation components. The project report documents the assumptions, implementation scope and limitations. The simulation results should not be interpreted as a formal proof of protocol security.

## Simulation Results

The selected protocol mechanisms were evaluated using Qiskit AerSimulator with a four-bit message length and 8,192 measurement shots per circuit.

| Metric | Recorded Result |
|---|---|
| Service provider message | `0101` |
| Message recovered at smart meter | `0101` |
| Smart meter message | `1010` |
| Message recovered at service provider | `1010` |
| Smart meter decoy error rate | 0.00% |
| Service provider decoy error rate | 0.00% |
| Identity authentication match rates | 100% in both subsets |
| Message authentication checks | Passed in both directions |
| Calculated Cabello efficiency | 94.12% |
| Simulated protocol outcome | Successful |

A separate BB84-style intercept-and-resend simulation recorded a 0% error rate without interference and a 24.95% error rate with the simulated attack.

These results illustrate the behavior of selected mechanisms under ideal simulation conditions. The decoy verification is simulated separately from the communication sequence, and the bidirectional decoding includes simplified components. The standalone BB84 experiment is not an attack simulation of the complete BDT protocol. The results are not a formal proof of security or validation on real quantum hardware.

### Output Files

The `results/` directory contains saved simulation results included in this repository. Running the notebook generates additional circuit figures, plots, and CSV files in an `out/` directory relative to the notebook's working directory. The directory is created automatically during execution.

## Project Materials

- **Source code:** `src/`
- **Project report:** `report/`
- **Simulation results:** `results/`

## Research Reference

Lou, X., et al. (2025). *Privacy-Preserving Bidirectional Data Transmission of Smart Grid Via Semi-Quantum Computation: On Mutual Identity and Message Authentication*. IEEE Transactions on Dependable and Secure Computing.

DOI: https://doi.org/10.1109/TDSC.2025.3568707
