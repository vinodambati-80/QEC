\# 1. Plaquettes \& Syndrome Qubits



\- \*\*Plaquettes:\*\* A 2D topology used to extract errors without directly measuring the data qubits.



\- \*\*Data qubits (0–8)\*\* are arranged in a 3×3 grid, where ancilla qubits (9–16) connect to 2 or 4 data qubits to extract parity information:



&#x20; - \*\*Bulk Syndrome Qubits (4-weight):\*\*

&#x20;   Ancillas connected to 4 data qubits (\*\*Z9, Z10, X13, X14\*\*). They catch errors occurring within the interior of the grid.



&#x20; - \*\*Boundary Syndrome Qubits (2-weight):\*\*

&#x20;   Ancillas connected to 2 data qubits (\*\*Z11, Z12, X15, X16\*\*). They catch errors occurring along the outer edges of the grid.



\- Both types overlap across the grid to eliminate blind spots along the perimeter.



\---



\# 2. Qubit Allocation \& Plaquette Definitions (17 Qubits Total)



\## Qubit Allocation



\- \*\*Data Qubits:\*\* 0, 1, 2, 3, 4, 5, 6, 7, 8

\- \*\*Z-Parity Ancillas (Bit-Flip Checkers):\*\* 9, 10, 11, 12

\- \*\*X-Parity Ancillas (Phase-Flip Checkers):\*\* 13, 14, 15, 16



\## Weights



\- \*\*4-Weight (Bulk):\*\* Z9, Z10, X13, X14

\- \*\*2-Weight (Boundary):\*\* Z11, Z12, X15, X16



\## Plaquette Connections



\### Z-Plaquettes



\- Z9 → 9, \[0, 1, 3, 4]

\- Z10 → 10, \[4, 5, 7, 8]

\- Z11 → 11, \[2, 5]

\- Z12 → 12, \[3, 6]



\### X-Plaquettes



\- X13 → 13, \[1, 2, 4, 5]

\- X14 → 14, \[3, 4, 6, 7]

\- X15 → 15, \[0, 1]

\- X16 → 16, \[7, 8]



\---



\# 3. How Bulk \& Boundary Checks Work Together



\- Because the plaquettes overlap, a bit-flip (\*\*X\*\*) on {0,1,3,4} causes a parity change detected by the 4-weight Z-checker \*\*Z9\*\*.



\- Similarly, a phase-flip (\*\*Z\*\*) on {1,2,4,5} is detected by the 4-weight X-checker \*\*X13\*\*.



\- A \*\*Y error\*\* triggers both X- and Z-type stabilizers since:



\\\[

Y = iXZ

\\]



\- However, weight-4 \*\*X13\*\* cannot reach corner qubit \*\*0\*\* (and \*\*Z9\*\* cannot reach qubit \*\*2\*\*).



\- Therefore, boundary syndrome qubits such as:



\\\[

X15 \\rightarrow \\{0,1\\}

\\]



are required to cover edge and corner qubits while overlapping with bulk checkers.



\## Center Qubit (4)



Because qubit \*\*4\*\* sits at the center of the grid:



\### Phase-Flip Detection



A \*\*Z error\*\* on qubit 4 is simultaneously detected by:



\- X13

\- X14



\### Bit-Flip Detection



An \*\*X error\*\* on qubit 4 is simultaneously detected by:



\- Z9

\- Z10



This makes qubit 4 the most redundantly protected qubit in the layout.



\---



\# 4. Circuit Algorithm \& Stim Implementation



\## 1. Noise Synthesis



Compute physical error probabilities from:



\- \\(T\_1\\) relaxation

\- \\(T\_\\phi\\) dephasing

\- Residual \\(ZZ\\)-coupling

\- Residual \\(XX\\)-coupling



\---



\## 2. Define Topology



Create:



```python

z\_plaquette

x\_plaquette

grid\_edges

```



which define stabilizer connectivity and nearest-neighbor interactions.



\---



\## 3. Build the Circuit



\### a) Initialize



Reset all 17 qubits into:



