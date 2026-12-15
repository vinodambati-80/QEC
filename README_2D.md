# 2D Rotated Surface Code Notes

## 1. Plaquettes & Syndrome Qubits

- **Plaquettes:** A 2D topology used to extract error information without directly measuring the data qubits.
- **Data qubits:** Qubits 0–8 are arranged in a $3\times 3$ grid. Ancilla qubits 9–16 connect to two or four data qubits to extract parity information.
  - **Bulk syndrome qubits (weight 4):** Ancillas Z9, Z10, X13, and X14 connect to four data qubits. They detect errors through interior plaquette checks.
  - **Boundary syndrome qubits (weight 2):** Ancillas Z11, Z12, X15, and X16 connect to two data qubits. They provide checks along the boundaries.
- The X- and Z-type checks overlap across the grid. Their supports are arranged so that every X-check commutes with every Z-check.

## 2. Qubit Allocation & Plaquette Definitions (17 Qubits Total)

### Qubit allocation

- **Data qubits:** 0–8
- **Z-parity ancillas (bit-flip checkers):** 9–12
- **X-parity ancillas (phase-flip checkers):** 13–16

### Plaquette weights

- **Weight 4 (bulk):** Z9, Z10, X13, X14
- **Weight 2 (boundary):** Z11, Z12, X15, X16

### Plaquette connections

**Z-plaquettes**

- Z9: ancilla 9, data qubits [0, 1, 3, 4]
- Z10: ancilla 10, data qubits [4, 5, 7, 8]
- Z11: ancilla 11, data qubits [2, 5]
- Z12: ancilla 12, data qubits [3, 6]

**X-plaquettes**

- X13: ancilla 13, data qubits [1, 2, 4, 5]
- X14: ancilla 14, data qubits [3, 4, 6, 7]
- X15: ancilla 15, data qubits [0, 1]
- X16: ancilla 16, data qubits [7, 8]

## 3. How Bulk & Boundary Checks Work Together

- An X error on any data qubit in the support of Z9, $\{0,1,3,4\}$, anticommutes with Z9 and changes that check's outcome. Similarly, a Z error on a data qubit in the support of X13, $\{1,2,4,5\}$, anticommutes with X13. A Y error can trigger both X- and Z-type checks.
- Boundary checks cover data qubits that are not included in a particular bulk plaquette. For example, X15 checks $\{0,1\}$, giving boundary coverage for qubits 0 and 1.
- The central data qubit 4 belongs to two bulk Z-check supports, Z9 and Z10, and two bulk X-check supports, X13 and X14. Therefore, an X error on qubit 4 can change both Z9 and Z10 outcomes, while a Z error can change both X13 and X14 outcomes.

## 4. Circuit Algorithm & Stim Implementation

1. **Noise synthesis:** Compute physical error probabilities from $T_1$, $T_\phi$, residual ZZ coupling, and residual XX coupling.
2. **Define topology:** Create the z_plaquette, x_plaquette, and grid_edges lists.
3. **Build the circuit:**
   - **a) Initialize:** Reset all 17 qubits to $|0\rangle$ using a single reset instruction on qubits 0 through 16.
   - **b) Insert noise:** Apply the selected single-qubit Pauli channels and two-qubit ZZ/XX correlated faults to the intended data-qubit pairs (0–8).
   - **c) Extract Z parity:** Prepare each Z-check ancilla in $|+\rangle$, apply the scheduled ancilla-data entangling operations implementing the parity interaction, then measure the ancilla in the Z basis. With CZ gates, the ancilla Hadamards implement the required basis changes.
   - **d) Extract X parity:** Prepare each X-check ancilla in $|0\rangle$, apply the scheduled data-ancilla entangling operations implementing the X-parity interaction, then measure the ancilla in the Z basis. The exact Hadamard placement depends on the chosen CZ/CNOT decomposition.
   - **e) Measure ancillas:** Measure all eight ancillas in a fixed, documented order, for example ancillas 9, 10, 11, 12, 13, 14, 15, 16.
   - **f) Store round-1 measurements:** With the measurement order above, the latest eight measurement records are:
     - Records $-8$ through $-5$: Z9, Z10, Z11, Z12.
     - Records $-4$ through $-1$: X13, X14, X15, X16.
   - **g) Round-1 detectors:** Add initial detectors for the four Z checks if the data state was initialized in $|0\rangle^{\otimes 9}$, since their ideal outcomes are deterministic. Do not add equivalent initial X-check detectors for this preparation because the initial X-check outcomes are not individually deterministic.
   - **h) Round-2 detectors:** After a second round with the same eight-measurement order, compare each round-2 syndrome bit (records $-8$ through $-1$) with its corresponding round-1 bit (records $-16$ through $-9$). This gives eight temporal detectors for round 2. Together with the four initial Z-check detectors, the circuit has 12 detector bits through round 2.
     - **Why retain the four initial Z detectors?** They can flag errors that occur before or during the first extraction round. A round-2-only difference does not, by itself, preserve every piece of information about the initial syndrome.
   - **i) Define logical observables:** After the final data-qubit measurement, define the logical operators using the chosen boundary convention:
     - Logical Z: $Z_L=Z_0Z_1Z_2$, the horizontal data-qubit string.
     - Logical X: $X_L=X_0X_3X_6$, the vertical data-qubit string.
     - These representatives overlap on qubit 0 and therefore anticommute, as required for a logical Pauli pair.

