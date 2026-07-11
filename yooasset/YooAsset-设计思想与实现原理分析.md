# YooAsset 设计思想与实现原理分析

YooAsset 是一套面向 Unity3D 的商业化资源管理系统，版本 2.3.17，经多款百万 DAU 产品验证。其核心定位是：**将“资源收集 -> 打包构建 -> 版本更新 -> 运行时加载”全链路工程化**，在保证灵活扩展的同时统一管理 AssetBundle 生命周期。

---

## 一、整体架构分层

YooAsset 在代码组织上分为两大阵营，职责清晰：

```
┌─────────────────────────────────────────────────┐
│  Editor (打包构建侧)                              │
│  AssetBundleCollector (收集配置)                  │
│  + BuildSystem (构建管线)                         │
│  + BuildPipeline (Builtin/SBP/EditorSimulate)    │
└─────────────────────────────────────────────────┘
                    │ 产出
                    ▼
┌─────────────────────────────────────────────────┐
│  Runtime (运行时侧)                              │
│  YooAssets (全局入口)                            │
│  -> ResourcePackage (资源包裹)                    │
│    -> PlayModeImpl (运行模式实现)                  │
│      -> IFileSystem (文件系统抽象)                 │
│      -> PackageManifest (资源清单)                 │
│    -> ResourceManager (资源加载/引用计数)           │
│  -> OperationSystem (异步任务调度)                 │
└─────────────────────────────────────────────────┘
```

---

## 二、核心设计思想

### 1. 以“资源清单(Manifest)”为中心的版本管理

YooAsset 最核心的设计是**资源清单驱动**。整个系统围绕 `PackageManifest` 运转：

- 构建阶段生成清单（记录每个资源的地址、所在 Bundle、依赖、标签、CRC/Hash）
- 运行时先获取版本号 -> 下载/加载清单 -> 以清单为唯一事实来源进行加载、下载、校验

这使得“热更新”被简化为“换一份清单 + 下载差异 Bundle”，版本比对、增量下载、缓存校验全部有据可依。CHANGELOG 中多次提到的 CRC 字段类型优化（字符串->整型）、可寻址地址替代资源路径以节省内存，都是围绕清单体积和内存做的优化。

### 2. 收集器规则化（Collector + Rule 接口族）

编辑器侧的 `AssetBundleCollector` 体系采用**配置 + 策略接口分离**的设计。收集器有三种类型 `ECollectorType`：

- `MainAssetCollector`：主资源，写入清单，可通过代码加载
- `StaticAssetCollector`：参与打包但不写入清单
- `DependAssetCollector`：作为依赖资源，未被引用则不打包

每个收集器通过若干可插拔规则接口决定行为：

- `IPackRule`：决定资源打到哪个 Bundle（`PackRuleResult` 生成 Bundle 名）
- `IAddressRule`：决定可寻址地址
- `IFilterRule`：决定哪些资源被收集（支持按资源类型搜索以加速）
- `IIgnoreRule`：决定哪些资源被忽略
- `IActiveRule`：决定分组是否激活

这是一种典型的**开闭原则**实现：新增打包/寻址策略只需实现接口，无需改动核心代码。`AssetBundleCollectorSettingData` 充当规则注册表，通过类名查找实例。

### 3. 运行模式抽象与文件系统插件化（IFileSystem）

这是 2.2.x 重构后的核心架构突破。运行模式 `EPlayMode` 被抽象为五种：

| 模式 | 用途 | 文件系统组合 |
|------|------|-------------|
| EditorSimulateMode | 编辑器模拟，不打包 | EditorFileSystem |
| OfflinePlayMode | 离线，内置资源 | BuildinFileSystem |
| HostPlayMode | 联机热更 | BuildinFileSystem + CacheFileSystem |
| WebPlayMode | WebGL/小游戏 | WebServerFileSystem + WebRemoteFileSystem |
| CustomPlayMode | 自定义 | 任意组合 |

关键在于 `IFileSystem` 接口将“资源从哪来、怎么下载、怎么加载”彻底抽象：

- `Belong/Exists/NeedDownload/NeedUnpack/NeedImport`：文件归属与状态查询
- `DownloadFileAsync/LoadBundleFile`：下载与加载
- `RequestPackageVersionAsync/LoadPackageManifestAsync`：版本与清单
- `ClearCacheFilesAsync`：缓存清理