\\\[

|0\\rangle

\\]



```python

R range(17)

```



\---



\### b) Insert Noise



Apply:



\- Single-qubit Pauli noise

\- Residual ZZ coupling

\- Residual XX coupling

\- Crosstalk errors



to the data qubits (0–8).



\---



\### c) Connect Z-Ancillas



Apply:



```text

H → CZ → H

```



between:



\- Ancillas 9–12

\- Their associated Z-plaquette data qubits



to measure Z stabilizers.



\---



\### d) Connect X-Ancillas



Apply:



```text

H → CZ → H

```



between:



\- Data qubits 0–8

\- X-ancillas 13–16



to measure X stabilizers.



\---



\### e) Measure Ancillas



Measure all syndrome qubits:



```python

MZ range(9,17)

```



\---



\### f) Store Round-1 Measurements



Stim stores ancilla measurements in the measurement record (`rec`).



| rec index | Syndrome |

|------------|-----------|

| -8 | Z9 |

| -7 | Z10 |

| -6 | Z11 |

| -5 | Z12 |

| -4 | X13 |

| -3 | X14 |

| -2 | X15 |

| -1 | X16 |



\---



\### g) Round-1 Detectors



Attach detectors only to:



\- Z9

\- Z10

\- Z11

\- Z12



Round-1 X-checks are omitted because the initialized state:



\\\[

|0\\rangle

\\]



has undefined X parity.



\---



\### h) Round-2 Detectors (12 Total)



Repeat a second syndrome extraction round.



Construct detector events by XORing:



```text

Round-2 measurements

```



with



```text

Round-1 measurements

```



Specifically:



```text

rec\[-8 ... -1]

```



against



```text

rec\[-16 ... -9]

```



This produces:



\- 4 detector bits from Round 1

\- 8 detector bits from Round 2



for a total of:



```text

12 detector bits

```



\### Advantage



Keeping the Round-1 Z detectors captures first-round faults that would otherwise disappear:



```text

1 XOR 1 = 0

```



while Round-2 detectors reveal newly generated faults.



\---



\### i) Define Logical Observables



Measure all data qubits:



```python

MZ range(9)

```



and define logical operators.



\#### Logical Z



Horizontal string:



```text

0 → 1 → 2

```



connecting:



```text

Z12 ↔ Z11

```



\---



\#### Logical X



Vertical string:



```text

0 → 3 → 6

```



connecting:



```text

X15 ↔ X16

```



\---



\# 5. Decoding \& Hardware Gate Scheduling



\## Decoding



The detector output:



```text

12 detector bits

```



(optionally augmented with final data measurements)



is supplied to a classical decoder such as:



\- MWPM (Minimum Weight Perfect Matching)

\- PyMatching



to infer and correct probable physical error chains.



\---



\## Simultaneous Gate Scheduling



In physical hardware, X- and Z-stabilizer checks cannot apply gates on the same data qubit during the same scheduling step without creating collisions and hook errors.



Instead, the checks are interleaved using orthogonal schedules.



\### Z-Stabilizer Schedule



```text

0 → 1 → 3 → 4

```



\---



\### X-Stabilizer Schedule



```text

0 → 3 → 1 → 4

```



These orthogonal schedules allow both stabilizer types to execute safely while minimizing correlated hook-error propagation.



\# 6. Physical Noise Architecture \& Pauli-Twirled Circuit Channels



This section defines the physical noise processes used to benchmark the 17-qubit rotated surface code under superconducting-transmon hardware conditions.



Continuous-time dynamics are approximated by discrete stochastic Pauli channels where appropriate. Coherent errors are converted using the \*\*Pauli-twirled approximation (PTA)\*\*. Processes that cannot be represented faithfully by a memoryless Pauli channel, such as leakage, cosmic-ray bursts, and TLS telegraph noise, are tracked with per-shot hidden state in the simulator.



> \*\*Modeling convention:\*\* Unless stated otherwise, probabilities below are per relevant gate, idle interval, measurement, or syndrome round. Use seconds for all times and hertz for all frequencies. The symbols \\(X,Y,Z\\) denote Pauli operators.



