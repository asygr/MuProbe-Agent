# Changelog

All notable changes to **MuProbe Agent** are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/).

---

## [1.0.6] - 2026-12-30

**MuProbe Agent v1.0.6** 重磅推出 **JADX + IDA 级原生反编译工作台**、**抓包重放前置加密与签名 Hook 引擎**、**DeepSeek Harness 桌面版（`0.2.x` & `0.4.x`）全栈适配**，并彻底重写**三端自动更新热替换引擎**以根治 Windows 中文路径/跨盘符更新失败与重启异常问题。

### 新增功能
- **JADX + IDA 级 APK / IPA / SO / Mach-O 反编译工作台**：全面升级原生反编译体验，支持直接拖入本地 APK / IPA / `.so` / Mach-O 文件打开与 APK `.so` 列表双击直入；完整对齐 IDA / JADX 核心交互与快捷键：`X` 弹窗交叉引用跳转直达调用行并补齐 Mach-O `__cfstring` 字符串间接引用、`N` 在光标处精准重命名且保留完整交叉引用、`/` 添加注释、`Tab` / `Space` 快速切换伪 C / 汇编 / CFG 流程图、支持标签页右键批量关闭并屏蔽中文输入法下的快捷键误触。
- **抓包重放前置加密与签名 Hook 引擎**：支持为抓包改包与重放请求配置前置 JS / Python 加密与签名脚本，自动在发包前完成参数加密、签名计算与 Header / Body 动态改写，并支持从反编译视图一键联动新建签名 Hook。
- **DeepSeek Harness (`DSH`) 桌面版（`0.2.x` & `0.4.x`）全链路支持**：三端自动发现官方 `DeepSeek Harness` 桌面客户端及其内置 CLI 运行时（未单独安装 CLI 也可直接使用）；同步写入并无损还原 `profiles/{headless,web,desktop}/cordis.patch.yml` 与 `0.4.0+` 顶层 `$DSH_HOME/cordis.patch.yml`，同步 `MCP` 挂载、模型列表与 `.credentials.yaml` 凭证；修复尝试以 `desktop` Profile 启动 Web UI 报错的问题，并强制保持 Unix 凭据文件 `0600` 权限，彻底消除 DSH `0.4.0+` 启动权限校验失败。

### 问题修复
- **重写三端自动更新热替换引擎（根治 Windows 中文路径/跨盘符自动更新失败）**：Windows 废弃 GBK 编码易乱码卡死的 `.cmd` 批处理，改为脱离父进程的 **UTF-8-BOM 纯 `.NET` PowerShell 热替换脚本**，原生兼容任意中文用户名、中文/空格/括号安装目录与跨盘符（如 `C:` → `D:`）覆盖；替换前自动清理目录内残留辅助进程（如 `adb.exe` / `muproxy-core.exe`），带 30 次重试上限与自动回滚，若遇权限或安全软件拦截将弹出明确提示并自动用资源管理器定位已下载的新版本。
- **macOS / Linux 自动更新加固与缓存可见性提升**：macOS 新增 Gatekeeper **App Translocation** 只读路径检测（自动安装至 `/Applications/MuProbeAgent.app`）并跳过 `__MACOSX` 干扰目录；Linux 升级为同目录原子替换并优先匹配顶层主程序；三端更新进度条新增「更新目录」一键直达与缓存路径展示，全程落盘 `~/.muscrcpy/updates/apply_update.log` 并在更新成功后自动清理旧缓存。

---

## [1.0.5] - 2026-12-29

**MuProbe Agent v1.0.5** 重点落地社区反馈高频需求：**统一 Android / 模拟器 / 越狱 iOS 与电脑端多版本及魔改 Frida 自定义路径管理**、**主流桌面模拟器自动发现与代理/系统 CA 适配**、**App 冷启动全量录包与有序请求链一键送 AI**，并修复抓包过滤空串导致的 `0/N` 显示异常。

