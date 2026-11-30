# ProtCell：面向单细胞蛋白组的基础模型

## 1. 研究背景

近年来，单细胞RNA测序（scRNA-seq）和单细胞多组学技术快速发展，但RNA表达并不能完全反映蛋白质水平。蛋白质作为细胞功能的直接执行者，对于细胞状态识别、免疫功能分析和疾病研究具有重要意义。

目前单细胞蛋白组研究主要面临三个问题：

- **检测面板不统一：** 不同实验检测的蛋白种类和数量存在差异。
- **数据整合困难：** 不同平台和批次之间存在技术偏差。
- **蛋白信息缺失：** 未检测蛋白无法直接获得，限制了下游分析。

针对这些问题，清华大学江瑞课题组提出了ProtCell，一种面向单细胞蛋白组的基础模型。

该模型整合约3.8亿个细胞、98个公开数据集，通过大规模预训练学习蛋白表达关系，实现细胞状态解析、蛋白表达重建和未测蛋白推断。

## 2. ProtCell模型架构

ProtCell的核心是利用Transformer学习不同蛋白之间的表达关系。

整体流程：

```text
单细胞蛋白组数据
       |
数据预处理与标准化
       |
统一蛋白词表
       |
蛋白身份编码 + 连续丰度编码
       |
Transformer Encoder
       |
Masked Abundance Modeling
       |
     下游任务
       |
  -------------------------
  |          |            |
细胞注释   蛋白重建    面板优化
```

### 2.1 统一蛋白词表

不同实验检测的蛋白面板不同，ProtCell首先建立统一的蛋白词表，将不同数据集中的蛋白映射到共享的Protein ID。

这样，即使两个实验检测的蛋白种类不同，也能够利用共同蛋白的信息进行联合建模。

### 2.2 连续丰度编码

与传统语言模型处理离散Token不同，蛋白表达量属于连续数值。

ProtCell分别对蛋白身份和表达丰度进行编码：

\[
E_i=E_{\mathrm{protein}}(p_i)+E_{\mathrm{abundance}}(x_i)
\]

其中，\(p_i\)代表蛋白身份，\(x_i\)代表蛋白表达丰度。连续丰度通过MLP映射为特征表示，再输入Transformer。

### 2.3 Masked Abundance Modeling

这是ProtCell最核心的预训练任务。

其思路类似BERT的Masked Language Modeling：

1. 随机选择部分蛋白。
2. 将对应蛋白丰度进行Mask。
3. 利用其他蛋白的表达信息预测被遮蔽的蛋白。
4. 比较预测值与真实值，计算训练损失。
5. 通过大规模自监督训练学习蛋白之间的关联关系。

例如：

| Protein | Expression |
|---|---:|
| CD3 | 2.35 |
| CD4 | 1.27 |
| CD8 | MASK |
| CD19 | 0.35 |
| CD56 | 1.83 |

模型根据其他蛋白的表达模式预测CD8的表达量，从而学习细胞内部的蛋白表达结构。

## 3. 主要应用

ProtCell主要提供以下几类下游应用。

| 应用 | 主要功能 |
|---|---|
| Cell Annotation | 细胞类型注释及迁移 |
| Batch Integration | 不同实验数据整合 |
| Protein Imputation | 未检测蛋白表达重建 |
| Unobserved Protein | 未测蛋白及功能状态推断 |
| Panel Search | 优化蛋白检测面板 |

其中，蛋白表达重建是一个重要应用。

例如，某个实验仅检测40种蛋白，模型可以利用已有蛋白表达模式推断未检测蛋白，从而扩展蛋白信息。

需要注意，模型预测值并不等于真实实验检测值，重要结果仍需独立实验验证。

## 4. 实验结果

论文从细胞注释、蛋白表达重建和蛋白面板优化等方面评估了模型性能。

部分报告结果如下：

| 评估任务 | 结果 |
|---|---:|
| 细胞注释Accuracy | 约0.98 |
| 细胞注释Macro F1 | 约0.98 |
| 跨批次迁移准确率 | 0.971～0.974 |
| 蛋白重建Pearson | 约0.586 |
| CytoVI蛋白重建Pearson | 约0.484 |
| AML克隆判别中位AUROC | 0.809 |

在蛋白面板优化中，研究探索了将128个候选蛋白缩减至60个或40个，在减少检测成本的同时尽可能保留生物学信息。

## 5. 国产GPU复现：MTT S5000

