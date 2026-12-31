# Project Goals & Guardrails

- **Project**: PHMbench Ecosystem (`PHM-Vibench` / `PHMFactory`, `phm-data-factory`, `.github`, `PHM_page`; `PHMGA` archived, `Awesome-PHM-Paper-Agent` retired)
- **Last Updated**: 2026-12-31
- **Aligned Principles**: Tier-1 Org Charter `P1` (实验语义保真), `P2` (窄口径认证先发包), `P3` (零守护进程轻量默认核), `P4` (只读防腐与声明式边界), `P5` (删减内联与双消费者准入), `P6` (单一事实源自动门禁) in `PHMbench/.github/PRINCIPLES.md`; Tier-2 Kernel Charter `P7`–`P11` (四维零基类装配、保守静态预检、任务标签防火墙、原始 SI 物理量纲保真、`[B, L, C_max]` 唯一轴序) in `PHM-Vibench/PRINCIPLES.md`
- **Milestone Gates**: Hosted at `PHMbench/.github/GOALS.md` as the organization-wide single source of truth. Each goal carries an explicit stage tag (`[v0.3.0 Gate]` vs. `[v0.3.1 Gate]`) so `v0.3.1` data-layer tasks never block `PHMFactory v0.3.0` core release (`P2`).

---

## Core Goals

### G1: [v0.3.0 Gate] 真实数据科学基线复核与主干正式发包解封 (对齐 P1, P2)

- **核心指标 (Primary Metric)**: 当前源码下通过完整科学协议复核的 `baseline_valid` 真实数据配置数量（个）及发布就绪门禁（`check_release_readiness.py --mode release`）通过率（%）。
- **当前基线 (Baseline)**: `baseline_valid = 0` 个（`configs/baselines/01_mfpt/mfpt_global_average_linear.yaml` 因前期指标生命周期、最佳权重选择与重复运行聚合逻辑变更，当前退回 `smoke_only` 并触发 `BASELINE_REVALIDATION_REQUIRED`）；`check_release_readiness.py --mode release` 通过率 `0%`（非零退出）；`main` 落后 `dev` 逾 3.5 个月，GitHub Releases 与 PyPI 已发布包数量 `= 0`（核验自 `docs/PHMFACTORY_V0_3_RELEASE_READINESS.md`）。
- **目标阈值 (Target)**: `[v0.3.0 Gate]` `baseline_valid >= 1` 个（完成 MFPT 标准协议复验）且 `check_release_readiness.py --mode release` 通过率 `= 100%`（退出码 `0`），完成 `dev -> main` 合流并发布首个 `PyPI phmfactory` 正式包；`[v0.3.1 Gate]` 扩展至 `baseline_valid >= 2` 个（新增 CWRU 本地验收基线或跨工况带原始 SI 状态物理条件化基线）。
- **护栏指标 (Guardrail)**: 复验过程对 MFPT 原始 20 文件总体（14 训练 / 6 测试）、域切分、模型结构、损失函数、优化器、轮数及固定种子（`17, 18, 19`）的篡改项数 `= 0`；框架输出的 `acc` 与 `macro-F1` 同独立脚本重算结果的绝对误差 `<= 1e-6`；重复运行有效样本数 `count = 3` 且 `NaN`/`Inf` 指标出现率 `= 0%`。
- **验收标准 (Acceptance Criteria)**: (1) 发布契约五项条件 $C_{\mathrm{config}} \land C_{\mathrm{runtime}} \land C_{\mathrm{baseline}} \land C_{\mathrm{package}} \land C_{\mathrm{docs}}$ 全部满足；(2) 6 个测试集 MAT 文件 100% 排除在训练、验证与 checkpoint 选择之外，每次测试前精确恢复单一最佳权重；(3) 未达认证门槛的流水线（`Pipeline 03–05`）与论文专属代码（`paper/p01–p09`）全部隔离出默认公开支持面，`PHMGA` 转为 GitHub 只读归档。
- **测量方式 (Verification)**: 执行 `phmfactory --config configs/baselines/01_mfpt/mfpt_global_average_linear.yaml`（种子 `17, 18, 19` 三次完整运行并与独立评估工作流交叉核对）、`python tools/repo/check_submodule_policy.py --mode release`、`python tools/repo/check_release_readiness.py --mode release`。

### G2: [v0.3.0 Gate] 零守护进程轻量默认核与受限环境快速开箱 (对齐 P3, P5, P7)

