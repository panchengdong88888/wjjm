# goldWarnBg金币警告面板创建链恢复（2026-12-02）

## 核验对象

- 独立候选：`11.16/测试管理/当前测试/唯一正式版_剑灵请求调度测试版.lua`
- 当前候选 Blob：`2649997c8ae8a54302594357c2194b04fc5435c7`
- 原始依据：root/52槽215–274
- 既有静态记录：7.59、7.60、7.61、7.62、7.63
- 状态表：`MainLeftBottom.a`

## 一、已闭合的原版创建参数

根据7.60–7.63逐槽恢复：

- 父布局：原版Attach_UITop返回值。
- 控件名：`goldWarnBg`。
- 宽高：220 × 220。
- X：`(screenW - 460) / 2`。
- Y：`(screenH - 220) / 2`。
- Layout_Create最后一个参数：true。
- 背景类型：1。
- 背景颜色：`#000000`。
- 背景透明度：200。
- 子文本名：`goldWarnTxt`。
- 文本坐标：110、110。
- 字体大小：30。
- 颜色：`#ff0000`。
- 文本：五行“金币不足10W”。
- 锚点：0.5、0.5。
- 初始显示状态：false。
- 两个控件引用均保存到 `MainLeftBottom.a`。

## 二、候选原有缺口

此前候选只有：
- DestroyUI中的goldWarnBg清理引用；
- UpdateGoldWarning中的显示控制；
- controls表中读取MainLeftBottom.a.goldWarnBg。

但没有真正创建goldWarnBg和goldWarnTxt，因此显示函数收到的控件引用一直可能是nil。这与此前用户反馈“未找到goldWarnBg控件”一致。

## 三、本轮修复

已在 `doInit_PlainButtons` 的UI父节点创建之后、信息面板创建之前，恢复金币警告面板创建：

1. 使用当前候选已经用于其他UI的 `uiParent`。
2. 使用 `MainLeftBottom.a.screenW/screenH` 计算原版位置。
3. 创建goldWarnBg并设置原版背景属性。
4. 创建goldWarnTxt并保存到 `MainLeftBottom.a.goldWarnTxt`。
5. 保存goldWarnBg到 `MainLeftBottom.a.goldWarnBg`。
6. 设置锚点并初始隐藏。

这样后续 `UpdateGoldWarning_11_16` 和 `controls.goldWarnBg` 会读取同一个已创建的状态字段。

## 四、保留的集成边界

7.62记录的原始root/52调用形态为 `GUI:Attach_UITop(scheduleResult)`；当前候选的既有UI初始化路径使用 `GUI:Attach_UITop()`，并且该返回值已用于现有信息面板和按钮父节点。

本轮没有擅自改变这个已存在的UI父节点获取方式，而是把原版goldWarnBg布局按已确认参数挂到同一父节点。因此：
- goldWarnBg本身的布局、尺寸、坐标、文字、背景和状态表保存参数已恢复；
- Attach_UITop的原始实参差异仍作为独立集成边界保留；
- 不把本轮静态恢复说成游戏内控件显示已通过。

## 五、结论

- goldWarnBg原先缺少创建链：已在独立候选补齐。
- goldWarnTxt创建与字段保存：已补齐。
- 初始隐藏：已恢复。
- 双余额及isHidden显示条件：由同日金币警告核验记录修正。
- 唯一正式版未修改。
- 候选需要重新执行Lua 5.1/5.4语法CI；游戏实机仍留待统一测试。


## 六、Lua语法CI结果

- 最终候选Blob：`2649997c8ae8a54302594357c2194b04fc5435c7`
- GitHub Actions：`46800083962`
- Lua 5.1：通过。
- Lua 5.4：通过。
- 运行记录：https://github.com/panchengdong88888/wjjm/actions/runs/46800083962

CI只证明语法编译成功，不代表goldWarnBg在游戏UI中显示正常；实机验证仍留待统一测试。
