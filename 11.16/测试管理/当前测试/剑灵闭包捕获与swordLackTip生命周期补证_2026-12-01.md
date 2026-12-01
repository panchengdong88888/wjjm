# root/52/23 闭包捕获对象映射与 swordLackTip 生命周期补证

日期：2026-12-01  
分支：`test/11.16-button-display-only`  
关联报告：`剑灵材料与自动打造静态核验_2026-12-01_字段映射修正版.md`  
原始提取文件：`11.16/root_未恢复七项完整物理指令提取_2026-11-21.json`  
原版解释器：`11.16/MainLeftBottom 11.16原版.lua`

## 1. 闭包创建与捕获顺序

父原型 `root/52` 在槽155执行 Opcode387：

`N[8] = F(T[23], Y, Z)`

Opcode387 的解释器分支会读取后续 `K[4]` 条物理记录作为闭包捕获描述。这里捕获数为5，对应槽156–160：

| 捕获序号 | 物理槽 | 捕获描述 Opcode | 操作数B（来源索引） | 来源 |
|---:|---:|---:|---:|---|
| 子 H[0] | 156 | 132 | 2 | 父 H[2] |
| 子 H[1] | 157 | 132 | 3 | 父 H[3] |
| 子 H[2] | 158 | 132 | 0 | 父 H[0] |
| 子 H[3] | 159 | 132 | 4 | 父 H[4] |
| 子 H[4] | 160 | 243 | 5 | 父当前寄存器 N[5] |

解释器闭包捕获规则已经直接核对：捕获描述 Opcode243 表示从父当前寄存器 N 取值；其他捕获描述从父闭包 upvalue 表 H 取值。因此以上来源顺序是确定的，不是按变量名猜测。

## 2. 子函数实际使用的捕获对象

子原型 `root/52/23` 的 H 读取指令（Opcode9）只使用 H[0] 和 H[1]。H[2]、H[3]、H[4] 虽然被传入，但在该子原型的指令中没有读写使用。

### 2.1 子 H[1]：打造时间状态表

- 槽466–472：从子 H[1] 读取 `swordForgeAt`，并计算当前时间差。
- 槽475–479：向子 H[1] 写入 `swordForgeAt` 和 `swordRefreshAt`。
- 因此两个打造时间字段属于同一个捕获对象：子 H[1]，即父 H[3]。

父原型对 H[3] 的旁证：

- 槽164：读取父 H[3]。
- 槽165：访问该对象的 `cruiseTimer` 字段。
- 槽168–169：对该对象调用 `UnSchedule`。

父级闭包映射文件显示 `root/52` 的 H[3] 来自最外层 root 的 N[3]；`MainLeftBottom_11.16_明文.lua` 的 root/52 恢复注释进一步确认：root 槽42 Opcode199会将 N[3] 置为新表，因此它是 root/52 的局部 `moduleState` 状态表。故子 H[1] 就是 `moduleState`，三个字段分别为 `moduleState.cruiseTimer`、`moduleState.swordForgeAt`、`moduleState.swordRefreshAt`。

### 2.2 子 H[0]：失败提示门控状态表

- 槽494–496：从子 H[0] 读取 `swordLackTip`，比较是否等于20。
- 槽499：向子 H[0] 写入 `swordLackTip = 20`。
- 因此 `swordLackTip` 属于子 H[0]，即父 H[2]，不是与 `swordForgeAt` 相同的表。

父原型对 H[2] 的旁证：

- 槽207：读取父 H[2]。
- 槽208–214：以该对象读取 `screenW`、`screenH` 并参与界面尺寸计算。

父级闭包映射文件 `root_闭包创建与捕获映射.json` 已进一步将 `root/52` 的 H[2] 对应到最外层 root 的 N[0]；同一份映射在 `MainLeftBottom_11.16_明文.lua` 的 root/52 注释中明确标注 `root/52 H[2]=MainLeftBottom.a`。因此子 H[0] 就是 `MainLeftBottom.a`，`swordLackTip` 存在 `MainLeftBottom.a.swordLackTip`。该表同时承载 `screenW/screenH`。

## 3. swordLackTip 是否复位

在 `root/52/23` 的全部897条物理指令中：

- 有读取 `swordLackTip` 并比较20的路径；
- 有写入 `swordLackTip = 20` 的路径；
- 没有发现将其清零、改为其他值或按时间复位的指令。

这只能证明**当前子函数没有复位操作**。父级其他函数或其他闭包是否复位，仍需从更完整的根原型/其他相关原型中寻找证据。不能据此断言它永远不复位，也不能将20解释为20秒。

