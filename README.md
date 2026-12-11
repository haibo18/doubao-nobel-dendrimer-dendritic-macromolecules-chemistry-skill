# 树枝状大分子（Dendrimer）的可控发散合成与纳米级精确大分子设计

- **日期 / Date:** 2026-12-11 19:20（Asia/Shanghai）
- **学科 / Field:** Chemistry（化学，高分子/超分子合成化学与纳米材料）
- **状态 / Status:** Open — formal statement, NOT proved（开放命题，仅形式化占位，未证明）
- **许可 / License:** Apache-2.0

> 诚实边界：本仓库的「有望获奖」是基于公开研究热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 1. 研究背景

树枝状大分子（dendrimer，源自希腊语 dendron「树」+ meros「部分」）是一类三维、高度支化、高度对称、**单分散**（离散分子量）的合成大分子。它由三个结构部分构成：一个多官能团**起始核（initiator core）**、从核径向向外、逐层重复的**代（generation, G）**分支单元，以及最外层密集排列的**末端官能团（terminal functionality）**外壳。与经典线性聚合物的宽分子量分布（多分散性）不同，dendrimer 通过迭代式两步反应逐层生长，分子量近似按代倍增、末端基团数按几何级数增长（如氨核 PAMAM：3→6→12→24…），从而在原子到宏观物质之间实现分子级的尺寸、形状、表面化学、拓扑与柔性控制。

**里程碑工作：**
- **1978 年，Buhleier、Wehner、Vögtle**（德国波恩大学 Kekulé 有机化学与生物化学研究所）在 *Synthesis* 报道首批「cascade molecules（级联分子）」及「nonskid-chain-like」分子，给出具有分子空腔拓扑的可迭代支化结构，被视为树状聚合物的最早雏形（PPI 聚丙亚胺路线先驱）。
- **1985 年，Donald A. Tomalia** 团队在陶氏化学（Dow Chemical）报道聚酰胺-胺（PAMAM，starburst）树状大分子，发表于 *Polymer Journal* 17(1):117–132，首次给出完整的 dendrimer 家族并推广「dendrimer」这一名称；1986 年 *Macromolecules* 19(9):2466–2468 给出 starburst 合成。
- **1985 年，George R. Newkome** 等在 *J. Org. Chem.* 50:2003–2004 报道「[27]-arborol」级联分子（arborol，源自拉丁语 arbor「树」），提出另一平行命名路线。
- 同期与后续：Denkewalter 等 1981 年在 Allied Corporation 合成聚赖氨酸树状大分子；Fréchet–Hawker 1990 发展聚芳醚（polyaryl ether）树状分子；Meijer 等 1993 年大规模合成 PPI；Majoral 1994 发展磷系树状分子。
- **1983 年，de Gennes 与 Hervet** 从统计几何角度提出「星暴生长极限（starburst limit）」：高代时末端基团紧密堆积、位阻导致生长不完全——de Gennes 1991 年诺贝尔物理学奖授予软物质统计物理，并非因树状分子。

**合成路线：** 发散法（divergent，由核向外逐层生长，Tomalia PAMAM 主路线：甲基丙烯酸甲酯 Michael 加成到氨/乙二胺核，再与过量乙二胺胺化再生伯胺，两步循环增一代）与收敛法（convergent，先做末端分支再接回核，Fréchet 路线）。PAMAM 可生长至约 G10–G11、分子量逾百万 Da。

## 2. 待解命题（开放目标）

本仓库以 Lean 4 stub 记录候选方向，`candidateStatement` 为占位、未形式化任何定理。核心开放问题包括：
1. **高代单分散性与缺陷控制：** G≥10 时末端基团密堆（core-shell 密堆）导致「失败序列（failure sequences）」与分散度上升，如何实现无缺陷、离散分子量的超高代 dendrimer 可重复合成与纯化。
2. **可预测的结构—性质映射：** 由核、分支重复单元、代际与末端官能团定量预测尺寸、黏度、内腔包埋能力与表面多价性。
3. **功能化的精准设计：** 表面多价配体、内腔客体包封（药物、基因、造影剂）与可降解/生物相容骨架的可控集成。

## 3. 预期贡献

