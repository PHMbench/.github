# Project Goals & Guardrails (PHMbench Open-Source Community)

- **Project**: PHMbench Open-Source Community (`PHM-Vibench`, `phm-data-factory`, `.github`, `PHM_page`; `PHMGA` archived)
- **Last Updated**: 2026-12-31
- **Aligned Principles**: Organization Charter `P1` (实验语义保真), `P2` (窄口径认证先发包), `P3` (零守护进程轻量默认核), `P4` (只读防腐与声明式边界), `P5` (删减内联与双消费者准入), `P6` (单一事实源自动门禁) — see `PHMbench/.github/PRINCIPLES.md` (paired with `PHM-Vibench/PRINCIPLES.md` `P7`–`P11` for engine-level modular contracts)
- **Track Scope**: Strictly governs **open-source community usability, framework engineering reliability, read-only industrial data service SLAs, and transparent benchmark governance**. Manuscript-specific scientific hypotheses and unpublished research goals live exclusively in private downstream paper repositories (`Paper-GOALS.md`) and never block or pollute community releases.

---

## Core Goals

### G1: 五分钟零守护进程开箱体验与核心依赖轻量化 (对齐 P3, P5)

- **核心指标 (Primary Metric)**: `PHM-Vibench` 默认必装顶层依赖包数量（个）以及无外网、零外部守护进程干净虚拟环境中的首次离线冒烟全链路耗时（秒）。
- **当前基线 (Baseline)**: `requirements.txt` 默认必装顶层依赖包为 `22` 个（捆绑了云端实验追踪 SDK 与大型视觉/语言模型库）；干净 Python 3.10 虚拟环境离线首跑耗时为 `TBD (待执行 time python main.py --config configs/demo/00_smoke/dummy_dg.yaml --override trainer.num_epochs=1 --override data.num_workers=0 采集)`。
- **目标阈值 (Target)**: 默认顶层必装依赖包数量 `<= 12` 个（云端追踪、重型第三方骨干库、可视化界面与企业级时序数据库后端全部拆分为按需可选扩展 Extras）；基于本地缓存安装后的首次离线冒烟全链路耗时 `<= 60 s`。
- **护栏指标 (Guardrail)**: 在零可选扩展且完全断网、无 Docker/IoTDB 守护进程的环境中，内置离线 Demo 与标准本地轴承数据集基线运行成功率不低于 `100%`（`= 100%`，因顶层饥饿导入导致的 `ModuleNotFoundError` 次数 `= 0`）；当用户配置显式请求未安装的可选扩展时，启动边界显式报错拦截率 `= 100%`（静默忽略或自动降级次数 `= 0`）。
- **测量方式 (Verification)**: 解析 `pyproject.toml` 校验 `[project.dependencies]` 条目数与重型包黑名单；在断网隔离的全新 `python -m venv .venv_min` 环境中仅安装默认核心包，顺序执行离线冒烟命令与缺包负例配置检查。

### G2: 核心框架五维模块化工程可靠性与无损解耦性能 (对齐 P1, P5, P7–P11)

- **核心指标 (Primary Metric)**: `PHM-Vibench` 已注册组件（`Pipeline × Data × Model × Task × Loss`）的 `L0/L1` 模块化契约测试通过率（%）以及非法五维混搭配置在启动预检阶段的零 GPU 静态拦截率（%）。
- **当前基线 (Baseline)**: 零外部数据依赖的五维契约测试套件 `test/test_5d_modular_contracts.py` 已建立并通过 `13/13` 组标准等价类套件（含 `16` 组正向五元组与 `12` 类负例静态阻断）；公开支持矩阵 `SUPPORTED_COMBINATIONS.md` 当前维护 `8` 条冒烟配置；存量全部 `41+` 注册模型与 `17+` 损失组件的全量生产源码 `L0` 原子接通率为 `TBD (待在主干 CI 运行全注册表遍历单测采集)`。
- **目标阈值 (Target)**: 仓内公开维护注册组件的 `L0` 单维原子契约通过率 `= 100%`、`L1` 能力等价类五维组合测试通过率 `= 100%`、`L1-Neg` 非法跨维配对的零 GPU 启动前静态拦截率 `= 100%`，且任务声明评估指标在最终测试输出中的有限值闭环率 `= 100%`。
- **护栏指标 (Guardrail)**: 全链路锁定 `[B, L, C_max]` 权威波形轴序与无状态 `ModelOutput` 分派改造后，存量纯波形基线在相同随机种子下的训练损失与评估指标绝对偏差 `<= 1e-6`；引入五维解耦分派与不可变 `StateBundle` 容器带来的单轮训练吞吐退化不超过 `5%`（`<= 5%`）、峰值显存占用增幅不超过 `5%`（`<= 5%`）；监督真值 `batch["y"]` 与溯源 `file_id` 泄漏至 `model.forward` 的次数 `= 0`。
- **测量方式 (Verification)**: 执行 `python -m pytest test/test_5d_modular_contracts.py -q`、`python -m scripts.validate_configs`、`SUPPORTED_COMBINATIONS.md` 全条目回归冒烟，以及固定随机种子改造前后吞吐/显存/数值等价基准对比脚本。