\---



\# 6.1 Single-Qubit Control \& Decoherence Channels



\## 1. X-Rotation Error (`X\_ERROR`)



\### Physical cause

Microwave-drive amplitude miscalibration, pulse-duration error, and control-line drift can cause an intended \\(X\\)-rotation to over-rotate or under-rotate.



\### Included

\- Coherent X-axis over- or under-rotation, represented by an effective angle error \\(\\delta\\theta\_X\\).



\### Pauli-twirled formula



For a coherent rotation error

\\\[

U\_X(\\delta\\theta\_X)=\\exp\\!\\left(-i\\frac{\\delta\\theta\_X}{2}X\\right),

\\]

the Pauli-twirled channel is

\\\[

\\mathcal{E}\_X(\\rho)

=(1-p\_{X,\\mathrm{rot}})\\rho

+p\_{X,\\mathrm{rot}}X\\rho X,

\\]

where

\\\[

\\boxed{p\_{X,\\mathrm{rot}}=

\\sin^2\\!\\left(\\frac{\\delta\\theta\_X}{2}\\right).}

\\]



If over- and under-rotation are mutually exclusive outcomes with probabilities \\(w\_{\\mathrm{over}}\\) and \\(w\_{\\mathrm{under}}\\), use

\\\[

p\_{X,\\mathrm{rot}}

=w\_{\\mathrm{over}}\\sin^2\\!\\left(\\frac{\\delta\\theta\_{\\mathrm{over}}}{2}\\right)

+w\_{\\mathrm{under}}\\sin^2\\!\\left(\\frac{\\delta\\theta\_{\\mathrm{under}}}{2}\\right),

\\]

with \\(w\_{\\mathrm{over}}+w\_{\\mathrm{under}}=1\\). Do \*\*not\*\* simply add the two sine-squared terms unless they represent sequential independent Pauli-channel events.



\### Stim representation

```python

circuit.append("X\_ERROR", \[q], p\_x\_rot)

```



\### Effect

Introduces stochastic bit-flip faults. An X fault anticommutes with Z-type stabilizers and can therefore change their measured syndromes.



\---



\## 2. Y-Rotation Error (`Y\_ERROR`)



\### Physical cause

I/Q gain imbalance, quadrature phase skew, or calibration error can produce an unintended Y-axis rotation component.



\### Pauli-twirled formula



For

\\\[

U\_Y(\\delta\\theta\_Y)=\\exp\\!\\left(-i\\frac{\\delta\\theta\_Y}{2}Y\\right),

\\]

the Pauli-twirled error probability is

\\\[

\\boxed{p\_{Y,\\mathrm{rot}}=

\\sin^2\\!\\left(\\frac{\\delta\\theta\_Y}{2}\\right).}

\\]



For mutually exclusive over- and under-rotation outcomes, use the weighted-average form given for the X-rotation channel, replacing \\(\\delta\\theta\_X\\) with \\(\\delta\\theta\_Y\\).



\### Stim representation

```python

circuit.append("Y\_ERROR", \[q], p\_y\_rot)

```



\### Effect

Introduces stochastic Y faults. Since \\(Y\\) has both X and Z components, it can anticommute with both X-type and Z-type stabilizers, depending on the qubit's stabilizer neighborhood.



\---



\## 3. Z-Rotation Error (`Z\_ERROR`)



\### Physical cause

Unintended phase accumulation can arise from frequency detuning, AC-Stark shifts, flux transients, or imperfect virtual-Z frame updates.



\### Pauli-twirled formula



For

\\\[

U\_Z(\\delta\\theta\_Z)=\\exp\\!\\left(-i\\frac{\\delta\\theta\_Z}{2}Z\\right),

\\]

the Pauli-twirled error probability is

\\\[

\\boxed{p\_{Z,\\mathrm{rot}}=

\\sin^2\\!\\left(\\frac{\\delta\\theta\_Z}{2}\\right).}

\\]



\### Stim representation

```python

circuit.append("Z\_ERROR", \[q], p\_z\_rot)

```