> **Implementation check:** The ancilla preparation and Hadamard placement must match the actual parity-measurement circuit. A bare statement such as "H → CZ → H" is incomplete unless it specifies which qubit receives each Hadamard and the direction of the equivalent CNOT.

## 5. Decoding & Hardware Gate Scheduling

### Decoding

The detector output, together with the final data readout and any required boundary information, is supplied to a classical decoder such as minimum-weight perfect matching (MWPM). The decoder estimates the most likely error chain consistent with the observed syndrome. Logical failure is determined by whether the inferred correction differs from the actual error by a nontrivial logical operator.

### Simultaneous gate scheduling

In hardware, X- and Z-check interactions must be scheduled to avoid conflicting operations on shared data qubits and to control hook-error propagation. A four-layer schedule can be constructed by assigning each ancilla-data interaction to a non-conflicting time slot.

The proposed interaction orderings are:

- **Z-check movement:** $0\rightarrow1\rightarrow3\rightarrow4$
- **X-check movement:** $0\rightarrow3\rightarrow1\rightarrow4$

These orderings are schedule templates, not a complete validated schedule by themselves. The full schedule must list every ancilla-data edge in each time step and verify that no qubit participates in two gates in the same step. It should also be checked for hook-error orientation and compatibility between simultaneous X- and Z-check operations.

---

# 6. Physical Noise Architecture & Pauli-Twirled Circuit Channels

This section defines the physical noise processes used to benchmark the 17-qubit rotated surface code under superconducting-transmon hardware conditions.

Continuous-time dynamics are approximated by discrete stochastic Pauli channels where appropriate. Coherent errors are converted using the **Pauli-twirled approximation (PTA)**. Processes that cannot be represented faithfully by a memoryless Pauli channel, such as leakage, cosmic-ray bursts, and TLS telegraph noise, are tracked with per-shot hidden state in the simulator.

> **Modeling convention:** Unless stated otherwise, probabilities below are per relevant gate, idle interval, measurement, or syndrome round. Use seconds for all times and hertz for all frequencies. The symbols $X,Y,Z$ denote Pauli operators.

---

# 6.1 Single-Qubit Control & Decoherence Channels

## 1. X-Rotation Error (X_ERROR)

### Physical cause

Microwave-drive amplitude miscalibration, pulse-duration error, and control-line drift can cause an intended $X$-rotation to over-rotate or under-rotate.

### Included

- Coherent X-axis over- or under-rotation, represented by an effective angle error $\delta\theta_X$.

### Pauli-twirled formula

For a coherent rotation error

$$U_X(\delta\theta_X)=\exp\left(-i\frac{\delta\theta_X}{2}X\right),$$

the Pauli-twirled channel is

