# uxs -> Android APK

Electron 应用换壳为 Capacitor WebView 工程，由 GitHub Actions 完成解包、构建与出包。

## 用法
1. 仓库根目录已包含 `uxs-2.5.10-win-x64.exe`（原样，勿改名）。
2. push 到 GitHub，或 Actions -> build-apk -> Run workflow。
3. 绿勾后在 run 页面底部 Artifacts 下载 `uxs-debug-apk`，解出 `app-debug.apk`。
4. 手机允许"未知来源"后直接安装。

## 已知边界
- 依赖 asar 内存在 index.html；若日志报 `no app.asar`，说明 exe 是引导器，真实载荷需运行时落盘。
- Electron 的 preload/IPC/本地文件能力在 WebView 中不存在，界面可渲染但相关按钮会失效。