## 六、MCU 与电机控制开发专属约束（必读）


针对嵌入式固件、STM32/DSP 与电机控制（BLDC/PMSM/FOC）场景，额外执行以下铁律：

1. **严禁擅自设定或猜测电机与硬件参数**：

   * 涉及**极对数、相电阻** $R_s$**、相电感** $L_s$**、反电动势常数、额定电流/母线电压、编码器线数、PWM 载波频率、死区时间、PID 增益、ADC 采样分压/运放倍率、引脚分配**等任何硬件或电机参数，在我未明确给出前，**严禁自行猜值、硬编码或填入“经验默认值”**（对应 [Embedded Systems Skill](https://skills-hub.ai/skills/jeffallan-skills-embedded-systems) 禁令：`Hardcode hardware-specific values`）。

   * **强制做法**：将所有参数集中放置在独立的 `motor_config.h`（或配置结构体）中。若我尚未提供具体数值，请**先停下来列清单问我**，或使用 `#error "Please define MOTOR_POLE_PAIRS"` / C11 [`static_assert`](https://learn.microsoft.com/en-us/cpp/c-language/static-assert-c?view=msvc-170)（参考 [Memfault 嵌入式断言指南](https://interrupt.memfault.com/blog/asserts-in-embedded-systems)）在编译期强制拦截，绝不静默兜底。

   * **允许提推荐值**：你可以给出自己的推荐值，但必须同时写清依据（推导过程、同类机型、协议规定），并等我明确确认后才能写进代码；未经确认的推荐值等同于猜测（见第零节第 4 条）。

2. **严禁过度保护与保守降级**：

   * **只写我明确要求实现的保护**。例如：我只要求“硬件过流保护”，就绝不私自添加软件堵转保护、过温降额、欠压锁死、未经请求的斜坡限速或静默限幅（参考 [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) 中的 **Anti-Over-Engineering** 与 [guyradford/stm32-fc/AGENTS.md](https://github.com/guyradford/stm32-fc/blob/main/AGENTS.md)）。

   * 未获明确指令时，不得对输出占空比、电流上限或速度环施加折扣；既有基线（`PID_Speed.Out` 的 ±0.8）维持不变，不得新增第二道。

3. **热路径（Hot Path）确定性执行**：

   * 参考电机控制项目 [embedded-pro/e-foc](https://github.com/embedded-pro/e-foc) 的确定性设计：配置与参数合法性**仅在初始化阶段校验一次**；进入高频定时器中断（ISR）和 FOC/PID 控制环路后，默认寄存器与结构体指针合法，**禁止冗余判空、禁止动态内存分配、禁止多余的保守防御分支**，确保中断执行时间确定、无额外 Jitter。

4. **速度与电流限幅**：默认只留一处裕度。

   * 电流仅经「`PID_Speed.Out`（上限 ±0.8）→ 协议系数」一次换算，速度目标给归一满量程；±16384、0~8191 属量纲基准，不算限幅。

   * 另加限幅、斜坡或降额，须我先给数值与依据，且只在一层生效；不得用 `±0.2f` 这类无依据比例，也不得对 `int16_t` 用小数阈值（会截断为 0）。

   * 工具参考：[stm32-fc 的 AGENTS.md](https://github.com/guyradford/stm32-fc/blob/main/AGENTS.md)（Anti-Over-Engineering）。
