# MuProbe Agent 零基础完整使用教程（v1.0.5 正式版）

> **面向零基础新手**：哪怕你之前没用过 Charles、scrcpy 或命令行 AI 工具，按这份教程一步步操作，也能在 **10 分钟内** 完成「Workbench V2 多标签工作台 + 60FPS 真机同屏 + iOS 工具箱 + 全协议抓包 + 内置 JS 逆向浏览器 + 22 款 AI 客户端协同分析 + 编解码试跑」全套环境搭建。

---

## 一、MuProbe Agent 能帮你做什么？

它把以前需要同时打开 **6～8 个独立软件**（投屏工具 + 抓包软件 + 浏览器调试 + 编解码网页 + 多款 AI CLI + 越狱签名工具）才能完成的逆向分析流，整合进了同一套原生桌面 **Workbench V2** 工作台：

```mermaid
flowchart LR
    A["1. 下载安装<br/>macOS / Win / Linux"] --> B["2. 连接手机 / iOS 工具箱<br/>60FPS 同屏 · 越狱适配 · 砸壳"]
    B --> C["3. 抓包与 JS 逆向浏览器<br/>自动绑代理证书 · 6 类隐身 Hook"]
    C --> D["4. 22 款 AI 协同分析<br/>读包 / 写脚本 / 沙箱试跑"]
    D --> E["5. 效率进阶<br/>⌘K 场景 · 编解码 · 4 层魔改 Frida · 云同步"]
```

- **Workbench V2 多标签协同工作台**：多标签编辑组、伴随停靠（AI 助手 + 内置 JS 逆向浏览器三栏并排）、标签固定（Pin）、底部编解码/日志辅助面板、`⌘K / Ctrl+K` 全局命令面板与逆向场景预设。
- **双平台真机 60FPS 同屏 + 全新 iOS 工具箱**：支持 Android 与越狱 iOS（Rootless / RootHide / Rootful）60FPS 同屏、未越狱 iOS 免驱动 AirPlay 同屏（`MuAirPlay`）；内置 **iOS 工具箱**（16 款可更新越狱方案矩阵覆盖 iPhone 6 至新款与 iPad M2、本地 IPA 自签、断点续接越狱与 Sileo OpenSSH 二维码、**RootHide 环境下 Rootless `.deb` 自动识别与流式日志一键转装**）、免 Frida 内存砸壳（`cryptid=0`）及 **4 层魔改 Frida 兼容**。
- **全协议抓包内核（`MuProxy`）+ 内置 JS 逆向浏览器**：同端口支持 HTTP / HTTPS MITM / HTTP2 / WebSocket / gRPC / SOCKS5，自定义 CA 链热导入、正序/倒序切换、`*` 通配符重写与 A/B 签名差分；旁侧内嵌多标签 JS 逆向浏览器（6 大类隐身 JS Hook、Cookie 管理器、条件断点与 7 个浏览器 MCP 工具）。
- **22 款 AI 客户端配置中枢（`MuRouter`）**：统一管理 Claude Code、Codex、Antigravity CLI (`agy`)、DeepSeek Harness (`dsh`，含本机 Profile 扫描与内置 Web UI)、Gemini CLI、OpenCode、Kimi Code、Qoder、CodeBuddy、Cline、Grok Build、Pi、Oh My Pi、MiniMax Code、Copilot CLI、WorkBuddy 等 22 款工具 + 可扩展自定义 CLI 插件；支持一池供全机、官方 5h/周额度监控、四协议 SSE 自动收流、「仅软件内」零污染隔离与「全局终端」黄金快照无损还原。
- **编解码沙箱与 1:1 加密云同步**：自适应三栏 85 算子编解码台、可运行 `curl → 21 语言代码`（15 秒本地沙箱或零依赖直接重放）及 `AES-256-GCM` 1:1 零知识加密云同步（含可视化四档冲突决策）。

---

## 二、第一步：下载与首次启动

### 命令行一键安装（推荐）