\### Effect

Introduces stochastic phase-flip faults. A Z fault anticommutes with X-type stabilizers and can change their measured syndromes.



\---



\## 4. Idle T₁/T₂ Decoherence and 1Q Gate Depolarization

(`PAULI\_CHANNEL\_1` + `DEPOLARIZE1`)



\### Physical cause



\*\*Idle decoherence\*\*

\- Energy relaxation, \\(|1\\rangle\\rightarrow|0\\rangle\\), characterized by \\(T\_1\\).

\- Pure dephasing, characterized by \\(T\_\\phi\\).

\- Total transverse coherence decay, characterized by \\(T\_2\\).



The times are related by

\\\[

\\boxed{\\frac{1}{T\_2}=\\frac{1}{2T\_1}+\\frac{1}{T\_\\phi}},

\\qquad T\_2\\leq 2T\_1.

\\]



\### Pauli-twirled idle channel



For an idle interval \\(t\_{\\mathrm{idle}}\\), define

\\\[

\\gamma\_1=1-e^{-t\_{\\mathrm{idle}}/T\_1},

\\qquad

\\lambda\_2=e^{-t\_{\\mathrm{idle}}/T\_2}.

\\]



The Pauli-twirled approximation to combined amplitude damping and dephasing is

\\\[

\\boxed{p\_X=p\_Y=\\frac{1-e^{-t\_{\\mathrm{idle}}/T\_1}}{4}}

\\]

and

\\\[

\\boxed{p\_Z=

\\frac{1-e^{-t\_{\\mathrm{idle}}/T\_2}}{2}

\-\\frac{1-e^{-t\_{\\mathrm{idle}}/T\_1}}{4}.}

\\]



These are the three probabilities supplied to Stim's `PAULI\_CHANNEL\_1`. They are non-negative when the physical \\(T\_1,T\_2\\) relation is satisfied.



\### 1Q depolarization



For an additional isotropic single-qubit depolarizing channel with total non-identity probability \\(p\_{1q,\\mathrm{dep}}\\),

\\\[

\\mathcal{E}\_{\\mathrm{dep},1}(\\rho)

=(1-p\_{1q,\\mathrm{dep}})\\rho

+\\frac{p\_{1q,\\mathrm{dep}}}{3}

\\left(X\\rho X+Y\\rho Y+Z\\rho Z\\right).

\\]



\### Stim representation

```python

circuit.append("PAULI\_CHANNEL\_1", \[q], \[p\_x, p\_y, p\_z])

circuit.append("DEPOLARIZE1", \[q], p\_1q\_dep)

```



> Apply the idle channel only for the modeled idle duration. Apply gate depolarization only to the qubits and gates for which that calibrated gate-error model is intended. Avoid counting the same physical error contribution twice.



\---



\# 6.2 Two-Qubit Coupling \& Entangling-Gate Channels



\## 5. Residual ZZ Coupling (`CORRELATED\_ERROR`)



\### Physical cause

Residual longitudinal coupling between neighboring transmons produces a state-dependent frequency shift.



\### Coherent interaction and twirled probability



For the interaction

\\\[

U\_{ZZ}(t)=\\exp\\!\\left(-i\\frac{\\theta\_{ZZ}}{2}Z\\otimes Z\\right),

\\qquad

\\theta\_{ZZ}=2\\pi j\_{ZZ}t,

\\]

the Pauli-twirled channel applies \\(ZZ\\) with probability

\\\[

\\boxed{p\_{ZZ}=\\sin^2\\!\\left(\\frac{\\theta\_{ZZ}}{2}\\right)

=\\sin^2(\\pi j\_{ZZ}t).}

\\]



Here \\(j\_{ZZ}\\) is in hertz and \\(t\\) is in seconds under the stated Hamiltonian convention.



\### Stim representation

```python

circuit.append("CORRELATED\_ERROR", \[stim.target\_z(q1), stim.target\_z(q2)], p\_zz)

```



\### Effect

Introduces a correlated Z fault on the two neighboring qubits.



