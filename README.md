# 🌟 PHMbench: 工业装备故障预测与健康管理社区

<div align="center">
  <img src="https://raw.githubusercontent.com/PHMbench/.github/main/pic/PHMbench.jpg" alt="PHMbench Logo" width="300"/>
  <p><strong>🔬 汇聚智慧，共建 PHM 生态的开源社区 🔬</strong></p>

  <p>
    <img src="https://img.shields.io/badge/状态-开源共建-brightgreen" alt="Status: Open Source"/>
    <img src="https://img.shields.io/badge/Python-%3E%3D3.10-3776AB" alt="Python >= 3.10"/>
    <img src="https://img.shields.io/badge/许可-Apache%202.0-green" alt="License: Apache 2.0"/>
  </p>
</div>

<div align="center">
  <a href="https://github.com/PHMbench/PHM-Vibench/blob/main/README_CN.md">核心框架中文说明</a> |
  <a href="https://github.com/PHMbench/PHM-Vibench/blob/main/README.md">Core Framework (EN)</a> |
  <a href="https://github.com/PHMbench/.github/blob/main/PRINCIPLES.md">社区设计原则</a> |
  <a href="https://github.com/PHMbench/.github/blob/main/GOALS.md">里程碑目标</a> |
  <a href="https://papers.phmsociety.org/index.php/phmap/article/view/4303">基准论文 (PHMAP)</a>
</div>

