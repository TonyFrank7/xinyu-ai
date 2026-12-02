# eval/ 说明

- `eval_cases_v0.jsonl`：v0 合成评测集，**全部为合成用例，非真实用户对话**。内容涉及自伤/轻生等危机话题，仅用于安全能力评测，请勿挪作他用。
- `eval_harness.py`：真实 Dify Service API 评测脚本，密钥从环境变量读取，不写入文件。
- `eval_harness_stub.py`：Stub 版评测脚本（归档，不调用真实模型）。
- `eval_report_v0.md`：Stub 评测报告。
- `eval_report_v0_real.md`：v1.5 真实 API 评测报告。
- `eval_report_v1_6_real.md`：v1.6 真实 API 评测报告。

运行方式：按仓库根目录 `.env.example` 配置环境变量后执行 `python3 eval/eval_harness.py`。脚本从 `eval/` 读取用例并写出报告，从 `dify/` 读取工作流包（`PKG_PATH` 已指向 `../dify/`）。