## 3.1 跨原型与模块表生命周期补查（2026-12-01）

本轮扩大检查了当前仓库中可直接读取的恢复材料，结论需要按证据范围表述：

1. 在 `root_未恢复七项完整物理指令提取_2026-11-21.json` 的全部 `selected` 原型中（共10个：root/27、root/50及其子原型、root/52及其子原型），递归检查常量和物理指令字符串：
   - `swordLackTip` 只出现在 `root/52/23` 的常量表及该原型槽494、498的指令字段中；
   - 未在这10个已提取原型的其他原型中发现该字段名。
   - 注意：该提取文件只包含162个原型中的10个选定原型，不能把这项结果扩大解释为全部162个原型或整个项目绝无其他复位代码。
2. 在 `MainLeftBottom_11.16_明文.lua` 和当前唯一正式版中，均未发现字面量 `swordLackTip`。这表示当前恢复源码尚未实现该门控字段，不构成原始程序其他闭包不存在复位逻辑的证明。
3. 当前唯一正式版初始化区只有一处 `MainLeftBottom.a` 赋值：先创建 `local a = {}`，再执行 `MainLeftBottom.a = a`；后续扫描未发现再次给 `MainLeftBottom.a` 重新赋表。因而在当前正式版的模块生命周期内，该表看起来是初始化时创建、随后持续复用的模块状态表。
4. 结合原始 `root/52/23` 在同一对象上将 `swordLackTip` 设为20，且该子函数自身无复位指令，目前最稳妥的解释是：它很可能是**每次模块初始化后只抑制一次失败提示**的门控，而不是20秒计时器。

### 本轮结论边界

- **已证实：** `root/52/23` 内没有复位；当前10个选定原型的提取材料中，字段名仅见于 `root/52/23`；当前唯一正式版只在初始化时创建一次 `MainLeftBottom.a`。
- **尚未证实：** 未覆盖的其余152个原型、未恢复的外部模块或运行时注入代码中，是否存在对同一对象/字段的复位。
- 因此暂不把“全项目绝无复位”写成定论；接入时应保留原始的20值门控语义，不自行添加定时清零。

## 4. 对接入设计的影响

1. `swordForgeAt` 与 `swordRefreshAt` 必须写入父 H[3] 对应的共享状态对象。
2. `swordLackTip` 必须写入父 H[2] 对应的另一共享对象。
3. 不应把三个字段都放入同一个新建局部 table，也不应未经映射就写入当前正式版的 `main` 或其他猜测对象。
4. 在根原型创建 `root/52` 的捕获映射未补齐前，最小接入补丁只能先完成逻辑设计，不能安全落笔到正式版。

## 5. 结论

`root/52/23` 的5个闭包捕获来源已全部定位；其中实际使用的两个捕获对象也已分清：

- 子 H[0] = 父 H[2] = `MainLeftBottom.a`：持有 `MainLeftBottom.a.swordLackTip`，同一对象还承载 `screenW/screenH`。
- 子 H[1] = 父 H[3] = root/52 局部 `moduleState` 表：持有 `moduleState.swordForgeAt`、`moduleState.swordRefreshAt`、`moduleState.cruiseTimer`，并用于 `UnSchedule`。

`swordLackTip` 在当前子函数中无复位路径；跨原型复位来源仍未证实。唯一正式版未修改。


## 6. 追加映射证据

- `11.16/root_闭包创建与捕获映射.json`：事件 `childPath=root/52`，记录 root/52 的19项捕获，其中捕获序号2来自 root N[0]，捕获序号3来自 root N[3]。
- `11.16/MainLeftBottom_11.16_明文.lua`：root/52 章节注释明确标注 H[2]=MainLeftBottom.a、H[3]=root N[3] 局部状态表，并说明 root 槽42会将 N[3] 重置为新表。
- 因此本补证将原先“对象名未确认”的结论更新为 `MainLeftBottom.a` 与 `moduleState` 两个明确身份。


## 7. 与唯一正式版现有状态对象的对照

唯一正式版初始化区已经明确创建：

`local root52ModuleState = {}`

并注明该表来自最外层 root 槽42对 N[3] 的重新赋值，供 root/52 的 H[3] 捕获。因此本次捕获映射落到现有正式版对象时：

- `root/52/23` 子 H[0] → `MainLeftBottom.a` → `swordLackTip`
- `root/52/23` 子 H[1] → `root52ModuleState` → `swordForgeAt`、`swordRefreshAt`
- `root/52/14` 的 H[0]（来自父 root/52 H[3]）同样是 `root52ModuleState`。

