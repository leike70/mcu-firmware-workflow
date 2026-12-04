# mcu-firmware-workflow

一套给 AI 编码助手用的**单片机固件开发规范**。把它装成技能，或者直接扔进项目根目录当 `AGENTS.md` / `CLAUDE.md`，让 AI 写 STM32 / FreeRTOS / 电机控制代码时不再胡来。

写给自己用的（RoboMaster 电控方向），也在实际工程里跑了半年多。

## 它解决什么问题

AI 写嵌入式代码有四个固定通病，这套规则就是逐条堵：

| 通病 | 典型表现 | 本规范的约束 |
|---|---|---|
| **爱猜硬件参数** | 自己编一个极对数、PID 增益、引脚号，还不告诉你 | 参数未知就停下来列清单问，或 `#error` / `static_assert` 编译期拦截 |
| **爱加没要的保护** | 你只要过流保护，它送你堵转、过温、欠压、斜坡、静默限幅 | 只写明确要求的保护，禁止"为了看起来安全"给输出打折 |
| **爱堆过度设计** | 三个函数重复两次就抽工厂模式，还加一堆预留接口 | KISS / YAGNI，重复少于 3 次不许抽象 |
| **爱在中断里判空** | 高频 ISR 里层层判指针、动态分配、兜底分支 | 配置只在 init 校验一次，热路径确定执行、无 Jitter |

## 用法

### 1. 当技能装（DeepSeek Harness / Claude Code）

```bash
# DSH
git clone https://github.com/leike70/mcu-firmware-workflow.git ~/.dsh/skills/mcu-firmware-workflow

# Claude Code
git clone https://github.com/leike70/mcu-firmware-workflow.git ~/.claude/skills/mcu-firmware-workflow
```

AI 在开发、修改、审查、调试固件时会自动加载。

### 2. 当项目规则文件（最省事，推荐）

把 `SKILL.md` 复制到工程根目录，改名 `AGENTS.md`（Codex、Cursor、DSH 都认）或 `CLAUDE.md`（Claude Code 认）。这样一个仓库里所有 AI 都读同一份规则，不用每开一个会话重复交代。

### 3. 当 Cursor 规则

```bash
mkdir -p .cursor/rules
cp SKILL.md .cursor/rules/mcu-firmware-workflow.mdc
```

## 里面有什么

`SKILL.md` 分八节，前六节是编码规范，后两节是固件工程流程：

| 节 | 内容 |
|---|---|
| 零 | 执行前最高指令：禁止静默假设、最小改动 |
| 一 | 可读性：命名即文档、函数 ≤ 25 行、注释只写 Why |
| 二 | 简洁性：KISS、YAGNI、死代码清理 |
| 三 | 可维护性：单一职责、三次法则、不过度抽象 |
| 四 | 健壮性：边界处校验、函数式内核 + 命令式外壳 |
| 五 | 性能：不过早优化、避免 O(n²) 与资源泄漏 |
| 六 | MCU / 电机专属：参数禁令、保护禁令、热路径确定性 |
| 七 | 固件实现与验收：入口核对、模块职责、保护追溯、实测范围 |
| 八 | 会话恢复与授权复核：改动前重新核对工程规则与用户确认 |

每条规范都标了对应的工具链（Clang-Tidy、ESLint、Ruff、Cppcheck）和出处，方便自己往下查。

## 核心思路

**光写在提示词里的规则，AI 会忘。** 真正管用的是两层：

1. **明确的行为红线** —— 什么必须停下来问、什么绝对不许自己决定；
2. **机械化门禁** —— 让编译器、Linter、`static_assert` 报错，倒逼 AI 改。

所以这套规则里大量条款是"可被工具验证的"，不是空话。

## 适用范围

- 适合：STM32 / 裸机 / FreeRTOS、外设驱动、电机控制、状态机、上板联调
- 不太适合：Linux 应用层、Web、纯算法仿真（可以砍掉第六节之后的部分）

规则里引用的工程案例集中在 RoboMaster 生态（DJI C 板例程、UICRM-Embedded、Taproot 等），做别的 MCU 也能用，只是示例要自己替换。

## 目录

```
mcu-firmware-workflow/
├── SKILL.md      # 全部规范正文（149 行）
├── README.md     # 本文件
└── LICENSE
```

## 相关

- [freemaster-watch](https://github.com/leike70/freemaster-watch) —— 同一个作者，批量往 FreeMASTER `.pmpx` 加 watch 变量的技能

## License

MIT
