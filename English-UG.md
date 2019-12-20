Welcome to the AdvancedRoadTools wiki!

1.Overview
===
This Mod can build more complex curve to help build a interchange quickly.

2.UI
===
You can find 4 new added button when you build road, that is Force Smooth mode. Y-junction (fork) tool. Simple Curve Tool .Compound Curve Tool(from left to right)

(1) Y-junction (fork) tool
---
It is used to split one single road to two single roads, or split one dual road to 3 roads(one dual road and 2 single roads)<br>

1. Select a node(tools will automatic determine this road is single or dual, this node must only contain 1 segment)<br>

2. Select leftaddwidth and rightaddwidth, leftaddwidth + rightaddwidth + leftaddwidth  is the totalwidth after the split<br>

3. Select leftroadwidth(if node is single road) or middleroadwidth(if node is duanl road), adjust road gaps, tools will auto set correct node position for these roads.<br>

4. Connect all the nodes and update these segments with correct road<br>

EG: 32m dual road can split to 16 + 16 + 16m road, so left&right add width is 8  (you can change gap to 1)<br>
EG: 16m single road can split to 8 + 12m road, so you can set left or right add width to 4m  (you can change gap to 3)<br>

(2) Compound Curve Tool
---
Use Compound Curve Tool to build a complex curve.(EG:Turbine interchange and X interchange)<br>

1. Select start node<br>

2. Select a round center and round radius for the middle round.<br>

3. Select end node<br>

4. Tools will conside start node dir and end node dir to get a curve(start node round, middle node round, end node round)<br>

(3) Simple Curve Tool
---
Use Simple Curve Tool to build a complex curve(EG: Cloverleaf interchange)<br>

1. Select start node<br>

2. Select post start node(2and1 will get a direction)<br>

3. Select end node and modify round radius<br>

4. Tools will conside start node dir and end node dir to get a curve(post start node to end node round)<br>


3.Hotkey
===
Can be modified in mod`s option<br>

+/-
---
Add or minus radius(1 and 3 round tools) / Add or minus left addwidth/ Add or minus leftroadwidth(middleroadwidth)<br>

Pageup/Pagedown
---  
Add or minus height(1 and 3 round tools) / Add or minus right addwidth/ Add or minus roadlenght<br>

H(key)
---
Store current curve for later build(1 and 3 round tools)<br>

J(key)
---
build all stored curve.(1 and 3 round tools)<br>

K(key)
---
clear all stored curve.(1 and 3 round tools)<br>

4.Other
===

1.In the same mode, if you select the same start node and end node, you can modify previous stored curve.<br>
2.In Compound Curve Tool tools, you can modify height/round center/round radius when you select round center in the screen.<br>
3.Tools will still detect your real cash amount even when you use unlimited money. If you want to build roads for free, you can click a option in mod`s option.<br>
4.Force smooth mode, in this mode, height is auto determined from start node to end node(smooth and do not consider terrain)