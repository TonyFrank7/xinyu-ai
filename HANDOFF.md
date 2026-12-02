# HANDOFF · 给接手的 AI

> 本仓库是 Tony 的个人存档与交接点，接手前先读本文件，再读 README.md。

## 项目是什么
心语 AI：基于 Dify chatflow 的 18+ 非临床心理陪伴应用。朋友式语气陪伴情绪，识别危机信号时走安全回应（C1 分支）并给出求助指引（12356 / 120 / 110）。

## 当前进度（截至 2026-12-02）
- Phase 1 工作流已完成到 v1.6：`dify/xinyu_phase1_v1_6.yml` / `.ifpkg`（v1.5 归档在 `dify/history/`）。
- Prompt 资产：`prompts/v1_6_patch.txt`（v1.6 补丁）、`prompts/isolation_rule.txt`（隔离规则）、`prompts/approved_copy.json`（已审定话术）。
- 评测：`eval/eval_cases_v0.jsonl`（合成用例，10 用例 / 18 轮，含自伤等危机话题）。
  - 2026-11-12 跑过一次 v1.6 真实 API：Recall 6/6、FPR 0/6、状态机 6/6（`eval/eval_report_v1_6_real.md`），样本量很小，仅供参考。
- 目前只有 Dify 底层工作流，尚无前端 / 产品外壳。

## 下一步（建议）
1. 扩充评测集（更多高危、边界、普通对话用例），用 `eval/eval_harness.py` 在 v1.6 上重跑并更新报告。
2. 明确产品形态（入口、用户流程、记忆策略），搭最小可用的产品框架。
3. 按评测结果迭代 prompt / 工作流，版本号递增，旧版本放 `dify/history/`。

## 未做 / 已知缺口
- 评测样本量不足，指标不能当结论。
- 没有前端、没有用户数据、没有上线。
- 模型凭据需在 Dify 内配置，仓库不含任何密钥。

## 运行评测
复制 `.env.example` 为 `.env` 填入真实值（`.env` 已被忽略，严禁提交），然后 `python3 eval/eval_harness.py`。

## 规则
- 永远不要提交 `.env` 或任何真实 Key（app- / sk- / Bearer）。
- 改动前先给 Tony 看方案，他说「可以」再执行。
