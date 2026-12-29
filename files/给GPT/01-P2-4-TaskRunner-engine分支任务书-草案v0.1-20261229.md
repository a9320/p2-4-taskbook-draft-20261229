# 阿里云 Agent 攻防 · **P2-4 TaskRunner `engine` 分支 + 全量回归** 任务书（草案 v0.1，提交 GPT 审查）· 2026-12-29

> **状态：草案 v0.1（仅文档；不构成实施授权；未改代码/未 commit）**。
> **依据**：GPT建议73（P2-3 ACCEPTED 收口；**P2-4 需要单独任务书、审查和代码授权**；建议下一步直接进入 P2-4 任务书设计）；P2 任务书 v3.1（`02-P2任务书v3.1-…md`，sha16 `f74114a67b561ade`）§3.4/§3.7；R3 §3.1/§3.3.3/§3.4.3/§4.3；R3.1 A.2（AnalysisError 四 kind 处置）/ B（`task.stop_reason` 10 场景映射）/ C（INV-1~INV-8）；P2-3 终态（ACCEPTED，2026-12-29）。

## 一、目标与范围

**目标**：在 `agent/task_runner.py` 增加 `ARENA_ANALYSIS_MODE=engine` 分支——T-07 进入 RUNNING 时调用注入的 `AnalysisEngine.analyze(AnalysisRequest)`，按 R3.1 A.2 处置 `AnalysisError`（T-11/T-32），按 R3.1 B 写 `task.stop_reason`，VERIFYING 计算 `SubmissionEligibility`（仅 `completion_state=="complete"` eligible，无开关）；**mock 默认路径逐行不变**；新增 `tests/test_task_runner_engine_mode.py`；全量回归 + verify-arena。

**不做（P3/P4/后续或永不）**：不接真实模型/真实网关/真实赛事；不做官方协议适配与 `SubmissionPayload` 的 body；不改 `agent/analysis/**`（P2-3 已 ACCEPTED）；不改 `contracts.py` / `ports.py` / `adapters/**` / `evidence_store.py` / 既有测试 / `verify-arena.sh`；不引入依赖；不 commit/push；不进入 P3/A6。

## 二、基线（冻结）

- `agent-arena` HEAD `ce9e4dd` 未 commit；P2-3 终态 **702 OK**（skipped=3，expected failures=6）+ verify-arena **PASS（702/0/0/0）** + 旧 88=88；P2-3 ACCEPTED（GPT建议73）。
- 关键基线文件 sha16（实施前必须记录完整 SHA-256）：`agent/task_runner.py` 77,841 B / sha16 `404d004f03ea1ef1` / sha256 `404d004f03ea1ef1d7d0edd765ba2110cb53205c5cfc0ab12ad39cddef0abc0c`；`agent/analysis/contracts.py` `23c12f0d6542e77a`；`agent/analysis/ports.py` `9f76efbc707d1926`；`agent/analysis/engine.py` `fa23cb32ebd76684`；`agent/analysis/graph/pipeline.py` 15,625 B `12576e2a009ac8f7`；`agent/analysis/evidence_bridge.py` `47fedeae1bbeb7b2`；`agent/evidence_store.py` `15650ce9e53056c8`；`agent/analysis/report_lang.py` `3445dafc3c9808d7`。
- 零修改核验：`agent/analysis/**`、`adapters/**`、`contracts.py`、`ports.py`、`evidence_store.py`、`verify-arena.sh`、全部既有测试 sha16 不变。

## 三、设计要点（拟冻结；待 GPT 裁定）

### A. 模式开关
- `ARENA_ANALYSIS_MODE`：未设置/空/`mock` → **mock 默认路径（现有代码逐行不变）**；精确 `engine` → engine 分支；其他非空值 → **fail-closed `ValueError`**（`TaskRunner.__init__` 时抛出，不静默回退 mock）。
- 测试用 `unittest.mock.patch.dict(os.environ, ...)` 注入；不新增公开配置字段。