- **核心指标 (Primary Metric)**: `phmfactory` 默认必装顶层依赖包数量（个）以及无外网、零外部守护进程干净虚拟环境中的首次冒烟全链路（`doctor -> preflight -> demo`）执行耗时（秒）。
- **当前基线 (Baseline)**: `PHM-Vibench/requirements.txt` 默认强制安装 `22` 个顶层依赖包（含精确锁死的 `torch==2.6.0`、`transformers==4.57.1` 以及 `timm`、`reformer_pytorch`、`huggingface_hub`、`wandb`、`swanlab`、`tensorboard`、`matplotlib`、`seaborn`、`xlrd`）；干净虚拟环境离线首跑耗时为 `TBD (待在干净 Python 3.10 venv 执行 time phmfactory doctor && time phmfactory preflight --config smoke && time phmfactory demo 采集)`。
- **目标阈值 (Target)**: 默认顶层必装依赖包数量 `<= 12` 个（仅保留 `torch`、`pytorch-lightning`、`torchmetrics`、`einops`、`numpy`、`scipy`、`pandas`、`scikit-learn`、`h5py`、`openpyxl`、`pydantic`、`PyYAML`，其中 `torch` 放宽至经验证兼容区间如 `>=2.4,<2.8`；其余 10 个重型/云端依赖迁入 `[models]`、`[tracking]`、`[plot]`、`[ui]`、`[iotdb]` 可选组）；基于本地 wheel 缓存安装后的首次冒烟全链路执行耗时 `<= 60 s`。
- **护栏指标 (Guardrail)**: 在零可选扩展（纯 `pip install .`）且完全断网、无 Docker/IoTDB 服务的干净虚拟环境中，`phmfactory doctor`、`phmfactory preflight --config smoke`、`phmfactory demo` 与本地 `MFPT` 基线执行成功率 `= 100%`（因工厂顶层饥饿导入导致的 `ModuleNotFoundError` 次数 `= 0`）；当配置显式声明未安装的可选组件（如 `wandb` 或 `timm` 骨干网）时，边界显式报错拦截率 `= 100%`（静默忽略或自动降级次数 `= 0`）。
- **验收标准 (Acceptance Criteria)**: (1) `pyproject.toml` `[project.dependencies]` 条目数 `<= 12` 且不含任何云端追踪 SDK 或视觉/语言大模型库；(2) `src/model_factory` 与 `src/trainer_factory` 完成按需惰性导入改造；(3) 所有本地离线数据加载继续严格走 `Data Factory` 统一只读契约，模型与任务层新增裸文件读取旁路数 `= 0`。
- **测量方式 (Verification)**: Python 脚本解析 `pyproject.toml` 校验默认依赖列表长度与黑名单包；在断网隔离的全新 `python -m venv .venv_min` 环境中仅安装核心包，顺序执行 `phmfactory doctor`、`phmfactory preflight --config smoke`、`phmfactory demo` 及缺包负例配置预检测试。

### G3: [v0.3.0 Gate] 五维正交契约预检与确定性生命周期闭环 (对齐 P1, P5, P7–P11)

