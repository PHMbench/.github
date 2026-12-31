# Project Design Principles

- **Project**: PHMbench Ecosystem (`PHM-Vibench` / `PHMFactory`, `phm-data-factory`, `.github`, `PHM_page`; `PHMGA` archived, `Awesome-PHM-Paper-Agent` retired)
- **Last Updated**: 2026-12-31
- **Scope**: Two-tier constitutional governance across the PHMbench organization. Tier 1 (`PHMbench/.github/PRINCIPLES.md`, `P1`–`P6`) governs cross-repository architecture, user-facing release qualification, minimal default packaging, external CLI/MCP anti-corruption boundaries, two-consumer abstraction discipline, and single-source-of-truth portal gates. Tier 2 (`PHM-Vibench/PRINCIPLES.md`, `P7`–`P11`, merging and superseding `PHM-Vibench/CORE.md`) governs intra-framework `PHMFactory` training-kernel trade-offs (`Data × Model × Task × Loss` orthogonal assembly, static preflight sets, asset-first split & task firewall, raw SI physical-unit state fidelity, and canonical `[B, L, C_max]` tensor layout). Active repositories link to Tier 1 via a single-line pointer in root `AGENTS.md`; whenever a Tier-2 rule conflicts with Tier-1 `P1`–`P6`, Tier-1 holds constitutional precedence.

---

## P1: 实验语义保真优先于运行期容错降级 (Execution Fidelity Over Silent Fallbacks)

- **裁决规则 (Decision Rule)**: 当请求的实验语义严格保真（`requested experiment = executed experiment`）与运行期自动容错或隐式降级便利性冲突时，优先选择请求的实验语义严格保真并在责任归属边界立即失败退出，因为静默回退（如 CUDA 失败退回 CPU、跳过损坏样本、自动修补标签通道或丢弃已声明指标）会在用户不知情时篡改实验五元组语义，产出的失真基准结论比显式报错昂贵得多。
- **适用边界与例外 (Boundary & Escape Hatch)**: 严格适用于 `PHMFactory` 的训练、评估、配置合成（`analyze_config`）与预检（`preflight`）全链路。例外场景仅限大规模历史数据一次性迁入存储底座的离线批处理命令（如 `phm-data-iotdb import`），允许用户通过显式命令行参数（如 `--continue-on-error`）开启容错，但必须在落盘报告中完整列出失败样本 ID 且禁止伪造数据集完整性摘要；遇到现有配置契约无法表达的跨平台差异时，必须暂停并升级人工拍板扩展配置协议，严禁植入隐式环境特判。
- **反例警示 (Anti-Pattern)**: 当配置声明 `trainer.device=cuda` 或请求三阶段预训练微调而当前环境无可用 GPU 或某阶段权重缺失时，框架仅打印 `WARNING` 便自动切回 CPU、截断跳过后续阶段或返回 `None` 充当运行成功。

## P2: 窄口径科学认证面优先于功能与原型广度 (Verified Narrow Surface Over Feature Breadth)

- **裁决规则 (Decision Rule)**: 当小范围端到端科学复核基线（`baseline_valid`）的稳定主干发包节奏与多任务流水线覆盖广度、前沿论文新特性展示或探索性原型维护冲突时，优先选择收缩公开支持面并强制隔离或归档未认证资产以保障稳定发包，因为基准社区的公信力取决于每一个正式发布结果能否被独立复算，任由未复核特性滞留主线会长期阻塞 `main` 合流与 `PyPI` 交付。
- **适用边界与例外 (Boundary & Escape Hatch)**: 核心故障诊断主线（如 `Pipeline_01`）一旦配齐至少一组完整复核的标准基线（如 MFPT 三随机种子复验或确定性仿真基准），即刻冻结范围、同步 `main` 并发布 `PyPI`；在 `dev` 或独立课题分支上允许推进尚未达 `baseline_valid` 的候选流水线（如 `Pipeline_02`、`Pipeline_06`），但必须显式标注支持等级且不得破坏既有认证基线。脱离核心工程维护周期的探索性仓库（如 `PHMGA`）直接转入只读归档（GitHub Archive），已裁撤仓库（如 `Awesome-PHM-Paper-Agent`）彻底下线；任何归档原型或实验性流水线若需晋升为官方正式支持能力，必须升级人工拍板并通过端到端科学复核门禁。
- **反例警示 (Anti-Pattern)**: 为追求与论文描绘的“多任务大一统生态”表面一致，任由未完成复核的多流水线改动与论文专属代码（`paper/p01–p09`）卡住 `v0.3.0` 正式发包长达数月，或将已停止工程维护的 `PHMGA` 原型与含合成占位数字的 `PHM_page` 模板在组织首页包装为活跃可用平台。

