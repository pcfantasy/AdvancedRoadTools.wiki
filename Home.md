Welcome to the AdvancedRoadTools wiki!

1.Overview
===
This Mod can build more complex curve to help build a interchange quickly.

2.UI
===
You can find 3 new added button when you build road, that is YRoadtool 1RoundRoadTool 3RoundRoadTool(from left to right)

(1) YRoadTool
---
It is used to split one single road to two single roads, or split one dual road to 3 roads(one dual road and 2 single roads)<br>

1. Select a node(tools will automatic determine this road is single or dual, this node must only contain 1 segment)<br>

2. Select leftaddwidth and rightaddwidth, leftaddwidth + rightaddwidth + leftaddwidth  is the totalwidth after the split<br>

3. Select leftroadwidth(if node is single road) or mainroadwidth(if node is single road), tools will auto set correct node position for these roads.<br>

4. Connect all the nodes and update these segments with correct road<br>

(2) 3RoundTools
---
Use 3 round to build a complex curve.(EG:Turbine interchange and X interchange)<br>

1. Select start node<br>

2. Select a round center and round radius for the middle round.<br>

3. Select end node<br>

4. Tools will conside start node dir and end node dir to get a curve(start node round, middle node round, end node round)

(3) 1RoundTools
---
Use 1 round to build a complex curve(EG: Cloverleaf interchange)<br>

1. Select start node<br>

2. Select post start node(2and1 will get a direction)<br>

3. Select end node and modify round radius<br>

4. Tools will conside start node dir and end node dir to get a curve(post start node to end node round)

3.Hotkey
===
Can be modified in mod`s option<br>

+ /-   Add or minus radius(1 and 3 round tools) or Add or minus