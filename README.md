Quantum Computing From Scratch

For this project, I learned the basic fundamentals of quantum computing. I started with Python and linear algebra testing, and then began to learn more about qubits and other quantum computing terms and ideas. This led to learning about entanglement and eventually creating my own two-qubit state system. This then allowed me to compare this with the actual Qiskit API, and then finally test against an actual IBM quantum computer.

What's in this repo
A single-qubit quantum simulator, built entirely from scratch in plain Python (no external quantum libraries) — state representation, the X/Z/H gates as hand-implemented matrices, and measurement via the Born Rule
An extension to two qubits, including a from-scratch tensor product and CNOT gate, used to build and verify a Bell state
A rebuild of the same Bell state circuit in Qiskit, run on Qiskit's local simulator
The same circuit submitted to real IBM quantum hardware, with results compared against both simulators

Setup
Install Anaconda
Create and activate the project environment:
   conda create -n quantum python=3.11
   conda activate quantum
Install dependencies:
   conda install jupyter
   conda install -c conda-forge qiskit
   pip install qiskit-ibm-runtime
Launch Jupyter:
   jupyter notebook
Running the Real-Hardware Circuit

To submit the circuit to real IBM hardware, you'll need a free IBM Quantum Platform account and API token. Save your credentials once with:

python
from qiskit_ibm_runtime import QiskitRuntimeService

QiskitRuntimeService.save_account(
    channel="ibm_quantum_platform",
    token="<your-api-token>",
    set_as_default=True,
    overwrite=True
)

Never commit your API token to this repo. Save it via save_account() so it's stored locally outside the project folder, not typed directly into a notebook cell.

Results

The same Bell state circuit — H on qubit 0, then CNOT — was run three ways:

Method	00	01	10	11
My own simulator (10,000 shots)	4918	0	0	5082
Qiskit local simulator (1,000 shots)	505	0	0	495
Real IBM hardware — ibm_fez (1,000 shots)	482	22	35	461

Both simulators agree closely and never produce 01 or 10 — exactly what the math predicts for a perfectly entangled state. The real hardware run shows the same entanglement pattern dominating (~94% of shots), but with 01/10 appearing due to real gate error, decoherence, and readout noise — a direct, visible demonstration of the difference between an ideal quantum state and current physical quantum hardware.