## P3: 零守护进程轻量默认核优先于重型底座与全量预装 (Zero-Daemon Minimal Core Over Heavy Default Stack)

- **裁决规则 (Decision Rule)**: 当受限计算环境（如无 Docker 权限、无外网追踪服务的高校 SSH/Slurm GPU 节点）的零外部守护进程与最小依赖开箱体验同 Apache IoTDB 企业级时序库统一运行或全量基础模型及实验追踪库预装冲突时，优先选择零守护进程与最小科学计算依赖核作为默认安装路径，因为过高的基础设施部署门槛与版本锁死冲突会在首次上手的五分钟内直接劝退外部算法研究者。
- **适用边界与例外 (Boundary & Escape Hatch)**: 默认 `pip install phmfactory` 仅允许包含运行核心配置解析、离线冒烟与基础 PyTorch 训练所必需的最小依赖集，实验追踪（`wandb`、`swanlab`、`tensorboard`）、重型模型库（`transformers`、`timm`）、可视化界面（`streamlit`）及工业时序库后端（`phm-data-factory` IoTDB）一律拆分为显式可选扩展（Extras）。但轻量默认绝不豁免数据契约一致性——所有本地离线文件读取器与企业级 IoTDB 后端必须对齐同一套只读样本标识与 `NumPy` 数组返回契约，严禁在模型或任务层编写裸文件读取旁路；向默认核心依赖新增任何第三方包必须升级人工拍板。
- **反例警示 (Anti-Pattern)**: 在默认安装清单中强行锁死单一 `torch` 小版本并无条件捆绑安装云端实验追踪 SDK 与大型视觉/语言模型库，或要求仅需在本地复现公开轴承数据集基线的研究者必须先部署 Docker 与 Apache IoTDB 服务。

## P4: 只读防腐隔离与声明式边界优先于跨层直连耦合 (Anti-Corruption & Declarative Contracts Over Direct Coupling)

- **裁决规则 (Decision Rule)**: 当外部工具（通用 MCP 智能体客户端、自动化脚本、Streamlit 前端）直接导入内部 Python Factory 或直读原始数据文件的开发捷径与跨层防腐隔离及声明式契约边界冲突时，优先选择通过只读防腐层（`AgentDataTools`）与五段式 YAML 公开 CLI 子进程通信，因为放任外部进程直连训练内核或暴露原始测试集路径会导致运行时依赖相互污染、测试标签隐式泄漏以及双控制面行为分叉。
- **适用边界与例外 (Boundary & Escape Hatch)**: 数据探查侧，`phm-data-factory` 保持零 PyTorch 依赖，对训练引擎仅暴露返回 `NumPy` 数组的 `PHMDataRepository`，对外部智能体（如 Claude Code、Cursor 等 MCP 客户端，社区不再重复自研维护 `PHMGA` 智能体框架）仅暴露返回有界 JSON 摘要的 `AgentDataTools`；实验执行侧，前端与自动化工具只能产出引用已注册组件的声明式 YAML 并调用 `phmfactory` 公开 CLI。若自动化分析发现现有注册算子或模型不足以表达新故障机理，严禁运行期热注入动态合成的 Python 代码，必须走“提交候选组件 PR + 防泄漏单元测试 + 升级人工审查合入注册表”的例外通道。
- **反例警示 (Anti-Pattern)**: 在 Streamlit 页面或外部自动化脚本中绕过 `phmfactory` CLI 直接实例化内部 `Model Factory` / `Trainer Factory`，向大模型工具返回未降采样的完整测试集原始波形路径与私有标签，或在基准评测运行期直接 `exec` 大模型即时生成的信号处理代码。

## P5: 删减内联与双消费者准入优先于预防性抽象 (Deletion & Two-Consumer Rule Over Speculative Abstraction)

