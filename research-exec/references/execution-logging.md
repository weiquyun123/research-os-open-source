# Execution Logging

`research-exec` 的核心不是“给建议”，而是留下真实可复查的执行轨迹与交付资产。

统一写入目录为 `session/execution/`。
如果当前环境不适合写盘，仍应在回复里按同构结构输出，而不是退回纯方法建议。

## Execution bundle layout

最小 persistent outputs：
- `session/execution/code/`
- `session/execution/notebooks/`
- `session/execution/runs/<run-id>/`
- `session/execution/figures/`
- `session/execution/tables/`
- `session/execution/execution_log.json`
- `session/execution/results_summary.json`

优先把每轮 execution bundle 细化成三层：
- `data-processing artifacts`
- `validation/test artifacts`
- `run/result artifacts`

建议在 `runs/<run-id>/` 下至少保留：
- `run.json`
- `processing_log.json`
- `validation_checks.json`
- `stdout.log` / `stderr.log`（如果发生真实执行）

## `session/execution/runs/<run-id>/run.json`

```json
{
  "run_id": "run-2026-04-02-001",
  "objective": "Test whether a simple sentiment factor beats a zero-information baseline.",
  "input_provenance": {
    "type": "user_provided_dataset",
    "source": "data/daily_returns_sample.csv",
    "notes": "Provided in the current task by the user."
  },
  "inputs": {
    "dataset": "daily_returns_sample.csv",
    "features": ["sentiment_score"],
    "split": "train/validation"
  },
  "mode": "real_execution",
  "baseline": "zero-information baseline",
  "commands_or_steps": [
    "python session/execution/code/run_sentiment_factor.py --input data/daily_returns_sample.csv",
    "python session/execution/code/make_summary_table.py"
  ],
  "artifacts": {
    "code": [
      "session/execution/code/run_sentiment_factor.py"
    ],
    "processing": [
      "session/execution/runs/run-2026-04-02-001/processing_log.json"
    ],
    "validation": [
      "session/execution/runs/run-2026-04-02-001/validation_checks.json"
    ],
    "tables": [
      "session/execution/tables/run-2026-04-02-001_metrics.csv"
    ],
    "figures": [
      "session/execution/figures/run-2026-04-02-001_ic_curve.png"
    ],
    "logs": [
      "session/execution/runs/run-2026-04-02-001/stdout.log"
    ]
  },
  "processing_summary": "Normalized the factor input, aligned train/validation splits, and wrote a metrics-ready intermediate table.",
  "validation_checks": [
    "row-count check passed",
    "required columns present",
    "output metrics file generated"
  ],
  "result": "The factor did not beat the baseline on the validation split.",
  "interpretation": "This run does not support the factor as currently specified, but it confirms the evaluation pipeline is working.",
  "failure_note": null,
  "next_step": "Test lagged normalization and sector-neutralization before discarding the idea.",
  "updated_at": "2026-04-02T12:00:00Z"
}
```

### `mode` allowed values
- `real_execution`
- `demo_execution`
- `execution_ready_plan`

## `session/execution/runs/<run-id>/processing_log.json`

```json
{
  "run_id": "run-2026-04-02-001",
  "steps": [
    {
      "step": "load_raw_data",
      "input": "data/daily_returns_sample.csv",
      "output": "session/execution/tables/run-2026-04-02-001_input_snapshot.csv",
      "notes": "Took a bounded snapshot for reproducible validation."
    },
    {
      "step": "normalize_feature",
      "input": "session/execution/tables/run-2026-04-02-001_input_snapshot.csv",
      "output": "session/execution/tables/run-2026-04-02-001_feature_table.csv",
      "notes": "Applied lag-safe normalization before evaluation."
    }
  ],
  "updated_at": "2026-04-02T11:55:00Z"
}
```

## `session/execution/runs/<run-id>/validation_checks.json`

```json
{
  "run_id": "run-2026-04-02-001",
  "checks": [
    {
      "name": "required_columns",
      "status": "passed",
      "details": "dataset contains date, asset_id, sentiment_score, return"
    },
    {
      "name": "metrics_output_exists",
      "status": "passed",
      "details": "run-2026-04-02-001_metrics.csv generated"
    },
    {
      "name": "smoke_test",
      "status": "passed",
      "details": "main pipeline command exited with code 0"
    }
  ],
  "updated_at": "2026-04-02T11:58:00Z"
}
```

## Minimum record requirements

