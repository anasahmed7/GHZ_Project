# GHZ State Project

This project demonstrates a 3-qubit GHZ (Greenberger–Horne–Zeilinger) state using Qiskit.

## Circuit
- Qubits: 3
- Gates used:
  - H gate on qubit 0 (creates superposition)
  - CNOT gates from qubit 0 to qubits 1 and 2 (entangles the qubits)

The GHZ state is given by: |GHZ> = (|000> + |111>)/√2

## Results
- Histogram of measurement outcomes on IBM Quantum hardware:

![GHZ Histogram](ghz_histogram.png)

- Most outcomes are `000` and `111`, as expected.
- Other outcomes appear due to hardware noise.
- On the local simulator, Bloch spheres show ideal qubit states and the histogram shows only `000` and `111`.

## How to Run
1. Requires Python and Qiskit.
2. Can run on local simulator (Aer) for Bloch sphere visualization.
3. Can run on IBM Quantum hardware to get histogram results.
