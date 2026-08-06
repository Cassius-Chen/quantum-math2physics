# QUANTUM: Math2Physics

[简体中文](README_ZN.md) | [English](README.md)

`QUANTUM: Math2Physics` 是一个可复用的 Codex Skill，用于把量子领域中的文字概念、符号、LaTeX 公式或公式截图转换成严谨、直观且可计算的物理解释。

它会说明数学定义与性质、对应的物理概念、映射成立的条件，并在具体量子系统中给出计算和可测量结果。对于“尚未对应”或“潜在新应用”，Skill 会要求文献核查，并明确区分已有结果与尚未证实的假设。

## 项目解决什么问题

量子力学、量子信息、凝聚态和量子场论中的公式往往同时包含抽象数学结构与具体物理含义。常见困难包括：

- 只知道公式的计算规则，却不清楚它描述了什么物理对象；
- 把数学性质、物理可观测量和直觉类比混为一谈；
- 缺少能落到具体量子系统、计算过程和测量结果的例子；
- 面对歧义符号或公式截图时，在转写错误的基础上继续推导；
- 讨论“研究空白”或“新应用”时，把推测误写成已有结论。

本项目用固定流程连接“数学定义 → 物理解释 → 性质映射 → 具体系统计算 → 可测量结果”，并明确标注严格形式对应、标准物理解释、模型依赖、仅作类比和尚无公认对应。

## 主要功能

- 自动匹配用户语言，完整支持中文和英文回答；
- 接受自然语言、Unicode 数学符号、Markdown/LaTeX、混合文本和公式图片；
- 识别数学对象的类型、定义、假设、定义域以及关键数学性质；
- 将数学对象和各项性质映射到物理意义，并注明映射级别与成立条件；
- 选择最小且合适的量子系统，给出显式状态、算符或哈密顿量、计算过程及可测量结果；
- 检查归一化、厄米性、正定性、迹、本征值范围、单位和算符定义域；
- 对歧义符号给出候选解释和置信度，必要时请求更清晰的公式图片；
- 支持简明、标准和深入三种回答深度；
- 在讨论研究空白或潜在应用时，区分文献事实、有限检索结论和待验证假设。

## 安装方法

本项目不包含运行时脚本或第三方依赖。安装时只需让 Codex 能发现 `skills/quantum-math2physics` 目录：

1. 下载或克隆本仓库。
2. 将 `skills/quantum-math2physics` 整个目录复制到你的 Codex Skills 目录中，并保留 `SKILL.md` 和 `agents/openai.yaml`。
3. 重新加载 Codex 会话，然后通过 `$quantum-math2physics` 调用。

如果当前 Codex 工作区能够直接发现仓库内的 `skills/` 目录，也可以在仓库根目录中直接使用，无需复制。

## 使用方法

在提示中写出 `$quantum-math2physics`，并提供要解释的概念、公式或公式图片。例如：

```text
使用 $quantum-math2physics 解释 Schmidt 分解，并用两个纠缠量子比特给出可计算的例子。
```

也可以直接输入公式：

```text
请解释 [x̂,p̂]=iℏ 的数学性质和物理意义，并在一维量子谐振子中展示一个可测量结果。
```

若输入来自图片，Skill 会先转写为 LaTeX；若关键字符无法可靠辨认，会列出候选转写并请求高清原图或局部裁剪。

### 选择回答深度

- **简明**：核心概念、关键性质和一个紧凑计算。
- **标准**：默认模式，增加性质映射表和可测量结果。
- **深入**：增加推导、实验限制、经文献核查的研究空白、潜在应用和自测题。

可以在提示中直接指定，例如“请用简明模式回答”或“请深入解释并给出自测题”。

## 输入输出示例

输入：

$$\rho=\frac{1}{2}\left(I+r_x\sigma_x+r_y\sigma_y+r_z\sigma_z\right)$$

标准模式输出示例：

### Bloch 表示 → 单量子比特状态

#### 核心知识

- 数学概念：把 $2\times 2$ 密度矩阵展开到 Pauli 基；合法状态要求 $\lvert\mathbf{r}\rvert\le 1$。
- 物理概念：$\mathbf{r}$ 是 Bloch 向量，其分量是 Pauli 测量的期望值。

#### 数学性质与物理性质映射

| 数学性质 | 数学含义 | 对应物理性质 | 关系级别与条件 |
|---|---|---|---|
| $\rho\succeq 0$、$\mathrm{Tr}(\rho)=1$ | 半正定且迹为一 | 合法量子态与归一化概率 | 严格形式对应 |
| $\lvert\mathbf{r}\rvert=1$ | 密度矩阵秩为一 | 纯态 | 严格形式对应，仅限单量子比特 |

#### 具体量子系统中的例子

若超导量子比特的层析结果为 $\mathbf{r}=(0,0,0.6)$，则：

$$\rho=\operatorname{diag}(0.8,0.2)$$

因此，测得 $\lvert 0\rangle$ 的概率为 $0.8$。

## 示例二：量子相对熵的数据处理不等式

$$S(\rho\Vert\sigma)\ge\sum_i p_i\log\frac{p_i}{r_i}$$

量子相对熵定义为：

$$S(\rho\Vert\sigma)=\operatorname{Tr}\!\left[\rho\left(\log\rho-\log\sigma\right)\right]$$

对 POVM 测量 $\{M_i\}$，有：

$$M_i\ge 0,\qquad \sum_i M_i=I$$

$$p_i=\operatorname{Tr}(M_i\rho),\qquad r_i=\operatorname{Tr}(M_i\sigma)$$

因此，右侧是经典分布之间的 KL 散度 $D(p\Vert r)$。该不等式表示测量不能增加两个量子态之间的可区分性。

考虑单量子比特状态：

$$\rho=\lvert+\rangle\!\langle+\rvert=\frac{1}{2}\begin{pmatrix}1&1\\1&1\end{pmatrix},\qquad \sigma=\frac{I}{2}$$

取自然对数时：

$$S(\rho\Vert\sigma)=\log 2$$

- 在 $Z$ 基中测量，$p=r=(1/2,1/2)$，所以 $D(p\Vert r)=0$。
- 在 $X$ 基中测量，$p=(1,0)$、$r=(1/2,1/2)$，所以 $D(p\Vert r)=\log 2$，不等式取等号。

> 公式渲染说明：README 中的块级公式统一写在单个物理行内，例如 `$$E=mc^2$$`。这样即使某个 Markdown 渲染器未启用数学扩展，公式中的独立等号也不会被误解析成 Setext 标题下划线。

## 测试与验证

可重复的中英文语义测试与公式渲染回归测试见 `tests/eval_cases.md`。Skill 结构使用官方 `quick_validate.py` 验证。

## 项目结构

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

本项目采用 MIT License，详见 `LICENSE`。
