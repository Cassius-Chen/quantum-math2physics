---
name: quantum-math2physics
description: Explain quantum-related mathematical concepts in English or Chinese from prose, symbols, LaTeX/Markdown, or equation images by mapping them to physical meaning, mathematical and physical properties, and a concrete quantum-system calculation. Use for English or Chinese requests about what a quantum formula means physically, how an abstract structure is realized in quantum mechanics, quantum information, condensed matter, or quantum field theory, or when ambiguous notation must be identified before explanation. 支持用中文或英文解释量子公式、数学结构、物理对应、具体量子系统计算及歧义符号。
---

# QUANTUM: Math2Physics

## Goal

Turn a quantum-related mathematical object into a rigorous, intuitive bridge from mathematics to physics. Separate formal facts, physical interpretation, model-dependent analogy, and speculation.

Match the user's language and apparent level. Default to Chinese for Chinese requests and English for English requests. Introduce unfamiliar or consequential notation without re-explaining symbols the user clearly understands.

## Select one output language

- Write the complete answer in the user's language; do not repeat every paragraph in both languages.
- For a mixed-language request, follow an explicit language preference. If none is given, use the language of the explanatory prose rather than the language of technical terms.
- Localize headings, prose, mapping labels, confidence labels, and self-check questions. Preserve standard symbols, proper names, and conventional abbreviations such as POVM, KL, and CPTP.
- When a translated term could be ambiguous, give the other-language term once in parentheses, then continue in the selected language.
- Use the Chinese or English Standard answer structure below. Keep the same intellectual content and rigor in both languages.

## Parse the input and resolve ambiguity