### 新增功能
- **统一 Android / 模拟器 / 越狱 iOS + 电脑端多版本/魔改 Frida 路径管理（`⌘⌥F` / `Ctrl+Alt+F`）**：全面打通 Android 真机、桌面模拟器、越狱 iOS 与电脑端的 Frida 管理；支持按设备保存多个官方或魔改（Florida / StrongR / 改名二进制）自定义路径预设（`存为常用` / 一键删除），点选预设即可自动停止旧进程并「切换并重启」新路径；Android / 模拟器自动探测 Root 方式（`Direct Root` / `su -c` / `su 0` / `adb root`）并自动配置 `adb forward` 映射；设备管理页 Android 卡片与列表新增 `Frida` 快捷入口。
- **主流 Android 模拟器自动发现、代理绑定与系统 CA 注入**：自动探测并接入 MuMu 12/Pro/6（`16384`/`16416`/`16448`/`7555`）、雷电（`5555`/`5557`/`emulator-*`）、夜神（`62001`/`62025`）、逍遥（`21503`）、BlueStacks、Genymotion 与 Android AVD；模拟器代理优先走 `adb reverse`（失败自动探测 `10.0.2.2` / 局域网回退）避免 NAT 丢包；系统 CA 注入兼容 `Direct Root` / `su -c` / `su 0` / `adb root` 及 `/system` 可写重挂载与 Android 14+ APEX tmpfs。
- **App 冷启动全量录包与有序请求链一键送 AI**：抓包工具栏新增「冷启动录包」、「多选」（支持 `⌘/Ctrl + 点击`）与「全量/已选链条送 AI」；支持选择在线真机/模拟器与目标包名自动强杀并冷启动 App、实时展示录制计数条、一键「停止并按序送 AI」，按时间正序自动打包 `Step 1 → Step N` 的关键鉴权头、`Set-Cookie` 与请求/响应体预览，辅助 AI 串联分析多步登录与签名依赖链路。

### 问题修复
- **修复抓包 `0/N` 幽灵过滤问题**：在 SQLite 读写层与前端状态同步层对 `traffic_method_filter` 实施自动规范化自愈，历史/云同步残留空串自动修正为 `"ALL"` 并持久化；点击「清空所有筛选条件」同步重置并落库；空列表状态清晰展示当前生效的过滤条件。
- **优化模拟器 `adb reverse` 归属与冷启动录包稳定性**：多台 Android 设备同时在线时，来自环回 `adb reverse` 的 `okhttp` / `Dalvik` API 流量准确归属到在线的本地模拟器/USB 设备，不再拆分到通用 `Android`；冷启动录包启动时自动切回实时会话、清理残留筛选并直接从原始实时流统计报文。

---

## [1.0.4] - 2026-12-29

**MuProbe Agent v1.0.4** 带来全新 **Workbench V2 多标签协同工作台**、**iOS 工具箱（越狱适配、IPA 签名与 RootHide 插件转装）**、**iOS 4 层魔改 Frida 兼容**，并全面完成 **15 款 AI CLI 全协议中转路由、模型发现、SSE 自动收流与无损回切** 三端深度打磨。

### 新增功能
- **Workbench V2 多标签协同工作台**：全新多标签编辑组与伴随停靠（Companion Dock）布局，支持 AI 助手与内置浏览器、设备管理、抓包工作台同屏并行协作；新增标签固定（Pin）、`⌘K / Ctrl+K` 全局命令面板、逆向场景预设、底部辅助面板与防挤压宽度自适应，并优化侧栏导航顺序。
- **全新 iOS 工具箱与 RootHide 插件转装**：整合 USB 真机越狱检测与可更新越狱方案矩阵（覆盖 iPhone 6 起多代机型及 iPad M2），支持本地 IPA 签名安装、可断点续接的越狱与 OpenSSH 引导（含 Sileo OpenSSH 二维码快捷安装），以及 RootHide 环境下 Rootless `.deb` 插件自动识别与流式日志一键转装。
- **DeepSeek Harness 本机 Profile 扫描与内置 Web UI 联动**：自动扫描 `$DSH_HOME/profiles/` 下的本机 Profile（保留自定义插件与规则），支持在 Chat 中按需继承并在内置浏览器中联动原生 `dsh web` 界面。
- **iOS 4 层魔改 Frida 兼容与内置浏览器 Cookie 管理**：支持探测与拉起魔改/改名 `frida-server` 以及自定义宿主机 Frida 路径；内置浏览器新增完整 Cookie 管理器与会话持久化；抓包列表新增正序/倒序切换（默认正序）。

