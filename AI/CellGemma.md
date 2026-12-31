# CellGemma：基于生物学基础模型的单细胞扰动预测与虚拟药物筛选

> Google DeepMind 开源生物学基础模型 CellGemma，通过基因级 Token、残差转录响应预测和数据集特异性解码器，实现对细胞药物、遗传及免疫干预响应的预测，为虚拟药物筛选与疾病机制研究提供新的计算框架。

## 1. 背景：从单细胞图谱到虚拟细胞

近年来，单细胞 RNA 测序（scRNA-seq）、Perturb-seq 和高通量药物筛选技术的发展，使研究人员能够在细胞分辨率下研究不同生物学干预的响应。

然而，传统研究仍面临一个重要问题：

**我们可以观察细胞在干预后的变化，但能否在实验之前预测细胞会如何响应？**

例如：

- 某种药物处理后，肿瘤细胞哪些基因会上调或下调？
- 某个基因敲除是否会激活细胞的代偿性生存通路？
- 不同细胞亚群对同一种药物是否具有不同的敏感性？
- 哪些药物可能提高肿瘤抗原表达，从而增强 CAR-T 细胞的杀伤能力？

传统方法通常需要针对不同细胞类型、药物浓度和遗传干预条件开展大量湿实验。由于可能的干预组合极其庞大，实验成本和时间成为重要限制。

2026 年 12 月，Google DeepMind 发布了开放生物学基础模型 **CellGemma**。

CellGemma 基于 Gemma 4 E4B 架构构建，专门用于预测人类细胞在药物、基因扰动、细胞因子和临床治疗等条件下的转录响应。

其核心思想是：

将单细胞表达谱转化为类似语言模型处理文本的基因序列，并通过模型学习细胞状态与生物学干预之间的关联，从而预测未实际测量的细胞响应。

官方资料：

