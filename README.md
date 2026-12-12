# QWMediaPlayer

基于 Qt 6 + libVLC 的 Windows 桌面视频播放器。无边框窗口、视频区悬浮控制层、播放列表、迷你模式，界面与交互参考 QQ 影音。

<p align="center">
  <img src="screenshots/main.png" width="46%" alt="主界面" />
  <img src="screenshots/playing.png" width="46%" alt="播放画面" />
</p>

## 功能

- 无边框自定义窗口：标题栏拖动、8 方向边缘缩放、Aero Snap、双击最大化
- 视频区悬浮控制层：鼠标移入显示按钮、移出隐藏，双击画面全屏
- 进度条：拖动跳转、点击槽身按比例跳转、淡入淡出
- 播放列表：添加文件/文件夹、双击切播、右键移除、去重
- 播放控制：播放/暂停、停止、上一个/下一个、顺序播放、音量与静音
- 窗口置顶、迷你模式、记住上次打开目录（QSettings 写注册表）

## 技术栈

- 语言：C++17
- GUI：Qt ≥ 6.8，MSVC 2022 套件（msvc2022_64 或更新）
- 播放内核：libVLC 3.0.x
- 工程：CMake ≥ 3.21 + Visual Studio 2022/2026
- 样式：QSS 集中管理（qss.h）

## 构建

### 环境要求

- Windows 10/11（无边框 DWM、窗口消息、libVLC hwnd 绑定均为 Win32 专有 API）
- Visual Studio 2022/2026，MSVC 2022 工具集或更新
- Qt ≥ 6.8，msvc2022_64 或更新套件
- CMake ≥ 3.21
- libVLC 3.0.x（二进制随本机获取，不进仓库）

构建预设通过环境变量 `QT_ROOT` 定位 Qt：在 Windows **用户级环境变量**中设置，值为 Qt 套件根目录，例如 `D:\...\6.8.3\msvc2022_64`。

### 1. 获取 libVLC

从 [VLC 官网](https://www.videolan.org/vlc/) 下载 Windows 64 位版（3.0.x 系列均可）。取出以下内容，放到源码目录 `QWMediaPlayer/vlc-win64/`：

```
vlc-win64/
├─ sdk/            # include 与 lib，编译用
├─ plugins/        # 运行时插件目录
├─ libvlc.dll      # 运行时
└─ libvlccore.dll  # 运行时
```

> 从 VLC 安装目录复制时，`sdk` 在安装目录下，`plugins` 和两个 dll 直接复制即可。

### 2. 编译

用 Visual Studio **打开文件夹**（Open Folder）选择仓库根目录：

1. 配置预设选 `VS 多配置 x64`（vs-x64）
2. 构建预设选 `VS x64 Debug` 或 `VS x64 Release`
3. 生成，产物位于 `out/build/vs-x64/<Debug|Release>/`

生成后事件自动把 `libvlc.dll`、`libvlccore.dll`、`plugins` 复制到输出目录。

命令行等价方式：

```powershell
cmake --preset vs-x64
cmake --build --preset vs-x64-debug    # 或 vs-x64-release
```

## 打包发布

Release 构建后，在输出目录下用 Qt 自带的 windeployqt 收集 Qt 依赖：

```powershell
"$env:QT_ROOT\bin\windeployqt.exe" --release --compiler-runtime QWMediaPlayer.exe
```

VLC 运行时已由生成后事件复制到输出目录，打包时带上 `plugins` 目录。目标机器缺 MSVC 运行库时，将 `MSVCP140.dll`、`VCRUNTIME140.dll`、`VCRUNTIME140_1.dll` 放到 exe 旁即可。

## 项目结构

```
QWMediaPlayer-dev/
├─ CMakeLists.txt              # CMake 构建脚本
├─ CMakePresets.json           # 配置/构建预设
├─ screenshots/                # 文档截图
└─ QWMediaPlayer/              # 源码目录
   ├─ main.cpp                 # 入口
   ├─ MainWidget.h/.cpp        # 主窗口：模块组装与信号接线
   ├─ CFrameLessWidgetBase.*   # 无边框窗口基类（边缘缩放/光标）
   ├─ CTitleBar.*              # 自定义标题栏
   ├─ VideoWidget.*            # 视频区容器
   ├─ CVideoWidgetTopWidget.*  # 画面悬浮层
   ├─ CTimeSlider.*            # 时间进度条
   ├─ CBottomCtrlBar.*        # 底部控制栏
   ├─ CPlayButtonGroupWidget.* # 播放按钮组
   ├─ COpenFileButton.*        # 打开文件胶囊按钮
   ├─ CVolumeButton.*          # 音量按钮
   ├─ CVolumeSliderDialog.*    # 音量滑块弹窗
   ├─ CRightPlayListWidget.*    # 右侧播放列表
   ├─ CVlcPlayer.h/.cpp        # libVLC 封装：C 接口转 Qt 信号
   ├─ AppConfig.h              # 配置常量
   ├─ qss.h                    # 全局 QSS
   ├─ QWMediaPlayer.qrc        # 资源文件（图标）
   ├─ resources/               # SVG 图标
   └─ vlc-win64/               # libVLC SDK 与运行时（需自行获取）
```

## 架构

```mermaid
graph TD
    Main[MainWidget 主窗口/协调者]
    Main --> Title[CTitleBar 标题栏]
    Main --> Video[VideoWidget 视频区]
    Main --> Bottom[CBottomCtrlBar 底部控制栏]
    Main --> PlayList[CRightPlayListWidget 播放列表]
    Video --> Top[CVideoWidgetTopWidget 悬浮层]
    Video --> Slider[CTimeSlider 进度条]
    Video --> OpenBtn[COpenFileButton 打开按钮]
    Bottom --> PlayGroup[CPlayButtonGroupWidget 播放按钮组]
    PlayGroup --> VolBtn[CVolumeButton 音量按钮]
    VolBtn --> VolDlg[CVolumeSliderDialog 音量弹窗]
    Main --> Base[CFrameLessWidgetBase 无边框基类]
    Main --> Player[CVlcPlayer 内核封装]
    Player --> VLC[libvlc]
```

界面控件不直接调用 libVLC：控件发信号给 CVlcPlayer，由它调用 C 接口；libVLC 的事件回调在后台线程，经 Qt 信号（QueuedConnection）切回主线程再更新界面。libvlc 头文件只在 .cpp 中包含，界面层不感知 libVLC。

## 许可证

- libVLC：[LGPL-2.1](https://www.videolan.org/legal.html)，动态链接使用，未修改其源码
- 本项目：MIT License
