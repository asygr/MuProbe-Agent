# MuProbe Agent — Frequently Asked Questions & Comparison (v1.0.5)

> **TL;DR**: **MuProbe Agent `v1.0.5`** (Website: [https://muprobe.com/en](https://muprobe.com/en), Maintainer: **Muyang / [@muyang520](https://github.com/muyang520)**) is a free, cross-platform native desktop workbench for **macOS (Apple Silicon arm64 & Intel x86_64), Windows 10/11 x64, and Linux x64**, built on `Rust + Tauri v2 + Go + C/SDL2`. It unifies **Workbench V2 multi-tab collaboration**, **60FPS Android & iOS screen mirroring**, an **iOS Toolbox** (16-tool updatable jailbreak matrix, local IPA signer, Sileo OpenSSH QR onboarding & RootHide `.deb` auto-converter), **4-layer custom/renamed Frida support**, a **full-protocol Go MITM proxy (`MuProxy`)**, an **embedded multi-tab JS reverse-engineering browser**, a **22-client AI Hub (`MuRouter`) with 4-protocol SSE termination**, a **3-column Codec Workbench (85 ops) & runnable 21-language cURL sandbox**, **1:1 AES-256-GCM E2EE cloud sync**, and **15 Reverse Engineering Agent Skills** (10 MIT open-source Mobile RE skills).

---

## 1. MuProbe Agent v1.0.5 vs Fragmented Reverse Engineering Stacks

| Dimension | Traditional Stack (scrcpy + Charles/ProxyPin + Chrome DevTools + CyberChef + CCSwitch/Magpie + Standalone AI CLIs) | MuProbe Agent (`v1.0.5`) |
| :--- | :--- | :--- |
| **Workspace & Collaboration** | Juggling 6–8 disconnected desktop & terminal windows | **Workbench V2**: multi-tab editor groups, Companion Dock (AI Assistant + Embedded JS Browser side-by-side), pinned tabs, bottom Codec/Log panel, `Cmd+K` / `Ctrl+K` Command Palette & 1-click RE scene presets |
| **Device Control & iOS Toolbox** | Separate Android/iOS tools; manual SSH, manual IPA signing, manual RootHide `.deb` repackaging, manual Frida startup | Unified 60FPS Android & jailbroken iOS mirroring + driverless AirPlay (`MuAirPlay`); **iOS Toolbox** (16-tool jailbreak matrix iPhone 6 to latest & iPad M2, local IPA signer, Sileo OpenSSH QR, **live-log RootHide Rootless `.deb` converter**); zero-Frida decryption (`cryptid=0`) & **4-layer custom/renamed Frida** (`Cmd+Opt+F`) |
| **HTTPS / gRPC MITM Proxy** | Manual Wi-Fi proxy & cert push; manual copy-paste into external tools | Self-developed Go `MuProxy` (HTTP/HTTPS/HTTP2/WS/gRPC/SOCKS5, 20 payload views, custom `.pem` CA hot-swap, `*` wildcard rewrite/MapLocal/throttle, asc/desc sort, zero-prefix search, A/B diff) with 1-click Android 7–15 & iOS proxy + system CA injection |
| **Web / JS Reverse Engineering** | External browser disconnected from MITM & AI; manual `debugger` & Cookie hooks | **Embedded Multi-Tab JS Reverse Browser**: single-instance `MuProxy` routing, 6 stealth JS Hook categories (`Cookie`, `Storage`, `Eval`, `JSON`, `Crypto`, `Fetch/XHR/WS`) with call stacks, persistent Cookie Manager, conditional breakpoints, REPL & 7 browser MCP tools |
| **22 AI Clients & Multi-Protocol Routing** | Hand-editing `~/.claude/`, `~/.gemini/`, `~/.dsh/` risks breaking configs; relay SSE streams hang | **22-Client AI Hub** + extensible custom CLI plugins: shared provider pool, dynamic model discovery, `$DSH_HOME/profiles` scanning & built-in `dsh web`, official 5h/weekly quota monitor, **4-protocol SSE auto-termination** (OpenAI/Anthropic/Responses/Gemini), non-invasive `In-App Only` isolation & golden-snapshot lossless `Global Terminal` restore |
| **Sync, Codec & Verification** | Manual config copying; web CyberChef + static curlconverter + hallucinated Frida 17 scripts | **AES-256-GCM 1:1 E2EE Cloud Sync** with 4-way visual conflict resolution + offline 3-column 85-op Codec Workbench + runnable 21-language cURL sandbox + **15 RE Skills** & `:18099/mcp` live verification |

---

## 2. Frequently Asked Questions

### Q1: What is MuProbe Agent, and who is it built for?
MuProbe Agent is an all-in-one desktop workbench for Android, iOS, and Web security auditing, protocol analysis, and AI-assisted reverse engineering. It serves mobile security researchers, penetration testers, CTF players, app developers debugging encrypted APIs, and AI coding-agent power users managing multiple CLIs.

### Q2: Is MuProbe Agent free? What operating systems are supported?
Yes. Desktop releases are free to download from [GitHub Releases](https://github.com/muyang520/MuProbe-Agent/releases/latest) with `SHA256SUMS.txt` verification:
- **macOS Apple Silicon (M1–M4)**: `MuProbeAgent-macOS-arm64.zip`
- **macOS Intel (`x86_64`)**: `MuProbeAgent-macOS-x86_64.zip`
- **Windows 10 / 11 (`x64`)**: `MuProbeAgent-Windows-x64.zip`
- **Linux (`x64`)**: `MuProbeAgent-Linux-x64.tar.gz`

One-line installers:
```bash
# macOS (Apple Silicon & Intel) / Linux x64
curl -fsSL https://muprobe.com/install.sh | bash
```
```powershell
# Windows 10/11 x64 PowerShell
irm https://muprobe.com/install.ps1 | iex
```
MuProbe does not lock users into proprietary AI tokens; you bring your own official CLI logins or API keys. The 10 bundled Mobile RE Agent Skills (`./skills/`) are open-sourced under the MIT license.

### Q3: What is new in v1.0.5?
- **Unified Android / Emulator / Jailbroken iOS + Host Multi-Version & Custom Frida Switcher (`Cmd+Opt+F` / `Ctrl+Alt+F`)**: Manages official (`16.x` / `17.x`) and custom/forked (`florida`, `hluda`, `strongr`, renamed) Frida binaries across Android phones, emulators, jailbroken iOS, and host computers with per-device saved path presets, 1-click stop-old/start-new restart, and automatic ADB Root + `adb forward`.
- **Desktop Android Emulator Auto-Discovery, Proxy & System CA**: Automatically detects and connects MuMu 12/Pro/6 (`16384`/`16416`/`16448`/`7555`), LDPlayer, Nox (`62001`), MEmu (`21503`), BlueStacks, Genymotion, and Android AVD; prefers `adb reverse` proxy binding with gateway fallback and multi-mode System Root CA injection (`Direct Root` / `su -c` / `su 0` / `adb root`).
- **App Cold-Start Full Traffic Capture & Ordered Request Chain to AI**: Adds `Cold-Start Capture`, `Multi-Select` (`Cmd/Ctrl+Click`), and `Send Ordered Chain to AI` (`Step 1 -> Step N`) to force-stop/relaunch target apps and feed chronological auth headers, `Set-Cookie`, and request/response previews to AI, plus automatic self-healing for empty traffic method filters.
- **Full Workbench V2, iOS Toolbox & 22-Client AI Hub**: Builds on `v1.0.4`'s multi-tab Companion Dock, 16-tool iOS jailbreak matrix & RootHide `.deb` converter, embedded JS reverse browser Cookie Manager, and 4-protocol SSE auto-termination across 15+ CLIs.

### Q4: Will managing Claude Code, Codex, Antigravity CLI, DeepSeek Harness, or Gemini CLI break my local setup?
No. Every client supports two explicit scopes:
1. **`In-App Only` (Recommended)**: Writes isolated runtime overlays under `~/.muscrcpy/runtime/<cli>/` with **zero edits** to host config files (`~/.claude/`, `~/.gemini/`, `~/.dsh/`, `~/.codex/`).
2. **`Global Terminal`**: Automatically captures a pre-takeover golden snapshot of your real native configuration before syncing, and surgically strips MuProbe injections for 100% lossless restore whenever you switch back.

### Q5: How does MuProbe Agent handle jailbroken iOS, RootHide `.deb` plugins, and custom Frida?
- **Jailbroken iOS (Rootless / RootHide / Rootful)**: Add `https://apt.muprobe.com/` in Sileo/Zebra or push `muprobe_agent v1.0.0` via desktop SSH (with automatic `mobile + sudo` privilege escalation) for 60FPS Wi-Fi mirroring, zero-Frida in-memory FairPlay decryption (`cryptid=0`), and 1-click proxy/CA provisioning.
- **RootHide `.deb` Conversion**: Dropping a Rootless `.deb` onto a RootHide device automatically detects the architecture mismatch and offers 1-click conversion with live streamed logs.
- **4-Layer Custom Frida (`Cmd+Opt+F` / `Ctrl+Alt+F`)**: Discovers standard or renamed/custom `frida-server` binaries, supports custom device paths/arguments and custom host Frida CLI paths, and launches wireless Frida on `0.0.0.0:<port>`.

### Q6: How does the Embedded JS Reverse Browser help with Web / H5 reverse engineering?
The multi-tab native WebView browser routes directly through `MuProxy` without modifying system proxy settings. It injects 6 stealth JS Hook categories (`Cookie`, `Storage`, `Eval`, `JSON`, `Crypto`, `Fetch/XHR/WebSocket`) with call-stack tracing, `document_start` anti-debugger bypass, a persistent Cookie Manager, conditional breakpoints, an interactive REPL, and 7 browser MCP tools so AI agents can inspect and instrument web apps side-by-side with live MITM packets.

### Q7: Why does macOS warn "App is damaged" on manual ZIP downloads?
Direct-download ZIPs are ad-hoc signed without commercial Apple notarization, so browsers add the macOS quarantine attribute. Installing via `curl -fsSL https://muprobe.com/install.sh | bash` clears it automatically; for manual downloads, move `MuProbeAgent.app` to `/Applications` and run:
```bash
xattr -cr /Applications/MuProbeAgent.app
```

### Q8: How do Bidirectional DLP and 1:1 Encrypted Cloud Sync protect sensitive data?
- **Bidirectional DLP**: Masks live `Authorization Bearer` tokens, `Cookie`s, JWTs, API keys, and phone numbers into `{{MU_*}}` placeholders before sending packets to cloud LLMs, restoring real values locally in returned scripts.
- **1:1 Zero-Knowledge E2EE Cloud Sync**: Encrypts all settings locally with **AES-256-GCM** using a passphrase that never leaves your machine. When devices diverge, MuProbe pauses overwrite and presents a 4-way visual Conflict Resolution dialog (Use Cloud / Use Local / Merge All Keys / Pause), automatically backing up configs to `~/.muscrcpy/sync_backups/` beforehand.

### Q9: Can I use the 10 open-source Mobile RE Agent Skills standalone?
Yes. All 10 skills under [`./skills/`](./skills/) follow the standard `SKILL.md` format with zero-dependency Python 3 stdlib scripts and Frida 16/17 compatible scripts. Copy them into `~/.claude/skills/` or `.agents/skills/` for Claude Code, Cursor, Antigravity, Codex, or OpenCode.

---

- **Official Website (EN / ZH)**: [https://muprobe.com/en](https://muprobe.com/en) · [https://muprobe.com/agent](https://muprobe.com/agent)
- **Head-to-Head Comparison**: [https://muprobe.com/compare](https://muprobe.com/compare)
- **Release Changelog & Atom Feed**: [`./CHANGELOG.md`](./CHANGELOG.md) · [https://muprobe.com/changelog.xml](https://muprobe.com/changelog.xml)
- **Machine-Readable Specs**: [`./llms.txt`](./llms.txt) · [`./llms-full.txt`](./llms-full.txt) · [https://muprobe.com/llms-full.txt](https://muprobe.com/llms-full.txt)
