1.Overview
===
1. Provide a UI panel which makes it easy to find CSUR roads<br>
2. Make it much easier to select roads with offsets on the map by clicking on road models instead of clicking on their center lines.<br>
3. Pillars will be adjusted to the offsets when you are building elevated CSUR roads with offsets.<br>
4. Smooth lane shifts<br>

CSUR Road Bug fixes:<br>

1. Fixed lack of available lanes in some CSUR 8DR (and more lanes) roads as outside connections.<br>
2. Fixed cims stopping on the intersections when directly connecting double-direction roads with different numbers of lanes. (e.g. 6DR & 8DR) (Not release yet)<br>
3. Fixed lack of lane connectors when using TM:PE.<br>

下面主要介绍一下CSUR UI的具体用法。<br>

2.UI Entry
===

进入主界面后，在内容管理器内，模组界面下找到CSURToolBox，并启用即可生效。<br>

进入游戏后，在画面右侧能找到UI按钮如右图: ![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/Button.png) <br>

左键按住可以拖动该按钮至任意你喜欢的位置<br>
左键单击可以呼出UI界面<br>

3.UI interface
===

呼出的UI界面如图，按从左到右，从上到下分为七个部分<br>
![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/overview.jpg) <br>

|序号|名称|作用|
|:---:|:---:|:---:|
|1|标题栏|拖动UI位置|
|2|预览框|查看选中情况|
|3|状态面板|切换同类型路不同样式|
|4|目标车道面板|选择道路末端车道接口|
|5|起始车道面板|选择道路首端车道接口|
|6|调整面板|调整4,5所选车道|
|7|关闭|关闭UI|

3.1 标题栏
--
左键按住可以拖动该界面的位置<br>

3.2 预览框
--
当选中的按钮有对应的道路，则显示该道路的图标，否则显示 Not found(无匹配项)<br>

3.3 状态面板
--
|按钮图案|名称|作用|
|:---:|:---:|:---:|
|![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/single.png)|单向|按车道面板**原样**产生单向的道路|
|![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/dual.png)|双向|按车道面板原样产生双向的道路(对向是**镜像**的)|
|![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/asym1.png)|不对称+1|产生在**双向**基础上，前进方向增加**1**个车道的类型|
|![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/asym2.png)|不对称+2|产生在**双向**基础上，前进方向增加**2**个车道的类型|
|![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/uturn.png)|调头车道|产生在**双向**基础上，前进方向增加**调头**车道的类型|
|![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/bike.png)|人行道和自行车道|同时带有非机动车道和人行道|
|![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/human.png)|仅人行道|仅带有人行道无非机动车道|
|![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/nohuman.png)|纯路面|无人行道无非机动车道|

3.4 目标车道面板，选择路段末端对应的车道
--
3.5 起始车道面板，选择路段首端对应的车道
--
此二面板为该UI的核心。上有多个按钮，分别对应CSUR道路的每一个车道。<br>
![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/example4.png) <br>
**注意：该面板选取的车道都是单向部分的，所有双向类型通过类型面板的按钮衍生<br>**

本UI从左侧的L2开始，因此，从左右位置来看，面板左侧绿色的四个按钮为L部分，黑色的C为分隔线，右侧的蓝色按钮为R部分。<br>
例如，我们常用的6DR，我们仅需选择面板中123车道，勾选双向，即可调用。<br>
![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/example3.png) <br>

而第二排带P的按钮，是标准位置右移半个车道的位置。<br>
![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/example5.png) <br>
因为护栏宽度的关系，选择带P的类型，能与普通类型刚好并排，而不会产生模型冲突。

实例:<br>
![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/example6.png) <br>
当我们需要将4R与2R和2R4P连接时<br>
起始端：4R，选择1234；<br>
目标端：2R，选择12； 2R4P，选择3P 4P。<br>
![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/example1.png) <br>

当我们需要将4R,1R5P与3R,2R5P连接时<br>
起始端：4R，选择1234	；1R5P，选择5P<br>
目标端：3R，选择123	；2R5P，选择4P 5P。<br>
![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/example2.png) <br>

3.6 调整面板
---
调整面板有三个按钮，作用是对车道面板的内容进行调整。<br>

|按钮图案|名称|作用|
|:---:|:---:|:---:|
|![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/copy.png)|复制|将**下方**起始面板选中的按钮复制到**上方**目标面板|
|![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/swap.png)|交换|将起始面板和目标面板选中的按钮调换，相当于反向修建|
|![](https://github.com/citiesskylines-csur/CSURToolBox/blob/master/Wiki/clear.png)|清除|将两个面板恢复初始状态，取消所有选中的按钮|

3.7 关闭按钮
---
点击关闭UI。另外，再次点击图标也可以关闭UI。<br>
