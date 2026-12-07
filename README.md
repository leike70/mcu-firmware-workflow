# mcu-firmware-workflow

给 AI 编程助手用的 MCU 固件工作流技能。核心是**三道门**：开工单 → 落码前差异清单 → 交付前外部清单。缺一件不许动代码。

## 为什么是三道门

纯文字规则容易被"读一遍就算过"，实测遵守率接近 0；结构化强制机制接近 100%。所以这里不写长篇规范，只写三个必须交东西的关卡。

- 纯文字规则 vs 结构化强制：[The Compiler Gap](https://zenodo.org/records/19384855)
- 外部详细清单 10/10，泛泛自查 5/10：[Context Rot 研究](https://arxiv.org/html/2607.17937v2)
- 常驻规则文件超过 ~150 行收益反转：[AuggieBench](https://github.com/deftai/directive/blob/master/content/docs/agent-docs.md)

## 结构

```
SKILL.md                       主流程（97 行）
references/
  quality.md                   可读性 / 简洁性 / 可维护性 / 健壮性 / 性能
  mcu-rules.md                 电机 / PID / CAN / 保护 / 限幅 / 热路径
  firmware-practice.md         状态机 / 上板联调 / 验收
  process.md                   会话恢复 / 授权复核 / 一致性
  work-order-template.md       开工单空白模板
```

## 用法

放进 `~/.dsh/skills/mcu-firmware-workflow/`（DSH）或项目根目录当 `AGENTS.md`。

改代码前，先按门 1 填 `docs/work/<日期>-<任务>.md`；用户只做决定：同意 / 改这里 / 停。

## 三条最常被违反的

| ⊗ 不许 | ✓ 改为 |
| ----- | ----- |
| 自己推一个参数就写进代码 | 写进决策表，标"我推导的"，等确认 |
| 凭经验直接给方案 | 先检索出至少 1 条带出处的做法 |
| 顺手改范围外的文件 | 只改开工单里列出的 |

## License

MIT