$$\mathcal{E}_X(\rho)=(1-p_{X,\mathrm{rot}})\,\rho+p_{X,\mathrm{rot}}\,X\rho X,$$

where

$$\boxed{p_{X,\mathrm{rot}}=\sin^2\left(\frac{\delta\theta_X}{2}\right)}$$

If over- and under-rotation are mutually exclusive outcomes with probabilities $w_{\mathrm{over}}$ and $w_{\mathrm{under}}$, use

$$p_{X,\mathrm{rot}}=w_{\mathrm{over}}\sin^2\left(\frac{\delta\theta_{\mathrm{over}}}{2}\right)+w_{\mathrm{under}}\sin^2\left(\frac{\delta\theta_{\mathrm{under}}}{2}\right),$$

with $w_{\mathrm{over}}+w_{\mathrm{under}}=1$. Do **not** simply add the two sine-squared terms unless they represent sequential independent Pauli-channel events.

### Stim representation

Apply the X_ERROR instruction to qubit $q$ with probability $p_{X,\mathrm{rot}}$.

### Effect

Introduces stochastic bit-flip faults. An X fault anticommutes with Z-type stabilizers and can therefore change their measured syndromes.

---

## 2. Y-Rotation Error (Y_ERROR)

### Physical cause

I/Q gain imbalance, quadrature phase skew, or calibration error can produce an unintended Y-axis rotation component.

### Pauli-twirled formula

For

$$U_Y(\delta\theta_Y)=\exp\left(-i\frac{\delta\theta_Y}{2}Y\right),$$

the Pauli-twirled error probability is

$$\boxed{p_{Y,\mathrm{rot}}=\sin^2\left(\frac{\delta\theta_Y}{2}\right)}$$

For mutually exclusive over- and under-rotation outcomes, use the weighted-average form given for the X-rotation channel, replacing $\delta\theta_X$ with $\delta\theta_Y$.

### Stim representation

Apply the Y_ERROR instruction to qubit $q$ with probability $p_{Y,\mathrm{rot}}$.

### Effect

Introduces stochastic Y faults. Since $Y$ has both X and Z components, it can anticommute with both X-type and Z-type stabilizers, depending on the qubit's stabilizer neighborhood.

---

## 3. Z-Rotation Error (Z_ERROR)

### Physical cause

Unintended phase accumulation can arise from frequency detuning, AC-Stark shifts, flux transients, or imperfect virtual-Z frame updates.

### Pauli-twirled formula

For

$$U_Z(\delta\theta_Z)=\exp\left(-i\frac{\delta\theta_Z}{2}Z\right),$$

the Pauli-twirled error probability is

$$\boxed{p_{Z,\mathrm{rot}}=\sin^2\left(\frac{\delta\theta_Z}{2}\right)}$$

### Stim representation

Apply the Z_ERROR instruction to qubit $q$ with probability $p_{Z,\mathrm{rot}}$.

### Effect

Introduces stochastic phase-flip faults. A Z fault anticommutes with X-type stabilizers and can change their measured syndromes.

---

## 4. Idle T₁/T₂ Decoherence and 1Q Gate Depolarization (PAULI_CHANNEL_1 + DEPOLARIZE1)

### Physical cause

**Idle decoherence**

- Energy relaxation, $|1\rangle\rightarrow|0\rangle$, characterized by $T_1$.
- Pure dephasing, characterized by $T_\phi$.
- Total transverse coherence decay, characterized by $T_2$.

The times are related by

$$\boxed{\frac{1}{T_2}=\frac{1}{2T_1}+\frac{1}{T_\phi}},\qquad T_2\leq 2T_1.$$

### Pauli-twirled idle channel

For an idle interval $t_{\mathrm{idle}}$, define

$$\gamma_1=1-e^{-t_{\mathrm{idle}}/T_1},\qquad \lambda_2=e^{-t_{\mathrm{idle}}/T_2}.$$

The Pauli-twirled approximation to combined amplitude damping and dephasing is

$$\boxed{p_X=p_Y=\frac{1-e^{-t_{\mathrm{idle}}/T_1}}{4}}$$

and

