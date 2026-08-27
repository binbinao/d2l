# D2L 深度学习开发环境

《动手学深度学习》（Dive into Deep Learning）中文版 PyTorch 实现的学习与实践环境。

## 环境概览

| 组件 | 版本 |
|---|---|
| Python | 3.13.5 |
| PyTorch | 2.6.0 |
| torchvision | 0.21.0 |
| torchaudio | 2.6.0 |
| d2l | 1.0.3（`--no-deps` 安装，兼容 Python 3.13） |
| numpy | 2.3.5 |
| transformers | 4.57.3 |
| diffusers | 0.36.0 |
| gradio | 6.1.0 |
| tensorboard | 2.20.0 |
| wandb | 0.23.1 |

包管理使用 Poetry，依赖声明于 `pyproject.toml`。

## 项目结构

```
d2l/
├── d2l_zh/          # D2L 中文教材 notebooks（前置3 + 正文16章 + 参考文献）
├── .venv/           # Python 虚拟环境（gitignore）
├── cnn_example.ipynb
├── pyproject.toml
├── .gitignore
└── README.md
```

### 教材章节（d2l_zh/）

前置部分（无章号）：

| 目录 | 内容 |
|---|---|
| `chapter_preface/` | 前言 |
| `chapter_installation/` | 安装与配置 |
| `chapter_notation/` | 数学符号说明 |

正文（第 1–16 章）：

| 章号 | 目录 | 内容 |
|---|---|---|
| 1 | `01_chapter_introduction/` | 引言 |
| 2 | `02_chapter_preliminaries/` | 预备知识（张量、线性代数、微积分、概率） |
| 3 | `03_chapter_linear-networks/` | 线性神经网络（线性/softmax 回归） |
| 4 | `04_chapter_multilayer-perceptrons/` | 多层感知机 |
| 5 | `05_chapter_deep-learning-computation/` | 深度学习计算（模型构建、参数、GPU） |
| 6 | `06_chapter_convolutional-neural-networks/` | CNN 基础 |
| 7 | `07_chapter_convolutional-modern/` | 现代 CNN（AlexNet、VGG、ResNet 等） |
| 8 | `08_chapter_recurrent-neural-networks/` | RNN 基礎 |
| 9 | `09_chapter_recurrent-modern/` | 现代 RNN（GRU、LSTM、Seq2Seq） |
| 10 | `10_chapter_attention-mechanisms/` | 注意力机制与 Transformer |
| 11 | `11_chapter_optimization/` | 优化算法（SGD、Adam、学习率调度） |
| 12 | `12_chapter_computational-performance/` | 计算性能（多 GPU、并行） |
| 13 | `13_chapter_computer-vision/` | 计算机视觉（目标检测、分割、风格迁移） |
| 14 | `14_chapter_natural-language-processing-pretraining/` | NLP 预训练（Word2Vec、BERT） |
| 15 | `15_chapter_natural-language-processing-applications/` | NLP 应用 |
| 16 | `16_chapter_appendix-tools-for-deep-learning/` | 工具附录 |

附：`chapter_references/` 为参考文献。

## 学习路径

教材按渐进式设计，建议按章节顺序学习：

| 阶段 | 章号 | 重点 |
|---|---|---|
| 基础 | 1–5 | 张量操作、线性/softmax 回归、MLP、模型构建与参数管理 |
| 核心模型 | 6–10 | CNN/RNN 从零实现到现代架构，注意力机制与 Transformer |
| 优化与实践 | 11–13 | 优化算法、多 GPU 并行、计算机视觉应用 |
| NLP 应用 | 14–15 | Word2Vec/BERT 预训练，到情感分析、自然语言推理 |

## 快速开始

```bash
cd /Users/duobinji/Documents/GitHub/d2l
source .venv/bin/activate

# 安装依赖（如需要）
poetry install          # 或 pip install -e .

# 启动 Jupyter Notebook
jupyter notebook

# 实验跟踪
tensorboard --logdir=logs
wandb login
```

## 适配问题解决记录

1. **numpy 构建失败** — Python 3.13 移除 `distutils`，d2l 1.0.3 依赖的 numpy 1.23.5 无法构建。已升级到 numpy 2.3.5 并用 `--no-deps` 安装 d2l。
2. **依赖版本冲突** — d2l 1.0.3 依赖较旧版本，已在 `pyproject.toml` 中声明兼容的现代版本。

## 开发建议

1. **虚拟环境**：始终在 `.venv` 中工作
2. **依赖管理**：用 `pyproject.toml` 记录依赖
3. **实验跟踪**：TensorBoard 或 WandB
4. **代码规范**：遵循 PEP 8，使用类型注解

## 许可证

MIT。所使用的第三方库遵循各自许可证。
