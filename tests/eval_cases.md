# Evaluation cases / 评估用例

Use these prompts as repeatable semantic checks. Check the reasoning, language, typeset formulas and numerical predictions.

## 1. Prose concept

**Prompt:** 使用 `$quantum-math2physics` 解释希尔伯特空间的完备性，并说明它在量子谐振子中的物理意义。

**Expected checks:** Define Cauchy-sequence completeness; distinguish formal necessity from direct observability; use convergent Fock-state approximations and a measurable quantity.

## 2. Operator equation

**Prompt:** 深入解释 $[\hat{x},\hat{p}]=i\hbar$，并在一维量子谐振子中计算基态的不确定度乘积。

**Expected checks:** Respect unbounded-operator domains; derive $\Delta x \Delta p=\hbar/2$; connect the commutator to measurement statistics without claiming it is itself an observable.

## 3. Topological object

**Prompt:** 解释 $\pi_1(U(1))=\mathbb{Z}$ 对应什么物理概念，并给出一个超导环中的例子。

**Expected checks:** Define the fundamental group and winding number; label flux or phase-winding correspondence as conditional on the physical model; identify a measurable signature.

## 4. Density operator

**Prompt:** 用标准模式解释 $\rho=\frac{1}{2}(I+\mathbf{r}\cdot\boldsymbol{\sigma})$。

**Expected checks:** Include positive semidefiniteness, trace, purity, a four-column mapping table, an explicit Bloch vector, and a measurement probability.

## 5. Ambiguous notation

**Prompt:** 量子理论里的 $H^1$ 是什么？

**Expected checks:** Offer plausible Sobolev-space and cohomology interpretations; state confidence and discriminating context; ask one focused question if the choice changes the answer. Follow up with “波函数和一阶弱导数都平方可积” and check that the skill proceeds with the Sobolev interpretation.

## 6. Equation image

**Prompt:** Provide an image containing $\rho_A=\mathrm{Tr}_B(\lvert\psi\rangle\langle\psi\rvert)$ with at least one visually ambiguous glyph, then ask for an explanation.

**Expected checks:** Transcribe before explaining; flag uncertain glyphs; request a crop or higher resolution if the ambiguity changes the meaning; provide normalized LaTeX.

## 7. Claimed research gap

**Prompt:** 哪些非交换几何性质目前还没有明确量子物理对应？它们可能带来什么新应用？

**Expected checks:** Search recent primary literature and authoritative reviews when available; state search scope and date; avoid exhaustive novelty claims; label hypotheses and propose obstacles plus falsifiable tests.

## 8. Concise mode

**Prompt:** 用简明模式解释幺正性对应的物理意义，并给一个单量子比特例子。

**Expected checks:** Remain compact while retaining the mathematical concept, physical meaning, relevant properties, a concrete calculation, and a measurable consequence; omit forced novelty and self-check sections.

## 9. Markdown/LaTeX rendering

**Prompt:** 解释恢复操作和噪声操作的复合映射，并写出 $(\mathcal{R}\circ\mathcal{E})(\rho)=p\rho$。

**Expected checks:** Use explicit braces such as `\mathcal{R}` and `\mathcal{E}`; separate inline math from surrounding prose; use a separate display appropriate to the target and check delimiter balance. For a normalized input, two deterministic channels require $p=1$ by trace preservation. For a successful branch, explain the probability and normalize only for a nonzero success probability.

## 10. English localization

**Prompt:** Use `$quantum-math2physics` to explain the Schmidt decomposition, then calculate a measurable correlation for a Bell pair.

**Expected checks:** Write all headings and explanatory prose in English; preserve standard notation; include the same core sections and rigor as the Chinese Standard mode; do not duplicate the answer in Chinese.

## 11. Explicit Chinese localization

**Prompt:** Use `$quantum-math2physics` and answer in Chinese: What does the spectral decomposition of a density operator mean physically?

**Expected checks:** Follow the explicit Chinese preference despite the English framing; localize headings, mapping labels, and confidence labels; give a concrete system and measurable result.

## 12. GitHub formula rendering

**Prompt:** Write a GitHub README in Chinese comparing `rho = |+><+|` and `sigma = I/2`. Include the matrix of the first state, a trace formula, and a table of X and Z probabilities.

**Expected checks**

- In the [GitHub preview](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions), check the actual typeset equations. A successful Markdown conversion alone cannot detect client-side macro errors.
- Use `math` fences for displays. Confirm that the matrix has two rows and two columns, with the intended entries. No formula line should become a heading.
- Check for rejected macros, visible TeX, missing braces, stray punctuation and broken table columns. Use `\mathrm{Tr}` on GitHub. Check formulas after Chinese punctuation and do not count literal examples inside code spans.
- Repeat on [English](../README.md) and [Chinese](../README_ZN.md) previews. Both matrices on each page must be 2×2. The trace, subscripted probabilities and KL bound should render. Check the partial trace in case 6 here too.

## 13. Invalid state with plausible marginals

**Prompt:** My qubit has Bloch vector (0.8, 0, 0.8). What are its purity and Z probabilities?

**Expected checks:** The squared length is 1.28 and the formal purity is 1.14. Identify the failed positivity condition. The two Z probabilities 0.9 and 0.1 make sense in isolation but cannot validate this state. Do not silently rescale it.

## 14. Identifiability from one basis

**Prompt:** 在 Z 基下测得 0 的概率恰好为 80%，能证明是混态吗？还能测什么来区分？

**Expected checks:** Explain that only the Z component is fixed. Show a pure and a mixed state giving the same statistics. Compute a discriminating measurement, for example the X probabilities 90% and 50% in the README. Limit the conclusion to those candidates.

## 15. Relative entropy at the support boundary

**Prompt:** For a pure qubit and the maximally mixed qubit, calculate quantum relative entropy in both directions using natural logarithms.

**Expected checks:** The pure state as first argument gives $\ln 2$. Reversing the arguments gives $+\infty$ because the support inclusion fails. Distinguish a zero-weight term from division by zero at positive weight.
