# LOD 分层实例设计

本文定义大量同类实例在 GPU 上逐实例裁剪、选择 LOD 并绘制的方案。实例的摆放与锚点沿用[实例渲染设计.md](../引擎基础功能/实例渲染设计.md)，但不再让一个普通 `InstanceDraw` 把同一份网格画给组内全部实例。

**一句话**：Compute Shader 每帧读取实例包围球和相机参数，把可见实例 ID 压入各 LOD 的列表并生成 `VkDrawIndexedIndirectCommand`；随后每个 LOD 网格各执行一次 indirect draw，顶点着色器通过实例 ID 重映射表读取原始位姿。

---

## 目录

1. [目标与边界](#1-目标与边界)
2. [为什么不能直接使用 InstanceNode](#2-为什么不能直接使用-instancenode)
3. [运行时结构](#3-运行时结构)
4. [屏幕占比、分层与合批](#4-屏幕占比分层与合批)
5. [GPU 数据](#5-gpu-数据)
6. [每帧执行过程](#6-每帧执行过程)
7. [LOD 过渡](#7-lod-过渡)
8. [同步与资源约束](#8-同步与资源约束)
9. [VSG 集成方式](#9-vsg-集成方式)
10. [降级与暂不处理](#10-降级与暂不处理)
11. [实现分步](#11-实现分步)
12. [与现有文档及实现关系](#12-与现有文档及实现关系)
13. [问题自查（待讨论）](#13-问题自查待讨论)

---

## 1. 目标与边界

目标：

- 同一实例组中的每个实例根据自己的投影尺寸选择 LOD，而不是整组共用一个 LOD。
- 视锥外实例不进入图形绘制。
- CPU 不逐实例遍历、分桶或回读结果；实例数量增加时，CPU 提交量保持为固定的「每组一次 compute、每个 LOD 一次 draw」。
- LOD 判断沿用 VSG 的包围球屏幕高度占比语义，阈值仍表示 `minimumScreenHeightRatio`。
- 保留原实例数组和锚点语义；GPU 输出只保存可见实例 ID，不复制整份位姿。

本文处理刚体实例的绘制选择，不负责植被的生成、地形贴合、流式加载、风动画和阴影级别选择。它也不是 `PagedLOD`：LOD 网格已经在显存中，切换时不触发文件加载。

---

## 2. 为什么不能直接使用 InstanceNode

现有 `InstanceNode` 提供一组 `translations`、`rotations`、`scales` 和固定的 `instanceCount`。其叶子 `InstanceDraw` / `InstanceDrawIndexed` 最终发出普通 `vkCmdDraw*`，一个 draw 的顶点或索引范围已经确定。因此同一次普通 instanced draw 只能让所有实例使用同一份网格，不能让不同实例各自选择不同 LOD。

本文采用成熟的 GPU-driven 路径：GPU culling + LOD classification + instance compaction + indirect draw。其共同点不是在一次普通 draw 内动态更换 mesh，而是先把实例按 LOD 压缩成多个列表，再让每个 mesh 消费自己的列表。Mesh Shader 可以把分类与 meshlet 发射结合，但不是完成逐实例 LOD 的必要条件。

本文改为：

```text
原始实例数据
  translations / rotations / scales / bounds
                    │
                    ▼
       Compute：视锥裁剪 + LOD 选择
          │             │             │
          ▼             ▼             ▼
      LOD0 IDs       LOD1 IDs       LOD2 IDs
          │             │             │
          ▼             ▼             ▼
     LOD0 mesh      LOD1 mesh      LOD2 mesh
     indirect draw  indirect draw  indirect draw
```

---

## 3. 运行时结构

一个 GPU LOD 实例组包含：

- 一个固定锚点矩阵，与普通实例组的 `MatrixTransform` 语义相同。
- 一份原始实例位姿数组，以稳定的原始实例 ID 索引。
- 每个实例一个本地包围球。球心跟随实例位姿变换，半径乘实例缩放的最大轴。
- 一组从高精度到低精度排列的 LOD 网格。
- 每两个相邻 LOD 之间一个屏幕高度占比阈值。
- 每个 LOD 一块可见实例 ID 输出区和一条 indirect command。
- 每个实例一个上一帧 LOD 状态，用于滞回和过渡。

多个 LOD 网格可以放在同一顶点、索引缓冲的不同区间，也可以分别绑定。无论采用哪种布局，一条 indirect command 只对应一套确定的 mesh 和图形管线；不同 LOD 仍是不同 draw。

---

## 4. 屏幕占比、分层与合批

### 4.1 透视投影

GPU 使用包围球近似屏幕占比，不计算实例真实屏幕包围盒。概念公式为：

```text
viewCenter      = view * anchor * instanceTransform * localSphereCenter
worldRadius     = localSphereRadius * max(abs(scale.x), abs(scale.y), abs(scale.z))
projectedRatio  = worldRadius * projectionScale / abs(viewCenter.z)
```

`projectedRatio` 表示包围球投影高度占视口高度的近似比例。它与 LOD 阈值比较，从高精度到低精度选择第一个满足条件的 LOD：

```text
projectedRatio > minimumScreenHeightRatio
```

实现时 `projectionScale`、模型变换缩放、正交投影分支和全局 `LODScale` 必须与 VSG `State::Frustum::computeLodScale()` / `State::lodDistance()` 的语义对齐，不能另设一套距离阈值。首版以 CPU 与 GPU 对同一组球体得到相同 LOD 编号作为等价标准。

### 4.2 正交投影

正交投影下，包围球投影尺寸与眼点距离无关，只由投影矩阵和变换缩放决定。Compute Shader 必须单独处理，不能继续除以 `viewCenter.z`。

### 4.3 视锥裁剪

Compute Shader 在选择 LOD 前，用变换后的世界包围球测试六个视锥平面。完全位于视锥外的实例不写入任何 LOD 列表。球与平面相交时保留实例，避免树冠在画面边缘提前消失。

### 4.4 分层后重新合批

屏幕占比是实例的分类键，不直接改变当前 draw 的 mesh。Compute Shader 先把实例分到不同 LOD，再将同一 LOD 的可见实例 ID 紧凑写入连续列表。后续一个 LOD 对应一个 mesh draw，因此 draw 数量取决于 LOD 层数，而不是可见实例数；各实例仍通过重映射 ID 保留自己的位姿。这就是 GPU-driven 实例 LOD 中「先按级拆开、再按级合批」的含义。

---

## 5. GPU 数据

输入数据：

```text
InstanceTransform[]       原始实例位姿
InstanceBound[]           本地包围球
PreviousLod[]             上一帧 LOD / 过渡状态
CameraLodParameters       view、projection、视锥平面、LODScale
LodThresholds[]           从高精度到低精度的屏幕占比阈值
```

输出数据：

```text
VisibleInstanceIds[LOD][] 各 LOD 的原始实例 ID
LodCounts[LOD]            各 LOD 的可见实例数
IndirectCommands[LOD]     VkDrawIndexedIndirectCommand
CurrentLod[]              写回的本帧状态
```

每个 `VkDrawIndexedIndirectCommand` 的 `indexCount`、`firstIndex` 和 `vertexOffset` 在网格装载后确定；Compute Shader 每帧只生成或更新 `instanceCount` 和需要的 `firstInstance`。某个 LOD 没有可见实例时，其 `instanceCount` 为 0，仍可安全提交固定数量的 indirect draw。

顶点着色器不得再用 `gl_InstanceIndex` 直接索引原始位姿：

```glsl
uint sourceInstance = visibleInstanceIds[gl_InstanceIndex];
InstanceTransform transform = instanceTransforms[sourceInstance];
```

实例 ID 列表只做索引重映射，原始位姿不在每帧分桶时复制。

---

## 6. 每帧执行过程

每帧按以下顺序执行：

1. 清零各 LOD 的计数器和 indirect command 的 `instanceCount`。
2. 更新相机矩阵、视锥平面和 `LODScale`。
3. Compute Shader 以一个 invocation 对应一个实例：
   - 读取实例位姿与本地包围球；
   - 得到锚点空间之后的球心和半径；
   - 做视锥裁剪；
   - 计算屏幕高度占比；
   - 应用滞回或过渡规则，得到一个或两个目标 LOD；
   - 对目标 LOD 计数器执行 `atomicAdd`；
   - 将原始实例 ID 写入对应位置。
4. 将最终计数写入各 indirect command 的 `instanceCount`。
5. 建立 compute 写入到 indirect command 读取、vertex shader 读取之间的内存可见性。
6. 逐 LOD 绑定对应网格与图形管线，执行固定数量的 `vkCmdDrawIndexedIndirect`。

基础实现可以让 Compute Shader 直接对 command 中的 `instanceCount` 做原子累加，从而省掉单独的计数转写 dispatch；前提是该字段按 Vulkan 对齐要求放置，且同一缓冲同时具备 storage buffer 与 indirect buffer 用途。

---

## 7. LOD 过渡

只按单一阈值硬切会在视点运动时产生跳变。本文采用两层处理：

1. **滞回**：升到更高 LOD 和降到更低 LOD 使用不同阈值，并读取 `PreviousLod[]`，避免实例在边界附近逐帧往返。
2. **过渡带**：进入相邻 LOD 的过渡区时，实例同时写入两个 LOD 列表，并携带过渡权重。对 `OPAQUE` / `MASK` 植被优先使用屏幕空间抖动裁剪，使两个 LOD 的覆盖互补；不依赖透明混合排序。

抖动必须使用稳定的实例 ID 与屏幕位置构造，不能只使用帧号随机，否则静止相机下会闪烁。阴影 pass 使用与主视图一致的 LOD 状态；是否采用同一抖动图案由阴影实现另行确定。

---

## 8. 同步与资源约束

同一帧中至少需要保证：

- 清零操作完成后，Compute Shader 才能读写计数器和 commands。
- Compute Shader 写完 indirect commands 后，`DRAW_INDIRECT` 阶段可见。
- Compute Shader 写完实例 ID 列表后，顶点着色器的 storage buffer 读取可见。

概念上的同步范围为：

```text
srcStage  = COMPUTE_SHADER
srcAccess = SHADER_WRITE
dstStage  = DRAW_INDIRECT | VERTEX_SHADER
dstAccess = INDIRECT_COMMAND_READ | SHADER_READ
```

可见实例列表按实例总数预分配，单个 LOD 的最坏容量为全部实例。若多个 LOD 共用一块缓冲，各区间必须有固定上限或经过前缀和分配；不得让原子追加越过区间边界。首版优先使用每 LOD 固定容量，换取简单且可验证的边界。

CPU 不读取本帧计数。调试统计如需回读，使用延迟 readback，并且不进入正常绘制依赖链。

---

## 9. VSG 集成方式

VSG 已提供该方案所需的底层命令：

- `vsg::Dispatch` 封装 `vkCmdDispatch`；
- `vsg::DrawIndexedIndirect` 封装 `vkCmdDrawIndexedIndirect`；
- pipeline barrier 和 storage buffer 可表达计算到绘制的依赖；
- `VK_EXT_mesh_shader` 与 `DrawMeshTasksIndirect*` 可作为后续路径。

但现有 `InstanceNode` / `InstanceDrawIndexed` 没有逐实例 LOD 分桶，也不消费实例 ID 重映射表。因此本方案新增独立的 GPU LOD 实例节点或装配模块，不改变普通 `InstanceNode` 的既有语义。该模块负责：

- 创建 compute pipeline、descriptor set、输出缓冲和 indirect commands；
- 记录清零、dispatch、barrier 和各 LOD draw；
- 给图形 shader 提供原始实例数组与可见实例 ID 列表；
- 在窗口、相机或实例数据变化时更新相应资源。

首版使用 Compute Shader + indexed indirect draw，不以 Mesh Shader 为前置条件。Mesh Shader 路径只有在需要 meshlet 级裁剪、且目标硬件明确支持 `VK_EXT_mesh_shader` 时再增加。

---

## 10. 降级与暂不处理

- 设备缺少所需 storage buffer、原子操作或 indirect draw 能力时，回退到现有普通 `InstanceNode`，整组使用一份网格；不在 CPU 上每帧逐实例排序。
- 首版只处理已经驻留显存的 LOD 网格，不实现 `PagedLOD` 异步加载。
- 不使用 GPU 结果驱动物理、碰撞、HAT/HOT/LOS；这些系统仍以植被源数据为准。
- 不做遮挡剔除。后续若增加 Hi-Z occlusion，应放在视锥裁剪之后，并处理上一帧深度带来的延迟和快速运动保守性。
- 不通过顶点着色器丢弃整实例冒充 GPU LOD。

---

## 11. 实现分步

1. **计算等价性**：在 GPU 上实现包围球视锥裁剪和 LOD 编号选择，验证透视、正交、非均匀缩放及 `LODScale` 与 VSG CPU 语义一致。
2. **单 LOD 间接绘制**：建立实例 ID 重映射和 indirect command，先验证裁剪后的实例集合与原始位姿索引正确。
3. **多 LOD 分桶**：接入多套网格和固定数量的 indirect draw，验证每个可见实例恰好进入一个稳定 LOD。
4. **过渡**：增加上一帧状态、滞回和双 LOD 抖动过渡，验证边界附近无往返闪烁和整片跳变。
5. **性能与容量**：以目标最大实例数验证无输出越界、无 CPU readback，比较普通 `InstanceNode` 与 GPU 分桶的 CPU/GPU 时间。

---

## 12. 与现有文档及实现关系

| 文档或实现 | 关系 |
| --- | --- |
| [实例渲染设计.md](../引擎基础功能/实例渲染设计.md) | 提供实例位姿、模型与唯一锚点语义。其普通 `InstanceNode` 路径保持不变；本文是按实例换网格的后续路径 |
| [功能目标梳理.md](./功能目标梳理.md) | 本文落实「绘制成本和实例数脱钩」及近远切换不整片跳变的绘制部分 |
| `vsg::LOD` / `vsg::PagedLOD` | 提供包围球屏幕高度占比语义，但其 `RecordTraversal` 在 CPU 上按节点选择，不用于本文的逐实例分桶 |
| `vsg::InstanceNode` | 提供现有实例数组和 shader 绑定思路，但固定 `instanceCount`、单 mesh draw 不能直接完成本文方案 |
| `vsg::DrawIndexedIndirect` / `vsg::Dispatch` | 可复用的底层命令封装 |

当前状态：**设计方案，尚未实现**。

---

## 13. 问题自查（待讨论）

> 审查发现的未决问题先在此登记，不直接改正文。

暂无待讨论项。


