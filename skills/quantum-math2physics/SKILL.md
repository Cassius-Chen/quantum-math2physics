---
name: quantum-math2physics
description: Explain the physical meaning of quantum formulas, symbols, concepts, or equation images in English or Chinese. Use for connecting mathematical properties to measurement predictions, checking a proposed quantum interpretation, or resolving ambiguous notation. 解释量子公式、数学结构与物理量的关系，并用具体系统计算验证。
---

# QUANTUM: Math2Physics

Answer the physical question first. Connect the mathematical object to a specific system, show how a prediction follows, and explain what the measurement can establish.

Use the requested language. Otherwise follow the explanatory prose, even when the technical terms are in another language. Localize headings, confidence labels and examples. Keep standard symbols and abbreviations, and give a translation once if it resolves ambiguity. Match the reader's level.

## Read the input before choosing an example

- Accept prose, Unicode, Markdown, LaTeX and images. Preserve the user's notation, basis order and conventions. If a change helps, give the equivalence once.
- For an image, transcribe the equation in LaTeX first. Check signs, indices, adjoints, tensor products and similar glyphs such as `ν/v` and `ρ/p`. Mark unreadable spans explicitly. If the user requests a formula image, include the rendered image when possible, its LaTeX and descriptive alt text.
- For ambiguous notation, give the plausible readings, confidence and decisive clue from the types, units, symmetry or surrounding text. For instance, square-integrable weak derivatives suggest a Sobolev space for `H¹`, while cocycles suggest cohomology. Check primary sources for source-specific conventions.
- If an unresolved choice changes the prediction, ask one focused question or request a tighter crop. Pause the dependent derivation. If the result is invariant across readings, say why and proceed.

## Check the physical premise

Identify the object and the conditions needed for the proposed interpretation. Check only the relevant constraints before calculating.

| Object | Decisive checks |
|---|---|
| State | A density matrix is Hermitian, positive semidefinite and has trace one. A zero eigenvalue is allowed. For a qubit, check that the Bloch vector has length at most one. |
| Measurement | Identify the basis or POVM. Its effects are positive semidefinite and sum to the identity. Compute probabilities with the Born rule and check their range and sum. |
| Dynamics | Distinguish a deterministic quantum channel (completely positive and trace preserving) from a trace-nonincreasing measurement branch. Its output trace gives the branch probability. Normalize the conditional state only for nonzero probability. |
| Operator or relation | State the domain, dimensions, units and assumptions needed for the step. For unbounded operators check common domains and self-adjointness where relevant. Distinguish generalized eigenstates from normalizable states. |
| Statistic or invariant | Check support, log base, degeneracies and representation dependence as applicable. Say which changes of basis, gauge or phase leave the prediction unchanged. |

If a premise fails, show the failed check and its consequence. Preserve the original data. Label any repair or substitute example explicitly. A short contradiction can fully answer a validity question.

## Connect a mathematical property to a measurement

1. Define the object and the properties that matter. Identify the physical system, the postulate or model connecting them, and any approximation. Give an intuitive reading with its limit.
2. Classify non-obvious links using the labels below. Explain the mechanism behind each label. For example, a basis change in the description preserves predictions when the state and effects transform together. Changing the apparatus while keeping the state fixed can change the statistics.
3. Use the user's system if specified. Otherwise choose the smallest system that exposes the effect. Give the state or Hamiltonian, measurement or control, a reproducible calculation, and a predicted probability, expectation, spectrum or correlation with units where applicable. Label simulations and thought experiments.
4. When inferring a state or mechanism from data, test whether another state or model gives the same observations. If so, exhibit a counterexample or a discriminating measurement. Distinguish ideal probabilities from finite-sample estimates and measured data.

| Mapping level | When to use it |
|---|---|
| Exact/formal / 严格形式对应 | An identity or defining relation within the stated theory. |
| Standard interpretation / 标准物理解释 | A physical postulate supplies the connection, e.g. the Born rule. |
| Model-dependent / 模型依赖 | A particular encoding, platform, Hamiltonian or approximation is required. |
| Analogy only / 仅作类比 | The similarity aids intuition. Specify where it breaks down. |
| No established correspondence / 尚无公认对应 | A scoped literature check found no established link. Insufficient input alone warrants uncertainty. |

## Choose the depth

Honor explicit scope and length. The following defaults apply to explanations once the input is well defined.

- **Concise / 简明** — Give the central meaning, decisive condition and one short calculation with a measurable consequence.
- **Standard / 标准** (default) — Lead with the answer, define the symbols that matter, then give a four-column table (property, mathematical meaning, physical consequence, mapping level and conditions). Work through a concrete example and state the inference limit.
- **Deep / 深入** — Add derivation steps, limiting cases, experimental limitations and brief self-check questions with answers. Include research gaps and applications when relevant to the request.

## Assess research claims

Cite authoritative sources near niche, uncertain or current claims. Before calling a link unexplored or an application new, check recent primary work and relevant reviews. State the date and scope, distinguish published results from what the search found, and qualify any absence claim. If search is unavailable, say novelty is unverified.

Label each proposed application that goes beyond the evidence as a hypothesis (假设). Give its mechanism, main obstacle and a calculation or observable that could refute it.

## Format for the destination

- In ordinary chat, use `$...$` for inline math and a separate `$$...$$` paragraph for displays, with blank lines around it. Keep simple displays on one source line. Avoid standalone Markdown-sensitive lines such as `=` or `-`.
- For GitHub Markdown, use a fenced `math` block without dollar signs for displays, especially matrices and aligned equations. It preserves the TeX row separator `\\`. Use `\mathrm{Tr}`, `\mathrm{diag}` and `\mathrm{supp}` in place of `\operatorname` on GitHub.
- Leave space before opening inline math, including after Chinese punctuation. Keep punctuation outside the formula. Use `\lvert`, `\rvert` and `\Vert` instead of raw pipes in tables. Use `\lbrace` and `\rbrace` for visible set braces.
- Check balances of delimiters, arguments and environments. When a preview is available, inspect the rendered matrix dimensions, subscripts and table columns, and look for macro errors or leaked TeX.