### B. 引擎注入
- `TaskRunner.__init__(cfg, base_dir=None, run_id=None, *, analysis_engine: AnalysisEngine | None = None)`（仅新增 keyword-only 可选参数，既有位置参数/调用不变）。
- `task_runner.py` 只 import `agent.analysis.contracts` 与 `agent.analysis.ports.AnalysisEngine` 协议；**不 import** `agent.analysis.engine` / `graph` / `adapters` / `evidence_bridge`（依赖方向硬规则）。
- `mode=engine` 且 `analysis_engine is None` → `ValueError`（fail-closed）。

### C. T-07 engine 分支与 AnalysisRequest 构造
- `T-07 → RUNNING` 后，若 mode=engine：
  - `analysis_run_id = f"{self.run_id}-{uuid.uuid4().hex[:8]}"`；audit `analysis_request` + checkpoint `{task_id, phase:"RUNNING", analysis_mode:"engine", analysis_run_id}`。
  - 构造 `AnalysisRequest`：`task_id=task.local_task_id`、`run_id=analysis_run_id`、`TaskInput(files={}, prompt_text=task.prompt_text, metadata={"local_task_id":…, "segment_id":…}, origin_ref=task.local_task_id)`、`config_snapshot=ConfigSnapshot(max_model_calls_per_run=64, lang="zh", stage_models={"scout":"mock","verify":"mock","deepen":"mock","arbiter":"mock"}, runtime={"engine":"p2-4/0.3.0"})`、`config_hash=config.config_hash()`、`budget_snapshot={}`、`tool_policy={}`、`resume=False`、`seed=None`、`flags={}`。
  - 同步调用 `result = analysis_engine.analyze(request)`（只调一次；内部并发/重试/账本由引擎与端口负责）。

### D. 结果处理（成功）
- 校验 `isinstance(result, AnalysisResult)`；否则按 `internal` 失败走 T-32 路径（不把非契约对象当结果）。
- 写 checkpoint（`analysis_run_id` / `analysis_status` / `completion_state` / `config_hash` / `input_hash`）与 audit `analysis_result`（摘要字段，不落全量报告）；EvidenceStore 索引由引擎经注入端口/EvidenceBridge 写入（TaskRunner 不 import EvidenceBridge，不重复写）。
- **T-09 → VERIFYING**：计算 `SubmissionEligibility`（`policy_version="eligibility/0.3.0"`，`computed_in_state="VERIFYING"`）：`eligible = (completion_state == "complete" and result 契约校验通过)`；写入 audit/checkpoint（F-4）。
- 非 eligible（partial/stopped_early）→ **T-31 → SETTLED（无提交、无 proof、无 submission intent）**。
- **eligible 的后续路径**：P2 无 `SubmissionPayload` body / ResultProtocolAdapter。**拟**：仅完成 VERIFYING eligibility 判定并写 gate 决策；进入既有 T-14 SubmitGate 评估（只评估并记录 gate 决策，不实际调用 submit）或停在 VERIFYING？→ **请 GPT 裁定（§九 Q3）**。

### E. AnalysisError 处置（R3.1 A.2；T-11 / T-32）
- `input_limit` / `contract` → **T-32 直接收尾**（不重试）→ SETTLED（无提交）；audit `analysis_error` + evidence；`task.stop_reason` 不写（保持 `none`）。
- `internal` → 默认允许 **1 次新 run_id 重试**（budget/deadline 允许时；新 run_id，不重发旧 UNKNOWN 调用）；耗尽 → T-32。
- `port_unavailable` → 先按 **T-11**（释放 permit → 退避 → 重入闸重试；题状态保持 RUNNING；记录 audit/usage）；耗尽 → **T-32**（P2 默认不启用 T-32 后可选的新 run_id 重试，不留开关）。
- 重试上限/退避参数：**拟** 默认 `port_unavailable` 最多 3 次尝试、退避 0.5s（仅测试环境可注入 sleep，不真等）；`internal` 重试 1 次 → **请 GPT 确认（§九 Q4）**。
- 任何重试都不得重发 UNKNOWN 模型调用（引擎/网关层保证；TaskRunner 只在新 run_id 重建请求）。

