# AETHERSPAN 引擎选型评估 · TASK-003

**建议用 Godot 4 + GDScript 做首个 PC 原型。** 假设小团队没有既定技术栈，先按[项目里程碑](PROJECT.md)验证移动、交互，再做一区一条任务线。Godot 无引擎授权费或收入门槛，内置脚本和后台加载足以起步。主要风险是团队要自己管理街区的加载、卸载和任务状态，不能据此推断整座城市能无缝运行。

## 四方案对比

学习成本按小团队从零做到可玩街区估算。规模判断依据是引擎提供的工具，尚无本项目实测数据。

| 方案 | 引擎授权成本 | 开放世界规模与流式加载 | 小团队学习成本 | 目标平台 | 资产生态 |
|---|---|---|---|---|---|
| Godot 4 | **零授权费**。[MIT](https://godotengine.org/license/)，分发时保留版权及许可声明 | 适合从街区扩展。用[后台加载](https://docs.godotengine.org/en/stable/tutorials/io/background_loading.html)预取相邻场景，自行控制实例化和卸载 | 低起步。[GDScript](https://godotengine.org/features/) 集成在编辑器中，跨区调度增加后期工作量 | [桌面、移动、Web](https://godotengine.org/features/)，[主机移植](https://godotengine.org/consoles/)需另评估技术与费用 | [Asset Library](https://godotengine.org/asset-library/asset) 可找插件和示例，城市模型需另核可用性 |
| Web（Three.js / Babylon.js） | **均零授权费**。[Three.js 为 MIT](https://github.com/mrdoob/three.js)，[Babylon.js 为 Apache-2.0](https://github.com/BabylonJS/Babylon.js)，须遵守各自分发条款 | 适合分块体验。按街区下载模型、释放远区资源，优先控制首屏下载量和移动端内存 | 熟悉 JS/TS 时中等。[Babylon.js](https://www.babylonjs.com/specifications/) 集成碰撞、音频等功能，Three.js 需自行组合更多游戏系统 | 桌面及移动浏览器，按设备验证 WebGL 支持 | 可复用通用 glTF 模型，见 [Three.js 加载器](https://threejs.org/docs/pages/GLTFLoader.html)和 [Babylon.js 插件](https://doc.babylonjs.com/features/featuresDeepDive/importers/glTF) |
| Unity | **有条件免费**。[Personal](https://unity.com/products/unity-personal) 要求过去 12 个月收入与融资合计低于 20 万美元，超出资格需另选方案 | 可将城区拆成场景，[异步](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/SceneManagement.SceneManager.LoadSceneAsync.html)[叠加加载](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/SceneManagement.LoadSceneMode.Additive.html)，自行编排切区与资源回收 | 中等。熟悉 C# 可较快上手，需掌握多场景生命周期 | [桌面、移动、Web、主机](https://unity.com/features/multiplatform)，主机发布另核[订阅资格](https://unity.com/products/unity-pro) | [Asset Store 城市环境分类](https://assetstore.unity.com/3d/environments/urban)便于选配街道和建筑 |
| Unreal Engine 5 | **游戏原型可零前期授权费**。按[标准游戏许可](https://www.unrealengine.com/license)，单款产品累计归属总收入超过 100 万美元的部分通常按 5% 计版税，另有豁免 | 连续大城首选。[World Partition](https://dev.epicgames.com/documentation/en-us/unreal-engine/world-partition-in-unreal-engine) 按距离自动加载网格，小地图也可能产生额外开销 | 中高。[蓝图](https://dev.epicgames.com/documentation/en-us/unreal-engine/blueprints-visual-scripting-in-unreal-engine)可快速验证玩法，分区和性能调优仍需投入 | [桌面、移动、主机](https://dev.epicgames.com/documentation/en-us/unreal-engine/packaging-your-project)，主机打包需源码构建 | [Fab](https://dev.epicgames.com/documentation/en-us/fab/fab-documentation) 提供免费和付费资产，可在编辑器内选用 |

零授权费仅指引擎或库。素材、插件、托管和移植费用另计，发行前应按实际主体和渠道复核条款。

## 哪些用户决定会改变推荐

- **首发必须浏览器即开即玩**，改选 Babylon.js，优先利用内置游戏功能。已有 Three.js 工具链时可沿用。
- **首版必须高速穿越连续大城，主攻高性能 PC 或主机**，改选 Unreal Engine 5，减少自建分区系统的工作。
- **首发同时覆盖移动端与 PC，且团队已有 Unity/C# 经验**，在授权条件可接受时改选 Unity，复用现有技能和城市资产。

建议在 M1 用两个相邻灰盒街区做验证。以预计最快移动速度反复跨区，记录最长帧耗时、内存峰值与卸载后占用，再返回检查任务状态。若目标设备上持续卡顿或内存无法回落，在 M2 制作整区内容前复评选型。
