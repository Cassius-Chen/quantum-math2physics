# QUANTUM: Math2Physics

**简体中文** · [English](README.md)

**在 Z 基下测得 0 的概率是 80%，能断定量子比特处于混态吗？** 不能。一个纯态和一个混态可以给出完全相同的 Z 基统计。换到 X 基，这两个候选态的差别就能测出来。

`$quantum-math2physics` 是一个中英文 Codex skill。它把量子公式、数学概念和论文截图里的符号与实际测量联系起来，解释推导用了哪些假设、能预测什么，以及哪些结论还需要额外证据。

[安装](#安装) · [使用方法](#使用方法) · [单量子比特](#示例一-单量子比特) · [量子相对熵](#示例二-量子相对熵)

## 安装

下载或克隆本仓库，将 [quantum-math2physics](skills/quantum-math2physics) 整个目录复制到以下任一位置，保留 `SKILL.md` 和 `agents/openai.yaml`。无需安装运行时依赖。

| 使用范围 | 复制后的目录 |
|---|---|
| 当前用户的所有项目 | `~/.agents/skills/quantum-math2physics/` |
| 单个项目 | `<项目根目录>/.agents/skills/quantum-math2physics/` |

在 Codex 中输入 `$quantum-math2physics` 调用。如果列表尚未刷新，重启 Codex。详见 [Codex 的技能目录说明](https://developers.openai.com/codex/skills/)。

## 使用方法

可用于量子力学、量子信息、凝聚态物理和量子场论。直接提问，或附上公式截图、LaTeX、Unicode 符号和上下文。默认跟随提问语言，也可以指定中文或英文。

```text
用 $quantum-math2physics 解释 Schmidt 分解。拿一对纠缠量子比特举例，算出能测到的关联。
```

```text
请用 $quantum-math2physics 深入解释 [x̂,p̂]=iℏ，并推导一维谐振子基态的不确定度乘积。
```

| 深度 | 回答内容 |
|---|---|
| 简明 | 直接结论、关键条件和一个短算例 |
| 标准（默认） | 定义与直觉、数学性质和物理意义的对照表、具体计算与测量能支持的结论 |
| 深入 | 补充推导、极限情形、实验限制和带答案的自测题 |

遇到模糊截图，skill 会先转写公式，标出可能改变结论的字符。若题设不成立，会指出哪一步检查失败。涉及研究空白或新应用时，会区分文献结果、有限检索结论和可检验的假设。

## 示例一 单量子比特

**问题**　在 Z 基下测得 0 的概率为 0.8，能确定量子态吗？

**不能。** 单量子比特的密度矩阵可以用实向量 $\mathbf{r}=(r_x,r_y,r_z)$ 表示，向量长度不能超过 1。三个分量分别是 Pauli 算符 X、Y、Z 的期望值。

```math
\rho=\frac{1}{2}\left(I+r_x\sigma_x+r_y\sigma_y+r_z\sigma_z\right)
```

| 数学性质 | 数学含义 | 物理意义 | 对应级别与条件 |
|---|---|---|---|
| $\rho\succeq 0$ 且 $\mathrm{Tr}(\rho)=1$ | 半正定且迹为一 | 合法密度矩阵 | 严格形式对应 |
| $\lVert\mathbf{r}\rVert=1$ | 密度矩阵的秩为一 | 纯态 | 严格形式对应，限单量子比特 |
| $P_Z(0)=(1+r_z)/2$ | 计算基下的第一个对角元 | 测得 0 的概率 | 标准物理解释，理想 Z 投影测量 |

由 $2P_Z(0)-1=0.6$ 得到 $r_z=0.6$。另外两个分量仍然未知。以下两个态都满足条件。

```math
\rho_{\mathrm{mix}}=\begin{pmatrix}0.8 & 0 \\ 0 & 0.2\end{pmatrix}
\qquad
\lvert\psi\rangle=\sqrt{0.8}\,\lvert 0\rangle+\sqrt{0.2}\,\lvert 1\rangle
```

**怎样区分这两个候选态？** 用相同方式重新制备量子比特，改测 X。混态的两个非对角元都是零，纯态密度矩阵的两个非对角元都是 0.4。它们的和就是 $r_x$。

```math
P_X(+)=\frac{1+r_x}{2}
```

| 候选态 | 在 Z 基测得 0 | 在 X 基测得 + |
|---|---|---|
| 上述混态 | 80% | 50% |
| 上述纯态 | 80% | 90% |

重复测量可以从统计上区分这两个候选态。若要重建任意未知单量子比特态，通常还需要 Y 基统计。

## 示例二 量子相对熵

**为什么换一个测量基，就可能丢掉区分两个态的全部信息？** 看下面的纯态与最大混态。

```math
\rho=\lvert+\rangle\langle+\rvert
=\frac{1}{2}\begin{pmatrix}1 & 1 \\ 1 & 1\end{pmatrix}
\qquad
\sigma=\frac{I}{2}
```

其中 $\lvert+\rangle=(\lvert0\rangle+\lvert1\rangle)/\sqrt{2}$。取自然对数。有限维下，若 $\mathrm{supp}(\rho)\subseteq\mathrm{supp}(\sigma)$ 成立，量子相对熵为

```math
S(\rho\Vert\sigma)=\mathrm{Tr}\left[\rho\left(\ln\rho-\ln\sigma\right)\right]
```

在各自的支撑空间上计算对数，约定 $0\ln 0=0$。若支撑条件不满足，相对熵为正无穷。本例中 $\rho$ 是纯态，且 $\ln\sigma=-(\ln 2)I$，所以 $S(\rho\Vert\sigma)=\ln 2$。交换两态后，相对熵为正无穷。

对两态做同一组测量。设 POVM 的测量效应为 $M_i$，两组结果概率分别为 $p_i$ 和 $q_i$。

```math
M_i\succeq 0,\qquad \sum_i M_i=I
```

```math
p_i=\mathrm{Tr}(M_i\rho),\qquad q_i=\mathrm{Tr}(M_i\sigma)
```

数据处理不等式给出了测量后经典 KL 散度的上界。

```math
D(p\Vert q)=\sum_{i:p_i>0}p_i\ln\frac{p_i}{q_i}\le S(\rho\Vert\sigma)
```

| 测量基与结果顺序 | 纯态分布 | 最大混态分布 | KL 散度 |
|---|---|---|---|
| Z 基（0，1） | $(1/2,1/2)$ | $(1/2,1/2)$ | $0$ |
| X 基（+，−） | $(1,0)$ | $(1/2,1/2)$ | $\ln 2$ |

Z 基测量只读出两态相同的对角元。改测 X 时，纯态总给出正号，最大混态给出正负号的概率各半，因而 KL 散度达到了上界。定义与不等式见 [Mark M. Wilde 量子信息论讲义第 19 讲，定义 2 与定理 4](https://markwilde.com/teaching/2015-fall-qit/lectures/lecture-19.pdf)。

## 验证与许可

[查看技能指令](skills/quantum-math2physics/SKILL.md) · [中英文评测与 GitHub 公式回归检查](tests/eval_cases.md) · [MIT 许可证](LICENSE)
