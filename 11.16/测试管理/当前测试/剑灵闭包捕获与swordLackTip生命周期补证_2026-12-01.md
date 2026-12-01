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