通过 `FileSystemParameters` + `SetParameter(name, value)` 的字典式参数注入，YooAsset 可以在不改核心代码的前提下适配微信小游戏、抖音小游戏、支付宝小游戏、Google Play、鸿蒙等特殊平台（见 RuntimeExtension/Mini Game 目录）。这是**策略模式 + 参数化配置**的组合，扩展性极强。

`CustomPlayModeParameters` 更是允许开发者自由组合文件系统列表（最后一个为主文件系统），实现完全自定义的资源来源链路。

### 4. 异步操作统一调度（OperationSystem）

运行时所有耗时操作（初始化、版本请求、清单加载、下载、Bundle加载、资源加载、卸载）都被建模为 `AsyncOperationBase`，由全局 `OperationSystem` 统一调度：

- **统一生命周期**：`InternalStart -> InternalUpdate -> InternalAbort/InternalWaitForAsyncComplete`，状态机为 `None -> Processing -> Succeed/Failed`
- **优先级排序**：实现 `IComparable`，高优先级任务优先执行（支持加载优先级）
- **时间片切片**：`MaxTimeSlice` + `IsBusy` 机制防止单帧异步任务耗时过长卡顿
- **同步等待**：`WaitForAsyncComplete()` + `ExecuteWhileDone()` 支持同步加载（有帧数上限防死循环）
- **子任务树**：`Childs` 列表支持任务嵌套，便于调试器展示
- **Task/Coroutine 双适配**：同时实现 `IEnumerator` 和提供 `Task` 属性，兼容协程与 async/await
- **回调与监听**：`Completed` 事件、`RegisterStartCallback/FinishCallback` 全局监听

这是一个**自研的轻量级异步任务调度框架**，不依赖 Unity Coroutine，避免 `MonoBehaviour` 耦合，且内置调试信息（耗时统计、OperationView）。

### 5. 引用计数与资源生命周期管理

`ResourceManager` 负责实际的 Bundle/Asset 加载与引用计数。从 `ResourcePackage` 的 API 可见：

- 每次加载返回 `HandleBase`（AssetHandle/SceneHandle/SubAssetsHandle/AllAssetsHandle/RawFileHandle）
- 句柄 `Release()` 时递减引用计数
- `UnloadUnusedAssetsAsync` 卸载引用计数为零的资源
- `AutoUnloadBundleWhenUnused` 参数支持引用计数为零时自动释放 Bundle
- `UseWeakReferenceHandle`（实验性）支持弱引用句柄，缓解引用持有导致的内存占用

CHANGELOG 中 “#638 引用计数为零时自动挂起”、“#650 互相依赖资源包无法卸载（YOOASSET_EXPERIMENTAL）”都指向对 Bundle 卸载复杂度的持续优化。

---

## 三、构建管线实现原理

### BuildSystem 核心三件套

```
BuildRunner.Run(List<IBuildTask> pipeline, BuildContext context)
```

- **IBuildTask**：构建任务接口，每个任务实现 `Run(BuildContext)`
- **BuildContext**：上下文容器，通过 `SetContextObject/GetContextObject<T>` 按**类型**存取中间产物（如收集结果、构建参数、报告），实现任务间数据传递且类型安全
- **BuildRunner**：顺序执行 pipeline，异常即中断并返回 `BuildResult`（含失败任务名、错误栈），每个任务独立计时

这是一种经典的**Pipeline + Context 模式**，任务解耦、可重组、可扩展。

### 构建管线变体

从 CHANGELOG 和目录结构可见三种 BuildPipeline：

1. **BuiltinBuildPipeline**：基于 Unity 原生 `BuildPipeline.BuildAssetBundles`
2. **ScriptableBuildPipeline (SBP)**：基于 `com.unity.scriptablebuildpipeline`（依赖 1.21.25），解决图集冗余、支持更细粒度构建参数
3. **EditorSimulateBuildPipeline**：编辑器模拟构建，不真正打 AB，配合依赖数据库（`AssetDependencyDatabase`）大幅降低模拟启动时间

### 关键构建参数演进

从 CHANGELOG 可提炼出构建侧的核心能力：

- `UseAssetDependencyDB`：依赖缓存数据库，收集速度提升 100 倍
- `ReplaceAssetPathWithAddress`：用地址替代路径，降低清单内存
- `SingleReferencedPackAlone`：单独引用的共享资源独立打包 vs 打入引用方
- `EnableSharePackRule`：共享资源打包规则
- `LegacyDependency`：兼容 1.5.x 依赖模式
- `StripUnityVersion`：从 AB 文件头剥离 Unity 版本
- `TrackSpriteAtlasDependencies`：图集依赖追踪

