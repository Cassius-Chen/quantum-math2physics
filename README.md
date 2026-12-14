# QUANTUM: Math2Physics

[简体中文](README_ZN.md) · **English**

**If a qubit yields 0 with probability 80% in the Z basis, must it be mixed?** No. A pure state and a mixed state can have identical Z statistics. Measuring in the X basis can distinguish these two candidates.

`$quantum-math2physics` is a bilingual Codex skill that connects quantum formulas, abstract concepts and equations in images to measurement outcomes. It explains which assumptions a calculation needs, what it predicts and what the data leave open.

[Installation](#installation) · [Usage](#usage) · [Single qubit](#example-1-a-single-qubit) · [Quantum relative entropy](#example-2-quantum-relative-entropy)

## Installation

Download or clone this repository. Copy the entire [quantum-math2physics](skills/quantum-math2physics) directory to one of the locations below, keeping `SKILL.md` and `agents/openai.yaml` together. The skill has no runtime dependencies.

| Scope | Resulting directory |
|---|---|
| All your projects | `~/.agents/skills/quantum-math2physics/` |
| One project | `<project-root>/.agents/skills/quantum-math2physics/` |

Type `$quantum-math2physics` in Codex. If the skill list has not refreshed, restart Codex. See [Codex skill locations](https://developers.openai.com/codex/skills/).

## Usage

Ask about quantum mechanics, quantum information, condensed matter or quantum field theory. Include prose, Unicode symbols, LaTeX or an equation image with context. The skill follows the language of your question unless you specify English or Chinese.

```text
Use $quantum-math2physics to explain the Schmidt decomposition and calculate a measurable correlation for two entangled qubits.
```

```text
Use $quantum-math2physics in Deep mode to explain [x̂,p̂]=iℏ and derive the ground-state uncertainty product for a 1D harmonic oscillator.
```

| Depth | What to expect |
|---|---|
| Concise | Direct answer, key condition and a short calculation |
| Standard (default) | Definitions, intuition, a property mapping table, a worked example and the limits of the inference |
| Deep | Derivations, limiting cases, experimental constraints and self-check questions with answers |

For an ambiguous image, the skill transcribes the equation and flags symbols that could change the result. If a premise fails, it shows which check failed. For research gaps or proposed applications, it separates published results, search limitations and testable hypotheses.

## Example 1. A single qubit

**Question** — Does a probability of 0.8 for outcome 0 in the Z basis determine the state?

**No.** A single-qubit density matrix has a real Bloch vector $\mathbf{r}=(r_x,r_y,r_z)$ of length at most one. Its components are the expectation values of the Pauli operators X, Y and Z.

```math
\rho=\frac{1}{2}\left(I+r_x\sigma_x+r_y\sigma_y+r_z\sigma_z\right)
```

| Property | Mathematical meaning | Physical consequence | Mapping and conditions |
|---|---|---|---|
| $\rho\succeq 0$ and $\mathrm{Tr}(\rho)=1$ | Positive semidefinite with unit trace | Valid density matrix | Exact/formal |
| $\lVert\mathbf{r}\rVert=1$ | Rank one | Pure state | Exact/formal for a qubit |
| $P_Z(0)=(1+r_z)/2$ | First diagonal entry in the computational basis | Probability of outcome 0 | Standard interpretation, ideal Z measurement |

This fixes only $r_z=2P_Z(0)-1=0.6$. Both of these states fit the data.

```math
\rho_{\mathrm{mix}}=\begin{pmatrix}0.8 & 0 \\ 0 & 0.2\end{pmatrix}
\qquad
\lvert\psi\rangle=\sqrt{0.8}\,\lvert 0\rangle+\sqrt{0.2}\,\lvert 1\rangle
```

**How can we distinguish them?** Repeat the preparation and measure X. The off-diagonal entries of the mixed state are both zero. Those of the pure state's density matrix are both 0.4. Their sum is $r_x$.

```math
P_X(+)=\frac{1+r_x}{2}
```

| Candidate | Outcome 0 in Z | Outcome + in X |
|---|---|---|
| Mixed state above | 80% | 50% |
| Pure state above | 80% | 90% |

Repeated measurements can distinguish these two candidates statistically. Reconstructing an arbitrary unknown qubit generally requires Y statistics as well.

## Example 2. Quantum relative entropy

**How can a choice of measurement erase all evidence of a difference between two states?** Consider a pure state and the maximally mixed state.

```math
\rho=\lvert+\rangle\langle+\rvert
=\frac{1}{2}\begin{pmatrix}1 & 1 \\ 1 & 1\end{pmatrix}
\qquad
\sigma=\frac{I}{2}
```

Here $\lvert+\rangle=(\lvert0\rangle+\lvert1\rangle)/\sqrt{2}$. We use natural logarithms. In finite dimensions, when $\mathrm{supp}(\rho)\subseteq\mathrm{supp}(\sigma)$, the quantum relative entropy is

```math
S(\rho\Vert\sigma)=\mathrm{Tr}\left[\rho\left(\ln\rho-\ln\sigma\right)\right]
```

Evaluate logarithms on the respective supports and take $0\ln 0=0$. If the support condition fails, the relative entropy is infinite. Here $\rho$ is pure and $\ln\sigma=-(\ln 2)I$, so $S(\rho\Vert\sigma)=\ln 2$. Reversing the states gives positive infinity.

Apply the same measurement to both states. With POVM effects $M_i$, the two outcome distributions have probabilities $p_i$ and $q_i$.

```math
M_i\succeq 0,\qquad \sum_i M_i=I
```

```math
p_i=\mathrm{Tr}(M_i\rho),\qquad q_i=\mathrm{Tr}(M_i\sigma)
```

The data-processing inequality bounds the classical KL divergence after measurement.

```math
D(p\Vert q)=\sum_{i:p_i>0}p_i\ln\frac{p_i}{q_i}\le S(\rho\Vert\sigma)
```

| Basis and outcome order | Pure state | Maximally mixed state | KL divergence |
|---|---|---|---|
| Z (0, 1) | $(1/2,1/2)$ | $(1/2,1/2)$ | $0$ |
| X (+, −) | $(1,0)$ | $(1/2,1/2)$ | $\ln 2$ |

Measuring Z reads out the identical diagonal entries. Measuring X gives + with certainty for the pure state and either sign with equal probability for the maximally mixed state, saturating the bound. See [Mark M. Wilde, Lecture 19, Definition 2 and Theorem 4](https://markwilde.com/teaching/2015-fall-qit/lectures/lecture-19.pdf).

## Validation and license

[Skill instructions](skills/quantum-math2physics/SKILL.md) · [Bilingual evaluations and GitHub rendering checks](tests/eval_cases.md) · [MIT License](LICENSE)