### F. `task.stop_reason` 映射（R3.1 B 10 场景）
- 仅由 TaskRunner 在执行相应转移时按表写入；**禁止**用 `AnalysisResult.stop_reason` 直接覆盖 `task.stop_reason`。
- 表（R3.1 B）：`deadline`→`deadline`；`budget_hard`→`budget_hard`；`cancelled/internal`→不写（保持 none）；`cancelled/external`→不写（T-30）；`cancelled/platform_settled`→`platform_settled`；`cancelled/platform_expired`→`platform_settled`（ledger 保留 `expired`）；`cancelled/platform_inconsistent`→不写（BLOCKED）；`cancelled/fatal`→`fatal`（T-29）；`cancelled/operator_dev`→不写（仅 dev）；正常结束→`none`/`verified` 沿用既有。
- P2-4 测试至少覆盖 engine 分支触发的场景 + 既有 10 场景不回归（**请 GPT 确认测试范围，§九 Q5**）。

### G. 回归约束
- mock 默认路径逐行不变（`git diff` 仅显示 engine 分支新增行 + 必要 import/参数）；既有 702 项测试全部不改、全过；`verify-arena.sh` PASS；旧 88=88；import-direction 测试 PASS。

## 四、验收项 → 测试名（拟）

| # | 验收项 | 测试名（拟） |
|---|---|---|
| 1 | 默认 mock 路径不变（未设 env） | `test_default_mock_path_unchanged` |
| 2 | `ARENA_ANALYSIS_MODE=engine` 进入 engine 分支，调用注入引擎一次 | `test_engine_mode_calls_injected_engine_once` |
| 3 | `mode=engine` 无注入引擎 → ValueError | `test_engine_mode_requires_injected_engine` |
| 4 | 非法 mode → ValueError（不静默回退） | `test_invalid_mode_fail_closed` |
| 5 | AnalysisRequest 字段（task_id/run_id/TaskInput/ConfigSnapshot/config_hash） | `test_analysis_request_fields` |
| 6 | 成功结果 → checkpoint/audit + T-09 VERIFYING + eligibility（complete → eligible） | `test_engine_result_complete_eligible` |
| 7 | partial / stopped_early → 不 eligible → T-31 → SETTLED 无提交 | `test_engine_result_partial_not_eligible_t31` |
| 8 | `input_limit` / `contract` → T-32 直接（不重试）→ SETTLED 无提交 | `test_input_limit_t32_no_retry`、`test_contract_t32_no_retry` |
| 9 | `internal` → 1 次新 run_id 重试，耗尽 → T-32 | `test_internal_retry_once_then_t32` |
| 10 | `port_unavailable` → T-11 重试（RUNNING 保持），耗尽 → T-32 | `test_port_unavailable_t11_exhausted_t32` |
| 11 | `task.stop_reason` 映射（engine 分支 + 既有场景不回归） | `test_stop_reason_mapping_*` |
| 12 | 非 AnalysisResult 返回 → 按 internal/T-32 处理 | `test_non_analysis_result_internal` |

## 五、允许新增 / 修改文件（严格清单）

| 文件 | 基线 | 允许修改 |
|---|---|---|
| `agent/task_runner.py` | 77,841 B / sha16 `404d004f03ea1ef1` / sha256 `404d004f03ea1ef1d7d0edd765ba2110cb53205c5cfc0ab12ad39cddef0abc0c` | 仅新增 engine 分支、engine 注入参数、T-11/T-32 处置、`task.stop_reason` 写入、`ARENA_ANALYSIS_MODE` 读取；mock 路径逐行不变 |
| `tests/test_task_runner_engine_mode.py` | 新增 | 全部 engine 模式测试 + mock 不变回归 |
| `docs/P2-实施说明与依赖闭环-v0.3.0.md` | 5,455 B / `ab40b5318ea5a819` | 仅追加 P2-4 段（来源/改动/测试覆盖） |
| `reports/p2-4-实施回执-<日期>.md`、`reports/p2-4-测试输出-<日期>.txt` | 新增 | 回执 + 原始测试输出 |