\---



\## 6. Residual XX Coupling (`CORRELATED\_ERROR`)



\### Physical cause

Residual transverse coupling can exchange excitations between neighboring transmons. An XX interaction is an effective model for the corresponding coherent two-qubit component.



\### Coherent interaction and twirled probability



For

\\\[

U\_{XX}(t)=\\exp\\!\\left(-i\\frac{\\theta\_{XX}}{2}X\\otimes X\\right),

\\qquad

\\theta\_{XX}=2\\pi j\_{XX}t,

\\]

the Pauli-twirled probability is

\\\[

\\boxed{p\_{XX}=\\sin^2\\!\\left(\\frac{\\theta\_{XX}}{2}\\right)

=\\sin^2(\\pi j\_{XX}t).}

\\]



\### Stim representation

```python

circuit.append("CORRELATED\_ERROR", \[stim.target\_x(q1), stim.target\_x(q2)], p\_xx)

```



\### Effect

Introduces a correlated X fault on the pair. The XX model should not be treated as a complete microscopic model of excitation exchange unless that approximation is justified for the device and operating point.



\---



\## 7. Two-Qubit Depolarization (`DEPOLARIZE2`)



\### Physical cause

Residual entangling-gate errors, including control imperfections and decoherence during CZ or other two-qubit operations.



\### Channel



For total two-qubit depolarizing probability \\(p\_{2q,\\mathrm{dep}}\\),

\\\[

\\boxed{

\\mathcal{E}\_{\\mathrm{dep},2}(\\rho)

=(1-p\_{2q,\\mathrm{dep}})\\rho

+\\frac{p\_{2q,\\mathrm{dep}}}{15}

\\sum\_{P\\in\\mathcal{P}\_2\\setminus\\{II\\}}P\\rho P,

}

\\]

where

\\\[

\\mathcal{P}\_2=\\{I,X,Y,Z\\}^{\\otimes 2}.

\\]



Thus, each of the 15 non-identity two-qubit Pauli operators is selected with probability \\(p\_{2q,\\mathrm{dep}}/15\\).



\### Stim representation

```python

circuit.append("DEPOLARIZE2", \[q1, q2], p\_2q\_dep)

```



\---



\# 6.3 Boundary SPAM Channels



\## 8. State-Preparation Error (`X\_ERROR` after `R`)



\### Physical cause

Residual thermal population, imperfect reset, and preparation-control errors can leave a qubit in \\(|1\\rangle\\) when \\(|0\\rangle\\) is intended.



\### State model



For a ground-state preparation with excited-state population \\(p\_{\\mathrm{prep}}\\),

\\\[

\\boxed{

\\rho\_{\\mathrm{init}}

=(1-p\_{\\mathrm{prep}})|0\\rangle\\langle0|

+p\_{\\mathrm{prep}}|1\\rangle\\langle1|.

}

\\]



\### Stim representation

```python

circuit.append("R", \[q])

circuit.append("X\_ERROR", \[q], p\_prep)

```



This represents a classical preparation bit-flip model. It does not represent arbitrary coherent preparation errors or residual coherences.



\---



\## 9. Measurement Assignment Error (`MZ(p\_measure)`)



\### Physical cause

Readout assignment errors can result from overlapping resonator IQ distributions, imperfect discrimination, and relaxation during readout.



\### Symmetric assignment-error model



Let

\\\[

p\_{0\\rightarrow1}=P(\\text{record }1\\mid\\text{state }0),

\\qquad

p\_{1\\rightarrow0}=P(\\text{record }0\\mid\\text{state }1).

\\]



A single Stim measurement-flip probability is appropriate only for a symmetric approximation:

\\\[

\\boxed{

p\_{\\mathrm{measure}}

=p\_{0\\rightarrow1}=p\_{1\\rightarrow0}.

}

\\]



If a single average error rate is being reported, it is

\\\[

\\boxed{

\\bar p\_{\\mathrm{measure}}

=\\frac{p\_{0\\rightarrow1}+p\_{1\\rightarrow0}}{2}.

}

\\]

