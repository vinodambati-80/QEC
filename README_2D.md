# 2D Rotated Surface Code Architecture & Noise Specification

## 1. Plaquettes & Syndrome Qubits
* **Plaquettes:** A two-dimensional topology used to extract error information without directly measuring the data qubits.
* **Data qubits:** Qubits $0\text{–}8$ are arranged in a $3 \times 3$ grid. Ancilla qubits $9\text{–}16$ connect to two or four data qubits to extract parity information.
  * **Bulk syndrome qubits (weight 4):** Ancillas $Z_9$, $Z_{10}$, $X_{13}$, and $X_{14}$ connect to four data qubits, detecting errors through interior plaquette checks.
  * **Boundary syndrome qubits (weight 2):** Ancillas $Z_{11}$, $Z_{12}$, $X_{15}$, and $X_{16}$ connect to two data qubits, providing checks along the lattice boundaries.
* **Commutativity:** The X- and Z-type checks overlap across the grid such that the support of every X-check commutes with every Z-check.

---

## 2. Qubit Allocation & Plaquette Definitions (17 Qubits Total)

### Qubit Allocation
* **Data qubits:** $0\text{–}8$
* **Z-parity ancillas (bit-flip checkers):** $9\text{–}12$
* **X-parity ancillas (phase-flip checkers):** $13\text{–}16$

### Plaquette Weights & Connections

| Check Type | Ancilla ID | Weight | Region | Connected Data Qubits |
| :--- | :--- | :---: | :--- | :--- |
| **Z-Plaquette** | $Z_9$ (Qubit 9) | 4 | Bulk | $\{0, 1, 3, 4\}$ |
| **Z-Plaquette** | $Z_{10}$ (Qubit 10) | 4 | Bulk | $\{4, 5, 7, 8\}$ |
| **Z-Plaquette** | $Z_{11}$ (Qubit 11) | 2 | Boundary | $\{2, 5\}$ |
| **Z-Plaquette** | $Z_{12}$ (Qubit 12) | 2 | Boundary | $\{3, 6\}$ |
| **X-Plaquette** | $X_{13}$ (Qubit 13) | 4 | Bulk | $\{1, 2, 4, 5\}$ |
| **X-Plaquette** | $X_{14}$ (Qubit 14) | 4 | Bulk | $\{3, 4, 6, 7\}$ |
| **X-Plaquette** | $X_{15}$ (Qubit 15) | 2 | Boundary | $\{0, 1\}$ |
| **X-Plaquette** | $X_{16}$ (Qubit 16) | 2 | Boundary | $\{7, 8\}$ |

---

## 3. Interaction Between Bulk & Boundary Checks
* **Single-qubit error detection:** An $X$ error on any data qubit in the support of $Z_9$ ($\{0, 1, 3, 4\}$) anticommutes with $Z_9$ and flips that check's outcome. Similarly, a $Z$ error on a data qubit in the support of $X_{13}$ ($\{1, 2, 4, 5\}$) anticommutes with $X_{13}$. A $Y$ error triggers both X- and Z-type checks.
* **Boundary coverage:** Boundary checks cover data qubits omitted from adjacent bulk plaquettes. For example, $X_{15}$ checks $\{0, 1\}$, providing boundary phase-flip coverage for qubits $0$ and $1$.
* **Central qubit degeneracy:** The central data qubit $4$ belongs to two bulk Z-check supports ($Z_9$ and $Z_{10}$) and two bulk X-check supports ($X_{13}$ and $X_{14}$). Consequently, an $X$ error on qubit $4$ flips both $Z_9$ and $Z_{10}$, while a $Z$ error flips both $X_{13}$ and $X_{14}$.

---

## 4. Circuit Execution & Syndrome Extraction Protocol
1. **Noise synthesis:** Compute physical error probabilities from $T_1$, $T_\phi$, residual $ZZ$ coupling, and residual $XX$ coupling.
2. **Topology definition:** Define the Z-plaquette lists, X-plaquette lists, and underlying grid edges.
3. **Circuit construction:**
   * **Initialization:** Reset all 17 qubits to the computational ground state $|0\rangle$.
   * **Noise injection:** Apply the selected single-qubit Pauli channels and two-qubit $ZZ$/$XX$ correlated faults to the intended data-qubit pairs ($0\text{–}8$).
   * **Z-parity extraction:** Prepare each Z-check ancilla in $|+\rangle$, apply the scheduled ancilla–data entangling operations implementing the parity interaction, and measure the ancilla in the Z basis. When using controlled-Z (CZ) gates, Hadamard gates on the ancillas implement the required basis transformations.
   * **X-parity extraction:** Prepare each X-check ancilla in $|0\rangle$, apply the scheduled data–ancilla entangling operations implementing the X-parity interaction, and measure the ancilla in the Z basis. Exact Hadamard placement depends on the chosen CZ or CNOT gate decomposition.
   * **Ancilla measurement:** Measure all eight ancillas in a fixed, documented order ($Z_9, Z_{10}, Z_{11}, Z_{12}, X_{13}, X_{14}, X_{15}, X_{16}$).
   * **Round-1 measurement storage:** Store the eight syndrome bits in order: records 1–4 correspond to $Z_9\text{–}Z_{12}$, and records 5–8 correspond to $X_{13}\text{–}X_{16}$.
   * **Round-1 detectors:** Establish initial detectors for the four Z checks when the data register is initialized in $|0\rangle^{\otimes 9}$, as their ideal outcomes are deterministic. Do not assign initial X-check detectors for this state preparation, as their initial outcomes are non-deterministic.
   * **Round-2 temporal detectors:** Following a second extraction round using the identical measurement order, compare each round-2 syndrome bit against its corresponding round-1 bit. This yields eight temporal detectors for round 2. Combined with the four initial Z-check detectors, the circuit tracks 12 detector bits through round 2.
     * *Retention rationale:* Retaining the four initial Z detectors flags errors occurring before or during the first extraction round; a round-2-only difference does not preserve complete information regarding the initial syndrome.
   * **Logical observables:** Following final data-qubit readout, define the logical Pauli operators according to the boundary convention:
     * **Logical Z:** $Z_L = Z_0 Z_1 Z_2$ (horizontal data-qubit chain)
     * **Logical X:** $X_L = X_0 X_3 X_6$ (vertical data-qubit chain)
     * Because these representatives overlap at data qubit $0$, they anticommute as required for a valid logical Pauli pair.