- **核心指标 (Primary Metric)**: `phmfactory preflight` 与五维契约测试套件（`test/test_5d_modular_contracts.py`）对非法五元组配对（`L1-Neg` 12 类跨维违规）的启动前静态拦截率（%）、正向能力等价类五元组（`L1` 16 组）通过率（%），以及任务声明评估指标在最终 `test_metrics` 中的有限值闭环率（%）。
- **当前基线 (Baseline)**: `preflight` 尚未校验全部下游构造函数签名且 `phmfactory/task_semantics.py` 仍含 `"custom"` 盲区（静态拦截率 `< 100%`）；`Components/loss.py` 存在 `MatchingLoss` 与 `Signal_mask_Loss` 返回未实例化类对象缺陷；部分模型仍经 `file_id` 反查全局 `metadata` 且 `GenerativeTask._to_ncl` 存在启发式猜轴（核验自 `KNOWN_LIMITATIONS.md`、`task_semantics.py` 与 `loss.py`）。
- **目标阈值 (Target)**: `test/test_5d_modular_contracts.py` 中 `L1-Neg` 12 类非法五元组零 GPU 静态拦截率 `= 100%`、`L0/L1/T1–T6` 正向五维等价类与不变性断言通过率 `= 100%`；配置声明指标在 `test_metrics` 中的非空有限值（`allow_nan=False`）闭环核验覆盖率 `= 100%`；多种子重复运行输出收纳于单一不可变调用根目录的比例 `= 100%`。
- **护栏指标 (Guardrail)**: 全链路主信号锁定 `[B, L, C_max]` 权威轴序下 `SUPPORTED_COMBINATIONS.md` 既有维护配置回归测试通过率不低于 `100%`（`= 100%`）；`StateBundle` 原始 SI 物理量纲被 `OptionalStateScaler` 原地覆写次数 `= 0`；监督标签 `batch["y"]` 与 `file_id` 流入 `model.forward` 次数 `= 0`；严禁新增无科学复核消费者的哈希回执或审计账本控制面（新增冗余账本模块数 `= 0`）。
- **验收标准 (Acceptance Criteria)**: (1) `inspect`、`preflight`、`run` 与 Streamlit 子进程统一经由 `phmfactory.config.analyze_config` 解析同一可见实验（`C_config`）；(2) `task_semantics.py` 升级至 7 大封闭语义族并修复 `loss.py` 未实例化类缺陷，`test/test_5d_modular_contracts.py` 接入 CI 必跑门禁；(3) 淘汰或隔离含静默跳过样本/改写配置行为的遗留 `department`/`id`、`Pipeline_04` 及 `Pipeline_ID` 路径。
- **测量方式 (Verification)**: 运行 `python -m pytest test/test_5d_modular_contracts.py -q`、`python -m scripts.validate_configs`、`python -m scripts.config_inspect` 以及 GitHub Actions `core-quality-gates.yml` 全量门禁。

### G4: [v0.3.1 Gate] `phm-data-factory` 契约完备度与轻重分级查询 SLA (对齐 P3, P4, P5)

- **核心指标 (Primary Metric)**: `phm-data-factory/docs/GOAL.md` 既有 7 项功能验收标准通过率（%），以及标准规模 IoTDB 验收库上元数据轻查询（`repository_summary` / `search_samples`）与有界信号窗口重查询（`get_signal_window`, `max_points=4096`）的 P95 响应延迟（ms）。
- **当前基线 (Baseline)**: 包版本 `0.2.1`（Agent Schema `1.0.0`），`PHMFactory v0.3.0` 已明确延期接入该后端；IoTDB 大库 `summary()` 存在已知慢扫描瓶颈（`repository.py:38` `availability_is_cheap=False`），标准工业规模库上的轻/重查询实测 P95 延迟为 `TBD (待在 >=1000 样本验收库上执行 python skills/iotdb/scripts/performance_test.py 采集)`（核验自 `docs/BENCHMARK_INTEGRATION.md` 与 `docs/PHMBENCH_INTEGRATION.md`）。
- **目标阈值 (Target)**: `[v0.3.1 Gate]` `docs/GOAL.md` 全部 `7/7`（`= 100%`）验收标准与 `PHMFactory` 有界适配器（`data.factory_name: phm_data`）集成测试通过率 `= 100%`；在标准验收库（`>= 1,000` 样本、`>= 10^7` 采样点）上，轻查询（`repository_summary`、`list_datasets`、`search_samples`）P95 延迟 `<= 500 ms`，有界窗口重查询（`get_signal_window`, `max_points=4096`）P95 延迟 `<= 1500 ms`。
- **护栏指标 (Guardrail)**: 严禁使用脱离实时库状态的硬编码静态缓存刷快 `summary()`——执行 `phm-data-iotdb import` 或 `sync-metadata` 后样本总数、通道形状与 `repo.metadata_frame("phm_vibench_v1")` 一致率 `= 100%`；`phm-data-factory` 运行环境对 `torch` 与 `phmfactory` 的依赖导入数 `= 0`；`benchmark_public`（Agent/MCP 视图）泄漏本地绝对路径、片段偏移或私有评估标签的次数 `= 0`；接入 `PHMFactory` 时对核心 `build_data()` 签名的破坏性改动数 `= 0`，且相同模型下 `phm_data` DataLoader 单 epoch 训练吞吐较本地文件后端退化不超过 `15%`。
- **验收标准 (Acceptance Criteria)**: 完整兑现 `docs/GOAL.md` 与 `docs/PHMBENCH_INTEGRATION.md` 契约：(1) 独立 Wheel 安装与导入无需 PyTorch 或 PHM-Vibench；(2) 旧版 CSV/XLSX 元数据与 HDF5 缓存可迁入 IoTDB（验收 `failed_count == 0`），运行期 CLI/MCP/Agent 零本地元数据或 HDF5 文件依赖；(3) Agent 波形响应严格有界并显式汇报降采样步长（downsampling step）；(4) IoTDB 导入写入时间轴对齐通道并镜像 `.meta` 样本元数据；(5) `v0.3.1` 经由 `packages/phm-data-factory` 不可变 commit gitlink 与有界适配器 PR 接入，不篡改 `sys.path`、不自动初始化子模块、后端不可用时直接失败且绝不静默回退本地数据；(6) 剥离文档中 `/mnt/e/D01_vibench` 等个人环境硬编码路径，补齐标准基准阈值文档。
- **测量方式 (Verification)**: `phm-data-iotdb check`（验证退出码 `== 0`）、`pytest`（含零 PyTorch 导入隔离测试与 `AgentDataTools` / `AgentDataPort` 标签脱敏边界测试）、`python skills/iotdb/scripts/performance_test.py` 延迟分位数报告，以及 `PHMFactory` `data.factory_name: phm_data` 端到端对比运行。

