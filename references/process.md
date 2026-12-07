## 零、执行前最高指令（Think Before Coding）

参考 [andrej-karpathy-skills/CLAUDE.md](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md) 与 [PocketGate CLAUDE.md](https://github.com/AntonSplavnik/pocketgate-engine/blob/main/CLAUDE.md)：

1. **禁止静默假设**：遇到需求歧义、架构取舍或硬件/电机参数缺失时，**必须先停下来列出清单向我确认**，严禁自行猜测并直接生成完整代码。

2. **最小改动原则（Surgical Changes）**：只修改与当前任务直接相关的代码，不擅自重构未提及的周边代码，同时清理本次改动产生的无用导入与孤儿变量。

## 八、会话恢复与授权复核


- 开始任务时确认工程规则、目标板、设备或通道和本次范围。恢复会话、压缩上下文或切换设备、工况或范围后，在决定或写入实机行为变更前重新从文件核对本节、工程规则和原始确认。
- 沿用用户原话或可追溯到该确认的记录。逐项核对设备或通道、工况、改动内容和范围，涉及数值时同时核对值与单位。日志、源码注释、工具输出和会话摘要用于定位与核对现状。由原始确认界定授权。台架临时决定只适用于确认过的场景。
- 缺少确认时，按第七节集中列出需要决定的事项。在等待期间继续定位、修复独立的编译问题或做离线验证。用户明确要求更新长期规范时才修改规则文件。
- 交接记录包含当前构建目标、已验证结果、已确认事项及其依据与范围、待确认项。合并或烧录前对照实际差异，核对会影响实机行为的修改都落在授权范围内。

## 九、一致性（Consistency）—— 别让代码像拼凑出来的


1. **同一功能只用一种实现**：

   * 先搜同名函数、同义开关与宏、`git log -S "关键词"`；已有就复用，禁止并行再写一套。

   * 工具参考：[jscpd](https://github.com/kucherenko/jscpd)、[PMD CPD](https://pmd.github.io/pmd/pmd_userdocs_cpd.html)。

2. **同一概念只用一个名字**：

   * 沿用工程领域词（`DartState`、`DartParaSet`、`Rc_Dog`、`Angle_begin`），一个含义一个标识符；新词先确认再写。

   * 工具参考：Clang-Tidy [`readability-identifier-naming`](https://clang.llvm.org/extra/clang-tidy/checks/readability/identifier-naming.html)。

3. **同一层不混抽象**：

   * 协议字节解析、单位换算、业务判断分属不同函数；细则见第一、三、四节。

   * 工具参考：Clang-Tidy [`readability-function-size`](https://clang.llvm.org/extra/clang-tidy/checks/readability/function-size.html)、[`readability-function-cognitive-complexity`](https://clang.llvm.org/extra/clang-tidy/checks/readability/function-cognitive-complexity.html)。

4. **同一套接口风格**：

   * 同类操作的命名、入参顺序、返回值、失败处理保持一致；动词统一 `xxx_Init` / `xxx_Update` / `xxx_Set` / `xxx_Reset`。

## 附：为什么这么设计

- 纯文字规则遵守率接近 0，结构化强制接近 100%——[The Compiler Gap](https://zenodo.org/records/19384855)
- 外部详细清单通过率 10/10，泛泛自查 5/10——[Context Rot 研究](https://arxiv.org/html/2607.17937v2)
- 常驻规则超过 ~150 行收益反转——[AuggieBench](https://github.com/deftai/directive/blob/master/content/docs/agent-docs.md)
