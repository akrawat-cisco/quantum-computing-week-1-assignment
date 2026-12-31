# Quantum Computing – Week 1 Assignment

**Quantum Computing with Qiskit: From Fundamentals to Quantum Algorithms (QuantumX)**
Week 1 – Quantum Computing Fundamentals and Programming (Sessions 1 & 2)

**Participant:** _[Your Name]_ · GitHub: [akrawat-cisco](https://github.com/akrawat-cisco)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/akrawat-cisco/quantum-computing-week-1-assignment/blob/main/Week1_Quantum_Fundamentals.ipynb)

---

## Overview

This repo has my Week 1 work: the theory questions, single-qubit state analysis, the
Bloch sphere, my first circuits in Qiskit and PennyLane, a Bell state, and a side-by-side
comparison of the two frameworks. Everything is in a single notebook that has been run
top to bottom, so all outputs and plots are saved in it. The full explanations are in
the notebook. This README summarises the answers and results.

## Objectives

- Understand how qubits differ from classical bits, and use Dirac notation comfortably
- Get from amplitudes to measurement probabilities, and see why phase still matters
- Read single-qubit states on the Bloch sphere
- Build and simulate circuits in Qiskit (statevector and Aer with shots)
- Use PennyLane devices and QNodes
- Create a Bell state and show that it really is entangled
- Compare Qiskit and PennyLane on the same circuit

## Repository structure

```
.
├── README.md                          ← this report
├── Week1_Quantum_Fundamentals.ipynb   ← the full assignment (code, outputs, explanations)
├── requirements.txt                   ← library versions used
└── images/                            ← figures exported by the notebook (used below)
```

## Tools and libraries

| Library | Version | Used for |
|---|---|---|
| Python | 3.11 | |
| Qiskit | 2.6.3 | circuits, `Statevector`, visualisation |
| Qiskit Aer | 0.18.4 | shot-based simulation |
| PennyLane | 0.45.1 | devices, QNodes, Bell state |
| NumPy | 2.4.6 | state analysis, comparisons |
| Matplotlib, Plotly, ipywidgets, sympy, pylatexenc, kaleido | | plots, Session 1 Bloch explorer, sliders, LaTeX statevectors, circuit drawings, PNG export |

## How to run

**Google Colab (easiest):** click the *Open in Colab* badge above, then *Runtime → Run all*.
The first cell installs Qiskit, Qiskit Aer and PennyLane automatically.

**Locally:**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Week1_Quantum_Fundamentals.ipynb
```

The two interactive widgets (the Bloch sphere sliders in Task 3 and the gate explorer
in the challenge) only work in a live session. They don't render on GitHub.

## Tasks completed

| Task | Topic | Status |
|---|---|---|
| 1 | Classical vs quantum computing (theory) | ✅ |
| 2 | Quantum state analysis with NumPy (+4 extra states) | ✅ |
| 3 | Bloch sphere: coordinates, θ/φ, explored states, relative phase | ✅ |
| 4 | Qiskit: H circuit, X/Y/Z/H gates, Aer with 1,000 and 10,000 shots | ✅ |
| 5 | PennyLane device, QNode, `qml.state()`, `qml.probs()`, `qml.draw()` | ✅ |
| 6 | Bell state in PennyLane, entanglement proof, circuit without CNOT | ✅ |
| 7 | Qiskit vs PennyLane comparison | ✅ |
| ★ | Optional challenge: quantum circuit explorer with gate sequences | ✅ |

---

## Task 1 – Theory (summary)

**1. Classical vs quantum computing.** Classical bits are always 0 or 1, so $n$ bits
hold one of $2^n$ strings at a time. $n$ qubits are described by $2^n$ complex
amplitudes, $|\psi\rangle = \sum_x c_x|x\rangle$ with $\sum_x|c_x|^2 = 1$. Gates are
reversible unitary matrices, amplitudes can interfere, qubits can be entangled, and
measurement gives one random outcome and destroys the superposition. Quantum computers
don't hand you every answer at once. Speed-ups come from arranging interference so
that wrong answers cancel.

**2. Qubit.** A two-level quantum system with state $\alpha|0\rangle + \beta|1\rangle$,
where $|\alpha|^2+|\beta|^2=1$. Unlike a bit, it can be in a continuum of states, it
collapses when read, it can't be copied (no-cloning), and it can be entangled. Even so,
a single measurement only yields one classical bit.

**3. Superposition.** $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle = (\alpha, \beta)^T$.
For example, $H|0\rangle = |+\rangle = \tfrac{1}{\sqrt2}(|0\rangle+|1\rangle)$. Applying
$H$ again gives back $|0\rangle$ because the $|1\rangle$ terms cancel. That shows
superposition isn't just "we don't know which one it is".

**4. Measurement.** Born rule: $P(0)=|\alpha|^2$ and $P(1)=|\beta|^2$. The state collapses
to the observed basis state and the amplitudes are lost, so probabilities have to be
estimated from many shots.

**5. Amplitude vs probability.** An amplitude is complex and can interfere. A probability
is $|\text{amplitude}|^2$, a real number in $[0,1]$. $|+\rangle$ and $|-\rangle$ have the
same probabilities but opposite-sign amplitudes, and a Hadamard tells them apart.

**6. Dirac notation.** A ket $|\psi\rangle$ is a column vector, a bra $\langle\psi|$ is
its conjugate transpose, and $\langle\phi|\psi\rangle$ is the inner product.
$|0\rangle=(1,0)^T$ and $|1\rangle=(0,1)^T$ are the orthonormal computational basis,
and $|\psi\rangle$ is a general state.

**7. Complex numbers.** The relative phase $e^{i\varphi}$ is what lets a state reach any
point around the Bloch sphere's equator (e.g. $|{+i}\rangle$). Schrödinger's equation
contains $i$, and gates like $Y$ and $S$ have complex entries. A global phase can't be
measured, but a relative phase can.

## Task 2 – State analysis

For $|\psi\rangle = \frac{1}{\sqrt3}|0\rangle + \sqrt{\frac23}|1\rangle$:

- $\alpha = 1/\sqrt3 \approx 0.5774$ and $\beta = \sqrt{2/3} \approx 0.8165$
- $|\alpha|^2 + |\beta|^2 = 1/3 + 2/3 = 1$, so it's normalised ✔
- $P(0) = 1/3 = 33.33\%$ and $P(1) = 2/3 = 66.67\%$

The NumPy program agrees, and I ran it on four more states:

| State | P(0) | P(1) | Note |
|---|---|---|---|
| assignment $\lvert\psi\rangle$ | 33.33 % | 66.67 % | |
| $\lvert+\rangle$ | 50 % | 50 % | |
| $\lvert{-i}\rangle$ | 50 % | 50 % | same as $\lvert+\rangle$: phase doesn't affect probabilities |
| $\tfrac{\sqrt3}{2}\lvert0\rangle + \tfrac12 e^{i\pi/4}\lvert1\rangle$ | 75 % | 25 % | |
| $3\lvert0\rangle + 4i\lvert1\rangle$ | 36 % | 64 % | not normalised (norm² = 25); code divides by 5 |

![Task 2 probabilities](images/task2_probabilities.png)

## Task 3 – Bloch sphere

$|\psi\rangle = \cos\frac\theta2|0\rangle + e^{i\varphi}\sin\frac\theta2|1\rangle$
maps to $(x,y,z) = (\sin\theta\cos\varphi, \sin\theta\sin\varphi, \cos\theta)$.
$\theta$ sets the 0/1 balance ($P(0) = \cos^2\frac\theta2 = \frac{1+z}{2}$), and $\varphi$
is the relative phase (rotation about $z$).

| State | Bloch vector |
|---|---|
| $\lvert0\rangle$ | (0, 0, 1) |
| $\lvert1\rangle$ | (0, 0, −1) |
| $\lvert+\rangle$ | (1, 0, 0) |
| $\lvert-\rangle$ | (−1, 0, 0) |

![Basis states](images/task3_basis_states.png)

I explored states with the **Session 1 interactive Bloch Sphere Explorer** (Program 4:
a Plotly sphere with θ and φ sliders), which is included in the notebook. The sliders
move in 0.05 rad steps, so I put the exact angles through the explorer's own functions
to record clean values:

| State | θ (rad) | θ | φ (rad) | φ | x | y | z | P(0) | P(1) |
|---|---|---|---|---|---|---|---|---|---|
| A | 1.047 | 60° | 0.000 | 0° | 0.866 | 0.000 | 0.500 | 0.750 | 0.250 |
| B ($\lvert{+i}\rangle$) | 1.571 | 90° | 1.571 | 90° | 0.000 | 1.000 | 0.000 | 0.500 | 0.500 |
| C | 2.094 | 120° | 3.927 | 225° | −0.612 | −0.612 | −0.500 | 0.250 | 0.750 |
| D (Task 2 state) | 1.911 | 109.47° | 0.000 | 0° | 0.943 | 0.000 | −0.333 | 0.333 | 0.667 |

Screenshots from the explorer (the camera is turned so each arrow is seen from the side):

| | |
|---|---|
| ![State A](images/task3_explorer_state_A.png) | ![State B](images/task3_explorer_state_B.png) |
| ![State C](images/task3_explorer_state_C.png) | ![State D](images/task3_explorer_state_D.png) |

A leans towards $|0\rangle$, so it's mostly 0. B is on the equator at $+y$: 50/50 like
$|+\rangle$, but a different state. C is below the equator, so $|1\rangle$ is more likely,
and it sits in the −x/−y quadrant because φ = 225°. D is the Task 2 state at $z = -1/3$.
In every case $P(0) = (1+z)/2$.

**Relative phase.** At θ = 90°, sweeping φ moves the state around the equator
($|+\rangle \to |{+i}\rangle \to |-\rangle \to |{-i}\rangle$). The Z-basis probabilities
stay at 50/50 throughout, but after a Hadamard, $P(0) = \cos^2(\varphi/2)$. So the phase
is real, measurable information. It just needs interference to show up.

![Phase rotation](images/task3_phase_rotation.png)
![Phase sweep](images/task3_phase_sweep.png)

## Task 4 – Qiskit circuits

**A. Hadamard circuit:** statevector $[0.7071, 0.7071] = |+\rangle$, with probabilities 0.5 / 0.5.

![H circuit](images/task4a_hadamard_circuit.png)

**B. Gate exploration on $|0\rangle$:**

| Gate | Result | P(0) / P(1) | Effect |
|---|---|---|---|
| X | $\lvert1\rangle$ | 0 / 1 | bit flip |
| Y | $i\lvert1\rangle$ | 0 / 1 | bit flip plus a global phase $i$ (not observable) |
| Z | $\lvert0\rangle$ | 1 / 0 | no visible change, since $\lvert0\rangle$ is an eigenstate of Z. On $\lvert+\rangle$ it gives $\lvert-\rangle$ |
| H | $\lvert+\rangle$ | 0.5 / 0.5 | equal superposition |

![Gates on Bloch sphere](images/task4b_bloch_summary.png)

**C. Aer simulation of H + measure:**

| Shots | Count 0 | Count 1 | Freq(0) | Difference from 0.5 | Expected σ |
|---|---|---|---|---|---|
| 1,000 | 514 | 486 | 0.5140 | +0.0140 | 0.0158 |
| 10,000 | 5012 | 4988 | 0.5012 | +0.0012 | 0.0050 |

![Histograms](images/task4c_histograms.png)

The true distribution stays 50/50. More shots only make the histogram a better estimate
of it. The statistical error shrinks like $1/\sqrt N$, which I confirmed by averaging
200 runs at each shot count:

![Error vs shots](images/task4c_error_vs_shots.png)

## Task 5 – PennyLane

The device is `qml.device("default.qubit", wires=1)` (analytic, shots = None). The
quantum function applies `qml.Hadamard(0)`, and wrapping it in `qml.QNode(...)` gives
statevector $[0.7071, 0.7071]$. A second QNode with `qml.probs(wires=0)` gives
$[0.5, 0.5]$. Circuit drawing: `0: ──H─┤  State`.

![PennyLane circuit](images/task5_pennylane_hadamard.png)

## Task 6 – Bell state

H on wire 0 followed by CNOT(0→1) gives $[0.7071, 0, 0, 0.7071] = \tfrac{1}{\sqrt2}(|00\rangle+|11\rangle)$,
with probabilities 0.5 / 0 / 0 / 0.5. Sampling 1,000 shots gave only `00` (464) and `11` (536).

![Bell circuit](images/task6_bell_circuit.png)

**Why it's entangled:** a state $a|00\rangle+b|01\rangle+c|10\rangle+d|11\rangle$ is a
product state only if $ad - bc = 0$. For $|\Phi^+\rangle$, $ad - bc = \tfrac12$, so it
can't be factored (concurrence = 1). The reduced state of qubit 0 is $\tfrac12 I$
(purity 0.5), so all the information is in the correlation between the qubits.

**Without the CNOT:** the state is $\tfrac{1}{\sqrt2}(|00\rangle+|10\rangle) = |+\rangle\otimes|0\rangle$,
with outcomes 00 or 10. The concurrence is 0 and qubit 0's purity is 1. The qubits are
independent. The CNOT is the only interaction between them: it copies qubit 0's basis
value onto qubit 1 in both branches of the superposition, and that's what creates the
entanglement.

![No CNOT circuit](images/task6_no_cnot_circuit.png)
![Comparison](images/task6_probability_comparison.png)

## Task 7 – Qiskit vs PennyLane

Both frameworks produce exactly the same Bell state (`np.allclose` → True, fidelity = 1.0)
and the same probabilities.

![Qiskit Bell circuit](images/task7_qiskit_bell_circuit.png)
![Framework comparison](images/task7_framework_comparison.png)

**Gotcha I found:** Qiskit is little-endian (qubit 0 is the *rightmost* bit), while
PennyLane puts wire 0 *leftmost*. The Bell state is symmetric, so it hides this. With H
on qubit 0 alone, Qiskit reports `00`/`01` and PennyLane reports `00`/`10`. They match
after `Statevector.reverse_qargs()`.

- **Similarities:** same circuit model, same gates, exact simulators, circuit drawing, access to hardware.
- **Construction:** Qiskit builds a `QuantumCircuit` object step by step. PennyLane writes the circuit as a Python function, with the measurement as its return value.
- **`QuantumCircuit`:** the container for registers and the ordered list of instructions that everything else (drawing, transpiling, running) works on.
- **QNode:** binds a quantum function to a device, so that calling it runs the circuit. It's also what PennyLane differentiates.
- **Same state from different frameworks?** Yes. The state is fixed by the maths, not the software, once you account for qubit-ordering conventions.

## Optional challenge – circuit explorer

`explore_gates([...])` applies any sequence of I, X, Y, Z, H, S, T, SX, RX, RY and RZ to
$|0\rangle$ and shows the circuit, statevector, probabilities and Bloch vector. There's
also a text-box widget for trying sequences interactively. Some results:

| Sequence | Result | Observation |
|---|---|---|
| H | $\lvert+\rangle$ | superposition |
| X | $\lvert1\rangle$ | bit flip |
| H → Z → H | $\lvert1\rangle$ | $HZH = X$: a phase flip in the ± basis becomes a bit flip |
| H → S → H | Bloch (0, −1, 0) | complex amplitudes, reaches the y-axis |
| H → T⁴ → H | $\lvert1\rangle$ | four T gates equal one Z |
| RY(π/3) | P(0) = 0.75 | same as state A in Task 3 |

## Conclusion

- A qubit is a pair of complex amplitudes. Measurement only shows their squared magnitudes, one random shot at a time.
- Relative phase can't be seen in a direct measurement, but interference (e.g. a Hadamard) makes it measurable. That's what quantum algorithms take advantage of.
- The Bloch sphere is a very useful picture: height = probability, rotation about the z-axis = phase, gates = rotations.
- Shot noise is predictable, and the error goes as $1/\sqrt N$.
- Entanglement needs an interaction (the CNOT). The Bell state has perfectly correlated outcomes, but neither qubit has a state of its own.
- Qiskit and PennyLane give identical physics with different programming styles, and they number their qubits in opposite directions.