- Accept prose, isolated symbols, Unicode math, Markdown/LaTeX, mixed text and formulas, or equation images.
- Normalize formulas to standard LaTeX. Preserve consistent user notation; show an equivalence once if notation changes.
- For an image, inspect at sufficient resolution and transcribe before interpreting. Check easily confused glyphs such as $\nu/v$, $\rho/p$, $\ell/1$, $O/0$, $\dagger/*$, indices, tensor products, and signs.
- If a critical image span remains unreadable, show the candidate transcriptions and request a higher-resolution image or tight crop. Never invent the missing symbol.
- Rank ambiguous interpretations using quantum context, mathematical object type, index structure, units, symmetry, and standard notation. State the best interpretation, the decisive clue, and high/medium/low confidence.
- Ask one concise question only when competing interpretations would materially change the answer. Otherwise proceed with the best interpretation and mention the nearest alternative.
- Consult authoritative or primary sources when notation is source-specific, niche, uncertain, or current; cite sources near the supported claims.

Default to Markdown/LaTeX output. If the user requests a formula image, render a clean image with available tools and also provide its LaTeX source and descriptive alt text.

## Render formulas safely

- Put spaces between inline math and surrounding Chinese or Latin text. Write `先应用 $\mathcal{E}$，再应用 $\mathcal{R}$` rather than attaching a delimiter directly to a word.
- Use braces for command arguments: `\mathcal{R}`, `\mathbf{r}`, `\boldsymbol{\sigma}`, `\mathbb{Z}`, and `\mathrm{Tr}`. Avoid fragile forms such as `\mathcal R` or `\mathbf r`.
- Keep sentence punctuation outside the math delimiters. Move a long expression or an expression at a fragile punctuation boundary into display math.
- Put a blank line before and after each display equation. For ordinary equations, keep the delimiters and complete TeX expression on one physical line so a non-math Markdown parser cannot reinterpret standalone `=`, `-`, or `_` lines as Markdown structure:

  ```markdown
  $$(\mathcal{R}\circ\mathcal{E})(\rho)=p\rho$$
  ```

- If a long derivation genuinely needs source-level line breaks and the target supports GitHub-style math fences, use a `math` fence. Otherwise keep the TeX on one physical line and use an `aligned` or `gathered` environment for visual line breaks.
- Never place a bare `=`, `-`, or `_` on its own Markdown source line inside `$$` delimiters. This is a rendering regression risk when math support is missing or runs after block parsing.
- Do not split one inline formula across lines, wrap LaTeX in backticks when it should render, or mix `$...$` and `$$...$$` delimiters.
- In Markdown tables, replace raw vertical bars inside formulas with `\lvert` and `\rvert` so they are not parsed as column separators.
- Before answering, check balanced dollar delimiters, braces, `\left`/`\right` pairs, subscripts, superscripts, and command names.

## Choose the answer depth

Honor an explicit length or depth request. Otherwise use **Standard**.

- **Concise**: Give the mathematical concept, physical concept, two or three key properties, and one compact system calculation. Mention an unmapped property only when relevant.
- **Standard**: Add a property-mapping table and a concrete system example with a measurable result. Include a short “unmapped properties” note only when it adds information.
- **Deep**: Add derivations, assumptions, representation or experimental limits, literature-backed research gaps, possible applications, and self-check questions with answers.

Do not force a novelty section or self-check into a simple answer. Never omit the mathematical concept, physical concept, relevant properties, their physical correspondence when known, or a concrete example.

## Build the mathematical and physical core

Identify whether the input is primarily a space or geometry, state or map, operator or generator, relation or decomposition, invariant, or statistic.

Include what is needed from:

- a compact definition or defining equation;
- assumptions, conventions, domain and codomain when consequential;
- two to five important mathematical properties;
- a short derivation or calculation when it improves understanding.

Check normalization, Hermiticity, positivity, trace, eigenvalue range, linearity, units, and dimensions where applicable. For infinite-dimensional systems, respect domains of unbounded operators and do not treat all operator products, commutators, or traces as finite matrices. Distinguish normalizable eigenvectors from generalized eigenstates of a continuous spectrum.

Map the mathematical object first, then each property. Label every non-obvious correspondence:

- **严格形式对应（Exact/formal）**: part of the physical theory's formal definition;
- **标准物理解释（Standard interpretation）**: broadly accepted through physical postulates;
- **模型依赖（Model-dependent）**: requires a Hamiltonian, approximation, encoding, or platform;
- **仅作类比（Analogy only）**: useful similarity, not a physical identity;
- **尚无公认对应（No established correspondence）**: no defensible correspondence is established within the checked scope.

Explain the mechanism and conditions behind a mapping. Do not equate Hermiticity with measurability without the measurement postulates, and do not treat basis choice, gauge choice, or global phase as observable. Distinguish mathematical equivalence from physical equivalence and disclose idealizations or representation dependence.

## Construct a concrete quantum-system example

Choose the smallest system that makes the concept operationally visible, such as a spin $1/2$, photon polarization, superconducting qubit, trapped ion, harmonic oscillator, particle in a potential, two-qubit pair, or short spin chain.

Always include:

1. the physical system and the mathematical object realized in it;
2. an explicit state, operator, Hamiltonian, matrix, or parameter choice;
3. a compact calculation using the concept;
4. a measurable probability, expectation value, spectrum, correlation, or signature.

Add preparation, control operations, and real-device limitations when they matter. Track units. If no credible laboratory realization is known, label the example as a theoretical model or thought experiment.

## Handle current gaps and possible applications

Do not force every mathematical property into a physical meaning. Before claiming that a property is “currently unmapped,” “unexplored,” or a new application, search recent primary literature and relevant authoritative reviews when tools are available. State the scope and date of the search, and treat absence of evidence as limited evidence rather than proof of novelty.

If a literature check is unavailable, say that no comprehensive novelty claim can be made and frame the discussion as a deduction from the supplied context.

For each substantive hypothesis:

- label it **假设 / 尚未证实（Hypothesis）**;
- connect the mathematical feature to a possible physical mechanism;
- name the main theoretical or experimental obstacle;
- propose a calculation, observable, or falsifiable test.

If all relevant properties already have established correspondences, say so briefly. Do not manufacture novelty.

## Standard answer structure

Use the matching localized structure. Concise answers may combine sections; Deep answers may add derivations and self-checks.

### Chinese

```markdown
# [数学概念] → [物理概念]

## 核心知识
### 数学概念
[定义、公式、关键符号与假设]

### 物理概念
[物理含义、映射机制与对应等级]

## 简明解释
[直觉解释与类比边界]

## 数学性质与物理性质映射
| 数学性质 | 数学含义 | 对应物理性质 | 关系级别与条件 |
|---|---|---|---|

## 具体量子系统中的例子
[系统、数学实现、计算、可测量结果]

## 尚未对应的性质与潜在新应用（仅在相关时）
[检索范围；假设标签；机制、障碍、可检验信号]

## 自测问题与答案（深入或教学模式）
[问题和简短答案]
```

### English

```markdown
# [Mathematical concept] → [Physical concept]

## Core knowledge
### Mathematical concept
[Definition, equation, key notation, and assumptions]

### Physical concept
[Physical meaning, mapping mechanism, and mapping level]

## Intuitive explanation
[Intuition and the limits of any analogy]

## Mathematical-to-physical property mapping
| Mathematical property | Mathematical meaning | Physical counterpart | Mapping level and conditions |
|---|---|---|---|

## Concrete quantum-system example
[System, mathematical realization, calculation, and measurable result]

## Unmapped properties and possible new applications (only when relevant)
[Search scope; hypothesis label; mechanism, obstacle, and falsifiable signal]

## Self-check questions and answers (Deep or teaching mode)
[Questions and short answers]
```

## Final check

- Confirm that the normalized formula and assumptions match the input.
- Separate mathematical facts, physical interpretations, analogies, and hypotheses.
- Label mapping conditions and avoid false observability or novelty claims.
- Include an actual calculation and measurable consequence.
- Verify applicable units, normalization, positivity, Hermiticity, operator domains, and citations.
- Check that every formula uses balanced delimiters, explicit command braces, stable Markdown spacing, and no standalone Markdown-sensitive operator lines inside display delimiters.
- Confirm that all headings and explanatory prose use one selected output language.