### 性能优化与问题修复
- **全量 AI CLI 中转协议对齐与四协议 SSE 自动收流**：对齐 Antigravity CLI (`~/.gemini/config/config.json`)、DeepSeek Harness、Grok、Cline 等 15 款 CLI 的配置路径、模型动态发现与专属定制面板；MuRouter 新增 OpenAI Chat / Anthropic Messages / OpenAI Responses / Gemini SSE 四协议流终态自动收流检测，并自动兼容仅纯文本数组消息结构，彻底解决部分中转站长连接挂起、转圈与无输出问题；关闭接管时完整无损还原宿主机原配置。
- **更新器多路加速与后台任务支持**：客户端与 CLI 更新全面支持后台静默下载（关闭页面不中断），更新包下载采用并发分片加速；启动阶段自动预初始化 CLI 检测状态；修复部分场景下开启本机代理后网络不通的问题。

---

## [1.0.3] - 2026-12-28

**MuProbe Agent v1.0.3** 全面升级**多端一比一加密云同步与冲突决策中心**、**AI 供应源全池统一调度与官方账号额度监控**、**可扩展自定义 CLI 插件体系**，并彻底根治 Windows 启动卡顿、多轮对话记忆及多款 CLI 隔离兼容性问题。

### 新增功能
- **多端一比一加密云同步与冲突决策中心**：云同步升级为精确 1:1 镜像模式（新增、编辑与删除均跨端精准同步，零复活）；多端配置出现分歧时不再私自覆盖，自动弹出可视化冲突决策弹窗，支持「以云端为准 / 以本机为准 / 合并双端保留全部 Key / 暂不同步并保留本机独立配置」四档选择，执行覆盖或合并前均自动备份原配置至 `~/.muscrcpy/sync_backups/`。
- **AI 供应源一池供全机与官方账号实时额度**：单一供应源/中转站可跨全部本机 CLI 与桌面端统一分配，自动选择原生直连或协议兼容桥接；正式接入 Antigravity CLI (`agy`) 并完善 DeepSeek Harness (`dsh`) 中转/官方双模式；官方登录账号（Antigravity / DeepSeek Harness / WorkBuddy）实时展示 5 小时窗口、周额度与账户余额。
- **可扩展自定义 CLI 插件与精简配置交互**：支持用户自行添加或拉取社区扩展 CLI 引擎（并随加密云同步跨机同步）；「本机 Agent」列表升级为清爽折叠详情视图，Intel macOS 自动隐藏不兼容的 Copilot CLI；内置逆向 Skills 全面补全中文摘要。
- **设备管理与同屏操控打磨**：设备列表自动同步手机本机名称；修复投屏悬浮工具栏层级遮挡问题；投屏音量控制改为原生设备按键事件；新增首次启动设备合规免责声明确认。

### 性能优化与问题修复
- **根治 Windows 启动与 AI 配置中心卡顿**：为 Windows 注册表 PATH 读取与 `which_bin_fresh` 增加 TTL 缓存、缺省刷新节流与无锁构建，消除扫描未安装 CLI 时高频派生 `reg.exe` 导致的百秒级阻塞，启动与配置页加载恢复秒开。
- **修复多轮对话记忆、PTY TUI 与隔离态 MCP 挂载**：修复 `agy` 会话初始化事件映射以恢复原生 `--conversation` 多轮记忆；为 `dsh` 及所有无状态 CLI 注入多轮上下文续接；`dsh` 内置 TUI 自动使用随机空闲端口消除 `EADDRINUSE` 崩溃；`dsh`「仅软件内」模式自动挂载 `muscrcpy-mcp`；`agy` 关闭接管时自动无损清理 `muprobe-settings.json` 且宿主机 `settings.json` 零污染。
- **消除误触发云同步与多端稳定性修复**：排除页面切换、栏宽、临时目录、遥测心跳等本机瞬态键，稳态下三端零误推；修复 WorkBuddy 流式响应异常及多款长尾 CLI 跨平台执行稳定性。

---

## [1.0.2] - 2026-12-26

