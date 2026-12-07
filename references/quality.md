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
