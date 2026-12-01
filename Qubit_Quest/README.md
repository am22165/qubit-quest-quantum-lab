# Qubit Quest: Quantum Lab — Advanced Edition

A two-qubit browser learning simulator built with HTML, CSS and vanilla JavaScript.

## Advanced systems
- Four complex amplitudes representing the computational basis states |00>, |01>, |10> and |11>.
- Complex-number arithmetic and normalisation.
- Hadamard (H), Pauli-X, Pauli-Z and controlled-NOT (CNOT) operations.
- Probability calculation from squared amplitude magnitudes.
- Probabilistic measurement and state collapse.
- Five progressively harder experiments, hints, undo checkpoints, scoring and level unlocking.
- Live state-vector readout with real and imaginary amplitude components.

## Run
Open `index.html` in a modern browser. No installation or external library is required.

## Controls
Choose H, X or Z and select qubit A or B in the prompt. CNOT uses A as control and B as target. Measure samples a classical result according to the current probabilities. Undo restores the previous checkpoint; Reset starts the experiment again.

## Model limitations
This is a small educational two-qubit simulator, not a complete quantum-computing platform. It does not model noise, decoherence, hardware constraints or arbitrary gate matrices. The five missions test selected state-preparation concepts.