**MuProbe Agent v1.0.2** 重磅推出**内置多标签 JS 逆向浏览器**、**经典三栏 CyberChef 编解码工作台**、**5 款可卸载 S 级逆向 Skills**、**21 款 AI 客户端全量对齐（含 DeepSeek Harness 三模式与 Gemini 零污染隔离）**，并完成 macOS / Windows / Linux 三端真机全量 QA 深度修复。

### 新增功能
- **内置多标签 JS 逆向浏览器工作台**：集成多标签原生 WebView、地址栏历史记忆与书签、移动端 UA 切换、F12 全量网络请求抓取、6 大类 JS Hook（Cookie / Storage / Eval / JSON / Crypto / Fetch·XHR·WebSocket）与完整调用链追踪、Cookie/Header 条件断点、自定义函数 Hook、交互式 REPL 及 AI MCP 浏览器直控。
- **经典固定三栏 CyberChef 编解码工作台**：重构为经典三栏布局（算子库 / 配方区 / 输入输出），支持实时选中字符数统计与全量 Rust 高性能编解码算子。
- **新增 5 款精选 S 级逆向 Skills（支持自由卸载）**：内置 Android 静态 API 逆向、JS 加密入口定位与反混淆、Webpack/补环境、JS RPC 自动化与 Web 协议爬虫 5 套合规模板，并可在发现中心按需一键卸载或重装。
- **21 款 AI 客户端配置规范对齐与 DeepSeek Harness (`dsh`) 三模式全栈支持**：全面对齐全部 21 款 CLI 与桌面端配置结构；完整打通 `dsh` 单 Key 原生直连、MuRouter 多 Key 粘滞池与跟随本机终端三模式，以及 Agent 专属参数定制注入、三端原生图片 Vision OCR 与 14 款 CLI 内置抽屉 / PTY TUI 协同。
- **设备管理工作台卡片/列表双视图与单机 SSH 密码**：全新极简设备卡片与紧凑列表双模式切换、筛选搜索栏、投屏窗口内置录屏计时开关、单设备独立 iOS SSH 密码记忆及新版 60 秒新手向导。

### 问题修复
- **彻底修复 AirPlay 花屏、色偏、断联、横屏与录屏损坏**：支持 iOS 横竖屏自动旋转缩放；通过 GOP 重放、SPS/PPS 同步、关键帧门控与 BT.709 色彩校正消除 macOS / Windows 绿屏花屏；采用 macOS 硬件 `AVAssetWriter` 与 Win/Linux 完整 GOP 缓存根治录屏花屏及 0 字节文件；修复后台保活断联与未投屏录屏报错后停止按钮卡死。
- **修复 AI Agent 跨端隔离与兼容问题**：新增 Gemini CLI `GEMINI_CLI_HOME` 独立运行时目录，彻底解决「仅软件内」模式下因宿主机 `oauth-personal` 导致 `Invalid auth method selected.` 且零污染宿主机配置；`grokbuild` 同步双写 `config.toml` 与 `user-settings.json`；Windows ConPTY 释放改后台线程彻底消除关闭 TUI 阻塞。
- **修复多端投屏、录屏与抓包核心缺陷**：多机平铺按设备真实宽高比动态计算列宽实现三端零重叠；Windows Android 录屏改由 ConPTY 优雅 `Ctrl+C` 落盘根治 0 字节 MP4；Linux 无声卡环境自动附加 `--no-audio` 并补全 `LD_LIBRARY_PATH`；Linux WebKitGTK 代理上下文自动信任 MuProxy 自签 MITM 证书；MuProxy 重写与弱网规则全面支持 `*` 通配符；修复 `proxy_stop` 后立即重启偶发 Windows `WSAEADDRINUSE (10048)`；修复内置浏览器 REPL 与 AI 操控触发同步 JS Hook 被静默吞掉的问题，并补齐 macOS `muprobe://` Deep Link 协议注册。

---

## [1.0.1] - 2026-12-25

**MuProbe Agent v1.0.1** 带来全新品牌蓝极简时间线更新弹窗、未越狱 iOS 免驱动 AirPlay 同屏、自定义签名 CA 证书链热切换、全平台 `mobile + sudo` 越狱一键推送与多项 macOS/Windows 稳定性修复。