$$\boxed{p_Z=\frac{1-e^{-t_{\mathrm{idle}}/T_2}}{2}-\frac{1-e^{-t_{\mathrm{idle}}/T_1}}{4}}$$

These are the three probabilities supplied to Stim's PAULI_CHANNEL_1. They are non-negative when the physical $T_1,T_2$ relation is satisfied.

### 1Q depolarization

For an additional isotropic single-qubit depolarizing channel with total non-identity probability $p_{1q,\mathrm{dep}}$,

$$\mathcal{E}_{\mathrm{dep},1}(\rho)=(1-p_{1q,\mathrm{dep}})\,\rho+\frac{p_{1q,\mathrm{dep}}}{3}\left(X\rho X+Y\rho Y+Z\rho Z\right).$$

### Stim representation

Apply PAULI_CHANNEL_1 to qubit $q$ with the probabilities $(p_X, p_Y, p_Z)$, and DEPOLARIZE1 to qubit $q$ with probability $p_{1q,\mathrm{dep}}$.

> Apply the idle channel only for the modeled idle duration. Apply gate depolarization only to the qubits and gates for which that calibrated gate-error model is intended. Avoid counting the same physical error contribution twice.

---

# 6.2 Two-Qubit Coupling & Entangling-Gate Channels

## 5. Residual ZZ Coupling (CORRELATED_ERROR)

### Physical cause

Residual longitudinal coupling between neighboring transmons produces a state-dependent frequency shift.

### Coherent interaction and twirled probability

For the interaction

$$U_{ZZ}(t)=\exp\left(-i\frac{\theta_{ZZ}}{2}Z\otimes Z\right),\qquad \theta_{ZZ}=2\pi j_{ZZ}t,$$

the Pauli-twirled channel applies $ZZ$ with probability

$$\boxed{p_{ZZ}=\sin^2\left(\frac{\theta_{ZZ}}{2}\right)=\sin^2(\pi j_{ZZ}t)}$$

Here $j_{ZZ}$ is in hertz and $t$ is in seconds under the stated Hamiltonian convention.

### Stim representation

Apply CORRELATED_ERROR with a Z target on qubit $q_1$ and a Z target on qubit $q_2$, with probability $p_{ZZ}$.

### Effect

Introduces a correlated Z fault on the two neighboring qubits.

---

## 6. Residual XX Coupling (CORRELATED_ERROR)

### Physical cause

Residual transverse coupling can exchange excitations between neighboring transmons. An XX interaction is an effective model for the corresponding coherent two-qubit component.

### Coherent interaction and twirled probability

For

$$U_{XX}(t)=\exp\left(-i\frac{\theta_{XX}}{2}X\otimes X\right),\qquad \theta_{XX}=2\pi j_{XX}t,$$

the Pauli-twirled probability is

$$\boxed{p_{XX}=\sin^2\left(\frac{\theta_{XX}}{2}\right)=\sin^2(\pi j_{XX}t)}$$

### Stim representation

Apply CORRELATED_ERROR with an X target on qubit $q_1$ and an X target on qubit $q_2$, with probability $p_{XX}$.

### Effect

Introduces a correlated X fault on the pair. The XX model should not be treated as a complete microscopic model of excitation exchange unless that approximation is justified for the device and operating point.

---

## 7. Two-Qubit Depolarization (DEPOLARIZE2)

### Physical cause

Residual entangling-gate errors, including control imperfections and decoherence during CZ or other two-qubit operations.

### Channel

For total two-qubit depolarizing probability $p_{2q,\mathrm{dep}}$,

$$\boxed{\mathcal{E}_{\mathrm{dep},2}(\rho)=(1-p_{2q,\mathrm{dep}})\,\rho+\frac{p_{2q,\mathrm{dep}}}{15}\sum_{P\in\mathcal{P}_2\setminus\{II\}}P\rho P}$$

where

$$\mathcal{P}_2=\{I,X,Y,Z\}^{\otimes 2}.$$

Thus, each of the 15 non-identity two-qubit Pauli operators is selected with probability $p_{2q,\mathrm{dep}}/15$.

### Stim representation

