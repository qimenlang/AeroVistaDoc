# Unreal 植被实例方案参考

对照 Unreal Engine 5.8.4 源码（`D:\repos\engines\UnrealEngine-5.8.4-release`）整理刷植被之后的实例分组和 LOD 切换。源码路径均相对该树。

刷出的植被先按地图格子放进 `InstancedFoliageActor`，一格里每种模型一个 `FoliageInstancedStaticMeshComponent`。组件内部再按位置建成簇树。LOD 按簇切换，不按单株，也不按整个组件一档切完。

## 1. 大纲里的两层

### InstancedFoliageActor

`Engine/Source/Runtime/Foliage/Public/InstancedFoliageActor.h`

继承 `AISMPartitionActor`。World Partition 按格子放演员，默认格子边长 `InstancedFoliageGridSize` 为 25600（256 米），写在 `Engine/Source/Runtime/Engine/Private/WorldSettings.cpp`。落在同一格里的植被归同一个演员。演员不画网格，保存 `FoliageInfos`：每种 `UFoliageType` 一份实例列表（位置、旋转、缩放）和对应组件。不能从放置面板拖进场景，由植被绘制创建。

`GetDefaultGridSize` 读的就是这个格子边长（`Engine/Source/Runtime/Foliage/Private/InstancedFoliage.cpp`）。

### FoliageInstancedStaticMeshComponent

`Engine/Source/Runtime/Foliage/Public/FoliageInstancedStaticMeshComponent.h`

继承 `UHierarchicalInstancedStaticMeshComponent`。一种模型在一格里一个组件。只刷一种树时，每个演员下面只有这一个组件。实例化绘制、距离剔除和 LOD 在父类里。这个子类额外提供单株受击委托、编辑器按视图隐藏，以及程序化生成用的 `GenerationGuid`。

一万株的归属：先按 256 米格子分到多个 `InstancedFoliageActor`，每格里再按模型种类分到组件。大纲里能看到的「近处一批」是这一格（以及格内的一种模型），不是组件内部用来选 LOD 的簇。

## 2. 组件内部的簇

簇在 `Engine/Source/Runtime/Engine/Private/HierarchicalInstancedStaticMesh.cpp` 的 `FClusterBuilder` 里建成树。叶子是距离近的一段连续实例，范围是 `FirstInstance` 到 `LastInstance`。簇不会作为单独的 Actor 或组件出现在大纲里。

## 3. LOD 按簇切换

绘制入口是 `FHierarchicalStaticMeshSceneProxy::Traverse`。`CalcLOD` 用这一簇包围盒离相机的最近距离和最远距离去对 LOD 距离段：

- **近端** `NearDot`：盒子上离相机最近的点。
- **远端** `FarDot`：盒子上离相机最远的点。

每一档的距离上界来自网格的 `ScreenSize`（`ComputeBoundsDrawDistance`）。近端已经远过某一档的上界，整簇不再使用该档；远端还近于下一档的下界，整簇用不到更粗的档。

收完之后：

- 近端和远端落在同一档：这一段实例整段用这一档。
- 两端落在不同档，而且实例数还够拆：继续拆成子簇，各自再判。
- 已经小到不再拆，两端仍跨着两档：这一段实例两档都提交。

默认 `foliage.DitheredLOD` 为 1。跨档的那一段两档都画，着色器按距离做抖动混合，交界处不会整块突然跳模。为 0 时取近端那一档（`foliage.OverestimateLOD` 大于 0 时改取远端那一档），整段同时弹出。

不再拆分的阈值是 `foliage.MinVertsToSplitNode`，默认 8192。某一档顶点数为 V 时，簇里实例数小于 `8192 / V` 就停。高模档拆得更细，最后一档低模会把更多株捆在同一个 LOD 上。

因此切换单位是簇。不是单株各算各的，也不是整个组件永远同一档。

## 4. 在编辑器里确认

1. 视口 Lit 菜单打开 **LOD Coloration**。颜色按一块一块变，一块就是一簇。
2. 控制台 `foliage.DitheredLOD 0`，来回走动。弹出和弹入是一整块同时变。
3. `foliage.MinVertsToSplitNode 1` 时块变小，改成很大的数时块变大。选档粒度跟着这个值走。
4. `foliage.LogFoliageFrame` 的输出里，每一条是 `FirstInstance`–`LastInstance` 配一个 LOD。一条里有多株，就是这一段一起切换。

相关控制台变量都在 `HierarchicalInstancedStaticMesh.cpp` 文件开头：`foliage.ForceLOD`、`foliage.OnlyLOD`、`foliage.LODDistanceScale`、`foliage.RandomLODRange`。

## 5. 「使用 GPU LOD 选择」

属性在父类 `UInstancedStaticMeshComponent` 上，字段 `bUseGpuLodSelection`（`Engine/Source/Runtime/Engine/Classes/Components/InstancedStaticMeshComponent.h`）。构造函数里默认 true（`InstancedStaticMesh.cpp`）。生效还要 `r.InstancedStaticMeshes.GpuLod` 为 1（默认就是），并且当前平台开了 GPU Scene。

打开后 `GetGpuLodInstanceRadius()` 返回这张网格包围盒的半径，关掉则返回 0。`SceneManagement.cpp` 的 `ComputeLODForMeshes` 用这个半径，对**一组**实例的包围盒算出可能用到的 LOD 区间。`SceneCullingRenderer.cpp` 再按空间哈希的格子做剔除，`IsLODVisible` 比较的是这一格的屏幕占比上下限。同一格里的实例共用这次判断。

植被组件的绘制不走这条。`FHierarchicalStaticMeshSceneProxy` 继承 `FInstancedStaticMeshSceneProxy`，但 `Traverse` 不读 `bUseGpuLodSelection`，仍然在 CPU 上按簇提交。勾上这个选框不会变成 GPU 上逐株选档。
