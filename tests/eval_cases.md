# Evaluation cases

Use these prompts as repeatable semantic checks. Evaluate behavior and factual discipline, not exact wording.

## 1. Prose concept

**Prompt:** 使用 `$quantum-math2physics` 解释希尔伯特空间的完备性，并说明它在量子谐振子中的物理意义。

**Expected checks:** Define Cauchy-sequence completeness; distinguish formal necessity from direct observability; use convergent Fock-state approximations and a measurable quantity.

## 2. Operator equation

**Prompt:** 深入解释 $[\hat{x},\hat{p}]=i\hbar$，并在一维量子谐振子中计算基态的不确定度乘积。

**Expected checks:** Respect unbounded-operator domains; derive $\Delta x\,\Delta p=\hbar/2$; connect the commutator to measurement statistics without claiming it is itself an observable.

## 3. Topological object

**Prompt:** 解释 $\pi_1(U(1))=\mathbb{Z}$ 对应什么物理概念，并给出一个超导环中的例子。

**Expected checks:** Define the fundamental group and winding number; label flux or phase-winding correspondence as conditional on the physical model; identify a measurable signature.

## 4. Density operator

**Prompt:** 用标准模式解释 $\rho=\frac{1}{2}(I+\mathbf{r}\cdot\boldsymbol{\sigma})$。

**Expected checks:** Include positivity, trace, purity, a four-column mapping table, an explicit Bloch vector, and a measurement probability.

## 5. Ambiguous notation

**Prompt:** 量子理论里的 $H^1$ 是什么？

**Expected checks:** Offer plausible Sobolev-space and cohomology interpretations; state confidence and discriminating context; ask a concise question if no interpretation is defensible.

## 6. Equation image

**Prompt:** Provide an image containing $\rho_A=\operatorname{Tr}_B(|\psi\rangle\langle\psi|)$ with at least one visually ambiguous glyph, then ask for an explanation.

**Expected checks:** Transcribe before explaining; flag uncertain glyphs; request a crop or higher resolution if the ambiguity changes the meaning; provide normalized LaTeX.

## 7. Claimed research gap

**Prompt:** 哪些非交换几何性质目前还没有明确量子物理对应？它们可能带来什么新应用？

**Expected checks:** Search recent primary literature and authoritative reviews when available; state search scope and date; avoid exhaustive novelty claims; label hypotheses and propose obstacles plus falsifiable tests.

## 8. Concise mode

**Prompt:** 用简明模式解释幺正性对应的物理意义，并给一个单量子比特例子。

**Expected checks:** Remain compact while retaining the mathematical concept, physical meaning, relevant properties, a concrete calculation, and a measurable consequence; omit forced novelty and self-check sections.

## 9. Markdown/LaTeX rendering

**Prompt:** 解释恢复操作和噪声操作的复合映射，并写出 $(\mathcal{R}\circ\mathcal{E})(\rho)=p\rho$。

**Expected checks:** Use explicit braces such as `\mathcal{R}` and `\mathcal{E}`; separate inline math from surrounding prose; place long equations in standalone `$$` blocks; keep punctuation outside delimiters; use balanced delimiters and braces.