### G3: `phm-data-factory` 只读工业数据服务与 Agent 防腐查询 SLA (对齐 P3, P4, P5)

- **核心指标 (Primary Metric)**: `phm-data-factory/docs/GOAL.md` 7 项核心契约验收通过率（%），以及标准规模工业时序库上元数据轻查询（`repository_summary` / `search_samples`）与有界信号窗口重查询（`get_signal_window`, `max_points=4096`）的 P95 响应延迟（ms）。
- **当前基线 (Baseline)**: 已发布独立包版本 `0.2.1`（Agent Schema `1.0.0`，`7` 项验收标准已界定）；大规模 IoTDB 下的 `summary()` 轻重查询实测 P95 延迟为 `TBD (待在 >=1,000 样本、>=10^7 采样点标准验收库上执行 python skills/iotdb/scripts/performance_test.py 采集)`。
- **目标阈值 (Target)**: `docs/GOAL.md` 全部 `7/7`（`= 100%`）验收标准及与 `PHM-Vibench` 有界数据适配器契约单测通过率 `= 100%`；标准验收库上元数据轻查询 P95 延迟 `<= 500 ms`，有界窗口重查询（`max_points=4096`）P95 延迟 `<= 1500 ms`。
- **护栏指标 (Guardrail)**: 执行数据导入或元数据同步后，查询摘要样本数、通道形状与实时库一致率不低于 `100%`（`= 100%`，禁止用脱离库状态的静态硬编码缓存刷快延迟）；`phm-data-factory` 对 `torch` 的依赖导入数 `= 0`；面向外部 MCP 客户端的 `AgentDataTools` 泄漏私有测试标签或本地绝对文件路径的次数 `= 0`；接入训练引擎时单轮 DataLoader 吞吐较本地离线文件后端退化 `<= 15%`。
- **测量方式 (Verification)**: 执行 `phm-data-iotdb check`、零 PyTorch 导入隔离单测、`AgentDataTools` 边界脱敏测试及 `python skills/iotdb/scripts/performance_test.py` 延迟分位数基准报告。

### G4: 开放基准资源生态、门户零死链与上游零论文污染 (对齐 P2, P6)

- **核心指标 (Primary Metric)**: 经完整三随机种子独立复算认证的公开标准数据集基线数量（个）、组织门户与核心文档导航的失效链接（HTTP 404 / 失效锚点）数量（个），以及上游公共仓库内残留的在研论文私有目录或论文特判分支数量（个）。
- **当前基线 (Baseline)**: 组织门户 `PHMbench/.github` 历史 404 死链与 0 字节 `citation.cff` 已修复清零；`PHM-Vibench` 主仓 `paper/` 目录历史遗留 `6` 个论文映射与说明文件待彻底迁离清零；当前主干源码下完成完整三随机种子独立复算归档的标准真实数据集基线数为 `TBD (待完成 MFPT 与 CWRU 标准协议三随机种子复核运行登记)`。
- **目标阈值 (Target)**: 公开维护且通过三随机种子独立脚本交叉复算的标准公开数据集基线 `>= 2` 个（首发覆盖 MFPT、CWRU 等代表性公开数据集），组织门户与核心仓主导航 HTTP 404 / 失效锚点数 `= 0`，公共仓库内 `paper/` 目录残留文件数与核心四工厂中的论文名特判分支数 `= 0`。
- **护栏指标 (Guardrail)**: 公开 README、`SUPPORTED_COMBINATIONS.md` 与 `configs/config_registry.csv` 单一事实源的状态不一致项数 `= 0`；未完成独立复算的配置被虚假宣传为已认证基线的次数 `= 0`；`PHM_page` 静态主页模板中未显著标注“合成模板占位数据（Synthetic Placeholder）”免责声明的示例表数量 `= 0`；外部社区提交的新数据集/模型 PR 均须 100% 通过 `L0` 契约门禁方可合入。
- **测量方式 (Verification)**: 执行 `python -m scripts.validate_docs`、`python tools/repo/check_agent_boundaries.py`、`python tools/repo/check_submodule_policy.py`、门户 HTTP 状态码扫描，以及公开基线配置三随机种子（`17, 18, 19`）独立评估比对工作流。

