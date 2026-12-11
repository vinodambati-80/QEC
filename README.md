# Quantum Error Correction from Scratch ⚛️

This repository documents my journey of learning and implementing Quantum Error Correction (QEC) from first principles using Stim.

Rather than jumping straight into pre-built templates, I built the quantum circuits, noise channels, and syndrome extraction loops from the ground up, documenting the core physics realizations, subtle pitfalls, and mental models I uncovered along the way so others learning QEC can avoid the same traps.

---

# Project Overview

I started by building a 17-qubit 1D parity-extraction baseline consisting of:

- 9 Data Qubits (0–8)
- 8 Ancilla Qubits (9–16)
- Total: 17 Qubits (matching the exact qubit budget of a distance-3 rotated surface code)

This baseline serves as a controlled testbed to verify one physical noise channel at a time before wiring the qubits into a full 2D surface code lattice.

---

# Key Realizations & Mental Models (Lessons Learned)

## 1. Regular Quantum Circuits vs. QEC Circuits

### The Trap
Treating QEC data qubits like a regular algorithm circuit by applying H, CX, or CZ gates directly to physical data qubits mid-circuit.

### The Realization
In a QEC circuit, you never apply arbitrary gates to isolated physical data qubits.

Every logical qubit from an algorithm is encoded across an entire patch of physical qubits from the very beginning.

Regular gates are compiled into transversal or fault-tolerant logical operations across patches, while ancilla qubits repeatedly extract parity syndromes in the background without collapsing the encoded superposition.

---

## 2. Why Commutation Rules Everything

### The Realization
Every stabilizer check you measure must commute with the logical state your data qubits are holding.

If data qubits are in:

```text
|0L⟩
```

then measuring:

```text
Zi Zi+1
```

leaves the state untouched.

If data qubits are in:

```text
|+L⟩
```

then measuring:

```text
Zi Zi+1
```

collapses the superposition into random outcomes and destroys deterministic observables.

Instead, you must measure:

```text
Xi Xi+1
```

which commutes with the encoded state.

---

## 3. Parity Extraction vs. Syndromes vs. Detectors

### Parity Extraction (Quantum)

Parity-check gates entangle data qubits with ancilla qubits, encoding parity information into the ancilla state.

### Syndromes (Classical)

Measurement (`M`) converts the ancilla state into a classical bit:

```text
0 or 1
```

This classical result is the raw syndrome.

### Detectors

A detector is **not** a syndrome.

A detector compares two syndrome rounds:

```text
Detector =
Syndrome(Round 2)
⊕
Syndrome(Round 1)
```

Detectors act as smoke alarms that identify when and where a parity flip occurred.

### Observables

`OBSERVABLE_INCLUDE` tracks the logical quantum information at the end of the circuit.

A logical observable flip means an error escaped tracking and corrupted the encoded logical state.

---

## 4. How Phase Kickback Extracts Errors Without Looking at Data

Using native transmon CZ gates:

### Step 1

The ancilla begins in:

```text
|0⟩
```

After a Hadamard gate:

```text
|+⟩ = (|0⟩ + |1⟩)/√2
```

### Step 2

The CZ interactions entangle the ancilla with neighboring data qubits.

If a detectable error is present, the ancilla acquires a phase shift:

```text
|+⟩ → |−⟩
```

### Step 3

The final Hadamard converts:

```text
|+⟩ → |0⟩
|−⟩ → |1⟩
```

allowing the error information to be measured without directly measuring the data qubits.

---

# Parity Extraction Cheat Sheet (Native CZ Implementation)

## Z-Parity Check (ZiZi+1)

### Detects

- X Errors
- Y Errors

### Safe Logical State

```text
|0L⟩
```

### Circuit

```text
H(ancilla)
→ CZ
→ H(ancilla)
→ MZ(ancilla)
```

### Equivalent CX Version

```text
CX(data, ancilla)
```

No Hadamards required.

---

## X-Parity Check (XiXi+1)

### Detects

- Z Errors
- Y Errors

### Safe Logical State

```text
|+L⟩
```

### Circuit

```text
H(data + ancilla)
→ CZ
→ H(data + ancilla)
→ MZ(ancilla)
```

### Equivalent CX Version

```text
H(ancilla)
→ CX(ancilla, data)
→ H(ancilla)
```

### Important Note

Count your Hadamard gates carefully.

An even number of Hadamard operations returns qubits to their original computational basis while converting phase information into measurable bit flips.

---

# Physical Transmon Noise Model

Cycle duration:

```text
t = 0.8 μs
```

---

## 1. T₁ Energy Relaxation

```text
T1 = 20 μs
```

Relaxation probability:

```text
p_relax = 1 - exp(-t/T1)
```

Pauli-twirled approximation:

```text
pX = pY = (1 - exp(-t/T1))/4
```

---

## 2. T₂ Decoherence and Tφ Pure Dephasing

```text
T2 = 30 μs
```

Pure dephasing time:

```text
1/Tφ = 1/T2 - 1/(2T1)
```

Pauli-Z contribution:

```text
pZ =
(1 - exp(-t/T2))/2
-
(1 - exp(-t/T1))/4
```

---

## 3. Residual Nearest-Neighbor Coupling

```text
JZZ = 50 kHz
JXX = 50 kHz
```

Always include the factor:

```text
2π
```

to convert Hz into angular frequency.

### ZZ Coupling

```text
θZZ = 2πJZZt

pZZ = sin²(θZZ/2)
```

### XX Coupling

```text
θXX = 2πJXXt

pXX = sin²(θXX/2)
```

---

# Current Progress

✅ 17-Qubit Architecture (9 Data + 8 Ancilla)

✅ T₁ Relaxation Modeling

✅ T₂ / Tφ Dephasing Modeling

✅ Pauli-Twirled Noise Channels

✅ Residual ZZ Coupling

✅ Residual XX Coupling

✅ Z-Parity Extraction

✅ X-Parity Extraction

✅ Verified Phase Kickback Syndrome Extraction

✅ Multi-Round Syndrome Extraction

✅ Detector Construction

✅ Deterministic Logical Observables

✅ Detector Error Model (DEM) Compilation

✅ 100,000+ Shot Sampling

---

# Next Steps

## 1. Distance-3 Surface Code

Arrange the 9 data qubits into a:

```text
3 × 3
```

lattice and implement:

- 4 Z-Stabilizer Plaquettes
- 4 X-Stabilizer Plaquettes

to detect both bit-flip and phase-flip errors simultaneously.

## 2. Enhanced Noise Modeling

Add:

- Measurement assignment errors
- Crosstalk errors
- Gate-dependent noise
- Non-Pauli pulse-level effects

## 3. Data-Driven Noise Analysis

- Leverage machine learning techniques on syndrome histories to study error patterns and hardware noise behavior.
---

# Tools Used

- Python
- NumPy
- Stim

---

# Author

**Ambati Mohana Sai Vinod**

B.Tech, Electronics and Communication Engineering

### Interests

- Quantum Error Correction
- Fault-Tolerant Quantum Computing
- Superconducting Qubits
- Quantum Hardware Diagnostics
- Quantum Computing Architectures
