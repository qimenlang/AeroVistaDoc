# LOD 分层实例

用现有 `vsg::LOD` 按片切换植被网格。一片是边长为 `cellSizeMeters` 的方格。一种植物一个 `vsg::LOD`，整片一帧只用一档。分组参考 [unreal植被实例方案参考.md](../../notes/植被系统/unreal植被实例方案参考.md)：Unreal 以 256 米格子装植被，一格一种一个组件，组件内再按簇选档。本文取其中的格子和「一种一个绘制单位」，这一步不建簇，整片一档。摆放见 [植被系统设计.md](./植被系统设计.md)，挂接见 [实例渲染设计.md](../引擎基础功能/实例渲染设计.md)。

**一句话**：方格只负责分组。球心在这一组实例摆好之后的包围盒中心，半径是该包围盒对角线的一半。盒子取从细到粗第一档网格的本地包围盒，每个位姿变换它的 8 个角再并起来。选档假设球心有一棵未缩放的树，单株半径是这只盒子对角线的一半，用它把配置占比换算成写进 `vsg::LOD` 的阈值。

---

## 目录

1. [目标与范围](#1-目标与范围)
2. [片与物种](#2-片与物种)
3. [场景图](#3-场景图)
4. [包围球](#4-包围球)
5. [选档](#5-选档)
6. [后续接在哪](#6-后续接在哪)
7. [功能梳理](#7-功能梳理)
8. [验收要点](#8-验收要点)
9. [TODO](#9-todo)
10. [与现有文档关系](#10-与现有文档关系)
11. [问题自查（待讨论）](#11-问题自查待讨论)

---

## 1. 目标与范围

**做**：

| 项 | 说明 |
| --- | --- |
| 片 | 边长为 `cellSizeMeters` 的方格。 |
| 一种植物一个 `vsg::LOD` | 子节点个数等于 §2 成功读入的档数，从细到粗。最后一档 `minimumScreenHeightRatio` 为 0 |
| 位姿 | 该片该物种的全部实例一份位姿。各档 `InstanceNode` 都指向它，并画出全部实例 |

位姿就是 `translations`、`rotations`、`scales` 这三块数组。`BufferInfo` 是它们在 `InstanceNode` 上的存放类型，不是另一套数据。

**这一步不做**：按实例选档、视锥内再剔单株、两档抖动、遮挡剔除、八面体采样、按片更换锚点。近远不能整片跳的要求见 [功能目标梳理.md](./功能目标梳理.md) §2，留到 §6。

---

## 2. 片与物种

格子在植被位姿锚点的局部米里划分，不读地形网格。锚点仍是 [实例渲染设计.md](../引擎基础功能/实例渲染设计.md) 的那一个 `MatrixTransform`。实例原点落在这一片的方格里。

输入是一组植物记录，不是三块已经拆开的数组。每条记录有物种 `type` 和一份 `PlantTransform`：`position`（`vsg::vec3`，东、北、天）、`rotation`（`vsg::quat`）、`scale`（`vsg::vec3`）。锚点仍是上面那个双精度矩阵，不另设 `vsg::vec3` 锚点。替身的旋转是单位四元数。

这一步的记录用 [植被系统设计.md](./植被系统设计.md) §4 的 100 棵：10×10，间距 10 米，网格中心在锚点，`type` 相同。数字在代码里写死，不读地形，也不用 `InstanceAttach.cpp` 里那 900 棵。

`splitPlantTiles` 返回 `std::map<CellKey, PlantTile>`。`CellKey` 是物种和东、北向片号，并带有方格中心 `center` 与边长 `sideLength`。片号是 `floor(米 / cellSizeMeters)`，不是米，天向不参与。`center` 与 `sideLength` 不参与键的比较。分片时写入 `center = ((east + 0.5) × sideLength, (north + 0.5) × sideLength, 0)`，`sideLength` 等于 `cellSizeMeters`。`PlantTile` 把这个键和该片该物种的位姿副本放在一起。旋转和缩放与输入一致，组内顺序也与输入一致。`x = -0.1` 的键是 `{0, -1, 0}`，`x = 0` 与边长减 0.1 米是 `{0, 0, 0}`，`x = cellSizeMeters` 是 `{0, 1, 0}`。这 100 棵是 `{0, -1, -1}`、`{0, -1, 0}`、`{0, 0, -1}`、`{0, 0, 0}`，每组 25 棵。不同 `type` 即使站在同一位置也是不同的键：`{0, 0, 0}` 与 `{1, 0, 0}`。map 的遍历顺序不验收。

调用方把一个 `PlantTile` 交给 `createPlantLods`，得到一个 `LOD`。这个函数不再分片，也不从位姿重算方格中心。网格由调用方按从细到粗传入，这里不读 glTF。挂上场景见 §3。不改植被系统设计 §4 的模型路径。没有位姿或网格列表为空时，各记一条警告，不建这个 `LOD`。第一档量不到包围盒，或对角线为 0 时，单株半径按 0，包围球按 §4 只包住实例位置，仍建这个 `LOD`。

同一片上每种植被各有一个 `vsg::LOD`。档和单株屏幕高度占比来自 `engine/resources/config/plantsConfig.json`，不再按文件名扫描 `_LOD{n}.gltf`。`plants` 的每一项是一个物种：

| 字段 | 内容 |
| --- | --- |
| `type` | 与 `PlantInstance.type` 是同一个整数 |
| `speciesDirectory` | 该物种的目录，相对资源根 |
| `lodConfig` | 从上到下是从细到粗。每档是 `file` 和 `screenFraction`。建议占比见 §5 |

`file` 相对 `speciesDirectory`。`screenFraction` 沿用 §5：全部有限，从细到粗严格递减，最后一项为 0，前面各项大于 0。`Engine::init` 按资源根把 `config/plantsConfig.json` 读成文本，调用 `loadPlantSpecies`，把物种列表传给 `attachPlantsSystem`。文件打不开，或解析后没有任何物种时，记一条警告，传入空列表，初始化继续，场景不增加植被节点。`attachPlantsSystem` 不解析 JSON，也不改写这两个字符串，由它拼成路径再读网格。读文件用调用方传入的 `Options`。列出的文件读不到就跳过该档和它的占比；剩下的占比不合法，或一个档都读不到，该物种不挂。配置里有、位姿里没有的 `type` 直接跳过，不记警告。同一个 `type` 出现两次时只用先出现的那条，后面的同号条目跳过并记一条警告。位姿仍是 `fakeTreePose`，锚点 LLA 仍是植被系统设计 §4。`cellSizeMeters` 不在这份文件里。按文件名扫描 `_LOD{n}.gltf` 不再作为场景来源。`collectPlantLodFiles` 已删除。验收码 `PLANT-lod-scan` 撤回，保留、不复用。单株半径是从细到粗第一档本地包围盒对角线的一半。这一档量不到包围盒或对角线为 0 时，单株半径按 0。

---

## 3. 场景图

```text
MatrixTransform                 // 唯一锚点。attachPlantsSystem 挂进场景
  LOD                           // fakeTreePose 划片后的一片
    InstanceNode                // 该片的一档网格
  LOD                           // 下一片
```

`fakeTreePose` 返回植被系统设计 §4 的 100 棵，全是 `type` 0。`attachPlantsSystem` 接收 §2 传入的物种列表，用这些位姿划片。只取与位姿 `type` 相同的物种，拼好路径读入还在的网格和占比，再逐片调用 `createPlantLods`。物种列表不传进 `createPlantLods`。`createPlantLods` 只接收一片，以及从细到粗的档；每一档是占比和网格。各片 `LOD` 直接挂在锚点下，锚点挂进 `scene`。函数不返回锚点。无椭球时锚点是单位矩阵，有椭球时是植被系统设计 §4 的 LLA。锚点不进启动时的场景包围盒。一个 `LOD` 都没有时，场景不增加节点。`Engine::init` 不再调用 `attachInstanceModel` 和 `attachLodModel`。这两处 demo 仍留在仓库。多档时，每个 `LOD` 按传入顺序从细到粗挂上多个 `InstanceNode`。各档 `minimumScreenHeightRatio` 按 §5 写入。只分片的那一步不挂这些档。

子节点从细排到粗，符合 VSG 的约定。`RecordTraversal` 找到第一个 `bound.r > lodDistance × minimumScreenHeightRatio` 的子节点就返回。一帧一片一种植物只画一档，该档画出这一片里该物种的全部实例。

同一 `vsg::LOD` 下各档的 `translations`、`rotations`、`scales` 是同一份 `BufferInfo`。`firstInstance` 为 0，`instanceCount` 等于该片该物种的实例数。

---

## 4. 包围球

方格只决定哪些实例进同一组。`LOD.bound` 包住这一组已经按位姿摆好的网格，同时交给视锥剔除和选档。`cellSizeMeters` 与 `PlantTile.key.center` 不进入这颗球。同一片上另一种植物用自己的网格和自己的位姿，各算一颗球。建片时算一次。

盒子 B 是从细到粗传入的第一档网格的本地包围盒，还没有套位姿。更粗的档不量包围盒。后面某一档在某个轴上伸出第一档时，B 不跟着变大。父节点无论画出哪一档都用同一颗球。

单株半径是 B 的对角线的一半。不乘缩放，各档共用，不随当前画出的档改变：

```text
单株半径 = length(B.max - B.min) / 2
```

第一档量不到包围盒，或 B 的对角线为 0 时，单株半径是 0。不再改用后面的档。

B 有 8 个角，每个角是三个轴上 `min` 或 `max` 的一种组合。每一棵用自己的位姿变换这 8 个角，式子与实例绘制相同。`scale` 按分量乘：

```text
世界角点 = position + rotation × (scale × 本地角点)
```

全部实例的世界角点并成世界盒子：最小坐标留在 `min`，最大坐标留在 `max`。网格顶点已经在 B 内。平移、旋转和分量缩放是仿射变换，变完仍落在这 8 个角围成的范围内，世界盒子不再收顶点。

单株半径为 0 时没有角可变。世界盒子改为只包住这一组实例的 `position`。

`LOD.bound` 的球心是世界盒子的中心，半径是世界盒子对角线的一半：

```text
球心 = (min + max) / 2
半径 = length(max - min) / 2
```

这颗球包住世界盒子，因此包住全部世界角点。位姿里的平移、旋转和缩放都进这 8 个角，实例的天向留在球内。

---

## 5. 选档

选档假设球心上有一棵未缩放的树，半径是 §4 的单株半径。位姿里的缩放把 §4 的世界半径撑大，不改变这棵假设树的单株半径。

每种植被自己有一组单株屏幕高度占比，个数等于档数，从细到粗严格递减。建议值见本节末尾的表，合法范围仍是后面的校验。最后一档写入 0。其余各档写入：

```text
minimumScreenHeightRatio = 单株屏幕高度占比 × 半径 / 单株半径
```

`半径 > lodDistance × 写入值` 因此等价于球心那棵树的屏幕高度超过该档的单株占比。距离是相机到 §4 的球心。实例铺开或被放大后，世界半径大于单株半径，写入值会大于单株占比，也可以大于 1。

占比由调用方和网格放在同一档里传给 `createPlantLods`，没有缺省值。一组合法的占比全部有限，从细到粗严格递减，最后一项是 0，前面各项大于 0，可以大于 1。最后一项写入 0，不代入上面的公式。前面各项写入公式的结果，不截断。只有一档时该档占比是 `0`，写入 0。不是严格递减、有非有限值、前面有小于等于 0 的项，或最后一项不是 0，记一条警告并返回空，不建这个 `LOD`。先做这套校验。通过之后，单株半径为 0 时各档写入 0，包围球仍按 §4 写。

填写 `plantsConfig.json` 时，相邻档大约减半，使每一档覆盖的距离大约翻倍。最细档不超过 0.5。倒数第二档落在 0.03 到 0.10。同一档数的幼苗和成树用同一行，植株大小已在上面的换算里消掉。整列一起抬高会更早换低模，一起放低则高模保持得更远。

| 档数 | `screenFraction`（细到粗） |
| --- | --- |
| 2 | 0.20, 0.00 |
| 3 | 0.40, 0.15, 0.00 |
| 4 | 0.50, 0.25, 0.10, 0.00 |
| 5 | 0.50, 0.25, 0.12, 0.06, 0.00 |
| 6 | 0.50, 0.25, 0.12, 0.06, 0.03, 0.00 |

`plantsConfig.json` 里成树 6 档、幼苗 3 档按上表填写。代码不拿这张表做校验。

---

## 6. 后续接在哪

GPU 按实例选档、视锥剔除仍读这一份位姿，并且只处理片级视锥留下的片，不把所有片合成一次 compute。那一步替换「一片一种植物只进一个子节点」。

八面体替换最粗一档的着色，不改变划片、包围球和位姿。见 [八面体渲染.md](./八面体渲染.md)。本阶段调试切片里 `Engine::init` 暂时注释掉 `attachPlantsSystem`，在实体或 `config.model` 之后额外挂一棵 Field_01 impostor。

---

## 7. 功能梳理

按依赖排列。某一行标出的依赖还没落地时，该行无从按本文验收。状态里的实验都在 `InstanceAttach.cpp` 的 `SPLIT_WITH_LOD`，当前 `attachMode` 不是这个模式。

| #   | 功能                             | 功能描述                                                                                                                                                      | 依赖                  | 状态                                                                                                                                                  |
| --- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | 按方格把同一物种分成组，供后面逐组建 LOD         | 一组植物记录按物种和 `cellSizeMeters` 边长分成若干组，键是 `CellKey`。不建 `LOD`。替身是植被系统设计 §4 的 100 棵                                                                            | 锚点（实例渲染设计）          | **分组已实现**。`splitPlantTiles` 按 `PLANT-cell-bin` 分组。`attachPlantsSystem` 调用它                                                                          |
| 2   | 读入每个物种有哪些档、每档的屏幕占比，作为选档输入      | 物种的档和 `screenFraction` 来自 `plantsConfig.json`，规则见 §2。`Engine::init` 读文件并调用 `loadPlantSpecies`，把物种列表传入 `attachPlantsSystem`。按文件名收集 `_LOD{n}.gltf` 不再作为场景来源 | `plantsConfig.json` | **已接入**。`Engine::init` 读 `config/plantsConfig.json`。`loadPlantSpecies` 按 `PLANT-lod-config` 读出物种。`collectPlantLodFiles` 已删除。`PLANT-lod-scan` 撤回、不复用 |
| 3   | 把一组位姿和各档网格挂成一个 LOD，使这一组能整组换档   | 调用方把一个 `PlantTile` 和从细到粗的档交给 `createPlantLods`，得到一个 `LOD`。每一档是占比和网格。子节点个数等于档数。占比按 §5 写入                                                                   | 1、2                 | **挂接已实现**。`createPlantLods` 按 `PLANT-lod-children` 挂档。占比不在该码的验收里。`attachPlantsSystem` 调用它                                                           |
| 4   | 让同一组各档共用一份位姿，换档时树仍停在原处         | 各档共用一份位姿 `BufferInfo`，`instanceCount` 覆盖该片该物种的全部实例                                                                                                        | 3                   | **共用已实现**。`createPlantLods` 按 `PLANT-lod-share` 共用一份 `BufferInfo`。`attachPlantsSystem` 经 `createPlantLods` 用到它                                      |
| 5   | 为这一组算出包围球，同时用于视锥剔除和整组选档 | `computeBoundsForInstance` 只接收第一档的 `InstanceNode`。它量一次子网格的本地盒子，用该节点的位姿变换 8 个角，返回包围球和单株半径。方格中心不进入这颗球。细则见 §4 | 1、2 | **已落地**。`createPlantLods` 对第一档调用 `computeBoundsForInstance`，按 `PLANT-lod-bound` 写 `LOD.bound`。`splitPlantTiles` 仍写入 `center` 与 `sideLength`，只供分组。没有位姿或网格列表为空时记警告并返回空。单株半径为 0 时仍写球 |
| 6   | 把配置占比换算成这一组的切换阈值，按球心那棵树的屏幕高度换档 | 单株半径取 `computeBoundsForInstance` 返回的未摆放盒子对角线的一半，不乘缩放。按 §5 把调用方传入的单株屏幕高度占比换算后写入各档。不合法的占比不建 `LOD`。一帧只进入一个子节点，整片硬切 | 4、5 | **已落地**。`createPlantLods` 按 `PLANT-lod-ratio` 写入。不合法的占比记警告并返回空。占比来自传入物种的 `screenFraction`。只进入一个子节点是 `vsg::LOD` 已有行为 |
| 7   | 启动时把植被分组挂进场景，使场景按片显示、按距离换档 | `attachPlantsSystem` 接收物种列表，用 `fakeTreePose` 的 100 棵划片，只挂位姿里出现的 `type`，把还在的网格和占比建成 `LOD`，直接挂到锚点上，再把锚点挂进场景。无椭球时单位矩阵，有椭球时用植被系统设计 §4 的 LLA。没有 `LOD` 时不增加节点 | 1、2、6 | **已接入**。`attachPlantsSystem` 按 `PLANT-system-attach` 接收物种列表并挂上 |

---

## 8. 验收要点

| 码 | 场景 | 验收 | Catch2 |
| --- | --- | --- | --- |
| `PLANT-cell-bin` | 同一物种按 `cellSizeMeters` 边长分成组 | `x = -0.1` 的键是 `{0, -1, 0}`，`x = 0` 与边长减 0.1 米是 `{0, 0, 0}`，组内顺序与输入一致，该组后一棵的旋转和缩放原样保留。`x = cellSizeMeters` 的键是 `{0, 1, 0}`。100 棵是 `{0, -1, -1}`、`{0, -1, 0}`、`{0, 0, -1}`、`{0, 0, 0}`，每组 25。不同 `type` 是 `{0, 0, 0}` 与 `{1, 0, 0}`。不验收 map 的遍历顺序 | `[unit][PLANT-cell-bin]` |
| `PLANT-lod-config` | 从 JSON 读出物种的档和占比 | 按 `plants` 数组顺序留下物种。`type`、`speciesDirectory` 与原文一致。`lodConfig` 从上到下保留相对路径 `file` 和 `screenFraction`。某一物种的占比不是严格递减，或最后一项不是 0，该物种不出现，其它物种仍在。文本无法解析时没有任何物种 | `[unit][PLANT-lod-config]` |
| `PLANT-lod-children` | 已经分好的一组位姿挂成一个 `LOD` | 一次调用一个 `LOD`。子节点与网格列表一一对应，从细到粗。不验收占比。网格为空则没有 `LOD` | `[unit][PLANT-lod-children]` |
| `PLANT-lod-share` | 同一个 `LOD` 的各档共用一份位姿 | 各档的 `translations`、`rotations`、`scales` 分别是同一个 `BufferInfo`。这一份里第二棵的位置、旋转、缩放与输入一致。不验收占比、`firstInstance`、`instanceCount`、`colors` | `[unit][PLANT-lod-share]` |
| `PLANT-lod-bound` | 第一档包围球，以及它写进 `LOD` 之后仍只认第一档 | 直接调用 `computeBoundsForInstance`：位姿含非零天向、非单位缩放和非单位旋转时，返回的球心是子网格 8 个角变换后的包围盒中心，半径是该包围盒对角线的一半，单株半径是未摆放盒子对角线的一半。子网格退化成点时，球包住实例位置，单株半径为 0。直接调用 `boundsOfPlacedInstances`：多棵树以单位旋转和缩放摆在同一水平面上时，世界盒子等于各棵摆好后的盒子并集，六个面都不超出这个并集。把这组树放到不同高度后，世界盒子改为这个三维并集，同样不另加边距。通过 `createPlantLods`：后一档在一个轴上伸出第一档时，`LOD` 的球仍按第一档。第一档量不到包围盒时球包住实例位置，不改用后面的档。方格中心和 `cellSizeMeters` 不进入这颗球。没有位姿，或网格列表为空时，没有 `LOD` | `[unit][PLANT-lod-bound]` |
| `PLANT-lod-ratio` | 各档写入换算后的屏幕高度占比 | 三档占比是 `0.5`、`0.2`、`0`。第二档可以在一个轴上伸出第一档，单株半径仍是第一档本地包围盒对角线的一半。位姿把各棵分开后，世界半径大于单株半径。前两档写入 `占比 × 世界半径 / 单株半径`，其中一档大于 1，不截断。最后一档写入 0。第一档量不到包围盒时各档写入 0，包围球仍按 §4 包住实例位置。不是严格递减时没有 `LOD` | `[unit][PLANT-lod-ratio]` |
| `PLANT-mesh-bounds` | 同一批植被 LOD 网格，普通读法和实例读法都能得到盒子 | 同样 10 个 LOD glTF 各读两次。不设置 `instanceNodeHint` 时绘制命令不是 `InstanceDrawIndexed`，`mesh->accept(ComputeBounds)` 盒子有效。设置平移、旋转、缩放提示时绘制命令是 `InstanceDrawIndexed`，套上 `instanceCount = 1` 的单位位姿 `InstanceNode` 再 `accept`，盒子有效。不要求两边尺寸相同，不核对具体尺寸 | `[integration][PLANT-mesh-bounds]` |
| `PLANT-system-attach` | `fakeTreePose` 的 100 棵挂进场景 | 场景增加一个锚点，各片 `LOD` 直接挂在它下面。无椭球时矩阵是单位矩阵，有椭球时等于植被系统设计 §4 的 LLA 变换。这 100 棵是 `type` 0，四个 `LOD`，每片 25 棵。各片包围球按 §4，本码不重复验收球心与半径。子节点个数等于该物种成功读入的档数。配置里有、位姿里没有的 `type` 不挂。同一个 `type` 出现两次时只挂先出现的那条。锚点不进启动时的场景包围盒。不验收占比公式，不验收子节点顺序 | `[integration][PLANT-system-attach]` |

---

## 9. TODO

- 划片边长 `cellSizeMeters` 目前写在代码里，需要改为在 JSON 中配置。不放进 `plantsConfig.json` 的物种档列表

---

## 10. 与现有文档关系

| 文档 | 关系 |
| --- | --- |
| [unreal植被实例方案参考.md](../../notes/植被系统/unreal植被实例方案参考.md) | 256 米格子、一格一种一个绘制单位的对照。本文不采用其组件内按簇选档 |
| [关键决策.md](./关键决策.md) | 本文是其中「LOD 分层实例」这一步的语义。GPU 按实例、八面体仍按该文的顺序，后做 |
| [植被系统设计.md](./植被系统设计.md) | 格子上的物种、数组和锚点从哪来。本文规定一片一种植物如何选档 |
| [实例渲染设计.md](../引擎基础功能/实例渲染设计.md) | 唯一锚点，以及位姿三块数组在 `InstanceNode` 上的 `BufferInfo`。本文让一片一种植物的各档共用这一份 |
| [功能目标梳理.md](./功能目标梳理.md) | §2 的连续换带本文做不到，整片硬切。§3 的成本和八面体不在这一步 |
| [八面体渲染.md](./八面体渲染.md) | 最粗一档的八面体着色。本阶段材质是 BaseColor、Normal 和常量金属度 / 粗糙度 / 高光。调试切片暂时注释掉 `attachPlantsSystem` |

---

## 11. 问题自查（待讨论）

> 审查发现的未决问题先在此登记，不直接改正文。

暂无待讨论项。