Apply DEPOLARIZE2 to qubits $q_1, q_2$ with probability $p_{2q,\mathrm{dep}}$.

---

# 6.3 Boundary SPAM Channels

## 8. State-Preparation Error (X_ERROR after R)

### Physical cause

Residual thermal population, imperfect reset, and preparation-control errors can leave a qubit in $|1\rangle$ when $|0\rangle$ is intended.

### State model

For a ground-state preparation with excited-state population $p_{\mathrm{prep}}$,

$$\boxed{\rho_{\mathrm{init}}=(1-p_{\mathrm{prep}})\,|0\rangle\langle0|+p_{\mathrm{prep}}\,|1\rangle\langle1|}$$

### Stim representation

Reset qubit $q$ with R, then apply X_ERROR to qubit $q$ with probability $p_{\mathrm{prep}}$.

This represents a classical preparation bit-flip model. It does not represent arbitrary coherent preparation errors or residual coherences.

---

## 9. Measurement Assignment Error (MZ with flip probability)

### Physical cause

Readout assignment errors can result from overlapping resonator IQ distributions, imperfect discrimination, and relaxation during readout.

### Symmetric assignment-error model

Let

$$p_{0\rightarrow1}=P(\text{record }1\mid\text{state }0),\qquad p_{1\rightarrow0}=P(\text{record }0\mid\text{state }1).$$

A single Stim measurement-flip probability is appropriate only for a symmetric approximation:

$$\boxed{p_{\mathrm{measure}}=p_{0\rightarrow1}=p_{1\rightarrow0}}$$

If a single average error rate is being reported, it is

$$\boxed{\bar p_{\mathrm{measure}}=\frac{p_{0\rightarrow1}+p_{1\rightarrow0}}{2}}$$

However, using this average as the measurement-flip probability discards the asymmetry between the two assignment directions.

### Stim representation

Measure qubit $q$ in the Z basis with MZ, using flip probability $p_{\mathrm{measure}}$.

The measurement-flip probability changes the recorded classical result; it does not apply a quantum Pauli operation to the post-measurement state.

---

# 6.4 Crosstalk, Spectator, Readout-Dephasing & Flux Channels

## 10. Active Crosstalk (PAULI_CHANNEL_2 or CORRELATED_ERROR)

### Physical cause

Microwave-drive leakage, flux-line coupling, and imperfect isolation can drive or phase-shift neighboring qubits during an operation.

### Pauli-twirled pair-error model

A coherent pairwise Pauli interaction

$$U_{PQ}(t)=\exp\left(-i\frac{\theta_{PQ}}{2}P\otimes Q\right),\qquad \theta_{PQ}=2\pi j_{PQ}t,$$

where $P,Q\in\{X,Y,Z\}$, maps under Pauli twirling to

$$\boxed{p_{PQ,\mathrm{xtalk}}=\sin^2\left(\frac{\theta_{PQ}}{2}\right)=\sin^2(\pi j_{PQ}t)}$$

Use a separate probability for each modeled Pauli pair, such as XX, XY, YX, YY, or ZZ. There is no single universal $p_{XY,\mathrm{xtalk}}$ that describes all possible crosstalk operators.

### Stim representation

For one specific pair fault, apply CORRELATED_ERROR with an X target on qubit $q_1$ and a Y target on qubit $q_2$, with probability $p_{XY,\mathrm{xtalk}}$.

For a general two-qubit Pauli channel, supply the 15 non-identity probabilities in the exact order required by Stim's PAULI_CHANNEL_2 instruction.

---

## 11. Spectator Error (DEPOLARIZE1)

### Physical cause

A nominally idle spectator qubit can experience residual drive, flux transients, or other control disturbances while neighboring qubits undergo gates.

### Channel

For an isotropic spectator depolarizing probability $p_{\mathrm{spec}}$,

$$\boxed{\mathcal{E}_{\mathrm{spec}}(\rho)=(1-p_{\mathrm{spec}})\,\rho+\frac{p_{\mathrm{spec}}}{3}\left(X\rho X+Y\rho Y+Z\rho Z\right)}$$

### Stim representation

