---
name: music-app-platform
description: music_app 平台架构与运行时红线：AVPlayer 状态机、AVSession 元数据、API 24 移除项与导入坑、V2 状态管理、真机渲染大坑、在线源与 SWR 缓存。触发：改播放内核、媒体会话、在线源、状态管理或排查真机渲染不更新/白屏。
---

# music_app 平台架构与运行时

## 平台基线

- 零第三方运行时依赖（仅 devDependencies `@ohos/hypium` 测试框架），全部使用系统能力。
- `compatibleSdkVersion`/`targetSdkVersion` 与 `modelVersion` 以 `build-profile.json5`、`hvigor-config.json5` 为准（现取（在仓库根执行）：`grep -nE 'SdkVersion|modelVersion' music_app/build-profile.json5 music_app/hvigor/hvigor-config.json5`）；本机 SDK 版本用 `ls /Applications/DevEco-Studio.app/Contents/sdk` 现查；bundleName `com.lsyb.musicplayer`（自动签名由华为账号绑定前缀决定）。
- **`module.json5` 必须含 `"pages": "$profile:main_pages"`**：缺失时构建不报错，但编译产物 module.json 无路由表，运行时 `loadContent` 返回 401 白屏。
- **脚本/agent 环境调用构建工具链必须补全 env**：受限进程若缺少 `HOME` 或标准系统目录，`sed`/`dirname` 等会 ENOENT，表象是 ohpm/hvigorw 莫名 exit 126/127；调用前核对 `HOME`、`PATH`、`JAVA_HOME`、`DEVECO_SDK_HOME`。`PATH` 至少包含 `<DevEco node bin>:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin`，DevEco 路径用 `ls -d /Applications/DevEco-Studio*.app` 现查，node 用 `command -v node` 核对。

## 媒体内核：AVPlayer / AVSession / API 24

- 播放内核 `AVPlayer`（每次切歌重建实例，靠代际号 `generation` 废弃旧实例回调）：
  - **状态迁移是异步事件**——`url` 赋值后须在 `on('stateChange')` 收到 `initialized` 才能调 `prepare()`，收到 `prepared` 才能调 `play()`；同步连调会 5400102。
  - 本地文件用 `player.url = 'fd://<fd>'`（`fs.openSync` 的 fd，播放期间保持打开，release 时关闭）；`file://` 路径不支持；**在线曲目 `player.url` 直接赋 http(s) 流地址**（`fileName` 以 http 开头即网络分支，`module.json5` 需声明 `ohos.permission.INTERNET`，网络请求用 `@ohos.net.http`）。
- 媒体会话 `@ohos.multimedia.avsession`：**命令监听必须逐个注册**（`on('play')`/`on('pause')`…，无统一 `'command'` 事件）；`PlaybackPosition` 字段为 `elapsedTime`+`updateTime`；**AVMetadata 可选字段必须整键省略**（真机 API 24 实测：键存在但值为 `undefined` 时系统 NAPI 按「键存在即校验类型」拒绝整条元数据，`setAVMetadata` 返回 401——元数据缺失则进不了系统有效会话列表，实况窗不显示、耳机按键路由到其他应用，`SessionController.updateMetadata` 已按此构造）；播放失败路径须回写会话暂停态，长驻任务在系统焦点打断后会被自行取消、每次 `playing` 都要实际重新申请（不能信内存标志）。
- API 24 已移除 `READ_MEDIA_AUDIO` 权限、`AVMetadataHelper`、`fileAccess`：本地音乐只能走 `AudioViewPicker` 导入（选项字段为 `maxSelectNumber`，非 maxNumber）；mp3 元数据由 `library/Id3Parser.ets` 自解析（ID3v2.3/2.4）；时长由 AVPlayer prepared 后回填。
- **导入 URI 两坑（已在 MusicLibrary 防御）**：① AudioViewPicker 对 Download 等目录返回 percent-encoded URI（`file://docs/.../%E5%91%A8...mp3`），`fs.statSync` 可读而 `fs.copyFile` 按字面解析报 13900002——须 decodeURIComponent 双形态尝试；② `fs.copyFile` 对 `file://docs/` 来源整体不支持（stat 可过、copy 恒 ENOENT），回退 `openSync`+分块 read/write 拷贝；导入 toast 按 added/dup/failed 分类提示，added=0 不再误报「已在曲库」。

## 音乐可视化

- 平台无音频频谱 API（已查证 API 24），频段能量由 `common/VisualizerCore.ets` 纯函数合成（种子=曲目 id FNV-1a、多频正弦+beat 包络，LocalUnit 可测）。播放页为 **shader 管线**：XComponent(SURFACE, libraryname=entry) + `entry/src/main/cpp`（libentry.so, EGL/GLES3, 零第三方依赖）——vertex 仅画全屏三角形，fragment shader 逐像素解算全部视觉（运算量只与像素数相关、与形态复杂度无关）。GLSL 源码规范、场景注册、性能架构、帧驱动与真机踩坑见 skill `music-app-shader-pipeline`。

## UI 状态管理（V2）与真机渲染红线

- 状态管理统一 V2 体系：`@ObservedV2`/`@Trace`（PlayerController）+ `@ComponentV2`/`@Param`/`@Local`；modelVersion 6.0.2 起 V2 组件**普通成员禁止父组件初始化**（回调用 `@Event`、入参用 `@Param`）；对象字面量必须对应 interface/class，回调集合用具名类实现；`@Trace` 数组元素字段变化不触发 UI，需整体替换数组引用。
- **真机 V2 渲染依赖大坑（Mate 60 Pro/API24 实测）**：全局单例 `appStore.player`（@ObservedV2）的 @Trace/@Computed 对 **if 分支条件与属性插值（fontColor/visibility 等）均不触发 UI 更新**，仅 Text 内容插值存活——表现为切歌后 mini bar 不出现、当前行高亮/EQ 不刷新、播放页歌名不跟随。**对策（现行架构）**：PlayerController 提供 `addStateListener/removeStateListener` 多播订阅（切歌/启停时 `notifyState()`），页面在 aboutToAppear 订阅并维护 **@Local 镜像**（Index 的 `mini: MiniInfo`、PlayerPage 的 `song`/`isPlaying`）驱动渲染；列表当前行高亮靠回调里 `songSource.reload` 强制重建 LazyForEach 项。**不要**在渲染层直接依赖 player 的响应式状态（进度时间等 Text 插值除外）。

## 设计实现

播放页、手势、视觉和主题约定不放在 skill；设计事实以当前 Figma 稿为准，项目实现细则见 `music_app/docs/ui-conventions.md`。

## 在线源与缓存（细则见 references/online-source.md）

- 首页一级签「在线」，`OnlineSource.fetchSongs(q)` 拉取 `/songs`（解析纯函数在 `source/OnlineApi.ets`，可 LocalUnit 单测）；在线搜索由 Index 防抖 600ms 触发，列表即服务端返回不做本地二次过滤；本地曲库时长由服务端解析容器元数据返回（durationMs），客户端 prepared 后仍会校准。
- SWR 缓存（内存按查询词键控 + 默认视图持久化、TTL 10 分钟、强制刷新路径）、`/providers` 登录态与 VIP 标注、播放失败熔断、收藏/最近跨源融合与收藏钉住缓存，见 references/online-source.md。