```bash
# macOS（自动识别 Apple Silicon M 系列 / Intel 芯片并自动清理隔离标记）& Linux x64
curl -fsSL https://muprobe.com/install.sh | bash
```

```powershell
# Windows 10 / 11 (x64) PowerShell 一行安装
irm https://muprobe.com/install.ps1 | iex
```

### 各系统首次启动避坑指南

| 系统 | 手动下载包（[Releases](https://github.com/muyang520/MuProbe-Agent/releases/latest)） | 首次启动说明 |
| --- | --- | --- |
| **macOS Apple Silicon (M1–M4)** | `MuProbeAgent-macOS-arm64.zip` | 解压拖入 `/Applications`，若提示无法验证开发者，执行：`xattr -cr /Applications/MuProbeAgent.app` |
| **macOS Intel (`x86_64`)** | `MuProbeAgent-macOS-x86_64.zip` | 同上执行 `xattr -cr /Applications/MuProbeAgent.app` |
| **Windows 10 / 11 (`x64`)** | `MuProbeAgent-Windows-x64.zip` | 完整解压目录后运行 `MuProbeAgent.exe`；若出现 SmartScreen 提示点击「更多信息 → 仍要运行」 |
| **Linux (`x64`)** | `MuProbeAgent-Linux-x64.tar.gz` | Ubuntu / Debian 安装依赖：`sudo apt install -y libwebkit2gtk-4.1-0 adb zenity xclip` |

---

## 三、第二步：30 秒认识 Workbench V2 工作台界面

![设备管理与右侧 AI 逆向助手](../assets/screenshots/01-devices-fleet.png)

打开软件后，整个界面采用 **Workbench V2 多标签协同架构**：

1. **左侧导航栏**（按 `⌘B` / `Ctrl+B` 可折叠）：
   - **工作区**：**设备管理**、**抓包分析**、**AI 助手**（伴随右栏）、**AI 配置**（22 款客户端与模型源中枢）。
   - **工具与扩展**：**iOS 工具箱**（越狱适配 / IPA 自签 / App Store / RootHide `.deb` 转装）、**浏览器**（内置 JS 逆向浏览器）、**编解码**（`⌘E`）、**发现**（在线扩展、Skills、MCP 与客户端安装中心）。
   - **左下角入口**：**账号与 1:1 云同步**、**新手引导**、**运行环境**、**缓存管理**、**运行日志**、**关于**（支持后台静默下载与 SHA-256 校验更新）。
2. **中间多标签主编辑区 + 底部辅助面板**：支持同时打开并保活多个主工作页签、右键固定（Pin）关键标签、双栏并排对照，底部可按需展开「编解码工作台 / 运行日志」。
3. **右侧伴随停靠区（Companion Dock）**：支持 **AI 助手**（Chat ⇄ 原生 PTY TUI）与 **内置 JS 逆向浏览器** 单栏切换或 **双栏并排协同**，底部状态栏可一键切换「标准 / 双栏对照 / AI + 浏览器 / 全屏」及「逆向场景预设」，按 **`⌘K` / `Ctrl+K`** 呼出全局命令面板直达任意功能。

---

## 四、第三步：连接手机、60FPS 同屏与 iOS 工具箱

点击左侧 **「设备管理」** 或 **「iOS 工具箱」**，按你的手机类型操作：

### 情况 A：连接 Android 手机（无需 Root 即可 60FPS 投屏）

1. 在手机打开 **设置 → 关于手机**，连续点击「版本号」7 次开启 **开发者选项**；
2. 进入 **开发者选项**，打开 **「USB 调试」**（小米 / 红米 / POCO 机型需同时开启 **「USB 调试（安全设置）」** 才能允许电脑鼠标点击屏幕）；
3. 插上 USB 数据线并点击 **始终允许 USB 调试**；
4. 回到 MuProbe Agent（按 `⌘R` / `Ctrl+R` 刷新），点击设备卡片上的 **「投屏」** 即可弹出 60FPS 低延迟控制窗口；同 Wi-Fi 下可一键切无线投屏。

### 情况 B：连接 iPhone（越狱 / 未越狱全覆盖）

- **未越狱 iPhone**：
  - 支持内置纯 Go `MuAirPlay` 接收端免驱动 AirPlay 同屏；
  - 打开 **「iOS 工具箱」** 插入 USB 后自动识别机型与系统版本，对照 **16 款可更新越狱方案矩阵**（覆盖 iPhone 6 起至新款与 iPad M2），支持下载/选择越狱 IPA 本地自签安装，并提供可断点续接的越狱 + Sileo OpenSSH 扫码引导。
- **已越狱 iPhone（Rootless / RootHide / Rootful）**：
  1. **方式一（Sileo / Zebra 源装）**：添加官方源 `https://apt.muprobe.com/` 安装 **`muprobe_agent v1.0.0`** 并注销桌面（Respring）；
  2. **方式二（电脑端 SSH 一键全自动推送）**：在设备管理点击「一键装机 → iOS」，输入手机 IP 和 SSH 密码（兼容仅设置 `mobile` 密码环境的 `mobile + sudo` 自动提权），自动识别架构推送安装；
  3. 安装完成后即可开启 **Wi-Fi 60FPS 同屏操控、免 Frida 原生内存砸壳（`cryptid=0`）与一键绑代理装根证书**；
  4. **RootHide 插件转装**：向 RootHide 越狱设备拖入 Rootless `.deb` 插件时，软件会自动识别架构差异并弹窗提供实时流式日志一键转装。

---

## 五、第四步：抓包分析与内置 JS 逆向浏览器联调

![抓包分析与请求响应双栏检视](../assets/screenshots/02-traffic-mitm.png)

### 1. 给设备绑定代理并信任 HTTPS 证书

| 抓包目标 | 一步到位操作方式 |
| --- | --- |
| **本机电脑流量** | 在抓包工具栏开启「系统代理」，点击「安装/信任根证书」（支持热导入自有 `mitmproxy-ca.pem` / Charles / Burp 证书链）。 |
| **Android 手机** | 选中目标安卓机 → 点击 **「安卓绑代理+证书」**（Root 机型自动注入 Android 7～15 系统级根证书区；未 Root 引导装用户证书）。 |
| **iPhone 真机** | 越狱 iPhone 点击 **「绑代理+证书」** 自动写入系统代理与 Root CA；未越狱 iPhone 配 Wi-Fi 代理后 Safari 访问 `http://muyang.ca` 信任根证书。 |
| **内置 JS 逆向浏览器** | 无需修改系统全局代理，单实例默认直连 `MuProxy`，点击底栏 **「AI + 浏览器」** 即可实现「抓包 + AI 助手 + 内置浏览器」三栏并排联调。 |

### 2. 高效搜包、改包与 JS Hook 实战

- **免前缀全文搜索 & 正序/倒序切换**：支持 `status:403`、`body:sign`、`!apple.com` 语法或直接输入关键词全文搜索，支持请求列表正序（默认）/ 倒序切换与按 `Z` 一键清屏；重写 / Map Local / 弱网规则全面支持 `*` 通配符。
- **20 种载荷解码与右键闭环**：自动解码 JSON / Protobuf / gRPC / MsgPack / WebSocket 单帧；右键请求可做 **A/B 签名差分**、**编辑重放**、**最小复现探测**、**断点/Mock**，或一键送入 AI 助手 / 编解码工作台。
- **内置 JS 逆向浏览器**：支持移动端 UA 切换、完整 **Cookie 管理器**与会话持久化、`document_start` 反无限 `debugger`、6 大类隐身 JS Hook（Cookie / Storage / Eval / JSON / Crypto / Fetch·XHR·WebSocket）调用栈追踪、条件断点、交互式 REPL 及 7 个浏览器 MCP 工具。

---

## 六、第五步：接入 AI 配置中心（22 款客户端）与协同逆向

![AI 配置中枢与客户端管理](../assets/screenshots/03-ai-hub-agents.png)

MuProbe Agent 不捆绑销售 Token，自由接入任意官方账号或自定义 API Key（全协议支持）。

### 1. 添加模型供应源（一池供全机 + 四协议 SSE 自动收流）

1. 打开 **「AI 配置」** → **「+ 添加 Key」**，选择预设或自定义协议并填入 `Base URL` 与 `API Key`（支持批量粘贴多 Key）；
2. 内置 **`MuRouter` 网关** 自动完成多协议桥接、多轮会话缓存粘性锁、429 自动冷却容灾、双向 `{{MU_*}}` 脱敏，以及 **OpenAI Chat / Anthropic / Responses / Gemini 四协议 SSE 终态自动收流**（彻底避免非标中转站长连接挂起）。

### 2. 给 22 款客户端分配模型（零污染原生配置 + 后台静默更新）

在 **「AI 配置 → 本机 Agent」** 可管理 Claude Code、Codex、Antigravity CLI (`agy`)、DeepSeek Harness (`dsh`)、Gemini CLI、OpenCode、Kimi Code、Qoder、CodeBuddy、Cline、Grok Build、Pi、Oh My Pi、MiniMax Code、Copilot CLI、WorkBuddy、Claude Desktop、Cursor 等 22 款客户端及自定义扩展 CLI 插件：

- **动态模型发现与专属定制**：自动拉取各 CLI 可用模型；DeepSeek Harness 支持自动扫描并选择本机 `$DSH_HOME/profiles/`（保留自定义插件与规则）并联动内置浏览器打开原生 `dsh web`；官方登录的 Antigravity / DeepSeek Harness / WorkBuddy 实时展示 5h/周额度与余额；支持一键后台静默更新客户端。
- **`仅软件内` vs `全局终端`**：
  - **`仅软件内`（默认推荐）**：写入 `~/.muscrcpy/runtime/<cli>/` 独立运行时目录，**零修改宿主机原生配置**；
  - **`全局终端`**：接管前自动保存原生配置黄金快照，随时点一下切回 `仅软件内` 或 `跟随本机终端` 即刻 100% 外科级无残留还原。

### 3. 右侧 AI 逆向实战闭环

1. 按 **`⌘J` / `Ctrl+J`** 打开右侧 AI 助手，支持多标签会话、Chat ⇄ 原生 PTY TUI 切换与 `⌘V` 贴图；
2. 抓包页右键目标接口 → **「发送到 AI 输入框」**，让 AI 结合内置 `:18099/mcp`（27+ 工具）与 15 套逆向 Skills 分析签名并输出验证脚本；
3. 点击代码块右上角 **`▶ 试跑`** 在 15 秒本地沙箱中验证，报错可一键回喂修复直至 `HTTP 200`！

---

## 七、第六步：三大进阶效率利器

### 1. 三栏编解码工作台 & 可运行 `curl 转代码`（`⌘E` / `Ctrl+E`）

![编解码工作台](../assets/screenshots/04-codec-workbench.png)

![可运行 cURL 转代码](../assets/screenshots/05-curl-code-runner.png)

- **三栏编解码工作台**（支持固定在主栏或底部面板）：85 种加解密/哈希/压缩/Protobuf/编码算子，支持 `Auto Bake` 与 `Magic` 识别。
- **可运行 `curl 转代码`**：离线生成 21 种语言代码并支持在线编辑，可点击 **`▶ 运行代码`** 在 15 秒本地沙箱实跑（支持一键装依赖及便携静态 PHP 8.5 秒装），或 **`⚡ 直接发请求`** 零环境依赖重放并一键送编解码解密。

### 2. 越狱 iOS 无线 Frida 与 4 层魔改兼容（`⌘⌥F` / `Ctrl+Alt+F`）

![越狱 iOS 无线 Frida 快捷启动](../assets/screenshots/06-ios-wireless-frida.png)

1. 任意页面按 **`⌘⌥F`**（Win/Linux 按 **`Ctrl+Alt+F`**）打开无线 Frida 弹窗；
2. 内置 **4 层魔改/改名 Frida 自动探测**：既支持标准路径，也能识别改名/魔改版 `frida-server`，并支持手动指定手机端二进制路径、自定义启动参数（如 `--directory /tmp`）及电脑端自定义 Frida CLI 路径；
3. 自动以 `0.0.0.0:<自定义端口>` 拉起监听并匹配本机版本，拔线直接 `frida -H <IP>:<端口> -F` 无线调试。

### 3. 多电脑 1:1 零知识加密云同步与冲突决策

在左下角 **「账号与云同步」** 登录并设置仅留在本机的同步口令后，AI 供应源、客户端绑定、扩展 CLI 插件、抓包规则与编解码收藏均经本地 **`AES-256-GCM`** 加密后 1:1 精确镜像同步。当多台电脑配置出现分歧时不会私自覆盖，会自动弹出 **可视化冲突决策弹窗**（支持「以云端为准 / 以本机为准 / 合并保留全部 Key / 暂不同步」），执行前自动备份原配置至 `~/.muscrcpy/sync_backups/`。

---

## 八、常用快捷键速查表

| 功能操作 | macOS 快捷键 | Windows / Linux 快捷键 |
| --- | --- | --- |
| 打开全局命令面板（跳转页面/场景/设备） | `⌘ + K` | `Ctrl + K` |
| 收纳 / 展开左侧导航栏 | `⌘ + B` | `Ctrl + B` |
| 切换 设备管理 / 抓包分析 / 发现 / iOS 工具箱 | `⌘ + 1` / `2` / `4` / `6` | `Ctrl + 1` / `2` / `4` / `6` |
| 打开 / 收纳右侧 AI 助手 | `⌘ + J` | `Ctrl + J` |
| 打开 / 收纳编解码工作台 | `⌘ + E` | `Ctrl + E` |
| 刷新在线 USB / Wi-Fi 真机 | `⌘ + R` | `Ctrl + R` |
| 一键平铺所有在线投屏窗口 | `⌘ + T` | `Ctrl + T` |
| 越狱 iOS 无线 Frida 快捷启动 | `⌘ + ⌥ + F` | `Ctrl + Alt + F` |
| 抓包快速过滤 / 全文深度搜索 | `⌘ + F` / `⌘ + Shift + F` | `Ctrl + F` / `Ctrl + Shift + F` |
| 抓包列表一键清屏 | `Z` | `Z` |
| 查看全部快捷键面板 | `⌘ + /` | `Ctrl + /` |

---

## 九、常见问题排查（FAQ）

1. **抓得到 HTTP 但抓不到 HTTPS，或 App 提示网络异常？**
   - 确认手机已信任根证书（iOS 需在「设置 → 通用 → 关于本机 → 证书信任设置」开启开关；Android 7+ 正式版 App 只认系统级根证书，建议使用 Root 机型一键注入系统区）。若目标启用了 SSL Pinning / BoringSSL 校验证书指纹，可安装越狱源里的 `SSL Kill Switch 3` 或结合内置 [`flutter-https-capture`](../skills/flutter-https-capture/SKILL.md) / [`ios-macho-re`](../skills/ios-macho-re/SKILL.md) Frida 17 脚本绕过。
2. **手机设置代理后连不上网？**
   - 确认手机与电脑同局域网、系统防火墙放行 `MuProxy` 端口且代理引擎已启动；本机代理结束后在抓包栏关闭即可恢复直连。
3. **如何检查和升级新版本？**
   - 左下角 **「关于」** 检测到新版本会显示更新提示，支持后台静默下载（关闭页面不中断）、多路并发加速与 SHA-256 校验自动重启升级。

---

## 十、问题反馈与延伸文档

- **完整 FAQ 与竞品对比**：[`../FAQ.md`](../FAQ.md) · [`../FAQ_EN.md`](../FAQ_EN.md) · [https://muprobe.com/compare](https://muprobe.com/compare)
- **更新日志**：[`../CHANGELOG.md`](../CHANGELOG.md)
- **GitHub Issues**：[https://github.com/muyang520/MuProbe-Agent/issues](https://github.com/muyang520/MuProbe-Agent/issues)
