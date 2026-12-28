# TGX 媒体管家

**Telegram X 已下载媒体 · 本机管理**

一个 Android 原生、界面精致的媒体管理工具：实时查看 Telegram X 已下载的视频、照片和文件，逐个或长按滑动多选，预览后再决定删除；默认先移入可还原的应用回收站。支持四套主题、相册自定义壁纸、毛玻璃效果和完整设置。

[**下载最新版 v2.1.2**](https://github.com/nsnjs64494/TGX-Media-Manager/releases/latest) · [问题反馈](https://github.com/nsnjs64494/TGX-Media-Manager/issues)

![TGX 媒体管家界面预览（仅使用合成示例文件）](docs/ui-preview.png)

## 特性

- **实时读取**：前台时按设置的间隔自动刷新，也支持手动刷新。仅显示 Telegram X 下载目录中的可见媒体，排除 `.nomedia`、点文件、内部缓存和 `mtproto` 内部存储。
- **逐项或批量删除**：点卡片选择；长按后拖动可连续多选，手指停在网格底部或顶部附近会自动滚动并继续勾选。松手只是选好了，可随时取消。
- **先预览，再决定**
  - 视频使用应用内 `TextureView` 渲染真实画面，支持暂停、拖动进度、左右滑动切换；页面停稳后才开始下一条，离开前台时释放音频焦点并暂停。
  - 照片可双击放大、拖动查看细节，平移边界按实际显示比例计算。
  - 文件可查看类型、大小、修改时间等详情。
- **删除安全**
  - 删除前展示选中文件数量、类别和大小，并再次确认。
  - 默认推荐「先移到应用回收站」，可逐项还原、全部还原；清空或永久删除对应副本后才释放存储。
  - 确认框打开后如果文件被重新下载或替换，会取消删除并提示刷新，不误删新文件。
  - 还原时先上传到同目录的独立临时文件，再用不覆盖方式提交；原位置已有新文件时保留双方。
- **主题与个性化**：极光夜航、薄荷清晨、樱雾微光、曜石黑四套主题；可从系统照片选择器挑选壁纸，图片仅复制到应用私有主题目录，不改原图。模糊度、壁纸不透明度、毛玻璃卡片浓度可调。
- **顺滑动效**：底部导航切换和进入新页面有缓冲过渡，可选择关闭。
- **日常设置**：页面动画、实时读取开关与间隔（1.5–10 秒）、三/四列布局、排序、长按滑动振动反馈、删除前二次确认、默认删除方式、回收站保留天数、恢复默认设置。
- **本机处理**：无账号、无云端上传。视频预览服务仅监听 `127.0.0.1` 随机端口，每次启动生成随机访问令牌，仅提供 GET/HEAD。

## 下载与安装

- **系统要求**：Android 8.0 及以上（`minSdk 26`），不需要 Root。
- **必须安装 Shizuku**：Android 11 及以上可用 Shizuku 的「无线调试」启动；旧系统或受限设备可能需要电脑 ADB。请从 [Shizuku 官方仓库](https://github.com/RikkaApps/Shizuku) 获取并按其指南启动。本项目不内置或重新分发 Shizuku 应用。
- **当前版本**：v2.1.2（`versionCode 5`），APK 约 11.1 MB。
- **安装包**：[从 GitHub Releases 下载](https://github.com/nsnjs64494/TGX-Media-Manager/releases/latest)。

### 首次使用

1. 安装并启动 Shizuku，确认其显示正在运行。
2. 安装 **TGX 媒体管家** APK 并打开。
3. 按提示开启「所有文件访问权限」，再允许 TGX 使用 Shizuku。两项缺一不可。
4. 授权成功后进入媒体页，会看到实时读取中的已下载视频、照片和文件；未出现可点刷新或「已授权，重新检测」。
5. 点卡片或长按滑动多选，点红色「删除」，核对确认框后选择移入回收站或仅永久删除。
6. 在「回收站」还原或清理；在「设置」调整主题、壁纸、刷新间隔和列数等。

> **提示**：手机重启后，非 Root 设备的 Shizuku 服务通常需要重新启动。不同厂商的省电策略可能终止后台服务，可将 Shizuku / TGX 的后台耗电设为允许。卸载 TGX 会清除应用私有数据；回收站里还有想留的文件时，请先还原。

## 权限与隐私

- `MANAGE_EXTERNAL_STORAGE`：用于访问已授权的本地文件与媒体，以及导入相册壁纸。
- Shizuku 授权：访问受 Android 保护的 Telegram X 已下载目录（通常是 `/storage/emulated/0/Android/data/org.thunderdog.challegram/files`）。读取和操作均在本机完成，不经过外部服务器。
- 仅处理 TGX 下载目录中的视频、照片、文件；删除本机已下载副本不会撤回聊天消息，Telegram X 之后重新打开时可能需要联网重新下载。
- 仅显示选中的内容会被处理；不扫描其他应用数据。调试构建支持通过额外 Intent 指定临时测试根目录，正式发布构建未启用该入口。
- 界面预览和自动化测试仅使用合成示例文件，不包含真实 Telegram 用户媒体。

## 版本记录

### v2.1.2

安全与稳定性修复：

- 删除前复核文件身份（大小、修改时间、inode），防止确认后重新下载的新文件被误删。
- 回收站拷贝校验、索引原子替换、同目录临时文件还原、不覆盖提交、防重复触发与旧扫描保护。
- 视频居中与音频焦点修复；横竖屏按比例显示；前后台暂停/继续；翻页停稳再播放。
- 长弹窗与权限页可滚动、搜索筛选回顶部、回收站缩略图圆角、壁纸加载请求复用并支持双击缩放平移。

### v2.1.1

- 修复视频预览仅有声音、没有画面：使用 `TextureView` 在应用窗口内渲染，并补充播放/暂停、进度条和时间显示。

### v2.1.0

- 合并三次目录扫描为一次本机 Shell 会话。
- 降低缩略图采样与解码压力，移除每张卡片常驻动画与强制离屏渲染，针对真机连续快速滑动进行优化。
- 初始版本已具备逐项/滑动多选、回收站、预览、主题壁纸与设置。

更详细的检查与边界说明见 [v2.1.2 审计记录](docs/bug-audit-2.1.2.md)。

## 从源码构建

需要 JDK 17、Android SDK（`compileSdk 35`）和 Gradle 8.9（项目未提交 Gradle Wrapper）。`app/build.gradle.kts` 使用 Android Gradle Plugin 8.7.3、Kotlin 2.0.21、Jetpack Compose BOM 2024.12.01、Coil 2.7.0 和 Shizuku API 13.1.5。

```bash
gradle assembleRelease
```

产物位于 `app/build/outputs/apk/release/`。仓库不包含签名密钥、Gradle 缓存或构建产物；Release 构建使用本机签名配置，若要发布你自己的版本，请替换为自己的签名密钥。

## 项目结构

```text
app/src/main/java/com/yihua/tgxmanager/
├── MainActivity.kt          # 根界面、导航、权限与确认弹窗
├── MainViewModel.kt         # 状态、筛选排序、删除/还原流程
├── TgxApp.kt                # 应用初始化
├── data/
│   ├── MediaRepository.kt   # Shizuku 目录扫描与身份校验
│   ├── ShizukuBridge.kt     # 本机 Shell/文件桥接
│   ├── TrashRepository.kt   # 回收站索引、还原与清理
│   ├── LocalMediaServer.kt  # 127.0.0.1 令牌保护的预览流服务
│   ├── SettingsStore.kt     # 主题与常规设置
│   ├── WallpaperImporter.kt # 相册壁纸解码、EXIF 方向与保存
│   └── Models.kt
└── ui/
    ├── MediaScreen.kt       # 网格、滑动多选、边缘自动滚动
    ├── Viewer.kt            # 视频/图片/文件预览
    ├── VideoTexturePlayer.kt# MediaPlayer + TextureView
    ├── RecycleScreen.kt     # 回收站
    ├── SettingsScreen.kt    # 设置、主题画廊、壁纸滑块
    ├── Theme.kt             # 配色与玻璃表面
    ├── Components.kt        # 通用卡片、图标、背景
    └── Dialogs.kt           # 确认/结果弹窗
```

## 兼容性与说明

- 当前 APK 主要在 **vivo V2403A / Android 17** 真机上完成安装和功能验证；其他品牌和系统版本未逐一实测。不同 ROM 对无线调试、Shizuku 和后台保活限制不同。
- 本项目是非官方第三方工具，与 Telegram / Telegram X、Shizuku 官方无隶属或合作关系，也未使用其官方标识进行背书。
- 仓库目前未附开源许可证（`LICENSE`）；公开可读不等于授予复制、修改或再分发许可。如需开源，请由仓库所有者补充许可证。