### 新增功能
- **品牌配色 B1 极简时间线更新弹窗**：全新独立「更新日志 / What's New」弹窗与多版本时间线，支持免 GitHub API 限流自动回退拉取 `CHANGELOG.md`、一键跳过当前版本、强制刷新检测与「下载 → SHA-256 校验 → 自动重启」三段式升级进度条。
- **未越狱 iOS 免驱动 AirPlay 投屏（`MuAirPlay`）与 60 秒新手向导**：内置纯 Go AirPlay 镜像接收端实现全平台零驱动观看未越狱 iOS 画面；新增高码率画质记忆、USB 插拔自动热监测与零基础快速上手向导。
- **MuProxy 自定义签名 CA 证书链热导入**：支持导入 `mitmproxy-ca.pem`、Charles / Burp 根证书或企业多级中间 CA PEM（兼容 ECDSA / RSA），热切换生效并支持一键还原内置 CA。
- **抓包免前缀全局检索与响应体内搜索定位**：搜索框输入任意关键词即可直查全报文内容，响应体预览支持站内高亮跳转并将大响应预览上限提升至 `2 MB`。
- **越狱 iOS `mobile + sudo` 自动提权与动态越狱源组件下拉框**：自动兼容 Dopamine / Rootless / RootHide 仅设置 `mobile` 密码环境并一键解锁 SSH `root` 直连；实时拉取 `https://apt.muprobe.com/Packages` 下拉选择推送 `muprobe_agent`、`SSL Kill Switch 3` 或组合套件。
- **全量脱敏运行日志面板与无线设备一键管理**：内置实时运行日志查看器（自动掩码 API Key / Bearer Token），支持局域网自动发现开关与一键断开全部无线设备。

### 性能优化
- **抓包引擎大文件流式转发与防自环保护**：视频及大体积响应零缓冲流式透传显著降低内存占用，新增代理自环拦截与前端流事件瘦身，同时完整保留 `User-Agent`、`X-Requested-With` 与 TLS 告警信息。
- **设备列表严格按连接先后顺序排列**：持久化设备接入次序，彻底消除多设备投屏、刷新或重启时卡片上下跳动。

### 问题修复
- **修复 macOS 本机 HTTPS 抓包与一键信任证书**：开启「免装证书(Apple)」时全平台（含 macOS）本机回环均自动走标准可信 CA 不再影响本机浏览器；macOS 系统代理同步覆盖全部活跃物理网卡（Ethernet + Wi-Fi）、仅设置 HTTP/HTTPS（不误开 SOCKS 防火墙避免与 Clash/FlClash Fake-IP 冲突）、自动合并本地绕过域并在退出或崩溃重启时自动恢复；修复 `trust_local_ca` 非 root 信任失败问题。
- **修复 iOS 一键推送 `SCP 上传认证被拒绝`**：已使用 `root` 登录时不再改动密码与 `sshd_config`，仅在回退 `mobile + sudo` 时改用 Procursus 非交互 `pw usermod root -h 0` 安全解锁，并为 SCP 增加 `root → mobile` 自动回退。
- **修复 Windows CLI 安装与界面细节**：修复 Windows 安装日志 GBK 乱码与便携版 npm 镜像回退、修复 MIUI/HyperOS 注入权限提示、修复「连接向导」React Error #310 崩溃、修复分屏窄窗下 Case Workspace 菜单裁切，并补齐 ZCode / WorkBuddy 发现路径。

---

## [1.0.0] - 2026-12-25

**MuProbe Agent v1.0.0 正式版** 全平台首发，同步提供 **macOS（Apple Silicon `arm64` / Intel `x86_64`）· Windows `x64` · Linux `x64`** 四款原生安装包，配套越狱端守护组件统一为 `muprobe_agent v1.0.0`（APT 源：`https://apt.muprobe.com/`），并开源内置的 **10 大移动端逆向 Agent Skills（`./skills/`）**。

> **各平台首次运行提示**：
> - **macOS**：手动解压下载包首次打开若提示「已损坏 / 无法验证开发者」，在终端执行 `xattr -cr /Applications/MuProbeAgent.app`（或直接使用一行安装脚本 `curl -fsSL https://muprobe.com/install.sh | bash`）即可正常启动。
> - **Windows**：解压后保持 `MuProbeAgent.exe` 与同目录文件完整；若遇 SmartScreen 提示点击「更多信息 → 仍要运行」。
> - **Linux**：需系统安装 `libwebkit2gtk-4.1-0`（Android 投屏建议同时安装系统 `adb`）。