However, using this average in `MZ(p)` discards the asymmetry between the two assignment directions.



\### Stim representation

```python

circuit.append("MZ", \[q], p\_measure)

```



The measurement-flip probability changes the recorded classical result; it does not apply a quantum Pauli operation to the post-measurement state.



\---



\# 6.4 Crosstalk, Spectator, Readout-Dephasing \& Flux Channels



\## 10. Active Crosstalk (`PAULI\_CHANNEL\_2` or `CORRELATED\_ERROR`)



\### Physical cause

Microwave-drive leakage, flux-line coupling, and imperfect isolation can drive or phase-shift neighboring qubits during an operation.



\### Pauli-twirled pair-error model



A coherent pairwise Pauli interaction

\\\[

U\_{PQ}(t)=

\\exp\\!\\left(-i\\frac{\\theta\_{PQ}}{2}P\\otimes Q\\right),

\\qquad

\\theta\_{PQ}=2\\pi j\_{PQ}t,

\\]

where \\(P,Q\\in\\{X,Y,Z\\}\\), maps under Pauli twirling to

\\\[

\\boxed{

p\_{PQ,\\mathrm{xtalk}}

=\\sin^2\\!\\left(\\frac{\\theta\_{PQ}}{2}\\right)

=\\sin^2(\\pi j\_{PQ}t).

}

\\]



Use a separate probability for each modeled Pauli pair, such as XX, XY, YX, YY, or ZZ. There is no single universal \\(p\_{XY,\\mathrm{xtalk}}\\) that describes all possible crosstalk operators.



\### Stim representation

For one specific pair fault:

```python

circuit.append(

&#x20;   "CORRELATED\_ERROR",

&#x20;   \[stim.target\_x(q1), stim.target\_y(q2)],

&#x20;   p\_xy\_xtalk

)

```



For a general two-qubit Pauli channel, supply the 15 non-identity probabilities in the exact order required by Stim's `PAULI\_CHANNEL\_2` instruction.



\---



\## 11. Spectator Error (`DEPOLARIZE1`)



\### Physical cause

A nominally idle spectator qubit can experience residual drive, flux transients, or other control disturbances while neighboring qubits undergo gates.



\### Channel



For an isotropic spectator depolarizing probability \\(p\_{\\mathrm{spec}}\\),

\\\[

\\boxed{

\\mathcal{E}\_{\\mathrm{spec}}(\\rho)

=(1-p\_{\\mathrm{spec}})\\rho

+\\frac{p\_{\\mathrm{spec}}}{3}

\\left(X\\rho X+Y\\rho Y+Z\\rho Z\\right).

}

\\]



\### Stim representation

```python

circuit.append("DEPOLARIZE1", \[q\_spectator], p\_spec)

```



Use this only for qubits that are spectators during the relevant operation window.



\---



\## 12. Measurement-Induced Dephasing (`Z\_ERROR`)



\### Physical cause

Readout photons, including photons coupled into neighboring resonators, can cause stochastic phase accumulation on nearby data qubits.



\### Exponential coherence-decay model



If the off-diagonal coherence decays as

\\\[

W(t\_{\\mathrm{meas}})

=\\exp\\!\\left(-\\frac{t\_{\\mathrm{meas}}}{T\_{\\phi,\\mathrm{meas}}}\\right),

\\]

the equivalent Pauli-Z probability is

\\\[

\\boxed{

p\_{\\mathrm{meas\\\_deph}}

=\\frac{1-W(t\_{\\mathrm{meas}})}{2}

=\\frac{1}{2}\\left\[

1-\\exp\\!\\left(-\\frac{t\_{\\mathrm{meas}}}{T\_{\\phi,\\mathrm{meas}}}\\right)

\\right].

}

\\]



\### Stim representation

```python

circuit.append("Z\_ERROR", \[q\_data], p\_meas\_deph)

```



Apply this to data qubits exposed to the modeled readout-induced dephasing interval.



\---



\## 13. Flux-Noise Dephasing During CZ (`Z\_ERROR`)



\### Physical cause