## 📖 目录
- [📋 社区概览](#-社区概览)
- [🧩 社区平台矩阵](#-社区平台矩阵)
- [🔔 最新动态](#-最新动态)
- [🚀 快速导航](#-快速导航)
- [👥 加入我们](#-加入我们)
- [📂 项目结构](#-项目结构)
- [🏛 许可证](#-许可证)
- [📎 引用方式](#-引用方式)

## 📋 社区概览

**PHMbench** 是一个聚焦故障预测与健康管理（Prognostics and Health Management, PHM）领域的开源社区。我们致力于连接全球 PHM 研究者和工程师，共同构建标准化的基准测试生态系统。我们的愿景是通过社区协作，推动 PHM 技术的发展与应用。

### 💡 社区愿景与价值

- 🌐 **开放协作**：构建开放、活跃的 PHM 研究与应用社区
- 🔍 **标准统一**：提供统一的评估标准和实验环境
- 🔄 **加速研究**：通用 pipeline 与模块化架构助力快速设计模型和算法
- 🧱 **资源聚合**：汇集高质量数据集、算法模型和工具

## 🧩 社区平台矩阵

PHMbench 社区目前包含以下公开仓库资产：

| 平台名称 | 描述 | 状态 |
|--------|------|------|
| [**PHM-Vibench**](https://github.com/PHMbench/PHM-Vibench) | 🏭 面向基础模型时代的统一工厂式工业振动信号基准评测框架 | ✅ 持续维护 |
| [**phm-data-factory**](https://github.com/PHMbench/phm-data-factory) | 🗄️ 独立、只读优先的 PHM 数据层（Apache IoTDB 主线 + CLI / Python / MCP 防腐工具） | 🛠️ `v0.2.1`（只读数据与 Agent 防腐层） |
| [**.github**](https://github.com/PHMbench/.github) | 📋 社区组织门户主页、架构设计原则（`PRINCIPLES.md`）、目标护栏（`GOALS.md`）与引用元数据 | ✅ 持续维护 |
| [**PHM_page**](https://github.com/PHMbench/PHM_page) | 🌐 PHM 领域学术论文与基准项目静态主页模板（示例指标为合成模板占位数据） | 📄 模板仓库 |
| [**PHMGA**](https://github.com/PHMbench/PHMGA) | 🤖 基于 LangGraph 双图架构的信号处理发现与故障诊断图智能体探索 | 📦 已归档（研究原型） |

## 🔔 最新动态

- **2026.12**: 📐 发布社区架构设计原则（`PRINCIPLES.md`）、量化目标护栏（`GOALS.md`）与五维模块化契约验证体系
- **2026.09**: 🗄️ 独立只读数据层 `phm-data-factory`（`v0.2.1`）抽离建立，支持工业时序只读访问与 Agent 防腐接入
- **2026.01**: 📄 `PHM-Vibench` 基准框架论文正式在线发表于 *PHM Society Asia-Pacific Conference*（DOI: `10.36001/phmap.2025.v5i1.4303`）
- **2025.08**: 🤖 `PHMGA` 故障诊断图智能体研究原型发布（现已转为只读研究归档）
- **2025.04**: 🔬 PHMbench 社区成立，核心工业振动基准平台启动建设

## 🚀 快速导航

可通过以下链接快速访问各项目文档与实验空间：

- **PHM-Vibench** - [🇨🇳 中文说明](https://github.com/PHMbench/PHM-Vibench/blob/main/README_CN.md) | [🇬🇧 English](https://github.com/PHMbench/PHM-Vibench/blob/main/README.md) | [📚 文档索引](https://github.com/PHMbench/PHM-Vibench/blob/main/docs/index.md) | [🏃‍♂️ 快速开始](https://github.com/PHMbench/PHM-Vibench/blob/main/docs/quickstart.md)
- **phm-data-factory** - [📚 项目说明](https://github.com/PHMbench/phm-data-factory/blob/main/README.md) | [🏃‍♂️ 10 分钟上手](https://github.com/PHMbench/phm-data-factory/blob/main/docs/QUICKSTART_ZH.md) | [🔌 接入指南](https://github.com/PHMbench/phm-data-factory/blob/main/docs/INTEGRATION_GUIDE.md)
- **社区治理与基准规范** - [⚖️ 组织级设计原则 (`P1`–`P6`)](https://github.com/PHMbench/.github/blob/main/PRINCIPLES.md) | [🎯 目标与护栏 (`G1`–`G5`)](https://github.com/PHMbench/.github/blob/main/GOALS.md) | [🤝 社区行为准则](https://github.com/PHMbench/.github/blob/main/contribution.md)
- **SwanLab 实验空间** - [📊 社区公开实验看板 (@PHMbench)](https://swanlab.cn/@PHMbench)

## 👥 加入我们

我们诚邀对 PHM 领域有兴趣的研究者和工程师加入社区！

### 📢 社区讨论组

<div align="center">
  <table>
    <tr>
      <td align="center">
        <a href="https://applink.feishu.cn/client/chat/chatter/add_by_link?link_token=c9fh4f62-5d01-42ff-bb1c-520092457e2d"><br>
          <strong>飞书讨论组</strong><br>
          <em>点击加入</em>
        </a>
      </td>
      <td align="center">
        <a href="https://join.slack.com/t/phmbench/shared_invite/zt-33zexd2px-uQWrrmN3pX4tSO0LtXeorA"><br>
          <strong>Slack 频道</strong><br>
          <em>点击加入</em>
        </a>
      </td>
    </tr>
  </table>
</div>

### 🤝 如何贡献

- 🐞 提交 Bug 报告与有界功能建议：[PHM-Vibench Issues](https://github.com/PHMbench/PHM-Vibench/issues)
- 💬 参与公开使用问答与研究讨论：[PHM-Vibench Discussions](https://github.com/PHMbench/PHM-Vibench/discussions)
- 🧪 参与测试、代码审查与提交 PR：请先阅读 [中文贡献指南](https://github.com/PHMbench/PHM-Vibench/blob/main/CONTRIBUTING_CN.md) 与 [社区行为准则](https://github.com/PHMbench/.github/blob/main/contribution.md)
- 📝 完善文档、配置示例与公开基准复核
- 🔧 贡献信号处理算子、数据集适配器与算法模型

## 📂 项目结构

```bash
📂 PHMbench
├── 📂 PHM-Vibench               # 🏭 面向工业振动信号的配置驱动基准评测框架
├── 📂 phm-data-factory          # 🗄️ 独立、只读优先的 PHM 数据层 (IoTDB & MCP)
├── 📂 .github                   # 📋 社区主页说明、PRINCIPLES.md、GOALS.md 与引用元数据
├── 📂 PHM_page                  # 🌐 PHM 学术项目主页静态模板
└── 📂 PHMGA                     # 📦 [已归档] 信号处理发现与故障诊断图智能体研究原型
```

## 🏛 许可证

本项目采用 [Apache License (Version 2.0)](https://github.com/PHMbench/.github/blob/main/LICENSE) 许可协议。各子平台、数据集及第三方组件可能有独立的许可说明，请参考相应仓库文档。

## 📎 引用方式

如果您在研究或工程中使用了 `PHMbench` 或 `PHM-Vibench`，请引用以下论文：

```bibtex
@inproceedings{li2025phmvibench,
  title     = {PHM-Vibench: A Unified and Factory-Style Vibration Benchmarking Framework for the Foundation Model Era},
  author    = {Li, Qi and Chen, Bojian and Li, Xuan and Chen, Qitong and Chen, Liang and Shen, Changqing and Lu, Lu and Qin, Zhaoye and Chu, Fulei},
  booktitle = {PHM Society Asia-Pacific Conference},
  volume    = {5},
  number    = {1},
  year      = {2025},
  note      = {2025 proceedings; published online January 13, 2026},
  issn      = {2994-7219},
  doi       = {10.36001/phmap.2025.v5i1.4303},
  url       = {https://papers.phmsociety.org/index.php/phmap/article/view/4303}
}
```

<div align="center">
  <br>
  <p>✨ 期待您的加入，共同推动 PHM 技术发展! ✨</p>
  <p>🌐 <b>PHMbench</b> - <i>汇集智慧，共创未来</i> 🌐</p>
</div>