ProtCell另一个值得关注的亮点是，研究团队在摩尔线程MTT S5000上完成了全流程预训练复现。

主要涉及：

| 组件 | 作用 |
|---|---|
| MTT S5000 | GPU计算硬件 |
| MUSA | GPU计算软件平台 |
| Torch-MUSA | PyTorch适配 |
| MCCL | 多GPU通信 |
| BF16 | 混合精度训练 |

官方代码提供了CUDA和MUSA两套训练入口：

```text
ProtCell/
├── train.py
├── train_musa.py
├── configs/
├── databank/
├── models/
├── data_info/
└── notebooks/
```

其中：

- `train.py`：NVIDIA GPU训练入口。
- `train_musa.py`：摩尔线程GPU训练入口。
- `configs/`：模型及训练配置。
- `databank/`：数据处理。
- `models/`：模型代码。
- `notebooks/`：下游分析示例。

研究团队报告，两种平台训练得到的模型在主要定量评测指标上的差异约为0.2%。

需要强调，这个差异指模型评测指标，而非训练速度或GPU算力差异。

## 6. 代码与复现

项目地址：

https://github.com/hubwenbwen/ProtCell

### 6.1 环境准备

```bash
conda create -n protcell python=3.10 -y
conda activate protcell

git clone https://github.com/hubwenbwen/ProtCell.git
cd ProtCell

pip install -r requirements.txt
```

具体依赖版本需要根据CUDA或MUSA环境进行适配。

### 6.2 数据准备

模型输入为AnnData格式的`.h5ad`文件。

```python
import scanpy as sc

adata = sc.read_h5ad("protein_data.h5ad")

print(adata)
print(adata.var_names)
print(adata.uns)
```

主要需要提供：

- 统一后的蛋白名称。
- `adata.uns["technology"]`：实验技术类型。
- `adata.uns["preprocess"]`：数据预处理方式。

例如：

```python
adata.uns["technology"] = "CITE-seq"
adata.uns["preprocess"] = "CLR"
```

注意，以上信息必须与实际数据处理过程一致。

### 6.3 构建预训练数据集

```bash
python -m databank.DataBankCreator \
  --input_dir /path/to/preprocessed_h5ad \
  --out_dir ./databank_pretrain \
  --tokenizer ./data_info/tokenizer_all_vars.json
```

### 6.4 MUSA预训练

```bash
python train_musa.py \
  --config_path configs/pretrain_musa.yaml \
  base.metadata_path=./databank_pretrain/metadata.json \
  base.tokenizer_path=./data_info/tokenizer_all_vars.json \
  base.expr_name=protcell_pretrain
```

### 6.5 CUDA预训练

```bash
python train.py \
  --config_path configs/large-scale-new-10_config.yaml \
  base.metadata_path=./databank_pretrain/metadata.json \
  base.tokenizer_path=./data_info/tokenizer_all_vars.json \
  base.expr_name=protcell_pretrain_cuda \
  trainer.device=cuda
```

具体参数以官方仓库当前版本为准。

## 7. 总结与展望

ProtCell通过统一蛋白词表、连续丰度编码和Masked Abundance Modeling，实现了单细胞蛋白组数据的统一表示学习。

其主要价值包括：

1. 利用大规模预训练学习蛋白之间的表达关系。
2. 支持细胞类型注释和跨数据集迁移。
3. 推断未检测蛋白的表达信息。
4. 优化蛋白检测面板，降低实验成本。
5. 验证国产GPU在生命科学基础模型预训练中的应用能力。

从单细胞多组学发展趋势来看，未来值得关注的是将scRNA-seq、scATAC-seq、蛋白组、VDJ和空间组学整合到统一的多模态模型中。

例如，在肿瘤免疫研究中，联合转录组、染色质开放、蛋白表达、TCR克隆及空间位置，有望更全面地解析T细胞状态和肿瘤免疫微环境。

ProtCell目前主要解决蛋白组内部的表示学习与表达推断问题，但它为单细胞基础模型向多组学联合建模发展提供了新的研究思路。

**参考资料：**

1. ProtCell论文：[bioRxiv](https://doi.org/10.64898/2026.10.22.760932)
2. 官方代码：[GitHub - ProtCell](https://github.com/hubwenbwen/ProtCell)
3. MUSA训练配置：[pretrain_musa.yaml](https://github.com/hubwenbwen/ProtCell/blob/main/configs/pretrain_musa.yaml)