- **裁决规则 (Decision Rule)**: 当通过删减、内联与合并（`DELETE → INLINE → MERGE → SIMPLIFY`）保持单链路直白可读与面向假想未来需求提前铺设通用抽象层（新增 Registry、Manager、Plugin 或跨仓封装层）冲突时，优先选择删减冗余与局部直白实现，因为缺乏至少两个当前受维护消费者验证的预防性抽象只会制造跨模块调试迷宫与无主技术债。
- **适用边界与例外 (Boundary & Escape Hatch)**: 当且仅当存在至少 **2 个当前受维护的真实消费者**且新抽象能立即消除已有重复逻辑时（例如 `analyze_config` 同时作为 CLI 运行、`preflight` 预检、注册表校验与 Streamlit 配置装配的单一权威解析器），允许提取共享组件；涉及跨 `PHM-Vibench` 与 `phm-data-factory` 的后端桥接时，仅允许通过不可变版本引用与有界适配器 PR（Bounded Adapter PR，不改动核心 `build_data()` 签名）接入，任何破坏既有四工厂边界的重构必须升级人工拍板。
- **反例警示 (Anti-Pattern)**: 在没有实际科学复核消费者的情况下引入复杂的配置哈希回执账本（Provenance Ledger）或插件动态发现框架，或为了单篇在研论文的特殊实验流程而在核心公共运行时中增加全局钩子与通用基类。

## P6: 单一事实源自动门禁优先于多文档手工同步 (Single-Source-of-Truth Gates Over Manual Multi-Doc Sync)

- **裁决规则 (Decision Rule)**: 当以代码注册表与自动化检查生成的单一事实源（Single Source of Truth）硬约束与在多处 README、门户页面及统计文件中手工编写宣传口径的便利性冲突时，优先选择单一事实源并果断删除无实测证据支撑的描述，因为多文档手工维护必然随分支演进产生口径漂移，自相矛盾的支持声明比坦承“当前仅维护离线冒烟路径”更伤害社区信誉。
- **适用边界与例外 (Boundary & Escape Hatch)**: 跨仓生态治理裁决以 `PHMbench/.github/PRINCIPLES.md`（`P1`–`P6`）为最高事实源，活跃子仓根目录 `AGENTS.md` 仅放单行链接指针而严禁全文复制 `P1`–`P6`；允许核心训练引擎仓将既有 `CORE.md` 合并升级为职责正交、全局不撞号的领域内核宪章 `PHM-Vibench/PRINCIPLES.md`（`P7`–`P11`，同步更新 `check_release_readiness.py` 的 `C_docs` 检查指向），上下层发生裁决冲突时以组织级 `P1`–`P6` 为准，而 `phm-data-factory` 直接继承 `P1`–`P6` 与 `docs/GOAL.md` 无需增设第三份原则文件。实验配置与组件支持状态以 `configs/config_registry.csv`、`SUPPORTED_COMBINATIONS.md` 及对应 CI 门禁为准；静态学术主页模板仓（`PHM_page`）需保留排版演示数据时，必须显著标注“合成模板占位数据（Synthetic Placeholder）”免责声明，严禁使用 `Ours` 等易被误读为官方评测结论的命名。
- **反例警示 (Anti-Pattern)**: 在子仓重复抄写 `P1`–`P6` 原文并在仓内同时保留职责重叠的 `CORE.md` 与 `PRINCIPLES.md`，或在论文摘要、组织首页矩阵与静态配置文件中各自手工填写不一致的数据集支持数量、版本号与开放状态。

---

## Changelog

| Date | Principle ID | Change Summary | Trigger / Incident |
| :--- | :--- | :--- | :--- |
| 2026-12-29 | P1–P6 | Establish organization-wide falsifiable principles baseline; lock zero-daemon default core, narrow `baseline_valid` release discipline, MCP/CLI anti-corruption boundaries, and `PHMGA` archival | PHMbench ecosystem audit & user-oriented roadmap stress-test |
| 2026-12-31 | P6 (Tier-2 Link) | Authorize two-tier merged kernel charter (`PHM-Vibench/PRINCIPLES.md` `P7`–`P11`, merging `CORE.md` without ID collision) while locking Tier-1 `P1`–`P6` constitutional precedence | Intra-framework `Data × Model × Task × Loss` modularity & heterogeneous `StateBundle` architecture stress-test |