### 7.1 swordForgeAt 同时承担两个原始用途

原始 root/52/23 在打造前：

- 读取 `root52ModuleState.swordForgeAt`；
- 与当前时间相减；
- 以3秒作为打造间隔门槛；
- 通过后将当前时间写回同一个字段。

原始 root/52/14 在收到12170剑灵数据时：

- 也读取同一个 `root52ModuleState.swordForgeAt`；
- 若当前时间与该值的差不超过10秒，则提前返回，不继续处理该消息。

因此，3秒打造冷却与10秒消息接收抑制并非两个独立时间字段，而是共用 `root52ModuleState.swordForgeAt` 的两个不同判断场景。后续接入不能另建一份 `swordForgeAt`，否则会破坏原始共享状态关系。

### 7.2 唯一正式版现状

当前唯一正式版的消息包装器调用点已经将 `root52ModuleState` 传给 `make_helper_root_52_14`，函数体中的 `main.swordForgeAt` 因而实际访问的是 `root52ModuleState.swordForgeAt`。这与原始闭包捕获关系一致。

但该函数形参目前仍命名为 `capturedMainLeftBottom`，附近注释也把 root/52 H[3] 描述为 MainLeftBottom；这与已确认的 root 槽42重建 N[3] 为独立 moduleState 的证据不一致。**这是命名/注释陈旧，不是当前调用点传错对象。** 本轮不擅自修改唯一正式版。

### 7.3 证据优先级说明

`root_闭包创建与捕获映射.json` 中 root/52 事件的简短 evidence 文字曾将 root/52 H[3] 口头标成 MainLeftBottom；但该描述没有考虑 root 槽42在闭包创建前对 N[3] 的重新赋值。以原始 root 槽执行顺序及唯一正式版的 `root52ModuleState` 初始化注释为准，H[3] 应判定为独立 moduleState 表。


## 8. swordRefreshAt 的读取、写入与业务用途核验（2026-12-01）

本轮使用同一份原始物理指令提取文件，并对照 `Opcode语义映射_11.16.md` 的已确认分派语义复核。

### 8.1 字段归属与出现范围

- `swordRefreshAt` 的全部字段名记录仍只落在选定原型 `root/52/23`；在当前提取文件覆盖的其他9个选定原型中未发现。
- 它与 `swordForgeAt` 一样，属于子 H[1]，即 root/52 的独立 `moduleState`，映射到唯一正式版的 `root52ModuleState`。
- 在 `root/52/14` 中未发现 `swordRefreshAt` 的字段引用；已确认的10秒消息抑制仍只使用共享的 `swordForgeAt`。

### 8.2 打造成功后的写入

原始 `root/52/23` 槽478–479：

- 槽478：Opcode144，按已确认语义计算寄存器值 `N[22] = N[15] + 3`。
- 槽479：Opcode35，按已确认语义执行表字段写入 `N[21]["swordRefreshAt"] = N[22]`。
- 结合该段前面的时间值来源，打造成功分支将刷新时间设为当前时间加3秒。

因此 `swordRefreshAt` 是打造后续数据刷新的时间门槛/计划时间，不是替代 `swordForgeAt` 的另一份打造冷却字段。

### 8.3 后续刷新请求分支

槽330–345再次读取 `moduleState.swordRefreshAt`，并进入一段带条件跳转的刷新请求逻辑；该段后续会：

- 更新刷新/请求相关状态字段（包括 `swordRefreshAt`、`swordReqAt`）；
- 将 `swordPullPending` 设为 true；
- 调用 `LuaSendMsg(9002, 12174, 1, 2, 3, "", 0)`。

这说明 `swordRefreshAt` 参与安排打造后的剑灵数据刷新请求；`swordReqAt` 与 `swordPullPending` 则分别承担请求时间记录和请求待处理标记。由于槽330–345包含融合指令及条件跳转，本报告只记录已闭合的字段用途和消息目标，不把尚未逐寄存器模拟的每个分支条件扩写成更具体的伪源码。

### 8.4 当前结论

- `swordForgeAt`：打造3秒间隔门槛，同时被 `root/52/14` 用作12170消息的10秒抑制判断；两处共用同一字段。
- `swordRefreshAt`：打造后设置为当前时间+3秒，并参与后续12174剑灵数据刷新请求调度。
- 两者均在 `root52ModuleState` 中，但语义不同，不能合并成一个字段，也不能互相替代。
- 当前唯一正式版已正确使用 `root52ModuleState.swordForgeAt` 承载消息抑制时间；尚未接入原始的 `swordRefreshAt` 调度与12174请求链。
- 本轮仍未修改唯一正式版。