Apply DEPOLARIZE1 to the spectator qubit with probability $p_{\mathrm{spec}}$.

Use this only for qubits that are spectators during the relevant operation window.

---

## 12. Measurement-Induced Dephasing (Z_ERROR)

### Physical cause

Readout photons, including photons coupled into neighboring resonators, can cause stochastic phase accumulation on nearby data qubits.

### Exponential coherence-decay model

If the off-diagonal coherence decays as

$$W(t_{\mathrm{meas}})=\exp\left(-\frac{t_{\mathrm{meas}}}{T_{\phi,\mathrm{meas}}}\right),$$

the equivalent Pauli-Z probability is

$$\boxed{p_{\mathrm{meas\_deph}}=\frac{1-W(t_{\mathrm{meas}})}{2}=\frac{1}{2}\left[1-\exp\left(-\frac{t_{\mathrm{meas}}}{T_{\phi,\mathrm{meas}}}\right)\right]}$$

### Stim representation

Apply Z_ERROR to each exposed data qubit with probability $p_{\mathrm{meas\_deph}}$.

Apply this to data qubits exposed to the modeled readout-induced dephasing interval.

---

## 13. Flux-Noise Dephasing During CZ (Z_ERROR)

### Physical cause

Flux-tuned qubits can become more sensitive to low-frequency flux fluctuations while biased away from a flux-insensitive operating point.

### Gaussian quasi-static dephasing model

If the coherence envelope is defined as

$$W(t_{2q})=\exp\left[-\left(\frac{t_{2q}}{T_{\phi,\mathrm{flux}}}\right)^2\right],$$

then the equivalent Pauli-Z probability is

$$\boxed{p_{Z,\mathrm{flux}}=\frac{1-W(t_{2q})}{2}=\frac{1}{2}\left[1-\exp\left(-\left(\frac{t_{2q}}{T_{\phi,\mathrm{flux}}}\right)^2\right)\right]}$$

### Stim representation

Apply Z_ERROR to qubit $q$ with probability $p_{Z,\mathrm{flux}}$.

The Gaussian envelope is a modeling assumption for quasi-static noise. A different measured coherence envelope requires a correspondingly different probability formula.

---

# 6.5 Non-Markovian & Multi-Round Burst Channels

## 14. Leakage and Seepage (Hidden-State Approximation)

### Physical cause

During an entangling operation, population can leave the computational subspace, for example through coupling near the $|11\rangle\leftrightarrow|02\rangle$ transition.

### Leakage-transition probability

For an idealized resonant two-level transition with effective coupling rate $\Omega$,

$$\boxed{p_{\mathrm{leak},2q}=\sin^2\left(\frac{\Omega t_{2q}}{2}\right)}$$

For a detuned two-level model with detuning $\Delta$,

$$\boxed{p_{\mathrm{leak},2q}=\frac{\Omega^2}{\Omega^2+\Delta^2}\sin^2\left(\frac{t_{2q}}{2}\sqrt{\Omega^2+\Delta^2}\right)}$$

The appropriate effective $\Omega$ and $\Delta$ depend on the device Hamiltonian and pulse.

### Seepage / return probability

If the mean residence time in the leaked state is $T_{\mathrm{seep}}$, the probability of returning to the computational subspace during an interval $t_{\mathrm{round}}$ is

$$\boxed{p_{\mathrm{seep}}=1-\exp\left(-\frac{t_{\mathrm{round}}}{T_{\mathrm{seep}}}\right)}$$

Do not set $T_{\mathrm{seep}}=T_1/2$ or use $1-e^{-2t/T_1}$ unless that relation is explicitly justified by the leakage-relaxation model.

### Simulation treatment

Stim's standard qubit model has no leakage level. Track a hidden leakage flag for each qubit (and, if needed, the leaked level) outside the Stim circuit. While leaked, apply the chosen effective rules for corrupted gates, measurements, and subsequent rounds. Clear the flag according to the seepage process. A Pauli approximation alone cannot reproduce leakage dynamics.

---

## 15. Cosmic-Ray / Quasiparticle Burst Events

### Physical cause

