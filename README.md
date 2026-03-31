# Neumina Knowledge Base (Neumina KB)

> 面向女性健康领域的医疗级 RAG 知识引擎技术架构展示

[中文](#简介) | [English](#introduction)

---

## 简介

**Neumina KB** 是专为女性健康领域打造的专业知识检索增强系统（RAG），支撑智能体精准回答医学问题。

本项目仅开源技术文档，展示我们的设计理念与方法论，**不包含核心实现代码**。

### 核心技术定位

- **领域专注**：更年期症状管理、HRT治疗、营养补充、运动指导等女性健康全生命周期
- **技术深度**：Vision-First文档理解 + 混合检索 + 四层SOP管理
- **安全边界**：医疗级权威性分级 + 自动风险标记机制
- **规模指标**：75,000+ 知识切片，923份专业医学文献

---

## 技术亮点

### 🎯 Vision-First 文档处理

解决传统PDF解析的表格乱码、多栏布局错位、层级标题丢失问题。

```
PDF → PNG图片 → Vision大模型 → Markdown → 标题感知分块 → Embedding
```

**效果**：医学文献表格准确率从 **40% 提升至 95%+**

### 🔍 混合检索架构

三层检索 + 多层Rerank：

- **Dense检索**：HNSW向量索引（语义相似度）
- **BM25检索**：pg_trgm关键词匹配
- **RRF融合**：Reciprocal Rank Fusion多路结果融合
- **多层Rerank**：年份衰减、文档主导性、近重复抑制

### 📊 四层SOP知识管理

构建医疗级知识管理体系：

```
文档类型 → 内容形态 → 检索层级 → 切片打标
    ↓         ↓           ↓           ↓
指南/FAQ  参考文档/   主要/补充    机制/适应症/
          成分卡                    剂量/禁忌
```

**核心元数据**：authorityRank(1-7)、evidenceGrade(A-D)、urgencyLevel(red/yellow/green)

### 🤖 多智能体领域路由

6个健康智能体按知识域精准过滤，检索空间从 **75K 缩减至 15-25K**，精度提升 **3倍**。

---

## 文档导航

| 文档 | 内容 | 适合读者 |
|------|------|---------|
| [技术白皮书](docs/whitepaper.md) | 完整架构设计、技术细节、性能指标 | 技术决策者、架构师 |
| [API设计文档](docs/api-design.md) | 接口规范、认证机制、错误处理 | 后端开发者、API设计者 |

---

## 许可协议

本文档采用 [CC BY 4.0](LICENSE) 知识共享署名 4.0 国际许可协议。

您可以自由地：
- **共享** — 在任何媒介以任何形式复制、发行本作品
- **演绎** — 修改、转换或以本作品为基础进行创作

惟须遵守下列条件：
- **署名** — 您必须给出适当的署名，提供指向本许可协议的链接，同时标明是否作了修改
- **非商业性使用** — 如果您再混合、转换或者基于本作品进行创作，您必须基于与原先许可协议相同的许可协议分发您的贡献作品

---

## 关于 Neumina

Neumina 是一家专注于健康科技的创新公司，致力于通过AI技术为大众提供循证、个性化、安全的健康管理服务。灵芝（Lingzhi）Agent 是我们为围绝经期女性打造的智能健康助手项目。

**注意**：本仓库仅包含灵芝 Agent 项目的技术文档，不包含核心代码实现。

---

## 联系我们

如有问题或建议，欢迎通过以下方式联系：

- 📧 Email: tech@neumina.ai
- 🌐 Website: https://neumina.ai

---

<div align="center">

**Made with ❤️ by Neumina Team**

</div>

---

# Introduction

> Medical-grade RAG Knowledge Engine for Women's Health

## Overview

**Neumina KB** is a professional knowledge retrieval augmented system (RAG) designed for women's health, supporting intelligent agents to accurately answer medical questions.

This project only open-sources technical documentation to showcase our design philosophy and methodology. **Core implementation code is not included**.

## Core Technologies

- **Vision-First Document Processing**: Multi-modal document understanding
- **Hybrid Retrieval Architecture**: Dense + BM25 + Multi-layer Rerank
- **Four-layer SOP Knowledge Management**: Medical-grade authority classification
- **Multi-agent Domain Routing**: Precise knowledge filtering

## Documentation

- [Technical Whitepaper](docs/whitepaper.md) (Chinese)
- [API Design Document](docs/api-design.md) (Chinese)

## License

This documentation is licensed under [CC BY 4.0](LICENSE).

You are free to:
- **Share** — copy and redistribute the material in any medium or format
- **Adapt** — remix, transform, and build upon the material

Under the following terms:
- **Attribution** — You must give appropriate credit, provide a link to the license, and indicate if changes were made
- **ShareAlike** — If you remix, transform, or build upon the material, you must distribute your contributions under the same license as the original

## About Neumina

Neumina is a health technology company dedicated to providing evidence-based, personalized, and safe health management services through AI technology. The Lingzhi Agent is our intelligent health assistant project designed for perimenopausal women.

**Note**: This repository contains only technical documentation, not core implementation code.
