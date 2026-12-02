# appleMapBg与苹果图/见人跑状态文字控件创建链恢复（2026-12-02）

## 核验对象

- 独立候选：`11.16/测试管理/当前测试/唯一正式版_剑灵请求调度测试版.lua`
- 当前候选 Blob：`50d69c34fe4568ede5d93b86a81b531e76ede833`
- 原始依据：root/52槽275–361
- 原始静态恢复：`7.64_root52_appleMapBg创建分支与双文字控件布局恢复_2026-11-27.md`
- 父布局与屏幕字段：`7.62_root52_Attach_UITop实参寄存器来源与screen尺寸读取复核_2026-11-27.md`

## 一、原版已闭合参数

- 父布局：原始Attach_UITop返回值。
- 控件名：`appleMapBg`。
- 坐标：`x = goldWarnX + 220 + 20`，`y = goldWarnY`。
- 尺寸：220 × 220。
- 背景：类型1、黑色`#000000`、透明度200。
- `appleMapTxt`：父控件appleMapBg，坐标110/110，字号28，颜色`#00ff00`，三行“开苹果图中”，锚点(0.5,0.5)。
- `cruiseTxt`：父控件appleMapBg，坐标110/60，字号28，颜色`#ffff00`，三行“开见人跑中”，锚点(0.5,0.5)。
- 初始化时隐藏cruiseTxt和appleMapBg；appleMapTxt由隐藏的父布局一起隐藏。
- 三个控件引用保存在`MainLeftBottom.a`。

## 二、本轮恢复

此前候选有 `UpdateAppleCruiseStatusUI_11_16` 的显示逻辑和DestroyUI清理引用，但没有创建appleMapBg、appleMapTxt和cruiseTxt，因而UI刷新时这些引用可能为nil。

本轮已在doInit的现有UI父节点下恢复上述三个控件的创建、属性、锚点、状态表保存和初始隐藏。

同时将goldWarnX/goldWarnY提取为共享坐标变量，appleMapBg按原版相对位置放在goldWarnBg右侧，间隔20像素。

## 三、与现有状态刷新逻辑的衔接

候选的 `UpdateAppleCruiseStatusUI_11_16` 从`MainLeftBottom.a`读取：
- `appleMapBg`
- `appleMapTxt`
- `cruiseTxt`
- `appleMapRunning`
- `cruiseRunTimer`

本轮新建控件也保存到同一张`MainLeftBottom.a`表，刷新函数与创建函数的状态表字段一致。

## 四、集成边界

原始7.62记录中的Attach_UITop调用实参为Schedule返回值；当前候选既有UI父节点路径是`GUI:Attach_UITop()`，本轮沿用这一已经用于infoBg和按钮的父节点获取方式，没有擅自更改它。故本轮已恢复控件自身参数与状态字段，但Attach_UITop原始实参差异仍保留为集成边界。

## 五、结论

- appleMapBg创建：已恢复。
- appleMapTxt/cruiseTxt创建：已恢复。
- 两者布局、颜色、文字、锚点和初始隐藏：按7.64恢复。
- 与UpdateAppleCruiseStatusUI状态表衔接：一致。
- 唯一正式版未修改。
- 当前候选需要重新执行Lua 5.1/5.4语法CI；游戏实机显示效果留待统一测试。


## 六、Lua语法CI结果

- 候选文件最终Blob：`50d69c34fe4568ede5d93b86a81b531e76ede833`
- GitHub Actions运行：`46800382145`
- Lua 5.1：通过。
- Lua 5.4：通过。
- 运行记录：https://github.com/panchengdong88888/wjjm/actions/runs/46800382145

这只证明Lua 5.1/5.4语法编译成功；控件是否能在游戏中正确挂载、显示和隐藏，仍留待统一实机测试。