A high-energy particle event can generate substrate phonons and quasiparticles, producing spatially correlated disturbances across multiple devices.

### Spatial-temporal burst model

For qubit $q$, define:

- $\Delta t\geq0$: elapsed time since the burst,
- $d_q$: distance from the burst location to qubit $q$,
- $\tau_{\mathrm{qp}}$: quasiparticle recovery time,
- $R_{\mathrm{spread}}$: characteristic spatial spread,
- $p_{\max}$: maximum per-qubit event probability.

One bounded phenomenological model is

$$\boxed{p_{\mathrm{burst}}(q,\Delta t)=\min\left[1,\;p_{\max}\exp\left(-\frac{\Delta t}{\tau_{\mathrm{qp}}}\right)\exp\left(-\frac{d_q^2}{2R_{\mathrm{spread}}^2}\right)\right]}$$

Require $0\leq p_{\max}\leq1$. A cap of 0.75 is not a general physical constant; use it only if it is an explicit modeling choice.

### Simulation treatment

Sample burst events at the shot level. When an event occurs, use the above conditional probability to determine which qubits are affected, then sample the selected fault type(s). The spatial and temporal correlations come from the shared burst event and its hidden state, not from independent per-round probabilities alone.

---

## 16. Time-Correlated Noise (TLS Telegraph Drift)

### Physical cause

A two-level-system (TLS) defect can switch between relatively quiet and noisy configurations, producing temporally correlated noise.

### Two-state Markov model

Let the hidden state be $s\in\{\mathrm{good},\mathrm{bad}\}$. Define:

- $\tau_{\mathrm{good}}$: mean dwell time in the good state,
- $\tau_{\mathrm{bad}}$: mean dwell time in the bad state,
- $\Delta t=t_{\mathrm{round}}$: duration of one syndrome round.

The transition probabilities are

$$\boxed{p_{\mathrm{on}}=P(\mathrm{good}\rightarrow\mathrm{bad})=1-\exp\left(-\frac{\Delta t}{\tau_{\mathrm{good}}}\right)}$$

and

$$\boxed{p_{\mathrm{off}}=P(\mathrm{bad}\rightarrow\mathrm{good})=1-\exp\left(-\frac{\Delta t}{\tau_{\mathrm{bad}}}\right)}$$

The state-transition matrix, with rows and columns ordered as good, bad, is

$$\boxed{\mathbf{T}=\begin{pmatrix}1-p_{\mathrm{on}} & p_{\mathrm{on}}\\ p_{\mathrm{off}} & 1-p_{\mathrm{off}}\end{pmatrix}}$$

While in the bad state, inject an additional Z error with a separately calibrated probability $p_{Z,\mathrm{bad}}$ per relevant round or idle interval:

$$P(Z\text{ fault}\mid s=\mathrm{bad})=p_{Z,\mathrm{bad}}.$$

### Simulation treatment

Maintain a hidden good/bad state for each modeled qubit or defect across syndrome rounds. Update the state using $\mathbf{T}$, then sample the additional fault conditional on the current state. This preserves temporal correlations; independently resampling a fixed Z-error probability every round would not model telegraph noise.

---

# Implementation Notes & Scope

1. **Pauli twirling is an approximation.** It preserves selected Pauli-channel statistics but removes coherent phase relationships and can change logical-error behavior.
2. **Keep channel probabilities distinct.** Rotation, idle decoherence, gate depolarization, crosstalk, and SPAM should be calibrated separately before being composed.
3. **Check probability validity.** Every channel probability must lie in $[0,1]$. For PAULI_CHANNEL_1, $p_X+p_Y+p_Z\leq1$.
4. **Avoid double counting.** If a measured gate infidelity already includes decoherence during the gate, do not add the same decoherence contribution again without separating the contributions.
5. **Stim limitations.** Stim directly supports Pauli channels, depolarization, and measurement flips. Leakage flags, burst events, and persistent TLS states require external shot-level simulation or a suitable extended simulator.
6. **Record conventions.** Document whether each quoted probability is per physical gate, per qubit per idle window, per measurement, or per syndrome round.