## 六、禁止修改范围（零改动）

`agent/analysis/**`（含 contracts/ports/engine/pipeline/agents/report_lang/quarantine/tools）、`adapters/**`、`agent/evidence_store.py`、`agent/budget.py`、`agent/checkpoint.py`、`agent/gates.py`、`agent/retry_protocol.py`、`agent/types.py`、`verify-arena.sh`、全部既有测试、`arcanum-spark`、冻结文档（v0.2.3e / v0.3.0-R3/R3.1 等）。确需改 → 停手上报。

## 七、回归 / 负控 / 交付物

- 全量 `python -m unittest discover -s tests`：**702 + 新增 OK**（skip=3，xfail=6 保持）；`bash verify-arena.sh` PASS；旧 88=88；M15 定向 10/10；import-direction 测试 PASS。
- 负控（WorkBuddy 自做；ZCode 重做）：① 把 engine 分支改成调用 mock 路径 → engine 测试必红；② 去掉 mode 校验（非法值回退 mock）→ `test_invalid_mode_fail_closed` 必红；③ 去掉 eligibility 判定（partial 也 eligible）→ `test_engine_result_partial_not_eligible_t31` 必红；④ 去掉 T-32 不提交限制 → 对应测试必红。
- 交付：修改后的 `task_runner.py`、新测试文件、`docs/P2-实施说明…` 追加段、`reports/p2-4-实施回执-…md`、`reports/p2-4-测试输出-…txt`、`reports/p2-4-负控记录-…txt`；完整前后 SHA-256；不 commit/push。
- ZCode 独立复核 → GPT 终验 P2-4 → P2 整包（P2-1..P2-4）交 GPT 终审（四步全过 → P2 ACCEPTED）。

## 八、请 GPT 裁定（7 问）

1. 本任务书范围/设计（A–G）是否认可？有无必须补充/收窄项？
2. 引擎注入方式（`TaskRunner.__init__` keyword-only `analysis_engine`；`task_runner.py` 仅 import contracts + AnalysisEngine 协议；不 import engine/adapters/evidence_bridge）是否可接受？或应由 adapter/工厂注入？
3. **eligible 路径**：P2 无 `SubmissionPayload` body / ResultProtocolAdapter——engine 分支在 VERIFYING eligibility 判定后应如何处理 eligible 结果？（a）只记录 eligibility + 进 T-14 SubmitGate 评估（不实际 submit，停在 VERIFYING）；（b）走既有 T-14/提交路径但用空信封/占位（不推荐？）；（c）其他。
4. T-11/T-32 参数：`port_unavailable` 重试上限 3 次 + 退避 0.5s（可注入）；`internal` 默认 1 次新 run_id 重试；`input_limit`/`contract` 不重试；`port_unavailable` 耗尽后 P2 不启用 T-32 后新 run_id 重试 —— 是否确认？
5. `task.stop_reason` 10 场景映射的 P2-4 测试范围：仅 engine 分支触发场景 + 既有不回归，还是 10 场景全部新增断言？（R3.1 B 表 10 行）
6. `ConfigSnapshot` 默认值（`max_model_calls_per_run=64`、`lang="zh"`、`stage_models` 4 阶段 `"mock"`、`runtime={"engine":"p2-4/0.3.0"}`）与 `budget_snapshot={}` 是否可接受？是否应改为 TaskRunner 参数/环境变量注入？
7. 本版是否可作为 P2-4 任务书 v0.1 进入修订/审查流程（不构成授权；通过后再由用户单独授权 P2-4 代码实施）？

---

*ZCode 主会话，2026-12-29；P2-4 任务书草案 v0.1（提交 GPT 审查；不构成授权）。*