---

## Subsystem Breakdown

| Subsystem | Parent Goal | Subsystem Metric | Baseline | Target | Guardrail |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PHM-Vibench` Packaging (`pyproject.toml`) | G1 | Default mandatory top-level packages & offline smoke time | `22` packages; smoke time `TBD` | `<= 12` packages; smoke `<= 60 s` | Offline Demo pass `= 100%`; silent extra fallback `= 0` |
| `PHM-Vibench` 5D Preflight & Contracts (`test/test_5d_modular_contracts.py`) | G2 | `L0` component plug pass rate & `L1-Neg` 0-GPU static catch | `13/13` synthetic contract suites PASS | `100%` registered components & `100%` `L1-Neg` catch | Legacy seed parity delta `<= 1e-6` |
| `PHM-Vibench` Task Firewall & `StateBundle` Runtime | G2 | Training throughput & peak VRAM overhead vs. plain tensor path | `TBD` (benchmark script queued) | `0` `y`/`file_id` leaks; `100%` raw SI immutability | Epoch throughput drop `<= 5%`; VRAM overhead `<= 5%` |
| `phm-data-factory` IoTDB Repository (`src/phm_data_factory`) | G3 | Light metadata query (`summary`/`search`) P95 latency | `v0.2.1` (`TBD` on `>= 1,000`-sample DB) | P95 `<= 500 ms` | Real-time count/schema parity `= 100%`; `torch` imports `= 0` |
| `phm-data-factory` MCP Anti-Corruption (`AgentDataTools`) | G3 | Bounded waveform window (`max_points=4096`) P95 latency | `v0.2.1` (`7` criteria defined) | `7/7` (`100%`) criteria; P95 `<= 1500 ms` | Private label/path leaks `= 0`; downsampling step reported `= 100%` |
| `PHM-Vibench` Public Benchmark Baselines (`configs/baselines`) | G4 | 3-seed (`17,18,19`) independently verified public dataset baselines | `TBD` (MFPT 3-seed rerun queued) | `>= 2` verified public baselines | Split/hyperparam tampering `= 0`; recompute delta `<= 1e-6` |
| `PHMbench` Portal & Upstream Purity (`.github`, `PHM-Vibench`) | G4 | Dead links & residual `paper/` files in public upstream repo | `0` portal 404s; `6` files in `PHM-Vibench/paper/` | `0` 404s; `0` `paper/` files in upstream | `0` registry mismatches; `0` unverified claim promotions |

---

## Measurement Log

| Date | Goal ID | Change / Experiment | Before | After | Guardrail Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-30 | G1 | Audit `PHM-Vibench/requirements.txt` mandatory top-level package count | `22` mandatory packages | `22` mandatory packages (Extras split queued) | PASS |
| 2026-12-31 | G2 | Land `test/test_5d_modular_contracts.py` (`L0` + `L1` 16-tuple + `L1-Neg` 12-tuple + `T1`–`T6`) | Unverified cross-dimension swaps | `13/13` contract suites PASS in `0.052s` | PASS |
| 2026-12-30 | G3 | Register `phm-data-factory v0.2.1` `docs/GOAL.md` (7 criteria) & `performance_test.py` SLA slot | Latency `TBD` | `7` criteria active; P95 measurement queued | PASS |
| 2026-12-31 | G4 | Clean `PHMbench/.github` portal (`profile/README.md`, `citation.cff`, `PRINCIPLES.md`), archive `PHMGA`, and migrate/delete `PHM-Vibench/paper/` | `>= 4` portal 404s; `6` files in `PHM-Vibench/paper/` | `0` portal 404s; `paper/` migrated to private paper repos & removed | PASS |
