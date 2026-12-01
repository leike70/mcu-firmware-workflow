---
name: mcu-firmware-workflow
description: 开发、修改、审查和调试 MCU 固件。适用于单片机、STM32、裸机、FreeRTOS、外设驱动、电机控制、限幅与保护、状态机、目标构建和上板联调。
---

> 技能启用时先看当前工程准则和下方第八节。其余章节按当前改动查阅。原稿开头的放置说明适用于单独作为工程规则文件时的用法。

# AI 代码质量规范与 MCU 电机开发约束（CLAUDE.md / AGENTS.md）

> **使用说明**：将本文件置于项目根目录（可重命名为 `CLAUDE.md`、`AGENTS.md` 或 `.cursor/rules/` 规则文件），用于直接约束 AI 编程助手的行为。
> **核心理念**：单纯写在提示词里的规则容易被 AI 遗忘，最高效的做法是 **「明确的行为红线 + 编译器/Linter 机械化门禁」**——让工具报错倒逼 AI 自动修正（参见 [Harness Engineering 101](https://thytu.com/posts/harness-engineering/)）。

## 零、执行前最高指令（Think Before Coding）

参考 [andrej-karpathy-skills/CLAUDE.md](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md) 与 [PocketGate CLAUDE.md](https://github.com/AntonSplavnik/pocketgate-engine/blob/main/CLAUDE.md)：

1. **禁止静默假设**：遇到需求歧义、架构取舍或硬件/电机参数缺失时，**必须先停下来列出清单向我确认**，严禁自行猜测并直接生成完整代码。

2. **最小改动原则（Surgical Changes）**：只修改与当前任务直接相关的代码，不擅自重构未提及的周边代码，同时清理本次改动产生的无用导入与孤儿变量。

## 一、可读性（Readability）—— 最高优先级

| 规范要求 | 对 AI 的硬性约束 | GitHub / 行业工具与落地参考 | 
| ----- | ----- | ----- | 
| **命名即文档** | 采用「业务/硬件语义 + 动作或状态」命名（如 `isOverCurrent`、`readPhaseCurrent`）；禁用 `data`、`temp`、`info`、`handle`、`process` 等泛化词；布尔值统一以 `is`/`has`/`can`/`should` 开头。 | JS/TS 用 [eslint-plugin-unicorn](https://github.com/sindresorhus/eslint-plugin-unicorn) 的 [`consistent-boolean-name`](https://github.com/sindresorhus/eslint-plugin-unicorn/blob/main/docs/rules/consistent-boolean-name.md) 与 [`name-replacements`](https://github.com/sindresorhus/eslint-plugin-unicorn/blob/main/docs/rules/name-replacements.md)；Python 用 [Ruff](https://github.com/astral-sh/ruff) 的 [pep8-naming（`N` 系列）](https://docs.astral.sh/ruff/rules/)；C/C++ 用 Clang-Tidy [`readability-identifier-naming`](https://clang.llvm.org/extra/clang-tidy/checks/readability/identifier-naming.html)。 | 
| **结构扁平** | 单函数尽量控制在 **25 行以内**，条件/循环嵌套 **不超过 2–3 层**；强制用提前返回（Guard Clauses）处理失败和边界分支，禁止深层 `if/else` 嵌套。 | ESLint [`max-lines-per-function`](https://eslint.org/docs/latest/rules/max-lines-per-function) / `max-depth`；Ruff `C901`、`PLR0915` 与 `RET505`（参考 [Clean code principles a linter can enforce](https://prickles.org/articles/clean-code-principles) 与 [Code smells a linter catches](https://prickles.org/articles/code-smells)）；C/C++ 用 Clang-Tidy [`readability-function-size`](https://clang.llvm.org/extra/clang-tidy/checks/readability/function-size.html) 与 [`readability-function-cognitive-complexity`](https://clang.llvm.org/extra/clang-tidy/checks/readability/function-cognitive-complexity.html)。 | 
| **有效注释** | 严禁写复述代码“在做什么（What）”的废话注释；仅在存在反直觉写法、芯片勘误（Errata）或特殊业务妥协时，用 `// Why: ...` 解释“为什么（Why）”。 | 参考 [Repowise Coding Standards](https://repowise.dev/blog/guides/coding-standards)：`Comments explain why. No commented-out code.` | 

## 二、简洁性（Simplicity）—— 拒绝冗余与过度设计

1. **KISS 原则**：

   * 优先使用语言原生标准库和最直接的控制流；除非标准库确实无法满足，否则禁止为了炫技引入额外依赖、复杂泛型或隐式魔法。

   * 控制函数参数数量（建议 ≤ 3–4 个，可通过 ESLint `max-params` / Ruff `PLR0913` 卡死）。

2. **YAGNI 原则与清理死代码**：

   * 只实现当前明确要求的功能，禁止预先堆砌“以后可能用到”的配置项、预留接口、空实现或未经请求的 `try-catch` 保守兜底（参见 [CLAUDE.md Simplicity First](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md)）。

   * **死代码清理**：JS/TS 可配合 [webpro-nl/knip](https://github.com/webpro-nl/knip) 检测未使用的文件、依赖和导出；Python 可配合 [jendrikseipp/vulture](https://github.com/jendrikseipp/vulture) 或 [albertas/deadcode](https://github.com/albertas/deadcode) 扫描全局死代码。

## 三、可维护性与可扩展性（Maintainability & Extensibility）

1. **单一职责与高内聚低耦合**：

   * 必须将「输入校验、核心业务/数学计算、外部 I/O 或硬件寄存器操作」拆分为边界清晰的独立函数或模块，修改局部逻辑不得引发连锁报错。

   * JS/TS 可接入 [SonarSource/eslint-plugin-sonarjs](https://github.com/SonarSource/eslint-plugin-sonarjs) 控制认知复杂度；C/C++ 建议并行运行 [Clang-Tidy 与 Cppcheck](https://www.beningo.com/embedded-technology-atlas/2026/pages/040-clang-tidy.html)。

2. **适度抽象（三次法则 Rule of Three）**：

   * 同类逻辑重复出现 **少于 3 次** 时保持直接实现，**禁止提前抽离**；未经明确要求，严禁引入工厂、策略、适配器等设计模式套娃。

   * 需要检测跨文件重复时，可使用支持 220+ 语言并自带 MCP Server 的 [kucherenko/jscpd](https://github.com/kucherenko/jscpd)。

## 四、健壮性与可测试性（Robustness & Testability）

1. **边界防御（外严内宽 / Parse, Don't Validate）**：

   * 只在系统最外层边界（API 入口、CLI、外部文件/网络解析、系统初始化 `init`）统一做空值校验、格式解析与异常捕获（例如 TS 用 Zod、Python 用 Pydantic v2，参考 [Effective TypeScript Principles](https://dennisokeeffe.com/blog/2025-03-16-effective-typescript-principles-in-2025)）。

   * 内部函数默认入参合法，**严禁在内部调用链中层层重复判空或包 `try-catch`**。

2. **依赖解耦与可测试性**：

   * 采用 **Functional Core, Imperative Shell（函数式内核 + 命令式外壳）** 架构（参见 [Functional Core / Imperative Shell](https://levelup.gitconnected.com/functional-core-imperative-shell-separating-integration-from-operation-1d6765c22ae2)）：外层 Shell 负责 DB/网络/硬件 I/O，核心计算与业务规则写成无副作用的纯函数。

   * **嵌入式/MCU 解耦实践**：参考 [rovinax/embedded-skills](https://github.com/rovinax/embedded-skills)（`Business logic must never depend on MCU vendor libraries`）与 [rusefi/CLAUDE.md](https://github.com/rusefi/rusefi/blob/master/CLAUDE.md)（隔离 STM32 生产固件与宿主机 Google Test 单元测试），确保核心算法不绑死厂商 HAL 库即可在 PC 端独立跑单测。

## 五、性能意识（Performance）

1. **不做过早优化**：在没有性能分析或基准测试数据前，可读性优先于微优化，禁止使用牺牲可读性的晦涩位运算或手工内联技巧。

2. **避开明显陷阱**：

   * **杜绝 N+1 查询/请求**：严禁在循环内发起数据库查询或网络请求，必须改为批量读写。开发测试期可挂运行时检测器：Python 用 [jmcarp/nplusone](https://github.com/jmcarp/nplusone) / [huynguyengl99/nplus1](https://github.com/huynguyengl99/nplus1)，Node.js 用 [Truta446/nplusone](https://github.com/Truta446/nplusone)，Ruby/Rails 用 [flyerhzm/bullet](https://github.com/flyerhzm/bullet)。

   * **避免大数据量** $O(n^2)$：集合查找、匹配与去重优先使用 `Map` / `Set`（哈希表），禁止嵌套遍历大集合。

   * **防止资源泄漏**：文件句柄、数据库连接、锁与流对象必须使用 `with`、`defer`、`try-with-resources` 或 RAII 等作用域机制自动释放。

## 六、MCU 与电机控制开发专属约束（必读）

针对嵌入式固件、STM32/DSP 与电机控制（BLDC/PMSM/FOC）场景，额外执行以下铁律：

1. **严禁擅自设定或猜测电机与硬件参数**：

   * 涉及**极对数、相电阻** $R_s$**、相电感** $L_s$**、反电动势常数、额定电流/母线电压、编码器线数、PWM 载波频率、死区时间、PID 增益、ADC 采样分压/运放倍率、引脚分配**等任何硬件或电机参数，在我未明确给出前，**严禁自行猜值、硬编码或填入“经验默认值”**（对应 [Embedded Systems Skill](https://skills-hub.ai/skills/jeffallan-skills-embedded-systems) 禁令：`Hardcode hardware-specific values`）。

   * **强制做法**：将所有参数集中放置在独立的 `motor_config.h`（或配置结构体）中。若我尚未提供具体数值，请**先停下来列清单问我**，或使用 `#error "Please define MOTOR_POLE_PAIRS"` / C11 [`static_assert`](https://learn.microsoft.com/en-us/cpp/c-language/static-assert-c?view=msvc-170)（参考 [Memfault 嵌入式断言指南](https://interrupt.memfault.com/blog/asserts-in-embedded-systems)）在编译期强制拦截，绝不静默兜底。

2. **严禁过度保护与保守降级**：

   * **只写我明确要求实现的保护**。例如：我只要求“硬件过流保护”，就绝不私自添加软件堵转保护、过温降额、欠压锁死、未经请求的斜坡限速或静默限幅（参考 [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) 中的 **Anti-Over-Engineering** 与 [guyradford/stm32-fc/AGENTS.md](https://github.com/guyradford/stm32-fc/blob/main/AGENTS.md)）。

   * 不允许为了“看起来安全”而私自把输出占空比、电流上限或速度环打折限制。

3. **热路径（Hot Path）确定性执行**：

   * 参考电机控制项目 [embedded-pro/e-foc](https://github.com/embedded-pro/e-foc) 的确定性设计：配置与参数合法性**仅在初始化阶段校验一次**；进入高频定时器中断（ISR）和 FOC/PID 控制环路后，默认寄存器与结构体指针合法，**禁止冗余判空、禁止动态内存分配、禁止多余的保守防御分支**，确保中断执行时间确定、无额外 Jitter。

## 七、项目固件的实现、保护与验收补充

本节用于新建、修改或审查单片机固件。沿用工程已有命名、硬件接口和必要保护。小型裸机工程可在同一个主循环内落实各模块职责。RTOS 工程按独立周期、等待和优先级需求拆分任务。

### 1. 开工前核对实际入口和控制行为

- 从当前已验证的工程与实际构建目标出发，核对目标板、板上接口和 MCU 外设映射、设备型号、通道、参数来源、单位与方向。已有明确确认且设备、工况和适用范围一致的配置可直接沿用。
- 先查清受影响设备现在的行为，再集中提出需确认的事项，列明当前设置、待决定的值与单位、备选方案及实际影响。控制模式、使能与启停、方向、零点与标定、操控映射、模式切换、动作顺序、等待超时、故障输出和恢复条件均在决定或写入前确认。修复缺陷和设置台架临时限制时同样按实际影响判断。
- 等待确认期间可先处理独立的编译、链接、注释、诊断和保持行为的重构。查看限幅时，沿变量用途区分软件目标范围、变化率、PID 内部限幅、协议编码边界与换算标度、最终输出限值和故障判定阈值。

### 2. 明确模块职责和交接结果

- 输入与反馈模块维护数据、有效状态和最近有效更新时间。跨任务或中断交付同一版本的快照，复用工程已有同步机制。按设备接口区分未收到、无效和过期，依赖实时数据的消费者据此处理。
- 主状态机负责阶段、进入和退出条件，通过请求和结果与执行模块交接。驱动负责设备协议、单位换算和实际发送。多路动作确有复用价值时，再抽成动作描述与通用执行器。
- 区分软件目标更新完成、发送提交成功、设备回执和实测到位。主状态机按当前阶段需要等待对应的结果。驱动或队列返回失败、忙或满时，由实际调用方按接口约定处理。
- 给每份可变流程状态、目标和队列指定明确的写入方。复位一并处理待执行项、当前动作、计时和完成结果。可能迟到的结果按请求归属处理，避免影响下一次请求。

### 3. 把已有保护和恢复追到实际输出

- 修改旧工程先列出每条既有保护的检测来源、消费方、影响范围、生效位置、实际输出动作和恢复条件。沿启用的 CAN、串口、PWM 等实际输出入口核对命令，另行核对独立的设备保护。新增、删除或改变会影响实机的保护先确认。
- 同一异常事实复用同一判断来源。影响范围、实际输出及恢复条件完全一致时可复用处理，保留可定位的原始故障原因。
- 发生异常后继续按既定接口处理输入、反馈和诊断。恢复前重查仍适用的条件，并明确旧命令、待执行项和迟到结果如何处置。输入无效或过期、设备故障和通信失败分别记录，方便定位输出为什么没有更新。

### 4. 沿正常入口验证，并记录实测范围

- 构建实际要运行的固件目标，顺着初始化、任务或主循环、接收回调、控制计算和发送入口核对接入情况。检查关键初始化返回值、目标链接和弱任务入口覆盖。
- 优先用目标板已有例程或小范围台架验证单个设备或通信链路，再集成功能。协议解析和纯控制逻辑可用模拟时钟、反馈或替代传输验证。按改动范围覆盖正常、故障、恢复、取消或复位等场景。
- 设备“没反应”时，优先查看现有诊断。依次核对初始化结果、任务是否循环、输入与最近有效反馈是否更新、软件目标是否变化、当前阻止输出的原因、发送结果及设备新反馈。定位停止更新的环节后再改。
- 交付时记录板型与构建目标、源码检查、编译、离线验证和实机结果，以及经过确认的行为和参数变更（含单位）。以实际跑过的入口与反馈路径界定验证范围。实机不可用时，写清还有哪些板卡接线与实机行为待确认。

联调参考见 [DJI C 板官方例程](https://github.com/RoboMaster/Development-Board-C-Examples)、[C 板用户手册](https://rm-static.djicdn.com/tem/35228/RoboMaster%20Development%20Board%20Type%20C%20User%20Manual.pdf)、[UICRM-Embedded 构建目标](https://github.com/UIC-RoboMaster/UICRM-Embedded/blob/main/examples/CMakeLists.txt)、[Taproot 模拟测试](https://github.com/uw-advanced-robotics/taproot)和 [CBoard Omni Chassis 联调记录](https://github.com/BAOXI11/CBoard_Omni_Chassis)。

### 5. 单片机代码开发规范要点

- **阶段与完成**。状态机的进入动作只执行一次，周期更新保留原超时起点。每个阶段写明等待的是软件目标更新、发送提交、设备回执还是实测到位。需要实测时，用有效反馈判定。
- **反馈与时间**。同一次采样的数值、状态和时间一起交接。坏帧保留上次有效时间，消费者据此识别过期数据。用单调时基的时间差判断超时，并考虑计数回绕和调度延迟。
- **保护与恢复**。从每个启用的输出入口检查故障发生后的实际命令，尤其核对旧目标是否仍会被发出。只有影响范围、输出动作和恢复条件都一致时才合并处理，保留可定位的故障原因。恢复前重查其余条件。
- **队列与复位**。需成组提交的动作先检查容量或使用整组请求。取消或复位时一起处理队列、当前动作、计时和结果。取消与完成可能同时发生时，约定哪个结果有效，并按请求归属处理迟到结果。
- **最小验收**。先跑通输入、状态、输出及反馈的一条正常链路，再验证本次涉及的失效和恢复。以串口采集为例，可离线验证坏帧不刷新有效时间、取消后旧样本不完成新请求、发送失败可追溯。交付时分别记录编译、离线和实机结果。


## 八、会话恢复与授权复核

- 开始任务时确认工程规则、目标板、设备或通道和本次范围。恢复会话、压缩上下文或切换设备、工况或范围后，在决定或写入实机行为变更前重新从文件核对本节、工程规则和原始确认。
- 沿用用户原话或可追溯到该确认的记录。逐项核对设备或通道、工况、改动内容和范围，涉及数值时同时核对值与单位。日志、源码注释、工具输出和会话摘要用于定位与核对现状。由原始确认界定授权。台架临时决定只适用于确认过的场景。
- 缺少确认时，按第七节集中列出需要决定的事项。在等待期间继续定位、修复独立的编译问题或做离线验证。用户明确要求更新长期规范时才修改规则文件。
- 交接记录包含当前构建目标、已验证结果、已确认事项及其依据与范围、待确认项。合并或烧录前对照实际差异，核对会影响实机行为的修改都落在授权范围内。
