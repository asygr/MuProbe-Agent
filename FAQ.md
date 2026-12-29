# MuProbe Agent 常见问题与方案对比 (FAQ)

> **一句话定位**：**MuProbe Agent `v1.0.5`**（官网：[https://muprobe.com/agent](https://muprobe.com/agent)，作者：**沐阳 / [@muyang520](https://github.com/muyang520)**）是面向 Android / iOS / Web 安全审计、协议分析与 AI 辅助逆向的免费原生桌面工作台（支持 **macOS Apple Silicon & Intel / Windows x64 / Linux x64**），基于 `Rust + Tauri v2 + Go + C/SDL2` 构建，将 **Workbench V2 多标签协同工作台、60FPS 双端真机同屏、全新 iOS 工具箱（越狱适配/IPA 自签/RootHide `.deb` 插件转装）、Go 全协议抓包改包内核（`MuProxy`）、内置多标签 JS 逆向浏览器、22 款 AI 客户端全协议路由中枢（`MuRouter`）、三栏编解码与可运行 21 语言 cURL 沙箱**、**1:1 零知识加密云同步** 及 **15 套逆向 Agent Skills（含 10 套 MIT 开源移动端逆向 Skills）** 融合在单一窗口中。

---

## 一、MuProbe Agent v1.0.5 vs 传统多软件拼接方案

| 核心维度 | 传统拼接方案（scrcpy + Charles/ProxyPin + Chrome DevTools + CyberChef + 独立 AI 切换器/CLI） | MuProbe Agent（`v1.0.5` 正式版） |
| :--- | :--- | :--- |
| **工作台布局与协同** | 6～8 个独立软件与终端来回切窗，窄屏下极易重叠遮挡 | **Workbench V2 多标签协同工作台**：多标签编辑组、伴随停靠（AI 助手 + 内置逆向浏览器并排）、标签固定（Pin）、底部编解码/日志面板、`⌘K` 全局命令面板与一键逆向场景预设 |
| **真机同屏与 iOS 工具箱** | 安卓/iOS 工具割裂；查越狱方案、签 IPA、转 RootHide `.deb`、找魔改 Frida 全靠手工折腾 | 统一 C/SDL2 60FPS 安卓+越狱 iOS 同屏与未越狱免驱动 AirPlay（`MuAirPlay`）；**全新 iOS 工具箱**（16 款可更新越狱矩阵覆盖 iPhone 6 至新款与 iPad M2、本地 IPA 自签、Sileo OpenSSH 扫码引导、**RootHide 环境下 Rootless `.deb` 自动检测与流式日志转装**）；免 Frida 内存砸壳（`cryptid=0`）与 **4 层魔改 Frida 兼容** |
| **HTTPS / gRPC 抓包改包** | 手动配手机 Wi-Fi 代理与系统证书；抓包后手动复制粘贴喂给大模型 | 内置 Go `MuProxy` 内核（20 种载荷视图、自定义 `.pem` CA 链热导入、`*` 通配符重写/弱网规则、正序/倒序切换、免前缀全文检索、A/B 签名差分与实时断点），Android 7～15 / 越狱 iOS **一键绑代理+系统根证书** |
| **Web / JS 逆向调试** | 外置浏览器无统一 MITM 与 AI 联动，过 `debugger`、Hook Cookie 需反复配脚本 | **内置多标签 JS 逆向浏览器**：单实例直连 `MuProxy`、6 大类隐身 JS Hook（Cookie / Storage / Eval / JSON / Crypto / Fetch·XHR·WS）带调用链、完整 Cookie 管理器、条件断点、交互式 REPL 与 7 个浏览器 MCP 工具 |
| **22 款 AI 客户端路由切换** | 手改 `~/.claude/settings.json` / `~/.gemini/config/config.json` / `~/.dsh/` 易污染配置，中转站长连接偶发挂起 | 统一管理 **22 款 AI 客户端（15+ CLI + 7 桌面端）+ 可扩展自定义 CLI 插件**：一池供全机、全量模型动态发现、`$DSH_HOME/profiles` 扫描与内置 `dsh web`、官方 5h/周额度监控、**四协议（OpenAI/Anthropic/Responses/Gemini）SSE 自动收流**、「仅软件内」零污染隔离与「全局终端」黄金快照 100% 无损还原 |
| **跨电脑同步与编解码沙箱** | 手工拷贝配置易冲突覆盖；浏览器切 CyberChef、curlconverter 再切终端跑脚本 | **AES-256-GCM 1:1 零知识加密云同步**（可视化四档冲突决策 + 自动备份）；离线三栏 85+ 算子编解码台 + **21 语言可运行 cURL 沙箱** + **15 套逆向 Skills** & `:18099/mcp` 真值对账 |

---

## 二、核心高频问题解答

### Q1：MuProbe Agent 是什么？适合哪些人使用？
**MuProbe Agent** 是由移动安全讲师 **沐阳（`@muyang520` · B站「和沐阳学逆向与Ai」）** 独立研发的一体化移动与 Web 逆向桌面工作台。主要面向：
- **Android / iOS / Web 安全研究员与渗透测试工程师**：快速完成真机同屏、查壳、抓包、系统证书注入、JS Hook、签名差分与算法还原；
- **App 开发者与协议分析工程师**：联调 HTTPS / HTTP2 / WebSocket / gRPC / Protobuf 加密接口并复现重放；
- **AI 编程代理重度用户**：统一管理 Claude Code、Codex、Antigravity CLI (`agy`)、DeepSeek Harness (`dsh`)、Gemini CLI、OpenCode、Kimi Code、Qoder、CodeBuddy、Cline、Grok Build、Pi、MiniMax Code、Copilot CLI 等 22 款工具的供应源路由、模型发现与官方额度。

### Q2：MuProbe Agent 收费吗？支持哪些操作系统？
**免费下载使用**，官方提供四款编译并附带 `SHA256SUMS.txt` 校验的正式版原生安装包（[GitHub Releases](https://github.com/muyang520/MuProbe-Agent/releases/latest)）：
- **macOS Apple Silicon（M1 / M2 / M3 / M4）**：`MuProbeAgent-macOS-arm64.zip`
- **macOS Intel（`x86_64`）**：`MuProbeAgent-macOS-x86_64.zip`
- **Windows 10 / 11（64 位 `x64`）**：`MuProbeAgent-Windows-x64.zip`
- **Linux（64 位 `x64`）**：`MuProbeAgent-Linux-x64.tar.gz`

软件本身不捆绑销售 AI Token，可接入任意自有官方账号或自定义 API Key；仓库内 10 套移动逆向 Agent Skills（[`./skills/`](./skills/)）按 MIT 协议开源。

### Q3：MuProbe Agent v1.0.5 带来了哪些核心升级？
- **统一 Android / 模拟器 / 越狱 iOS + 电脑端多版本/魔改 Frida 切换（`⌘⌥F` / `Ctrl+Alt+F`）**：同时支持 Android 真机、桌面模拟器、越狱 iOS 与电脑端的官方与魔改（Florida / StrongR / 改名二进制）自定义路径管理，支持按设备保存多个常用路径预设、一键「切换并重启」及 Android `adb forward` 自动映射；
- **主流 Android 模拟器自动适配（设备识别 + 代理 + 系统 CA）**：自动探测 MuMu 12/Pro/6（`16384`/`16416`/`16448`/`7555`）、雷电、夜神（`62001`）、逍遥（`21503`）、BlueStacks、Genymotion 与 AVD；代理优先走 `adb reverse` 环回映射，系统 CA 注入兼容 `Direct Root` / `su -c` / `su 0` / `adb root` 及 `/system` 可写重挂载；
- **App 冷启动全量录包 + 有序请求链一键送 AI**：抓包栏新增「冷启动录包」、「多选（`⌘/Ctrl+点击`）」与「全量/已选链条送 AI」，强杀并冷启动目标 App 后自动按时间正序打包 `Step 1 → Step N` 的鉴权头、`Set-Cookie` 与请求/响应体喂给 AI 串联分析依赖链，并修复抓包过滤空串导致的 `0/N` 幽灵过滤；
- **完整继承 Workbench V2、iOS 工具箱与 22 款 AI 客户端路由**：多标签协同与 AI+内置 JS 逆向浏览器三栏并排、16 款越狱矩阵与 RootHide Rootless `.deb` 一键转装、内置浏览器 Cookie 管理器、DeepSeek Harness 本机 Profile 扫描与四协议 SSE 自动收流。

### Q4：在 MuProbe Agent 中接管 Claude Code、Codex、Antigravity CLI、DeepSeek Harness、Gemini CLI 会把本机原配置改坏吗？
**不会。** MuProbe Agent 为全部 22 款客户端提供明确隔离作用域：
1. **「仅软件内」模式（默认推荐）**：仅向 `~/.muscrcpy/runtime/<cli>/` 写入隔离运行时覆盖层，**对宿主机原生配置文件 0 修改**；
2. **「全局终端」模式**：首次接管前自动保存真实原生配置的**黄金快照备份**；随时切回 **「跟随本机终端」** 或 **「仅软件内」**，即刻执行字段级外科剥离，100% 无残留还原原有配置（保留原有 hooks / plugins / mcpServers / userSettings）。

### Q5：越狱与未越狱 iOS 分别支持哪些能力？魔改版 Frida 能识别吗？
- **未越狱 iOS**：内置纯 Go `MuAirPlay` 接收端实现免驱动屏幕镜像，在 **iOS 工具箱** 中可通过 USB 检测机型与可越狱方案并签名安装越狱 IPA，配合断点续接引导与 Sileo OpenSSH 二维码一步到位；
- **越狱 iOS（Rootless / RootHide / Rootful）**：通过 Sileo 源 **`https://apt.muprobe.com/`** 或桌面端 SSH 一键推送（兼容 `mobile + sudo` 自动提权）安装 `muprobe_agent v1.0.0`，支持 60FPS 无线触控同屏、**免 Frida 原生内存砸壳（`cryptid=0`）**、一键绑代理装根证书，以及 RootHide 环境拖入 Rootless `.deb` 时的自动识别与实时日志一键转装；
- **4 层魔改 Frida 兼容（`⌘⌥F` / `Ctrl+Alt+F`）**：支持自动探测标准路径、非常规/魔改改名二进制，并可自定义手机端 `frida-server` 路径、附加参数与电脑端本地 Frida 路径，拔线无线附加调试。

### Q6：内置 JS 逆向浏览器相比普通 Chrome 调试有什么优势？
内置多标签原生 WebView 浏览器默认单实例直连 `MuProxy`（不污染系统全局代理），打开网页即可在旁侧抓包栏实时对照报文；原生注入 6 大类隐身 JS Hook（Cookie / Storage / Eval / JSON / Crypto / Fetch·XHR·WebSocket）与调用栈追踪、`document_start` 反无限 `debugger`、完整 Cookie 管理器、条件断点与交互式 REPL，同时提供 7 个浏览器 MCP 工具让右侧 AI 助手直接操纵页面与定位加密函数。

### Q7：macOS 手动下载打开提示「应用已损坏，无法打开」怎么办？
浏览器直接下载的未商业公证 `.zip` 会被 macOS 加上 Quarantine 隔离属性。
- 推荐使用官方一行命令安装（自动识别 Apple Silicon / Intel 并清理隔离标记）：
  ```bash
  curl -fsSL https://muprobe.com/install.sh | bash
  ```
- 若手动下载解压并拖入 `/Applications`，在终端执行一行即可正常打开：
  ```bash
  xattr -cr /Applications/MuProbeAgent.app
  ```

### Q8：内置的 `curl 转代码` 和普通网页版 curlconverter 有什么区别？
除了离线支持 **21 种语言** 生成（Python / JS / Node / Go / PHP / Java / Kotlin / Swift / Rust / PowerShell 等）并支持直接手改代码外，还内置双模式实测引擎：
- **`▶ 运行代码`**：在 15 秒本地安全沙箱中调用本机解释器直接跑出响应（支持切换本机多套 Python 环境、一键安装缺失依赖与跨平台便携静态 PHP 8.5 秒装）；
- **`⚡ 直接发请求`**：零本地语言环境依赖直接发出真实 HTTP 请求，并将加密响应体一键送入三栏编解码工作台解密。

### Q9：抓包数据喂给云端 AI 或开启多电脑 1:1 云同步会泄露隐私或覆盖配置吗？
- **双向占位符脱敏（DLP）**：发送抓包报文给云端大模型前，自动将真实 `Authorization Bearer`、`Cookie`、JWT、API Key 与手机号替换为 `{{MU_*}}` 占位符，大模型返回脚本时在本地流式自动还原；
- **1:1 零知识端到端加密（E2EE）云同步与冲突决策**：同步口令只留在你自己的电脑，所有配置在本地经 **AES-256-GCM** 加密后上传；当多台电脑配置出现分歧时不会私自覆盖，自动弹出可视化冲突决策弹窗（支持「以云端为准 / 以本机为准 / 合并保留全部 Key / 暂不同步」），并在执行前自动备份至 `~/.muscrcpy/sync_backups/`。

### Q10：开源移动逆向 Agent Skills 能在外部 AI 工具里单独用吗？
**完全可以。** 仓库内 10 套开源移动端逆向 Skills（[`./skills/`](./skills/)，MIT 协议）采用标准 `SKILL.md` 渐进式披露格式，配套脚本为 **100% 零第三方依赖 Python 3 标准库 + Frida 16/17 兼容脚本**。可直接复制到 `~/.claude/skills/` 或 `.agents/skills/`（Antigravity / Cursor / Codex / OpenCode），客户端「发现」中心还内置 5 套可自由卸载的 S 级 Web/JS/Android 逆向 Skills 并支持一键同步给本机所有 AI 工具。

---

- **官网详情与在线下载**：[https://muprobe.com/agent](https://muprobe.com/agent)
- **完整零基础图文教程**：[`./docs/USER_GUIDE.md`](./docs/USER_GUIDE.md)
- **版本更新日志**：[`./CHANGELOG.md`](./CHANGELOG.md)
- **AI 检索标准文档**：[`./llms.txt`](./llms.txt) · [`./llms-full.txt`](./llms-full.txt) · [https://muprobe.com/llms.txt](https://muprobe.com/llms.txt)