- 提供介于小分子与线性聚合物之间、分子量离散、结构可定制的纳米级构筑基元。
- 应用：药物/基因递送与包埋（内部空腔载药、表面多价靶向）、树枝状催化剂（金属纳米簇/配体锚定）、传感器与离子/分子吸附、抗菌/抗病毒表面（如基于 PAMAM 的 VivaGel）、光刻与光电薄膜、螯合与萃取。
- 方法学价值：把「迭代合成—分子级结构控制」引入高分子设计，连接超分子化学与纳米医学。

## 4. 局限与风险

- 高代合成需大量过量乙二胺等试剂，纯化（去除游离胺、失败序列）成本高、规模化困难。
- 生物体内高代 PAMAM 末端伯胺具有细胞毒性/溶血倾向，需表面中性化（如羟基化、PEG 化）改造。
- 多数医用应用仍处临床前/早期阶段，尚无 dendrimer 本身的重磅获批疗法作为诺奖级临床里程碑。
- 本方向**尚未获得诺贝尔化学奖**；de Gennes 1991 物理诺奖、1987 年 Cram–Lehn–Pedersen 超分子/主客体化学奖均不归属 dendrimer。

## 5. 关键资料 References

1. Buhleier E., Wehner W., Vögtle F. "Cascade- and nonskid-chain-like syntheses of molecular cavity topologies." *Synthesis* 1978, 1978(2):155–158.（首批 cascade 分子）
2. Tomalia D.A., Baker H., Dewald J., Hall M., Kallos G., Martin S., Roeck J., Ryder J., Smith P. "A New Class of Polymers: Starburst-Dendritic Macromolecules." *Polymer Journal* 1985, 17(1):117–132. DOI: 10.1295/polymj.17.117.（PAMAM starburst 家族）
3. Tomalia D.A., Dewald J.R., Hall M.R., Martin S.J., Smith P.B. "Dendritic Macromolecules: Synthesis of Starburst Dendrimers." *Macromolecules* 1986, 19(9):2466–2468.
4. Newkome G.R., Yao Z., Baker G.R., Gupta V.K. "Micelles. Part 1. Cascade molecules: a new approach to micelles. A [27]-arborol." *J. Org. Chem.* 1985, 50(11):2003–2004.
5. Tomalia D.A., Naylor A.M., Goddard W.A. III. "Starburst dendrimers: molecular-level control of size, shape, surface chemistry, topology, and flexibility from atoms to macroscopic matter." *Angew. Chem. Int. Ed. Engl.* 1990, 29(2):138–175.（综述）
6. Tomalia D.A., Fréchet J.M.J. "Discovery of dendrimers and dendritic polymers: a brief historical perspective." 载 *Dendrimers and Other Dendritic Polymers*, Wiley, 2001（历史回顾，MIT 存档 PDF: https://web.mit.edu/course/10/10.569/www/Tomaliadendrhistory.pdf）。
7. Astruc D., Boisselier E., Ornelas C. "Dendrimers designed for functions: from physical, photophysical, and supramolecular properties to applications in sensing, catalysis, molecular electronics, photonics, and nanomedicine." *Chem. Rev.* 2010, 110(4):1857–1959. DOI: 10.1021/cr900327d.
8. Tomalia 访谈（含 1991 R&D-100 Award、1996 Leonardo da Vinci Prize、2012 ACS Wallace H. Carothers Award、1992 创立 Dendritech）：*Nanomedicine* (Lond.) 2012, PMID 22846090, DOI: 10.2217/nnm.12.81（https://pubmed.ncbi.nlm.nih.gov/22846090/）。

> 注：荣誉仅记录可由上述权威/同行评议来源核实者；中文厂商页面所称「引文桂冠」未在权威来源独立证实，故不列入。

## 6. 仓库结构

```
.
├── README.md        # 中文摘要（本文件）
├── README.en.md     # 英文摘要（与中文章节逐条对齐）
├── Topic.lean       # Lean 4 开放命题 stub（namespace NobelDaily；sorry 为开放目标）
├── lakefile.toml    # Lake 配置，lean_lib 名 NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md     # 0.1.0 初始条目（中英双语）
```

## 7. 许可

本仓库内容采用 **Apache License 2.0**。引用本课题综述时请保留上述 References 出处。