### 核心特性
- **双平台真机 60FPS 原生同屏群控**：支持越狱 iOS（Rootless / RootHide / Rootful 免 Token Wi-Fi & USB 即连）、未越狱 iOS USB 画面查看及多台 Android 真机 4K/60FPS 平铺同屏，统一配备 10 键矢量快捷工具栏（返回、主页、多任务、音量、无损 PNG 截图、零重编码 MP4 录屏、锁屏唤醒、置顶、画面流重置）、Android APK/APKs 流式提包与越狱 iOS 免 Frida 原生内存砸壳（`cryptid=0`）。
- **越狱 iOS 无线 Frida 快捷启动（`⌘⌥F` / `Ctrl+Alt+F`）**：自动识别越狱环境 `frida-server` 路径并以 `0.0.0.0:<自定义端口>` 一键拉起无线监听，弹窗内置本机多版本 Frida 自动匹配下拉框与缺失组件一键部署。
- **自研全协议抓包拦截内核（`MuProxy`）**：同端口复用 HTTP / HTTPS MITM / HTTP2 / WebSocket 单帧拆解 / gRPC / SOCKS5 / HTTP3 降级，支持实验性 Apple 免装证书抓包模式（`CVE-2026-114015`，仅限已授权未修复测试机），内置 20 种载荷解码视图、9 合 1 规则中心（域名黑白名单、SSL 透传、请求屏蔽、正则重写、Map Local/Remote、实时断点改包、Hosts、弱网模拟）、本机 TCP 进程归因、Android/iOS 一键绑代理并注入系统级受信任根证书、A/B 报文差分与最小复现探测。
- **18 款 AI 客户端配置中枢与 `MuRouter` 网关**：
  - 统一管理 Claude Code、Codex、Antigravity、Gemini CLI、OpenCode、Kimi Code、Qoder、CodeBuddy、Cline、GitHub Copilot CLI、Pi 等 18 款桌面与命令行客户端，支持并行多标签 Chat ⇄ 原生 PTY 终端 TUI、多模态贴图 + 原生 Vision OCR、Git Worktree 隔离；
  - 支持 `仅软件内` 零侵入运行与 `全局终端` 黄金快照保护，切回「跟随本机终端 / 仅软件内」100% 无残留还原；
  - 内置 `MuRouter` 多 Key 轮询与 429/5xx 自动容灾网关、双向敏感凭证占位符脱敏（`{{MU_*}}`）及 `:18099/mcp` 20 项真机/抓包动态 MCP 聚合总线。
- **自适应三栏编解码工作台与可运行 `curl 转代码`**：
  - **编解码工作台**：宽屏三栏（算子库 / 配方区 / 输入输出）与窄侧栏自适应布局，内置 85 种编解码/加解密/哈希算子、`Auto Bake` 与 `Magic` 自动识别；
  - **可运行 `curl 转 21 语言代码`**：生成代码支持直接在线编辑，既可在 15 秒安全沙箱中调用本机 Python / Node / Go / PHP / Ruby / PowerShell 真实运行（支持解释器切换、缺包一键安装与便携静态 PHP 8.5 秒装），也可零依赖一键直接发出 HTTP 请求并将结果送入编解码工作台。
- **端到端加密（E2EE）双向无感云同步、发现中心与自动升级**：支持跨电脑 `AES-256-GCM` 零知识双向云同步、在线检索安装 MCP / Skills / 抓包过滤包，以及侧栏「关于」呼吸红点版本提醒与 SHA-256 校验一键热更新。
- **10 大开源移动逆向 Agent Skills（`./skills/`）**：随仓开源 Android 查壳脱壳、Flutter 抓包、Frida 17 Hook 规范、Native SO & Unidbg 逆向污点、iOS Mach-O 全栈分流、反调试探针、IL2CPP/Hermes/小程序、HTTP 签名 1:1 还原、多阶段证据编排与 iDroid 沙盒联调 Skills 及零依赖 Python 3 / Frida 17 实战脚本。
