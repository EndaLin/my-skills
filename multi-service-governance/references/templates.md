# 模板参考

以下模板用于快速复用这套治理方式。默认保留结构，替换占位符，示例信息保持脱敏。

## 1. 仓库级规范模板

```markdown
# AGENTS.md

## 1. 仓库目标

说明这个仓库承载的系统链路、联调范围或执行目标。

## 2. 环境信息

| 服务 | 路径 | 端口 | 说明 |
|---|---|---:|---|
| frontend-app | `/path/to/frontend-app` | 3000 | 本地前端 |
| gateway | `/path/to/gateway` | 8080 | 请求适配层 |
| workflow-runner | `/path/to/workflow-runner` | 8000 | 工作流与工具执行 |
| llm-proxy | `/path/to/llm-proxy` | 7070 | 模型网关 |

## 3. 启动与验证

1. 按依赖顺序启动服务。
2. 明确哪些环境变量必须设置，哪些必须 unset。
3. 给每个关键服务提供至少一个验证命令。
4. 启动参数、环境变量、命令和新踩坑点一旦变化，要及时更新这里。

## 4. 请求约定

列出最小请求体、关键字段名、字段缺失的后果。

## 5. 目录规范

- `AGENTS.md` 是唯一规范入口
- `README.md` 只保留概览
- 迭代工作统一落到专用工作区

## 6. 写回规则

- 代码改动 -> iteration `changes/`
- 方案调整 -> iteration `plan/`
- 测试结果 -> iteration `results/`
- 跨迭代结论 -> round 文档或 README
- 用户反馈问题、启动参数变化、环境变量变化 -> 优先更新 `AGENTS.md`
```

## 2. 工作区目录模板

```text
workspace/
├── README.md
├── scripts/
├── docs/
│   ├── specs/
│   ├── strategy/
│   ├── architecture/
│   └── analysis/
├── reviews/
├── iterations/
│   └── roundNN_slug/
│       ├── README.md
│       ├── docs/
│       └── results/
├── eval_snapshots/
└── archive/
```

## 3. Round 目录模板

```text
roundNN_slug/
├── README.md
├── docs/
│   ├── iteration_plan_YYYY-MM-DD.md
│   └── topic_progress_YYYY-MM-DD.md
├── iter_01_slug/
│   ├── plan/
│   │   ├── execution_plan.md
│   │   └── decision_log.md
│   ├── changes/
│   │   └── impl_log_YYYY-MM-DD.md
│   └── results/
│       └── eval_report.md
└── results/
    ├── baselines/
    ├── evaluations/
    ├── experiments/
    └── logs/
```

## 4. Round README 模板

```markdown
# roundNN_slug

## 目标

说明这一轮的目标和退出条件。

## 基线

记录当前表现、已有问题或基准指标。

## 迭代索引

| 迭代 | 日期 | 主题 | 状态 |
|------|------|------|------|
| [iter_01](iter_01_slug/) | YYYY-MM-DD | 一句话主题 | 🔄 进行中 |
```

## 5. 执行计划模板

```markdown
# execution_plan

## 目标

说明本次 iteration 要解决什么。

## 步骤

1. 阅读相关代码、日志或数据。
2. 做最小且闭环的改动。
3. 用明确命令或 case 验证。
4. 把结论、风险和后续动作写回仓库。

## 退出条件

- 目标行为已复现或修复
- 关键验证证据已落盘
- 残留风险已明确

## 决策更新

- YYYY-MM-DD：记录范围变化、关键假设、技术取舍。
```

## 6. 主进度文档模板

```markdown
# topic_progress_YYYY-MM-DD

## 当前状态

用 2-4 行总结最新结论。

## 已完成

- item

## 未解决问题 / 风险

- item

## 下一次执行

- item

## 最新产物

- `results/evaluations/...`
- `iter_02_slug/results/eval_report.md`
```

## 7. 改动记录模板

```markdown
# impl_log_YYYY-MM-DD

## 范围

列出本次改动涉及的文件或模块。

## 改动

- 描述功能改动

## 修复

- 描述发现的问题和处理方式

## 遗留关注点

- 描述仍需跟进的问题
```

## 8. 评测报告模板

```markdown
# eval_report

## 检查项

- 命令或测试 case

## 结果

- 实际观察到的行为

## 对比

- 基线 vs 当前

## 退出条件核验

- 已满足 / 未满足

## 遗留问题

- item
```