### 收集流程（AssetBundleCollector.GetAllCollectAssets）

```
1. 按 CollectPath（文件夹/单文件）+ IFilterRule 搜索资源
2. 对每个资源：
   - IIgnoreRule 过滤
   - IFilterRule 二次确认
   - IAddressRule 生成地址（仅 MainAssetCollector）
   - IPackRule 生成 Bundle 名（Shader 走独立打包规则）
   - 收集 AssetTags（collector + group 合并）
   - 通过 AssetDependency.GetDependencies 获取依赖列表
3. 检测地址重复
4. 返回 List<CollectAssetInfo>
```

其中 `CollectCommand` 携带 `ECollectFlags` 控制是否忽略 StaticCollector/DependCollector/是否获取依赖，支持不同构建阶段差异化收集。

---

## 四、运行时资源加载链路

以 `ResourcePackage.LoadAssetAsync` 为例：

```
ResourcePackage.LoadAssetAsync(location)
  -> ConvertLocationToAssetInfo (location -> AssetInfo，通过清单映射)
  -> ResourceManager.LoadAssetAsync(assetInfo, priority)
     -> 通过 IBundleQuery(PlayModeImpl) 获取主Bundle + 依赖Bundle
     -> IFileSystem.LoadBundleFile / DownloadFileAsync 按需加载/下载
     -> AssetBundle.LoadAssetAsync
     -> 返回 AssetHandle（引用计数+1）
  -> 句柄 Release() -> 引用计数-1 -> 达零可卸载
```

关键解耦点：`ResourcePackage` 只面向用户 API，`ResourceManager` 管引用计数与 Provider，`PlayModeImpl` 实现模式逻辑并实现 `IBundleQuery` 供 ResourceManager 查询 Bundle 信息，`IFileSystem` 负责具体 IO。分层清晰，职责单一。

---

## 五、热更新与下载机制

- **版本流程**：`RequestPackageVersionAsync` -> `UpdatePackageManifestAsync` -> `CreateResourceDownloader` -> 下载 -> 加载
- **下载器**：`ResourceDownloaderOperation` 支持按全部/按标签/按资源创建，支持 `recursiveDownload`、断点续传、看门狗机制（`DOWNLOAD_WATCH_DOG_TIME`）、失败重试
- **缓存校验**：`EFileVerifyLevel` + CRC/Hash 校验，`FileVerifyMaxConcurrency` 控制并发
- **清理策略**：`EFileClearMode`（ClearAll/ClearUnused/ClearByTags/ClearManifest）+ `EOverwriteInstallClearMode`（覆盖安装清理）
- **服务接口**：`IRemoteServices`（远端地址）、`IDecryptionServices`（解密，含 Fallback 机制）、`IManifestProcessServices/RestoreServices`（清单加解密）、`ICopyLocalFileServices`（本地拷贝）

---

## 六、关键工程亮点

1. **版本宏隔离实验特性**：`YOOASSET_EXPERIMENTAL` / `YOO_ASSET_2_3` 等宏控制实验代码与版本兼容
2. **可编程扩展**：EditorSimulateBuild 支持自定义构建类（`InvokeClassFullName`），构建页面可扩展
3. **调试体系**：AssetBundleDebugger（BundleView/OperationView/AssetView）、AssetBundleReporter、AssetArtScanner
4. **多平台适配**：微信/抖音/支付宝小游戏、鸿蒙、WebGL、Google Play、Steam DLC、UWP、TVOS
5. **性能优化**：依赖数据库加速收集、清单字段瘦身、缓存搜索效率优化（安卓1倍/IOS3倍）、异步系统耗时降低50%、分帧卸载

---

## 七、总结

YooAsset 的设计哲学可概括为：**以资源清单为数据中枢，以接口抽象为扩展手段，以异步任务调度为执行引擎，以引用计数为生命周期准绳**。

它没有发明新的资源格式，而是把 Unity AssetBundle 体系的碎片化能力（收集、打包、版本、下载、加载、卸载、校验、加密、多平台）**工程化、流程化、可配置化**，并通过 `IFileSystem` + `CustomPlayMode` 留足了特殊平台和定制需求的扩展口。其代码结构体现了成熟的商业引擎模块设计：核心稳定、边缘可插拔、调试可观测、性能可调优。

**适用场景**：需要热更新、多平台发布（尤其小游戏）、资源量大的商业化 Unity 项目。学习价值在于：Pipeline 模式、异步任务调度、引用计数管理、文件系统抽象、规则接口体系等工程模式的实战范本。