Flux-tuned qubits can become more sensitive to low-frequency flux fluctuations while biased away from a flux-insensitive operating point.



\### Gaussian quasi-static dephasing model



If the coherence envelope is defined as

\\\[

W(t\_{2q})=

\\exp\\!\\left\[-\\left(\\frac{t\_{2q}}{T\_{\\phi,\\mathrm{flux}}}\\right)^2\\right],

\\]

then the equivalent Pauli-Z probability is

\\\[

\\boxed{

p\_{Z,\\mathrm{flux}}

=\\frac{1-W(t\_{2q})}{2}

=\\frac{1}{2}\\left\[

1-\\exp\\!\\left(-\\left(\\frac{t\_{2q}}{T\_{\\phi,\\mathrm{flux}}}\\right)^2\\right)

\\right].

}

\\]



\### Stim representation

```python

circuit.append("Z\_ERROR", \[q], p\_z\_flux)

```



The Gaussian envelope is a modeling assumption for quasi-static noise. A different measured coherence envelope requires a correspondingly different probability formula.



\---



\# 6.5 Non-Markovian \& Multi-Round Burst Channels



\## 14. Leakage and Seepage (Hidden-State Approximation)



\### Physical cause

During an entangling operation, population can leave the computational subspace, for example through coupling near the \\(|11\\rangle\\leftrightarrow|02\\rangle\\) transition.



\### Leakage-transition probability



For an idealized resonant two-level transition with effective coupling rate \\(\\Omega\\),

\\\[

\\boxed{

p\_{\\mathrm{leak},2q}

=\\sin^2\\!\\left(\\frac{\\Omega t\_{2q}}{2}\\right).

}

\\]



For a detuned two-level model with detuning \\(\\Delta\\),

\\\[

\\boxed{

p\_{\\mathrm{leak},2q}

=\\frac{\\Omega^2}{\\Omega^2+\\Delta^2}

\\sin^2\\!\\left(

\\frac{t\_{2q}}{2}\\sqrt{\\Omega^2+\\Delta^2}

\\right).

}

\\]



The appropriate effective \\(\\Omega\\) and \\(\\Delta\\) depend on the device Hamiltonian and pulse.



\### Seepage / return probability



If the mean residence time in the leaked state is \\(T\_{\\mathrm{seep}}\\), the probability of returning to the computational subspace during an interval \\(t\_{\\mathrm{round}}\\) is

\\\[

\\boxed{

p\_{\\mathrm{seep}}

=1-\\exp\\!\\left(-\\frac{t\_{\\mathrm{round}}}{T\_{\\mathrm{seep}}}\\right).

}

\\]



Do not set \\(T\_{\\mathrm{seep}}=T\_1/2\\) or use \\(1-e^{-2t/T\_1}\\) unless that relation is explicitly justified by the leakage-relaxation model.



\### Simulation treatment

Stim's standard qubit model has no leakage level. Track a hidden leakage flag for each qubit (and, if needed, the leaked level) outside the Stim circuit. While leaked, apply the chosen effective rules for corrupted gates, measurements, and subsequent rounds. Clear the flag according to the seepage process. A Pauli approximation alone cannot reproduce leakage dynamics.



\---



\## 15. Cosmic-Ray / Quasiparticle Burst Events



\### Physical cause

A high-energy particle event can generate substrate phonons and quasiparticles, producing spatially correlated disturbances across multiple devices.



\### Spatial-temporal burst model



For qubit \\(q\\), define:

\- \\(\\Delta t\\geq0\\): elapsed time since the burst,

\- \\(d\_q\\): distance from the burst location to qubit \\(q\\),

\- \\(\\tau\_{\\mathrm{qp}}\\): quasiparticle recovery time,

\- \\(R\_{\\mathrm{spread}}\\): characteristic spatial spread,

\- \\(p\_{\\max}\\): maximum per-qubit event probability.



One bounded phenomenological model is