每次 execution bundle 至少尽量记录：
- `objective`: 这次要验证什么
- `input_provenance`: 输入来自哪里，为什么这轮可以合法使用
- `inputs`: 用了什么数据 / 参数 / 配置
- `mode`: real / demo / execution-ready plan
- `baseline`: 这轮的对照或为什么暂时没有合格 baseline
- `commands_or_steps`: 实际运行了什么或最接近执行的一步
- `processing_summary`: 做了哪些 preprocessing / cleaning / transform
- `validation_checks`: 做了哪些 smoke test / schema check / output check
- `artifacts`: 产出了哪些代码、图表、表格、日志
- `result`: 跑出了什么结果
- `interpretation`: 结果支持了什么，不支持什么
- `failure_note`: 如果失败，失败在何处
- `next_step`: 接下来修什么或试什么
- `manuscript_hooks`: 哪些内容可进入 methods / results / discussion

## `session/execution/execution_log.json`

```json
{
  "project": "sentiment-factor-mvp",
  "runs": [
    {
      "run_id": "run-2026-04-02-001",
      "objective": "Test whether a simple sentiment factor beats a zero-information baseline.",
      "input_provenance": {
        "type": "user_provided_dataset",
        "source": "data/daily_returns_sample.csv"
      },
      "mode": "real_execution",
      "status": "completed",
      "primary_artifacts": [
        "session/execution/tables/run-2026-04-02-001_metrics.csv",
        "session/execution/figures/run-2026-04-02-001_ic_curve.png"
      ],
      "validation_checks": [
        "required_columns passed",
        "metrics_output_exists passed",
        "smoke_test passed"
      ],
      "failure_note": null,
      "next_step": "Test lagged normalization and sector-neutralization before discarding the idea."
    }
  ],
  "updated_at": "2026-04-02T12:05:00Z"
}
```

## `session/execution/results_summary.json`

```json
{
  "topic": "sentiment factor MVP",
  "mode": "real_execution",
  "input_provenance": {
    "type": "user_provided_dataset",
    "source": "data/daily_returns_sample.csv"
  },
  "baseline": "zero-information baseline",
  "artifacts": {
    "processing": [
      "session/execution/runs/run-2026-04-02-001/processing_log.json"
    ],
    "validation": [
      "session/execution/runs/run-2026-04-02-001/validation_checks.json"
    ],
    "tables": [
      "session/execution/tables/run-2026-04-02-001_metrics.csv"
    ],
    "figures": [
      "session/execution/figures/run-2026-04-02-001_ic_curve.png"
    ]
  },
  "result_summary": [
    "The current factor specification did not outperform the baseline.",
    "The execution pipeline completed successfully and produced a comparable metrics table."
  ],
  "manuscript_hooks": {
    "methods": [
      "Factor construction, preprocessing, and validation split are now concretely specified."
    ],
    "results": [
      "The baseline comparison table can be cited in the results section."
    ],
    "discussion": [
      "The negative result and next-step repair can be discussed as part of model refinement."
    ]
  },
  "updated_at": "2026-04-02T12:10:00Z"
}
```

## Artifact-first result discipline

- 已执行结果：可以进入后续 synthesis
- demo execution：`result summary` 里要显式写 `这轮 demo 能支持 ...`、`这轮 demo 不能支持 ...`，并明确标注 `demo observation` / `not real research result`
- execution-ready plan：只能作为离执行最近的一步
- 失败执行：要保留，不要删掉痕迹
- 数据处理和测试检查也是交付资产，不是隐含步骤

## Failure and manuscript discipline

每次 execution bundle 尽量补齐：
- baseline / comparison 是什么
- 主要 artifacts 是什么
- 哪些 preprocessing / validation artifacts 已经产生
- 哪些结果可进入 methods / results / discussion
- 哪些失败或限制需要回到 execution 补强

如果这轮失败：
- 失败记录本身算交付物
- 不要隐藏 failure log
- `next_step` 要具体到 repair path，而不是泛泛而谈

## Inline fallback

如果没有 persistent write 条件，回复中仍应保留与上面结构同构的信息：
- 运行记录对应 `runs/<run-id>/run.json`
- 处理过程对应 `processing_log.json`
- 测试检查对应 `validation_checks.json`
- 汇总记录对应 `execution_log.json`
- 结果摘要对应 `results_summary.json`
- code / figure / table / log 作为显式 artifacts 列出
- `input provenance` 仍需显式说明
- data-processing artifacts 与 validation/test artifacts 仍需显式说明