### G5: [v0.3.0 & v0.3.1 Gate] 组织门户、双层原则指针与公开支持声明零漂移 (对齐 P2, P6)

- **核心指标 (Primary Metric)**: 组织门户（`PHMbench/.github`）与核心仓导航文档中的失效链接（HTTP 404 / 失效目录锚点）数量（个），以及公开文档支持声明与 `configs/config_registry.csv` 单一事实源的不一致项数（个）。
- **当前基线 (Baseline)**: 线上旧版 `.github/profile/README.md` 存在 `>= 4` 处 404 死链、0 字节 `citation.cff`、“内测阶段仅限邀请”过期提示及已裁撤仓库残留引用；`PHM-Vibench/configs/README.md` 仍残留与 `CORE.md` §5 冲突的 `effective_config_sha256` 描述；`PHM_page` 存在未标注占位免责声明的合成数字且缺失开源许可证文件。
- **目标阈值 (Target)**: 组织门户与核心仓主导航文档 HTTP 404 链接数与失效锚点数 `= 0`；公开支持声明（`README.md`、`README_CN.md`、`SUPPORTED_COMBINATIONS.md`）与 `configs/config_registry.csv` 的状态不一致项数 `= 0`；两座活跃业务仓（`PHM-Vibench`、`phm-data-factory`）根目录 `AGENTS.md` 对组织级 `PRINCIPLES.md` 与 `GOALS.md` 的单行指针覆盖率 `= 100%`。
- **护栏指标 (Guardrail)**: 严禁为美化门户宣传将 `smoke_only`、`experimental` 或模板示例包装成 `baseline_valid` 正式成果（虚假支持等级上调次数 `= 0`）；严禁在活跃子仓重复抄写组织级 `P1`–`P6` 正文（跨层 ID 冲突数 `= 0`，`PHM-Vibench/PRINCIPLES.md` 专管 `P7`–`P11`）；`PHM_page` 中未携带“合成模板占位数据（Synthetic Placeholder）”醒目声明的示例指标表数量 `= 0`。
- **验收标准 (Acceptance Criteria)**: (1) `PHMbench/.github` 合入 `profile/README.md`、`citation.cff`、`PRINCIPLES.md`（`P1`–`P6`）与 `GOALS.md`；(2) `PHM-Vibench` 合入 `PRINCIPLES.md`（`P7`–`P11`）并将 `CORE.md` 转为兼容跳转说明；(3) `Awesome-PHM-Paper-Agent` 下线，`PHMGA` 转为只读归档并在门户如实标注为“已归档（研究原型）”；(4) `PHM_page` 补齐开源协议与合成占位数据免责声明；(5) `scripts/validate_docs.py` 与 `check_release_readiness.py` 文档检查项 100% 通过。
- **测量方式 (Verification)**: HTTP 状态码与 GFM 目录锚点自动扫描脚本、`python -m scripts.validate_docs`、YAML / `cffconvert` CFF 1.2.0 校验、`python tools/repo/check_release_readiness.py --mode audit`。

---

## Subsystem Breakdown