\\\[

\\boxed{

p\_{\\mathrm{burst}}(q,\\Delta t)

=

\\min\\!\\left\[

1,\\;

p\_{\\max}

\\exp\\!\\left(-\\frac{\\Delta t}{\\tau\_{\\mathrm{qp}}}\\right)

\\exp\\!\\left(-\\frac{d\_q^2}{2R\_{\\mathrm{spread}}^2}\\right)

\\right].

}

\\]



Require \\(0\\leq p\_{\\max}\\leq1\\). A cap of 0.75 is not a general physical constant; use it only if it is an explicit modeling choice.



\### Simulation treatment

Sample burst events at the shot level. When an event occurs, use the above conditional probability to determine which qubits are affected, then sample the selected fault type(s). The spatial and temporal correlations come from the shared burst event and its hidden state, not from independent per-round probabilities alone.



\---



\## 16. Time-Correlated Noise (TLS Telegraph Drift)



\### Physical cause

A two-level-system (TLS) defect can switch between relatively quiet and noisy configurations, producing temporally correlated noise.



\### Two-state Markov model



Let the hidden state be \\(s\\in\\{\\mathrm{good},\\mathrm{bad}\\}\\). Define:

\- \\(\\tau\_{\\mathrm{good}}\\): mean dwell time in the good state,

\- \\(\\tau\_{\\mathrm{bad}}\\): mean dwell time in the bad state,

\- \\(\\Delta t=t\_{\\mathrm{round}}\\): duration of one syndrome round.



The transition probabilities are

\\\[

\\boxed{

p\_{\\mathrm{on}}

=P(\\mathrm{good}\\rightarrow\\mathrm{bad})

=1-\\exp\\!\\left(-\\frac{\\Delta t}{\\tau\_{\\mathrm{good}}}\\right)

}

\\]

and

\\\[

\\boxed{

p\_{\\mathrm{off}}

=P(\\mathrm{bad}\\rightarrow\\mathrm{good})

=1-\\exp\\!\\left(-\\frac{\\Delta t}{\\tau\_{\\mathrm{bad}}}\\right).

}

\\]



The state-transition matrix, with rows and columns ordered as good, bad, is

\\\[

\\boxed{

\\mathbf{T}=

\\begin{pmatrix}

1-p\_{\\mathrm{on}} \& p\_{\\mathrm{on}}\\\\

p\_{\\mathrm{off}} \& 1-p\_{\\mathrm{off}}

\\end{pmatrix}.

}

\\]



While in the bad state, inject an additional Z error with a separately calibrated probability \\(p\_{Z,\\mathrm{bad}}\\) per relevant round or idle interval:

\\\[

P(Z\\text{ fault}\\mid s=\\mathrm{bad})=p\_{Z,\\mathrm{bad}}.

\\]



\### Simulation treatment

Maintain a hidden good/bad state for each modeled qubit or defect across syndrome rounds. Update the state using \\(\\mathbf{T}\\), then sample the additional fault conditional on the current state. This preserves temporal correlations; independently resampling a fixed Z-error probability every round would not model telegraph noise.



\---



\# Implementation Notes \& Scope



1\. \*\*Pauli twirling is an approximation.\*\* It preserves selected Pauli-channel statistics but removes coherent phase relationships and can change logical-error behavior.

2\. \*\*Keep channel probabilities distinct.\*\* Rotation, idle decoherence, gate depolarization, crosstalk, and SPAM should be calibrated separately before being composed.

3\. \*\*Check probability validity.\*\* Every channel probability must lie in \\(\[0,1]\\). For `PAULI\_CHANNEL\_1`, \\(p\_X+p\_Y+p\_Z\\leq1\\).

4\. \*\*Avoid double counting.\*\* If a measured gate infidelity already includes decoherence during the gate, do not add the same decoherence contribution again without separating the contributions.

5\. \*\*Stim limitations.\*\* Stim directly supports Pauli channels, depolarization, and measurement flips. Leakage flags, burst events, and persistent TLS states require external shot-level simulation or a suitable extended simulator.

6\. \*\*Record conventions.\*\* Document whether each quoted probability is per physical gate, per qubit per idle window, per measurement, or per syndrome round.





