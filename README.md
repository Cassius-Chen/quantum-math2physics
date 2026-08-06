# QUANTUM: Math2Physics

[简体中文](README_ZN.md) | [English](README.md)

`QUANTUM: Math2Physics` is a reusable Codex Skill that turns quantum concepts, symbols, LaTeX equations, and equation images into rigorous, intuitive, and computable physical explanations.

It explains mathematical definitions and properties, their physical counterparts, the conditions under which each mapping is valid, and a concrete quantum-system calculation with a measurable result. Claims about “unmapped properties” or “potential new applications” require a literature check and must remain distinct from unverified hypotheses.

## What problem does it solve?

Equations in quantum mechanics, quantum information, condensed matter, and quantum field theory often combine abstract mathematical structure with concrete physical meaning. Common difficulties include:

- knowing how to manipulate a formula without knowing which physical object it describes;
- conflating mathematical properties, physical observables, and intuitive analogies;
- lacking an example that reaches a concrete quantum system, calculation, and measurement;
- continuing a derivation from a mistaken transcription of ambiguous notation or an equation image;
- presenting speculation about a research gap or new application as established knowledge.

The skill follows a fixed path: mathematical definition → physical interpretation → property mapping → concrete-system calculation → measurable result. It labels mappings as exact/formal, standard interpretation, model-dependent, analogy only, or no established correspondence.

## Features

- Match the user's language and provide a complete answer in either English or Chinese.
- Accept natural language, Unicode math, Markdown/LaTeX, mixed text, and equation images.
- Identify the mathematical object, definition, assumptions, domain, and key properties.
- Map the object and its properties to physical meaning, with validity conditions.
- Choose the smallest suitable quantum system and give an explicit state, operator, or Hamiltonian, followed by a calculation and measurable result.
- Check normalization, Hermiticity, positivity, trace, eigenvalue ranges, units, and operator domains.
- Offer candidate readings and confidence levels for ambiguous notation; request a clearer image when necessary.
- Support Concise, Standard, and Deep answer modes.
- Separate literature-backed facts, limited-search conclusions, and testable hypotheses.

## Installation

The project has no runtime scripts or third-party dependencies. Codex only needs to discover the `skills/quantum-math2physics` directory:

1. Download or clone this repository.
2. Copy the complete `skills/quantum-math2physics` directory into your Codex Skills directory, retaining `SKILL.md` and `agents/openai.yaml`.
3. Reload the Codex session and invoke `$quantum-math2physics`.

If the current Codex workspace discovers repository-local `skills/` directories, you can use the skill directly from the repository root.

## Usage

Mention `$quantum-math2physics` and provide a concept, equation, or equation image. For example:

```text
Use $quantum-math2physics to explain the Schmidt decomposition and give a computable example with two entangled qubits.
```

You can also enter an equation directly:

```text
Explain the mathematical properties and physical meaning of [x̂,p̂]=iℏ, then show a measurable result for a one-dimensional quantum harmonic oscillator.
```

For an image, the skill first transcribes the equation to LaTeX. If a consequential glyph cannot be read reliably, it provides candidate transcriptions and requests a higher-resolution image or tight crop.

### Choose an answer depth

- **Concise**: the core concepts, key properties, and one compact calculation.
- **Standard**: the default, adding a property-mapping table and measurable result.
- **Deep**: derivations, experimental limits, literature-checked research gaps, possible applications, and self-check questions.

Specify the mode in your request, for example, “Answer concisely” or “Give a deep explanation with self-check questions.”

## Input and output example

Input:

$$\rho=\frac{1}{2}\left(I+r_x\sigma_x+r_y\sigma_y+r_z\sigma_z\right)$$

Example Standard answer:

### Bloch representation → single-qubit state

#### Core knowledge

- Mathematical concept: expand a $2\times 2$ density matrix in the Pauli basis; a valid state requires $\lvert\mathbf{r}\rvert\le 1$.
- Physical concept: $\mathbf{r}$ is the Bloch vector, and its components are expectation values of Pauli measurements.

#### Mathematical-to-physical property mapping

| Mathematical property | Mathematical meaning | Physical counterpart | Mapping level and conditions |
|---|---|---|---|
| $\rho\succeq 0$ and $\mathrm{Tr}(\rho)=1$ | Positive semidefinite with unit trace | Valid quantum state and normalized probabilities | Exact/formal |
| $\lvert\mathbf{r}\rvert=1$ | The density matrix has rank one | Pure state | Exact/formal, for a single qubit |

#### Concrete quantum-system example

If tomography of a superconducting qubit gives $\mathbf{r}=(0,0,0.6)$, then:

$$\rho=\operatorname{diag}(0.8,0.2)$$

The probability of measuring $\lvert 0\rangle$ is therefore $0.8$.

## Example 2: data processing for quantum relative entropy

$$S(\rho\Vert\sigma)\ge\sum_i p_i\log\frac{p_i}{r_i}$$

Quantum relative entropy is:

$$S(\rho\Vert\sigma)=\operatorname{Tr}\!\left[\rho\left(\log\rho-\log\sigma\right)\right]$$

For a POVM measurement $\{M_i\}$:

$$M_i\ge 0,\qquad \sum_i M_i=I$$

$$p_i=\operatorname{Tr}(M_i\rho),\qquad r_i=\operatorname{Tr}(M_i\sigma)$$

The right-hand side is the classical KL divergence $D(p\Vert r)$. The inequality says that measurement cannot increase the distinguishability of two quantum states.

Consider the single-qubit states:

$$\rho=\lvert+\rangle\!\langle+\rvert=\frac{1}{2}\begin{pmatrix}1&1\\1&1\end{pmatrix},\qquad \sigma=\frac{I}{2}$$

Using natural logarithms:

$$S(\rho\Vert\sigma)=\log 2$$

- A $Z$-basis measurement gives $p=r=(1/2,1/2)$, so $D(p\Vert r)=0$.
- An $X$-basis measurement gives $p=(1,0)$ and $r=(1/2,1/2)$, so $D(p\Vert r)=\log 2$ and equality holds.

> Formula-rendering note: every display equation in this README occupies one physical line, such as `$$E=mc^2$$`. If a Markdown renderer has no math extension enabled, a standalone equals sign inside a formula still cannot be mistaken for a Setext heading underline.

## Tests and validation

Repeatable English and Chinese semantic checks, including a formula-rendering regression case, are in `tests/eval_cases.md`. Validate the skill structure with the official `quick_validate.py`.

## Project structure

```text
LICENSE
README.md
README_ZN.md
skills/
└── quantum-math2physics/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
tests/
└── eval_cases.md
```

## License

This project is available under the MIT License. See `LICENSE`.