| Subsystem | Parent Goal | Subsystem Metric | Baseline | Target | Guardrail |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PHMFactory` Baseline Runner (`configs/baselines/01_mfpt`) | G1 | MFPT 3-seed (`17,18,19`) requalification & independent metric parity | `smoke_only` (`0` `baseline_valid`) | `protocol_status = baseline_valid` (`count = 3`) | Split/hyperparam edits `= 0`; recomputation delta `<= 1e-6` |
| `PHMFactory` Core Packaging (`pyproject.toml`) | G2 | Top-level mandatory dependencies & `torch` pin flexibility | `22` packages (`torch==2.6.0` hard pin) | `<= 12` packages (`torch>=2.4,<2.8`) | Offline zero-extra `demo` & local `MFPT` pass rate `= 100%` |
| `PHMFactory` 5D Modular Preflight & Contracts (`test/test_5d_modular_contracts.py`) | G2, G3 | L0 atomic + L1 16-tuple positive + L1-Neg 12-tuple static preflight catch | `"custom"` loss loophole & uninstantiated loss classes | `100%` L0/L1 pass & `100%` L1-Neg 0-GPU block | `[B, L, C_max]` legacy regression `= 100%`; raw SI mutations `= 0` |
| `PHMFactory` Lifecycle & Firewall (`phmfactory/runtime`, `Task`) | G3 | Declared-metric closure, `Task` label/ID firewall & single output root | `file_id` passed to `ISFM`; missing closure check | `100%` finite metrics; `0` `y`/`file_id` leaks into `Model` | Zero broad exception wrappers (`0` masked tracebacks) |
| `phm-data-factory` IoTDB Store (`src/phm_data_factory`) | G4 | Metadata light-query (`repository_summary` / `search_samples`) P95 latency | `TBD` (`summary()` slow on large IoTDB) | P95 `<= 500 ms` on `>= 1,000`-sample DB | Post-import/sync count & schema parity `= 100%`; `torch` imports `= 0` |
| `phm-data-factory` Agent Anti-Corruption (`AgentDataTools` / MCP) | G4 | Bounded window (`max_points=4096`) P95 latency & `docs/GOAL.md` 7 criteria | `v0.2.1` (`7` criteria defined; latency `TBD`) | `7/7` (`100%`) criteria pass; window P95 `<= 1500 ms` | Private label / local path leaks `= 0`; downsampling step reported `= 100%` |
| `PHMFactory` `v0.3.1` Adapter (`data.factory_name: phm_data`) | G4 | Immutable gitlink adapter integration without `build_data()` signature change | Deferred outside `v0.3.0` | `100%` contract tests pass in `v0.3.1` PR | `build_data()` breaking edits `= 0`; epoch throughput drop `<= 15%` |
| `PHMbench` Org Portal & Two-Tier Docs (`.github`, `PHM-Vibench/PRINCIPLES.md`) | G5 | Broken links, stale claims & cross-repo governance pointer coverage | `>= 4` 404s, 0-byte CFF, hash-doc drift | `0` 404s, `0` registry mismatches, `100%` pointer coverage | `0` unverified `baseline_valid` upgrades; `0` `P1`–`P11` ID collisions |

---

## Measurement Log

| Date | Goal ID | Change / Experiment | Before | After | Guardrail Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-30 | G1 | Register `PHMFactory v0.3.0rc1` baseline readiness state (`PHMFACTORY_V0_3_RELEASE_READINESS.md`) | `0` `baseline_valid` (`BLOCKED`) | `0` `baseline_valid` (MFPT 3-seed rerun queued) | PASS |
| 2026-12-30 | G2 | Audit `PHM-Vibench/dev/requirements.txt` mandatory top-level package count | `22` mandatory packages | `22` mandatory packages (offline timing `TBD`) | PASS |
| 2026-12-31 | G3 | Author & execute `test_5d_modular_contracts.py` (`L0` + `L1` 16-tuple + `L1-Neg` 12-tuple + `T1`–`T6`) | `"custom"` loss loophole & unverified 5D swaps | `13/13` contract suites (`16` pos + `12` neg) PASS in `0.05s` | PASS |
| 2026-12-30 | G4 | Register `phm-data-factory v0.2.1` `docs/GOAL.md` (7 criteria) & `performance_test.py` SLA baseline slot | Latency `TBD` (`summary()` unindexed) | Latency `TBD` (`v0.3.1` gate registered) | PASS |
| 2026-12-31 | G5 | Finalize two-tier `PRINCIPLES.md` (`P1`–`P6` + `P7`–`P11`), `GOALS.md`, `citation.cff` & `PHMGA` archived portal draft | `>= 4` 404s, 0-byte `citation.cff` | Non-README governance files synced; `README.md` ready for user sign-off | PASS |