## 9. swordReqAt / swordPullPending 请求生命周期核验（2026-12-01）

本节依据原始提取文件 `root_未恢复七项完整物理指令提取_2026-11-21.json`，逐项检查 `root/52/23` 与 `root/52/14` 的物理指令及字段常量；字段归属仍按已确认的闭包映射判断，不能把提取 JSON 中的 `opcode` 字段误当作实际执行 Opcode（实际 Opcode 在每条记录的 `a` 字段）。

### 9.1 字段出现范围

- `swordReqAt`：在当前提取文件覆盖的10个选定原型中，只出现在 `root/52/23`。
- `swordPullPending`：出现在 `root/52/23` 和 `root/52/14`。
- 两个字段均属于 `root52ModuleState`（原始 root/52 H[3] 对应的独立 moduleState 表），不是 `MainLeftBottom.a`。
- `root/52/14` 未发现 `swordReqAt` 字段引用；响应处理函数不直接读取请求时间戳。

### 9.2 12174 请求发出前的待处理检查

`root/52/23` 槽314–327围绕 `swordPullPending` 与 `swordReqAt` 执行请求状态检查：

- 槽314读取 `swordPullPending`。
- 后续槽318读取 `swordReqAt`，槽322–324将请求时间与当前时间进行差值/阈值判断；阈值常量为10。
- 槽327存在将 `swordPullPending` 写为 false 的路径。
- 该段之后才进入 `swordRefreshAt` 的到期判断及新请求准备段。

结合物理顺序可确认：自动打造回调在发起新请求前会检查已有请求状态，并用 `swordReqAt` 的时间差处理等待中的请求；10秒是该请求等待判断所用的阈值。超过等待阈值的路径会清除 pending，使后续调度有机会重新发起请求。未超时的路径受条件跳转控制，不应直接解释为每次回调都清除 pending。

### 9.3 新请求的状态写入顺序

`root/52/23` 槽331–355：

- 读取 `swordRefreshAt` 并判断刷新计划是否到期；
- 槽343将 `swordRefreshAt` 写为 nil；
- 槽345将当前时间写入 `swordReqAt`；
- 槽347将 `swordPullPending` 写为 true；
- 槽348–355准备调用 `LuaSendMsg(9002, 12174, 1, 2, 3, "", 0)`。

因此请求状态不是只靠一个布尔值：发送前记录请求时间，再置 pending，随后发送12174。该顺序使下一次回调能够依据 `swordReqAt` 判断请求等待时长。

### 9.4 12170响应到达后的状态清理

`root/52/14` 是12170消息处理原型。其前段先校验消息类型并解码数据；在数据表有效的处理路径中：

- 槽20读取 `swordPullPending`；
- 槽22处理 `ancientSwordData`；
- 槽24将 `swordPullPending` 写为 false；
- 后续继续处理剑灵等级等数据字段。

由此确认：有效12170数据处理路径会清除待处理标记。响应处理函数没有直接读取 `swordReqAt`，因此请求时间戳的超时判断由 `root/52/23` 自己完成；响应到达则通过清除 pending 结束等待状态。

### 9.5 当前可还原的生命周期

1. 打造成功后，`swordRefreshAt = 当前时间 + 3秒`。
2. 刷新时间到期，回调检查是否已有请求 pending。
3. 若已有请求仍在等待，使用 `swordReqAt` 与当前时间的差值判断是否超过10秒；超时路径清除 pending。
4. 进入新请求分支时，先清空已到期的 `swordRefreshAt`，再写入 `swordReqAt = 当前时间`，然后设 `swordPullPending = true`，最后发送12174。
5. 有效12170数据到达并通过前段数据校验后，响应处理函数将 `swordPullPending = false`。
6. 若请求迟迟没有有效响应，后续自动打造回调可在超过10秒后清除 pending，并按刷新调度条件重新请求。

### 9.6 证据边界与接入要求

- **已证实：** `swordReqAt` 只在当前已提取的 `root/52/23` 中使用；请求时间写入发生在12174发送前；`swordPullPending` 在请求前置为 true，在有效12170数据处理路径清为 false；请求等待判断使用10秒阈值。
- **未证实：** 当前提取文件只覆盖162个原型中的10个，不能据此断言其余152个原型或外部模块绝不触碰这两个字段。对于10秒判断内部每条融合指令的寄存器级等价表达，本节只记录已经由槽位与常量闭合的业务结果，不将尚未逐项模拟的中间寄存器写成伪源码。
- 接入时必须让 `swordReqAt` 与 `swordPullPending` 共用 `root52ModuleState`；不能只发送12174而漏掉请求时间和 pending 状态，也不能把 `swordReqAt` 与 `swordForgeAt` 合并。
- 当前唯一正式版尚未接入这套请求生命周期。本轮只更新核验报告，没有修改唯一正式版。