- [Google DeepMind 官方发布文章](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)
- [CellGemma 技术报告](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf)
- [CellGemma Hugging Face 模型](https://huggingface.co/google/cellgemma-e4b)

---

## 2. CellGemma 模型概览

### 2.1 基本参数

| 参数 | CellGemma |
|---|---|
| 模型名称 | CellGemma |
| 开发团队 | Google DeepMind |
| 基础架构 | Gemma 4 E4B |
| 总参数量 | 约 8B |
| 有效参数量 | 约 4.5B |
| Transformer 层数 | 42 |
| 上下文长度 | 16K Tokens |
| 词表大小 | 约 282K Tokens |
| 专用人类蛋白编码基因 Token | 19,881 |
| 预训练数据 | 超过 5.64 亿单细胞表达状态 |
| 微调数据集 | 10 个公开扰动数据集 |
| 覆盖扰动数量 | 15,905 |
| 覆盖细胞系 | 235 |
| 覆盖组织谱系 | 20 |
| 模型许可 | Apache 2.0 |

需要注意，E4B 中的 4B 表示有效参数规模，而不是模型总参数量。模型采用 Per-Layer Embeddings（PLE），因此总参数量与有效参数量存在差异。

### 2.2 主要预测任务

CellGemma 支持四类主要干预：

| 干预类型 | 代表性任务 |
|---|---|
| Small Molecule | 预测小分子药物处理后的转录响应 |
| Genetic Perturbation | 预测 CRISPRi、CRISPRa 等基因扰动 |
| Cytokine | 预测 IFNG、TNF 等细胞因子刺激响应 |
| Clinical Treatment | 预测患者肿瘤微环境对临床治疗的响应 |

此外，模型也支持部分组合遗传扰动预测，例如同时干预两个基因，探索潜在的协同或代偿性效应。

这里需要强调：CellGemma 的主要预测目标是转录表达变化，而不是直接预测临床疗效、药物毒性或细胞死亡率。

---

## 3. 核心技术一：将基因表达转化为 Cell Sentence

### 3.1 传统语言模型与生物学基础模型

传统语言模型处理自然语言：

```text
The cell responds to treatment.
```

CellGemma 则将单细胞表达谱转化为基因 Token 序列。

例如，一个具有 T 细胞特征的表达谱可能包含：

```text
CD3D CD3E TRBC1 LCK LAT IL7R ...
```

普通语言模型通常会将陌生的基因名称拆分为多个子词 Token。

例如，一个基因名可能被拆分成：

```text
GENE_NAME -> GENE + _ + NAME
```

这种处理方式并不符合基因表达数据的天然结构。

CellGemma 扩展了 Gemma 4 的 Tokenizer，为近 20,000 个蛋白编码基因分配专用 Token，使每个基因能够作为一个完整的语义单元进行建模。

### 3.2 基因级 Token 的优势

主要优势包括：

1. **保留基因身份**：每个基因对应独立 Token，减少子词拆分带来的信息损失。
2. **提高序列压缩效率**：基因表达序列能够以更紧凑的形式输入模型。
3. **增强基因间关系学习**：模型可以学习不同基因在细胞状态及干预响应中的关联。
4. **适配单细胞表达数据**：表达谱可以通过排序后的基因序列进行表示。

CellGemma 的输入并不是简单地将全部基因名拼接在一起，而是采用特定的表达排序和任务格式。

通常，基线细胞表达会被处理成 Top 1,000 高表达基因的排序列表。

这一表示方式使单细胞转录组能够被统一纳入语言模型框架。

---

## 4. 核心技术二：Residual Response Prediction

这是 CellGemma 最重要的技术设计之一。

### 4.1 为什么不直接预测完整表达谱？

假设某个细胞在药物处理后测量了约 20,000 个基因的表达。

其中：

- 大量基因在干预后保持相对稳定；
- 一部分基因变化属于普遍的细胞应激响应；
- 只有一部分基因变化与具体药物的特异性作用相关。

如果直接预测完整的扰动后表达谱，模型需要同时学习大量不变的背景表达和干预相关变化。

CellGemma 采用残差预测策略，重点学习相对于群体平均响应的特异性变化。

### 4.2 数学表达

设：

- \(x_c\)：细胞 \(c\) 的基线表达；
- \(d\)：药物或其他生物学干预；
- \(y_{c,d}\)：干预后的真实表达；
- \(\mu_d\)：该数据集内干预 \(d\) 的群体平均响应；
- \(\Delta_{c,d}\)：细胞特异性的残差响应。

则可以表示为：

\[
y_{c,d}=\mu_d+\Delta_{c,d}
\]

CellGemma 的核心目标是预测：

\[
\hat{\Delta}_{c,d}
=
f_{\theta}(x_c,d,\mu_d)
\]

最终通过：

\[
\hat{y}_{c,d}
=
\mu_d+\hat{\Delta}_{c,d}
\]

重建扰动后的表达状态。

这里的 \(\mu_d\) 是经验性的群体平均响应，并不是一个固定的生物学规律。

### 4.3 为什么残差预测更有价值？

假设某种药物在多数肿瘤细胞中都会诱导相似的应激反应。

但在部分细胞中：

- 凋亡相关基因表达显著增加；
- 代偿性生存通路被激活；
- 药物靶点表达发生特异性变化。

这些细胞特异性响应才是药物敏感性或耐药性研究中更值得关注的信号。

残差预测能够减少对普遍响应的重复建模，将学习重点转向不同细胞状态之间的差异。

---

## 5. 核心技术三：两阶段预测架构

CellGemma 并不是单一模型直接输出完整的连续表达矩阵，而是采用两阶段架构。

### 5.1 Stage 1：CellGemma

第一阶段是基于 Gemma 4 E4B 的自回归语言模型。

输入包含：

- 任务描述；
- 干预信息；
- 基线细胞表达；
- 数据集的平均响应预测。

模型输出排序后的残差差异表达基因 Token。

例如：

```text
+GENE_A
+GENE_B
-GENE_C
-GENE_D
+GENE_E
```

其中：

- `+GENE` 表示预测上调；
- `-GENE` 表示预测下调。

输出基因按照预测的残差变化幅度进行排序。

这一阶段主要完成：

**基因级别的差异表达方向及相对重要性预测。**

### 5.2 Stage 2：ExpressionDecoder

第二阶段是数据集特异性的轻量级 MLP 解码器。

Stage 1 输出的是离散化、排序后的基因 Token，而下游分析通常需要连续的表达量和 log-fold change。

ExpressionDecoder 将以下信息结合：

- Stage 1 预测的基因排序；
- 基线表达；
- 平均响应相关信息。

最终输出连续的扰动后表达向量及 log-fold change（LFC）。

其逻辑可以概括为：

```text
CellGemma
    |
    | Ranked residual DEG tokens
    |
    v
ExpressionDecoder
    |
    | Continuous expression / LFC
    |
    v
Predicted perturbation response
```

### 5.3 数据集特异性解码器

虽然 CellGemma 主模型可以统一处理多种扰动类型，但 ExpressionDecoder 需要根据对应数据集选择。

例如：

| 类型 | 代表性 Decoder |
|---|---|
| Small Molecule | Tahoe、L1000、Emerald Bay、SciPlex |
| CRISPR | Replogle、VCC、Norman 等 |
| Cytokine / Clinical | Parse、Dong、Tisch 等 |

因此，不能认为任意单细胞表达矩阵都可以直接使用任意一个 Decoder。

模型输入预处理、数据集适配以及 Decoder 匹配，是实际部署时需要重点关注的环节。

---

## 6. CellGemma 的训练策略

CellGemma 的训练主要包含两个阶段。

### 6.1 第一阶段：单细胞表达预训练

模型首先利用大规模非扰动单细胞 RNA-seq 数据学习细胞表达状态。

训练数据来源包括：

- scBaseCount；
- Human Cell Atlas（HCA）；
- CZ CELLxGENE；
- 其他相关单细胞数据资源。

预训练数据超过 5.64 亿单细胞表达状态，约对应 5000 亿 Tokens。

这一阶段的目标是建立模型对细胞类型、表达模式以及基因关联的基础表示能力。

### 6.2 第二阶段：扰动响应微调

模型进一步使用 10 个公开扰动数据集进行微调。

覆盖：

- 小分子药物；
- 单基因 CRISPR 扰动；
- 组合遗传扰动；
- 细胞因子刺激；
- 临床治疗相关数据。

通过这些数据，模型学习不同干预条件与细胞表达变化之间的映射关系。

这一训练策略可以理解为：

```text
Large-scale scRNA-seq
          |
          v
Cell State Representation Learning
          |
          v
Perturbation Fine-tuning
          |
          v
CellGemma
          |
          v
Virtual Perturbation Prediction
```

与仅依赖单一 Perturb-seq 数据集训练的模型相比，CellGemma 试图通过多来源数据提高不同扰动类型之间的迁移能力。

---

## 7. Benchmark：模型性能如何？

根据 CellGemma 技术报告，模型在 32 个留出测试场景中进行了评估，并与 8 种竞争方法进行了比较。

报告中的关键结果为：

| 模型 | Pearson Delta 信号恢复比例 |
|---|---:|
| CellGemma | 48.9% |
| Population Mean-shift Baseline | 32.7% |
| TxPert | 约 31% |

CellGemma 在论文所使用的差异表达相关指标上，恢复了约 49% 的可实现生物学信号。

与群体平均响应基线相比，模型取得了更好的表现。

这一结果的意义在于：

很多扰动预测模型在跨场景评估中难以稳定超过简单的平均响应基线。

CellGemma 则表明，利用基因级 Token、细胞基线状态和残差预测，有机会进一步学习细胞特异性响应。

需要注意：

- 48.9% 不是药物预测准确率；
- 不是药物有效率；
- 不是临床成功率；
- 也不是预测细胞死亡的概率。

它是论文定义的生物学信号恢复指标。

模型在不同数据集、细胞类型及扰动条件下的泛化能力仍需分别评估。

---

## 8. 实验验证：CAR-T 细胞疗法的潜在增敏策略

CellGemma 的一个重要应用案例是 GPNMB CAR-T 肿瘤研究。

### 8.1 研究背景

CAR-T 细胞疗法依赖肿瘤细胞表面的特定抗原进行识别。

GPNMB 是研究中关注的肿瘤相关抗原之一。

当肿瘤细胞表面 GPNMB 表达不足时，GPNMB CAR-T 细胞可能难以有效识别并杀伤肿瘤细胞。

研究人员希望寻找能够提高 GPNMB 表达的干预方式，从而增强 CAR-T 细胞对肿瘤细胞的杀伤能力。

### 8.2 虚拟筛选流程

研究团队利用 CellGemma 开展：

- 近 20,000 个人类基因的虚拟遗传扰动筛选；
- 15,000 种化合物的虚拟药物筛选；
- 超过 100 万次虚拟模拟。

通过预测不同干预对 GPNMB 表达的影响，筛选潜在候选药物。

整体流程：

```text
GPNMB-low / GPNMB-negative Tumor Cells
                    |
                    v
          CellGemma Virtual Screen
                    |
        +-----------+-----------+
        |                       |
        v                       v
Genome-wide Perturbation   Chemical Screening
        |                       |
        +-----------+-----------+
                    |
                    v
          Candidate Compounds
                    |
                    v
        Wet-lab Experimental Test
                    |
                    v
     GPNMB Surface Protein Validation
                    |
                    v
          GPNMB CAR-T Co-culture
                    |
                    v
        Tumor Cell Killing Analysis
```

### 8.3 实验结果

研究团队对模型推荐的候选干预进行了前瞻性实验验证。

在部分甲状腺癌细胞模型中，候选化合物能够：

1. 提高肿瘤细胞表面 GPNMB 表达；
2. 增强 GPNMB CAR-T 细胞对肿瘤细胞的杀伤作用。

但不同细胞系之间的响应存在差异。

该研究证明了模型指导虚拟筛选并生成可验证实验假设的可行性。

需要强调，这属于体外研究的概念验证，不能直接推导为患者临床获益或已建立的治疗方案。

---

## 9. 与其他单细胞扰动预测模型的比较

目前常见的单细胞扰动预测方法包括 scGen、CPA、GEARS、TxPert 等。

| 模型 | 主要方法 | 核心特点 |
|---|---|---|
| scGen | VAE | 潜在空间中的细胞状态迁移 |
| CPA | Conditional VAE | 建模药物、剂量及细胞条件 |
| GEARS | Graph Neural Network | 利用基因关系网络预测遗传扰动 |
| TxPert | Transformer | 融合生物学先验进行扰动预测 |
| CellGemma | Gene-token LLM | 基因级 Token + 残差响应预测 |

CellGemma 的主要区别：

- 将基因表达序列化为语言模型输入；
- 使用专门的基因 Token；
- 采用残差差异表达预测；
- 通过 ExpressionDecoder 重建连续表达；
- 统一覆盖多种干预类型。

需要注意，CellGemma 并不意味着在所有任务中都优于其他模型。

实际比较时应考虑：

- 训练集与测试集是否独立；
- 是否存在细胞类型泄漏；
- 是否属于同药物泛化或跨药物泛化；
- 是否属于组合扰动预测；
- 评价指标是否一致；
- 是否能够超过简单统计基线。

---

## 10. 在单细胞与空间组学中的潜在应用

对于单细胞转录组、空间转录组及单细胞 ATAC 研究，CellGemma 具有较大的拓展空间。

### 10.1 scRNA-seq：细胞类型特异性药物响应预测

假设已有单细胞 RNA-seq 数据，并完成细胞注释。

```text
scRNA-seq
    |
    v
Cell Type Annotation
    |
    v
Baseline Expression
    |
    v
CellGemma Drug Prediction
    |
    v
Predicted Differential Expression
    |
    v
Pathway Enrichment
    |
    v
Drug Sensitivity / Resistance Hypothesis
```

可以探索：

- 不同细胞亚群对药物的差异响应；
- 药物诱导的凋亡相关通路；
- 潜在耐药细胞群；
- 药物处理后细胞状态迁移。

### 10.2 Visium：空间药物响应预测

对于 Visium 空间转录组，可以结合：

- `adata.X`：表达矩阵；
- `adata.obs['celltype']`：细胞类型注释；
- `adata.obs['region']`：组织区域；
- `adata.obsm['spatial']`：空间坐标。

理论上可以预测不同空间区域的转录响应。

例如：

```text
Visium h5ad
    |
    v
Spot Baseline Expression
    |
    v
CellGemma Perturbation Prediction
    |
    v
Predicted Gene Expression / LFC
    |
    v
Spatial Visualization
    |
    v
Region-specific Drug Response Analysis
```

潜在研究问题：

- 肿瘤核心与边缘区域是否具有不同药物响应？
- 免疫浸润区域是否表现出不同的细胞因子响应？
- 肿瘤细胞与免疫细胞的潜在药物响应是否存在差异？

需要注意，Visium spot 通常包含多个细胞的混合表达。

CellGemma 并不会自动完成空间去卷积，也不能仅凭空间表达预测直接证明细胞间因果关系。

### 10.3 scATAC-seq：从转录响应到调控机制

CellGemma 原生输入主要是 RNA 表达，而不是 ATAC peak 矩阵。

因此，对于单细胞 ATAC-seq，需要额外建立 ATAC 与 RNA 之间的关联。

例如：

```text
scATAC-seq
    |
    v
Peak Accessibility
    |
    v
Gene Activity / RNA-ATAC Integration
    |
    v
CellGemma Predicted DEGs
    |
    v
TF Motif Enrichment
    |
    v
Candidate Regulatory Network
```

可进一步结合：

- ArchR；
- Signac；
- SnapATAC2；
- SCENIC；
- chromVAR；
- peak-to-gene linkage。

通过整合预测的差异表达基因与开放染色质区域，探索潜在的转录因子调控网络。

但需要强调：这是一种拓展分析框架，并非 CellGemma 原生支持的 ATAC 预测功能。

---

## 11. CellGemma 的局限性

尽管 CellGemma 展示了较好的研究潜力，但仍存在若干限制。

### 11.1 转录响应不等于真实药物疗效

模型主要预测基因表达变化。

但药物实际疗效还受到以下因素影响：

- 蛋白质表达；
- 药物代谢；
- 细胞存活；
- 细胞周期；
- 微环境；
- 药物毒性；
- 免疫相互作用。

因此，预测的差异表达不能直接等价于药物有效性。

### 11.2 跨数据集泛化能力仍需验证

不同单细胞数据集可能存在：

- 测序平台差异；
- 基因捕获效率差异；
- 细胞类型组成差异；
- 表达分布差异；
- 扰动实验设计差异。

这些因素可能影响模型的预测表现。

### 11.3 数据集特异性 Decoder 的限制

CellGemma 主模型可以处理多种扰动，但 ExpressionDecoder 与特定数据集关联。

因此，实际应用中需要确保输入数据与 Decoder 的适配性。

### 11.4 不能直接用于临床决策

CellGemma 是研究用途的生物学基础模型。

所有生物学预测均需要通过实验验证，不能直接用于临床诊断、患者治疗或医疗决策。

---

## 12. 总结

CellGemma 将语言模型技术应用于单细胞扰动预测，提出了一种结合基因级 Token、残差响应预测和数据集特异性解码器的生物学基础模型架构。

其主要技术特点包括：

1. 利用专用基因 Token，将基因表达转化为 Cell Sentence；
2. 通过大规模单细胞表达预训练建立细胞状态表示；
3. 通过多来源扰动数据微调，学习干预与细胞响应的关联；
4. 采用 Residual Response Prediction，重点建模细胞特异性变化；
5. 通过 ExpressionDecoder 将排序基因 Token 转换为连续表达和 LFC；
6. 在 CAR-T 肿瘤研究中展示了虚拟筛选与湿实验验证的可行性。

从生物信息学发展趋势来看，单细胞分析正在从传统的描述性研究，逐渐向预测性和机制探索方向发展。

未来，CellGemma 与 Perturb-seq、空间组学、单细胞 ATAC-seq 以及药物筛选数据的结合，可能进一步推动虚拟细胞研究的发展。

**其真正的价值并不是取代湿实验，而是帮助研究人员更高效地筛选候选药物、提出机制假设，并将有限的实验资源集中于更有潜力的研究方向。**

---

## 参考资料

1. Google DeepMind. [CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/). 2026.
2. Google DeepMind. [Predicting Transcriptional Responses to Diverse Perturbations with CellGemma](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf). Technical Report, 2026.
3. Google. [CellGemma Model Card](https://gemma.ai/models/cellgemma/model-card/).
4. Google. [CellGemma Inference Documentation](https://gemma.ai/models/cellgemma/inference/).
5. Hugging Face. [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b).
6. [scGen](https://github.com/theislab/scgen).
7. [CPA](https://github.com/theislab/cpa).
8. [GEARS](https://github.com/snap-stanford/GEARS).