> **Implementation Verification:** Ancilla preparation and Hadamard placement must strictly match the physical parity-measurement circuit. A high-level sequence such as $H \rightarrow \text{CZ} \rightarrow H$ is incomplete unless it specifies the target qubits for each Hadamard and the control-target orientation of the equivalent CNOT gate.

---

## 5. Decoding & Hardware Gate Scheduling

### Decoding
Detector outcomes, final data-qubit readouts, and boundary conditions are passed to a classical decoder such as Minimum-Weight Perfect Matching (MWPM). The decoder infers the most probable error chain consistent with the observed syndrome. A logical failure occurs if the inferred correction differs from the actual physical error by a nontrivial logical operator.

### Simultaneous Gate Scheduling
In physical hardware, X- and Z-check interactions must be scheduled to prevent gate collisions on shared data qubits and to suppress hook-error propagation. A four-layer schedule is constructed by assigning each ancilla–data interaction to a non-conflicting time step.

* **Z-check interaction ordering:** $0 \rightarrow 1 \rightarrow 3 \rightarrow 4$
* **X-check interaction ordering:** $0 \rightarrow 3 \rightarrow 1 \rightarrow 4$

These orderings serve as schedule templates rather than complete validated schedules. A complete hardware schedule must explicitly enumerate every ancilla–data edge per time step, verify that no qubit participates in multiple gates simultaneously, and validate hook-error orientation alongside simultaneous X/Z check compatibility.

---

## 6. Physical Noise Architecture & Pauli-Twirled Circuit Channels

This section defines the physical noise models used to benchmark the 17-qubit rotated surface code under superconducting-transmon operating conditions. Continuous-time error dynamics are approximated by discrete stochastic Pauli channels where valid, converting coherent errors via the **Pauli-Twirled Approximation (PTA)**. Non-Markovian processes that cannot be represented by memoryless Pauli channels—such as leakage, cosmic-ray bursts, and two-level-system (TLS) telegraph noise—are tracked via per-shot hidden states.

> **Modeling Convention:** Unless stated otherwise, error probabilities are defined per relevant gate, idle interval, measurement, or syndrome round. All times are expressed in seconds ($\text{s}$) and frequencies in hertz ($\text{Hz}$). The symbols $X, Y, Z$ denote standard single-qubit Pauli operators.

---

### 6.1 Single-Qubit Control & Decoherence Channels

#### 1. X-Rotation Error
* **Physical cause:** Microwave-drive amplitude miscalibration, pulse-duration inaccuracies, and control-line drift causing coherent over- or under-rotation by an effective angle error $\delta\theta_X$.
* **Pauli-twirled channel:** For a coherent unitary error $U_X(\delta\theta_X) = \exp\!\left(-i\frac{\delta\theta_X}{2}X\right)$, the Pauli-twirled channel is:
  $$\mathcal{E}_X(\rho) = (1 - p_{X,\mathrm{rot}})\rho + p_{X,\mathrm{rot}}X\rho X$$
  $$p_{X,\mathrm{rot}} = \sin^2\!\left(\frac{\delta\theta_X}{2}\right)$$
  If over-rotation and under-rotation occur as mutually exclusive events with probabilities $w_{\mathrm{over}}$ and $w_{\mathrm{under}}$ (where $w_{\mathrm{over}} + w_{\mathrm{under}} = 1$), the effective probability is the weighted average:
  $$p_{X,\mathrm{rot}} = w_{\mathrm{over}}\sin^2\!\left(\frac{\delta\theta_{\mathrm{over}}}{2}\right) + w_{\mathrm{under}}\sin^2\!\left(\frac{\delta\theta_{\mathrm{under}}}{2}\right)$$
* **Syndrome effect:** Introduces stochastic bit-flip ($X$) faults that anticommute with Z-type stabilizers.

#### 2. Y-Rotation Error
* **Physical cause:** In-phase/quadrature (I/Q) gain imbalance, quadrature phase skew, or calibration drift producing an unintended Y-axis rotation component $\delta\theta_Y$.
* **Pauli-twirled channel:** For $U_Y(\delta\theta_Y) = \exp\!\left(-i\frac{\delta\theta_Y}{2}Y\right)$, the error probability is:
  $$p_{Y,\mathrm{rot}} = \sin^2\!\left(\frac{\delta\theta_Y}{2}\right)$$
  For mutually exclusive over- and under-rotation outcomes, apply the weighted-average formulation defined for X-rotations with $\delta\theta_Y$.
* **Syndrome effect:** Introduces stochastic $Y$ faults that anticommute with both X- and Z-type stabilizers.

#### 3. Z-Rotation Error
* **Physical cause:** Unintended phase accumulation from qubit frequency detuning, AC-Stark shifts, flux transients, or imperfect virtual-Z frame updates.
