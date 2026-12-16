# Quantum Projects

A small collection of quantum computing experiments written in Python with [Qiskit](https://qiskit.org/), each in its own Jupyter notebook.

| Notebook | Topic | What it does |
|---|---|---|
| [`QRAM.ipynb`](QRAM.ipynb) | QRAM, quantum arithmetic, Grover search | Loads a list into a QRAM-style circuit, sums elements in superposition with a QFT adder, and uses Grover search to find the subsets that add up to a target |
| [`subspace_expansion_v1_Copy1.ipynb`](subspace_expansion_v1_Copy1.ipynb) | Quantum error correction, subspace expansion | Builds a logical state of the 5-qubit `[[5,1,3]]` code and solves the generalized eigenvalue problem `HC = SCE` used in quantum subspace expansion |

---

## 1. QRAM: subset sum with Grover search

**File:** `QRAM.ipynb`

The notebook takes a small list, `l = [1, 3, 2]`, and looks for the subsets whose elements add up to `target_sum = 3`.

How it works:

1. **Address register (`qram`)**: one qubit per list element, put into an equal superposition with Hadamard gates, so every subset of the list is represented at once.
2. **Loading values**: each address qubit controls CNOTs that write its list value into an element register (`e`). The value is then added into a `sum` register with Qiskit's `DraperQFTAdder` (a QFT-based adder), and the element register is cleaned up.
3. **Uncomputation**: the circuit is followed by its inverse.
4. **Grover search**: an oracle and a diffusion operator act on the `sum` register to amplify the target sum.
5. **Measurement**: the address and sum registers are measured, and the circuit runs on the `AerSimulator` (density-matrix method, 100,000 shots).

The output is a histogram of `address`/`sum` bitstrings. The high-count results point to the subsets (for example `{1, 2}` and `{3}`) that reach the target.

**Concepts:** QRAM-style data loading, quantum addition (Draper QFT adder), Grover's algorithm, uncomputation.

---

## 2. Subspace expansion on the [[5,1,3]] code

**File:** `subspace_expansion_v1_Copy1.ipynb`

The goal is to reproduce a figure from the quantum subspace expansion method: for a given state |Ψ⟩, compute the matrices **H** and **S** and solve the generalized eigenvalue problem **HC = SCE**.

How it works:

1. **Stabilizer code**: defines the four stabilizer generators of the 5-qubit perfect code `[[5,1,3]]`:
   `XZZXI, IXZZX, XIXZZ, ZXIXZ`.
2. **Codespace projection**: builds the projector onto the codespace and applies it to a starting state. It then normalizes the result and checks that every generator has expectation value +1.
3. **Building the matrices**: uses the projector terms as expansion operators `Mᵢ` and computes
   - the overlap matrix `Sᵢⱼ = ⟨Ψ|Mᵢ Mⱼ|Ψ⟩`
   - the Hamiltonian matrix `Hᵢⱼ = ⟨Ψ|Mᵢ H Mⱼ|Ψ⟩`, with `H = −Σ Mᵢ`
4. **Solving**: uses `scipy.linalg.eig` to solve `HC = SCE` for the energies `E` and coefficients `C`.

**Status:** work in progress. Notes in the notebook list the next steps: encode a general logical state `a|0_L⟩ + b|1_L⟩`, add errors, and plot fidelity against the amount of noise.

**Concepts:** stabilizer codes, codespace projectors, quantum subspace expansion, generalized eigenvalue problems.

---

## Getting started

### Requirements

- Python 3.8–3.10
- Jupyter Notebook or JupyterLab
- `numpy`, `scipy`, `matplotlib`
- **Qiskit before 1.0** (`qiskit`, `qiskit-aer`, and `qiskit-ibmq-provider`)

> ⚠️ These notebooks use APIs that were removed in Qiskit 1.0, such as `execute`, `IBMQ`, `qiskit.opflow` and `qiskit.extensions`. Install an older release to run them as they are:

```bash
pip install "qiskit<0.46" qiskit-aer qiskit-ibmq-provider numpy scipy matplotlib pylatexenc jupyter
```

### Running

```bash
git clone https://github.com/<your-username>/Quantum-projects.git
cd Quantum-projects
jupyter notebook
```

Then open either notebook and run the cells in order.

> **Note:** `subspace_expansion_v1_Copy1.ipynb` calls `IBMQ.load_account()`, which needs a saved IBM Quantum account. The rest of the notebook runs locally, so you can comment out that line if you don't have an account.

---

## Repository structure

```
Quantum-projects/
├── QRAM.ipynb                          # QRAM + QFT adder + Grover subset-sum search
├── subspace_expansion_v1_Copy1.ipynb   # [[5,1,3]] code + quantum subspace expansion
└── README.md
```

## Additional notes

More background and project notes are in this [Google Doc](https://docs.google.com/document/d/1_1rvXjrdpFvMhjrrsO4fJgvwZw3rO2k-mwaaH6OgJEw/edit?tab=t.0).
