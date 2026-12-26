# Mac Cleaner 液态玻璃版 v3.0.0

Mac 清理工具，免费下载。简洁大气、磨砂液态玻璃前端，纯 Swift 原生，macOS 13+。

下载最新版：https://github.com/rejre/-MacCleaner/releases/latest


![Mac Cleaner 主界面](screenshots/cleaner-home.jpg)

![Mac Cleaner 扫描结果与应用残留分组](screenshots/cleaner-scan.jpg)

![Mac Cleaner 空间占比](screenshots/cleaner-space.jpg)

## 功能

- 磁盘总览环图（总量 / 已用 / 可用）
- 一键只读扫描：应用残留（主功能）、应用缓存、浏览器缓存、开发缓存
  （Xcode/npm/Homebrew/pip 等）、日志与崩溃报告、旧安装包、备份与大块数据、
  废纸篓、大文件清单、重复文件提示、系统级空间
- 应用残留按已卸载应用分组，覆盖支持文件、偏好设置、缓存、容器、共享容器、
  启动项、日志与窗口状态；在装应用及其扩展组件自动跳过
- 每类大小、风险徽标（安全 / 谨慎 / 手动确认 / 需管理员）、明细与路径、在访达显示
- 勾选清理：安全项默认勾选，谨慎项默认不勾；确认框汇总后才执行
- 删除进废纸篓可恢复（废纸篓类别为永久清空，单独提醒）
- 系统级空间经系统管理员密码框授权后清理，路径白名单写死
- 设置页玻璃透明度滑杆（0 真透明 / 100 最实），实时预览并记住
- 清理前后对比报告 + 历史记录
- 空间占比栏目（图表+进度条）与侧栏清理前/后空间进度条
- 全部选中一键全选；首次打开一页式权限引导（可跳过，基本清理零设置）
- 特权助手：批准一次后系统级清理免输密码（只接受白名单路径）

## 安全红线

- 扫描只读；不删用户文档照片、虚拟机、照片图库、正在运行应用的缓存
- 不碰在装应用的支持目录；不删浏览器 Local Storage（不掉登录）
- 不卸载任何软件包；大文件只列清单默认不删；重复文件只提示

## 安装

双击 DMG，把 MacCleaner 拖进「应用程序」。首次打开如被拦截，右键选「打开」。
建议在系统设置里给它开完全磁盘访问，扫描才完整。

---

## 纯净软件家族

**纯净、无广告、装上就能用。** 这是同一家族的几款软件：不靠广告赚钱，核心功能不强制注册，下载直达，不玩假按钮、不捆绑安装。

- **KlineGo Android 手机版** — A股看盘，纯净、无广告、装上就能用。[免费下载](https://github.com/rejre/KlineGo-Releases/releases/latest) · [介绍文章](https://cnre.ccwu.cc/notes/2026-12-17-asharechart-android/)
- **KlineGo Mac 电脑版** — 大屏看盘，自选与手机云同步。[免费下载](https://github.com/rejre/KlineGo-Mac/releases/latest) · [介绍文章](https://cnre.ccwu.cc/notes/2026-12-22-klinego-mac/)
- **OxFlow**（Mac）— 悬浮玻璃下载面板：粘贴链接、选画质、加入队列，视频站与直链文件都能下，可暂停续传。[免费下载](https://github.com/rejre/OxFlow/releases/latest) · [介绍文章](https://cnre.ccwu.cc/notes/2026-12-22-oxflow-mac-downloader/)

每款软件的详细介绍都在官网选物栏目：[风物志 · 选物](https://cnre.ccwu.cc/picks/)。

## 许可证

专有软件，免费下载，源码不公开。见 LICENSE。
