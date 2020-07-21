# Random Quantum Circuits
## Generation

1. Apply a _H_ gate to all qubits
2. Apply subsequent layers of 2-qubit gates
3. For each qubit not being acted upon by a 2-qubit gate in the current layer but yes in the previous layer, uniform randomly apply a _X<sup>1/2</sup>_ or _Y<sup>1/2</sup>_ gate
4. For each qubit not being acted upon by a 2-qubit gate in the current layer but was being acted upon by a _X<sup>1/2</sup>_, _Y<sup>1/2</sup>_ or _H<sup>1/2</sup>_ in the previous layer, apply a _T_ gate
5. Apply a _H_ gate to all qubits