# WPF WebView2 综合示例项目（经典用法 & 避坑实战）

基于 `.NET 8` + `WPF` + `Microsoft.Web.WebView2` 构建的交互式演示项目，内嵌离线 `WebAssets` 前端资源，无需外网即可运行体验 **6 大经典使用方式** 与 **6 大高频工程坑及其主流解决方案**。

---

## 运行环境要求

- Windows 10 1809+（Build 17763+）或 Windows 11
- .NET 8 Desktop Runtime / SDK
- Microsoft Edge WebView2 Runtime（Evergreen）

```powershell
cd WebView2Demo
dotnet build .\WebView2Demo.sln
dotnet run --project .\Demo\Demo.csproj
```

---

## 一、经典使用方式与适用场景

| 模块 | 核心 API | 典型使用场景 |
| --- | --- | --- |
| **1. 基础导航与安全配置** | `CoreWebView2Environment.CreateAsync`、`EnsureCoreWebView2Async`、`CoreWebView2.Settings`、`NavigateToString` | 内嵌在线帮助文档、报表预览、企业门户、第三方 OAuth 登录页，裁剪右键菜单/F12/缩放 |
| **2. JS ↔ C# 双向通信** | `ExecuteScriptAsync`、`PostWebMessageAsJson` + `WebMessageReceived`、`AddHostObjectToScript` | Hybrid 混合应用（WPF 提供本地文件/硬件/数据库能力，前端负责图表、表单、富文本） |
| **3. 虚拟主机与请求拦截** | `SetVirtualHostNameToFolderMapping`、`AddWebResourceRequestedFilter`、`WebResourceRequested` | 打包离线 Vue/React SPA（解决 `file://` 下 ES Module / Fetch CORS 限制）、无端口本地 API、统一注入认证 Header |
| **4. 新窗口、下载与导出 PDF** | `NewWindowRequested` + `GetDeferral()`、`DownloadStarting`、`CapturePreviewAsync`、`PrintToPdfAsync` | 接管 `target="_blank"` / `window.open`、静默重定向文件下载、HTML 报表导出 PDF 与高清截图 |
| **5. MVVM 解耦封装模式** | Attached Behavior（`WebView2MvvmBehavior`）+ `IWebViewBridge` + `ICommand` | 企业级 MVVM 架构，让 ViewModel 位于 `.NET Standard 2.0` 类库、零 UI 引用、易于单元测试 |
| **6. Cookie/SSO 与多 Profile** | `CoreWebView2.CookieManager`、`CreateCoreWebView2ControllerOptions().ProfileName`、`IsInPrivateModeEnabled` | 客户端与网页单点登录 Cookie 同步、多账号/多店铺同时在线互不串号 |

---

## 二、经典坑复现与最佳/最常用解决方案