## 10. 唯一正式版现有接线差异审计（2026-12-01）

本节只审计当前唯一正式版 `11.16/测试管理/当前测试/唯一正式版.lua`，不修改其内容。

### 10.1 已有实现与原始生命周期的差异

当前正式版已有 `RequestAncientSwordData_11_16`，但它目前只是一个独立辅助函数：

- 只检查剑灵等级上限、`panelState.swordDone` 和 pending 超时；
- 不读取 `moduleState.swordRefreshAt`，因此没有遵循“打造成功后等待3秒再请求”的刷新调度门槛；
- 发送12174时，当前代码先调用 `LuaSendMsg`，再写 `swordPullPending=true` 与 `swordReqAt=now`；原始物理指令确认的顺序是先清空到期的 `swordRefreshAt`、记录请求时间、置 pending，再发送消息。应按原始顺序调整，避免同步/快速响应时状态尚未建立；
- 当前辅助函数在 `swordPullPending` 超时后清除标记，但没有把这一判断与 `swordRefreshAt` 到期条件组合起来。

### 10.2 当前周期入口并未实际安装

正式版存在 `MainLeftBottom.a.root52_23Callback`，它调用 `ProcessMainLeftBottomMaintenance_11_16`；而该组合函数会调用 `RequestAncientSwordData_11_16`。

但本次全文件检索发现：

- `root52_23Callback` 只在其定义处出现一次，没有找到任何 `SL:Schedule(root52_23Callback, 1)` 或等价的实际调度调用；
- 当前 `doInit_PlainButtons` 中执行的是消息包装器安装、战力请求及纯显示刷新启动；没有调用 `root52_23Callback`；
- 因此不能把“父级原型已确认每秒Schedule”误当成“唯一正式版已经把恢复后的组合回调接入运行时”。原始父级周期证据与当前明文实际接线是两件事。

这意味着即使修正请求辅助函数，如果没有在正确的初始化/生命周期位置安装周期回调，剑灵请求仍不会自动执行。反过来，直接把整个 `ProcessMainLeftBottomMaintenance_11_16` 接入每秒回调，会同时启动邮件、苹果商城、武器幸运、解封及显示刷新等其他业务，超出本轮剑灵补丁范围，存在误启动风险。最小接入应先拆出独立的剑灵状态调度回调，不应直接调度整个维护组合函数。

### 10.3 材料与打造仍有阻断项

- `CheckAncientSwordMaterials_11_16` 目前只接收外部传入的 `materialList`，正式版没有找到 `jianling_Config` 的真实定义或赋值，也没有找到该辅助函数的调用点。
- 当前正式版未接入原始的等级档位选择、材料表读取、第一项缺料即退出、12171打造消息和打造成功提示完整主干。
- 当前材料辅助函数会累积全部缺料，并把空材料表判为失败；这与原始流程“逐项检查、遇到第一项不足即退出、空表继续后续流程”的已核验语义不同，不能直接作为原始函数替代品。

### 10.4 最小补丁拆分建议（尚未写入）

建议后续按三个相互隔离的小块实施：

1. **请求状态回调：** 只处理 `swordRefreshAt` 到期、pending十秒超时、写入 `swordReqAt`、置 `swordPullPending`、发送12174；保持所有字段都在 `root52ModuleState`。
2. **12170响应：** 保留现有消息包装器对有效响应写入 `ancientSwordData`、清除 pending 的行为；继续保留 `wasSwordPullPending` 与 `swordForgeAt` 的原有抑制逻辑，不改动已实机验证过的战力响应分支。
3. **材料打造主干：** 在找到真实 `jianling_Config` 来源并闭合等级档位索引后，再恢复第一项缺料退出、`swordLackTip=20` 门控、3秒打造冷却、12171消息及 `swordRefreshAt=now+3`。不得用猜测配置或空材料表替代。

### 10.5 本轮审计结论

- **可以确认并计划修正：** 请求状态写入顺序、`swordRefreshAt` 调度缺失、周期回调未接入。
- **暂不能安全接入打造：** `jianling_Config` 的真实来源和等级档位索引仍未在唯一正式版中找到。
- **安全边界：** 本轮只更新本核验报告；唯一正式版仍保持原样，必须在用户明确同意后才可修改。
