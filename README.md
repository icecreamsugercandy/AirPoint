# AirPoint · 隔空触控板

打个响指，伸出食指移动光标，轻捏一下完成点击。只需电脑摄像头，无需佩戴设备。

**Free · Offline · Closed source**  
Control your cursor with a webcam. Snap to start, point to move, pinch to click.

## 下载 · Downloads

[查看已发布的版本与附件 · View releases](https://github.com/icecreamsugercandy/AirPoint/releases)

在版本页的 **Assets** 中选择系统对应的安装包。若尚未显示安装包，说明仍在准备发布。

| 平台 | 启动方式 |
|---|---|
| Windows 10/11 x64 | 完整解压，保留 runtime 文件夹，双击 AirPoint.exe |
| macOS 14+ Apple Silicon | 解压后将 AirPoint 拖入应用程序，允许相机和辅助功能权限 |

测试版提示：Windows 版尚未经过实机验证，未做数字签名。Mac 版使用临时签名，未经 Apple 公证。系统可能阻止启动。

## 手势 · Gestures

点击「启动摄像头」，让手和手腕入镜。先在空白文档中试用。**按 Esc 暂停全部操控**，点击「关闭摄像头」停止预览。

| 手势 | 功能 | Action |
|---|---|---|
| 拇指和中指打响指，无需发声 | 开启或暂停该手 | Snap to toggle each hand |
| 伸出食指 | 移动光标 | Point to move |
| 食指和拇指轻捏一次或两次 | 左击或双击 | Pinch to click or double-click |
| 捏住不动一秒 | 右击 | Hold still to right-click |
| 捏住后立即移动，松开放下 | 拖拽 | Pinch and move to drag |
| 双指向上或向下，横放停止 | 上下滚动 | Two fingers to scroll |
| 张掌左右移动 | 横向滚动 | Slide an open palm sideways |
| 拇指内收，四指上移或下移 | 放大或缩小 | Four fingers up or down to zoom |
| 双掌向外分开或向内靠拢 | 放大或缩小 | Spread palms apart or bring them together |
| 三指上推 | 任务视图或调度中心 | Three fingers up for overview |
| 三指左挥或右挥 | 切到右侧或左侧桌面 | Swipe three fingers to switch desktops |

两手分别启用后，单手入镜即可接管，两手同框时右手优先。横滑或缩放后稍停再重复。横向滚动和缩放效果取决于前台应用。

## Quick start

Extract the entire Windows archive and open AirPoint.exe, or move the Mac app to Applications. Allow camera access and, on macOS, Accessibility access. Start the camera and keep your wrist visible. Enable each hand separately. Either hand can work alone. The right hand takes priority when both are visible. Press **Esc** to pause control. Stop the camera to end preview.

Windows is unsigned and untested on Windows hardware. The Mac build is ad hoc signed and not notarized. Your operating system may block launch.

## 隐私与反馈 · Privacy and feedback

视频仅在本机处理，不保存画面，不使用麦克风。欢迎在 [Issues](https://github.com/icecreamsugercandy/AirPoint/issues) 提交系统版本、操作步骤和实际表现。请勿上传敏感画面。

Video stays on your device. No recording or microphone access. AirPoint is free to use and closed source. Third-party components retain their respective licences.