| 经典坑 | 根因 | 最佳 / 常用解决方案 |
| --- | --- | --- |
| **坑 1：WPF 空域问题（Airspace）** | 标准 `WebView2` 基于 `HwndHost`（独立 Win32 HWND），永远盖住同窗口 WPF 浮层、遮罩、圆角与旋转动画 | **方案 A（现代首选）**：`WebView2CompositionControl`（DirectComposition + `D3DImage` 合成）<br>**方案 B（经典兼容）**：独立顶层 `Popup` + 监听主窗口移动/缩放/失焦防“飘走”<br>**方案 C（弹窗零依赖）**：弹窗前 `CapturePreviewAsync` 截图占位并隐藏 WebView2 |
| **坑 2：UserDataFolder 权限与初始化竞态** | 默认在 `exe` 同目录创建数据目录，装进 `C:\Program Files\` 无写权限崩溃；同目录传不同 `EnvironmentOptions` 报 `0x8007139F`；XAML 写 `Source` 触发隐式初始化竞态 | 显式指向 `%LocalAppData%\<App>\UserData`；全进程用 `Lazy<Task<CoreWebView2Environment>>` 单例复用；严禁在 XAML 直接写 `Source`，统一先 `EnsureCoreWebView2Async(env)` 再 `Navigate()` |
| **坑 3：TabControl 切换重置与进程泄漏** | WPF `TabControl` + `ContentTemplate` 切 Tab 会卸载旧视觉树导致页面刷新、草稿丢失；不 `Dispose()` 导致 `msedgewebview2.exe` 残留 | 使用保活容器（保留视觉树并用 `Visibility` 切换）+ 后台 Tab 调用 `TrySuspendAsync()` 释放 CPU/内存，切回 `Resume()`；关闭页面时先解绑事件再 `Dispose()` |
| **坑 4：暗色白屏、UI 线程死锁、快捷键被吞** | `DefaultBackgroundColor` 默认纯白；事件回调中写 `.Result`/`.Wait()` 阻塞 UI 线程死锁；浏览器焦点吞掉 `Ctrl+K`/`Esc`/`F5` | 设置 `DefaultBackgroundColor` 与深色背景一致（或 `Transparent`）；全链路 `async/await` + `Dispatcher.InvokeAsync`；在 `WebView2.PreviewKeyDown` 拦截快捷键并设 `e.Handled = true` |
| **坑 5：Runtime 缺失与渲染进程崩溃死白** | 精简系统/旧系统未装 Runtime；前端 OOM 崩溃后界面卡死空白 | 启动前用 `GetAvailableBrowserVersionString()` 自检并区分 Evergreen / Fixed Version 分发策略；监听 `ProcessFailed`，渲染进程崩溃自动重载、主进程崩溃重建控件 |
| **坑 6：文件拖拽覆盖页面 & 拿不到真实路径** | 默认拖入本地文件会直接导航打开并冲掉业务页；浏览器沙箱隐藏了 JS `File` 对象的 `C:\` 绝对路径 | 仅禁拖入设 `AllowExternalDrop = false`；需接收文件并拿真实路径时，前端 `preventDefault()` + `window.chrome.webview.postMessageWithAdditionalObjects(..., files)`，C# 端读取 `e.AdditionalObjects` 中的 `CoreWebView2File.Path` |

### WPF 空域三种主流方案取舍对比

对应示例中 `Demo\Views\Pitfalls\AirspacePitfallView.xaml.cs` 与 `Demo\Controls\AirspacePopupHelper.cs` 演示的 3 种解法：

| 对比维度 | 方案 A：`WebView2CompositionControl` | 方案 B：窗口跟随 `Popup` 浮层 | 方案 C：`CapturePreviewAsync` 截图占位 |
| --- | --- | --- | --- |
| **实现原理** | 放弃 `HwndHost`，改用 DirectComposition + `Windows.Graphics.Capture` 把网页合成进 WPF `D3DImage` | 保留标准 `WebView2`，用独立顶层 HWND 的 `Popup` 盖在网页上方 | 打开弹窗前截取网页画面贴到 `<Image>` 并隐藏 `WebView2`，关闭弹窗后恢复 |
| **视觉与交互能力** | **最强**：完美支持半透明遮罩、圆角裁剪、旋转/缩放动画、任意 WPF 浮层与网页同时交互 | **中等**：浮层可半透明，但网页本身仍无法圆角裁剪或做 WPF 动画 | **受限**：弹窗期间网页画面静态冻结（适合模态遮罩/抽屉，不适合常驻悬浮条） |
| **性能与资源开销** | 略高：多一层 GPU 纹理拷贝与合成，高刷视频/高频重绘场景 GPU 占用高于标准控件 | **极低**：网页仍是原生 `HwndHost` 零拷贝渲染 | **极低**：平时零开销，仅打开弹窗瞬间有一次异步截图 |
| **系统与框架门槛** | 需 Windows 10 1809+（Build 17763+），`.NET 8` 需 `net8.0-windows10.0.17763.0`+，`.NET Framework` 需 `Microsoft.Windows.SDK.Contracts` | **无门槛**：Win7 / `.NET Framework 4.6.2+` / 纯 `net8.0-windows` 全兼容 | **无门槛**：Win7 / `.NET Framework 4.6.2+` / 纯 `net8.0-windows` 全兼容 |
| **隐藏坑 / 维护成本** | 部分老旧显卡/远程桌面（RDP）或输入法候选框定位需实测验证 | 需处理“窗口拖动/缩放时 Popup 飘走”和“切到别的软件时 Popup 仍置顶”的二次坑 | 弹窗期间网页无法滚动或实时播放动画；截图瞬间若窗口正在缩放需注意宽高对齐 |

**选型建议：**
- **仅面向 Win10/Win11，且需要常驻悬浮菜单、Toast、圆角卡片或 WPF 动效**：优先选 **方案 A（`WebView2CompositionControl`）**，彻底根治空域。
- **只需解决“WPF 模态弹窗 / 确认框 / 全屏抽屉被 WebView2 遮挡”**：首选 **方案 C（截图占位替换法）**，代码少、无兼容门槛、无 Popup 置顶副作用。
- **需在低版本系统或纯 `net8.0-windows` 上叠加“非模态悬浮工具条 / 下拉菜单”，且要求背后网页继续动态播放**：选 **方案 B（窗口跟随 `Popup`）**，并务必做好 `LocationChanged` / `SizeChanged` / `Deactivated` 同步。

---

## 三、跨框架（.NET 8 / .NET Framework 4.7.2 / .NET Standard 2.0）说明

- **为什么本项目使用 `net8.0-windows10.0.17763.0`？**
  复现空域问题及使用 `Popup` / 截图占位方案在纯 `net8.0-windows` 下即可运行；但微软官方的 `WebView2CompositionControl` 内部调用了 WinRT 合成接口（`Microsoft.Windows.SDK.NET` + `WinRT.Runtime`），需要将项目目标 OS 版本设为 `10.0.17763.0`（Windows 10 1809）及以上才能在运行时正常加载。
- **`.NET Framework 4.7.2` 如何适配？**
  标准 `WebView2` 及 `Popup`/截图占位方案直接安装 `Microsoft.Web.WebView2` 即可；如需使用 `WebView2CompositionControl`，额外安装 NuGet 包 `Microsoft.Windows.SDK.Contracts` 并在 Win10 1809+ 上运行即可。
- **`.NET Standard 2.0` 如何适配？**
  `.NET Standard 2.0` 不包含 WPF UI 层，不能直接承载 WebView2 控件。请参考本项目的 `Demo\Mvvm` 模块：将 ViewModel 与 `IWebViewBridge` 抽象接口放在 `.NET Standard 2.0` 类库中，由上层 WPF 启动工程提供 `WebView2MvvmBehavior` 实现。
