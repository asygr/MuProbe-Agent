<p align="center">
  <img src="./assets/logo.svg" width="72" alt="MuProbe Agent Logo" />
</p>

<h1 align="center">MuProbe Agent</h1>

<p align="center">
  Cross-platform desktop workbench for mobile security research and protocol analysis — combining real-device control, full-protocol packet capture, an embedded JS reverse-engineering browser, and a unified multi-agent hub.
</p>

<p align="center">
  <a href="./README_EN.md">English</a> ·
  <a href="./README.md">简体中文</a> ·
  <a href="https://github.com/muyang520/MuProbe-Agent/releases/latest">Download v1.0.5</a> ·
  <a href="./docs/USER_GUIDE.md">User Guide (ZH)</a> ·
  <a href="./FAQ_EN.md">FAQ (EN)</a> ·
  <a href="./FAQ.md">FAQ (ZH)</a> ·
  <a href="https://muprobe.com/compare">Compare</a> ·
  <a href="./skills/">Open-Source Skills</a> ·
  <a href="./CHANGELOG.md">Changelog</a> ·
  <a href="https://muprobe.com">Website</a>
</p>

<p align="center">
  <a href="https://github.com/muyang520/MuProbe-Agent/releases/latest"><img src="https://img.shields.io/badge/Release-v1.0.5-334155?style=flat-square" alt="Release v1.0.5" /></a>
  <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-475569?style=flat-square" alt="Platforms" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/Skills%20License-MIT-64748B?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <img src="./assets/screenshots/01-devices-fleet.png" width="920" alt="MuProbe Agent Workbench" />
</p>

---

## Overview

**MuProbe Agent** is a native desktop application built with `Rust + Tauri v2 + Go + C/SDL2`. It consolidates real-device mirroring, HTTPS/WebSocket/gRPC interception, WebView JavaScript instrumentation, codec/cURL testing, and local AI CLI management into a single workspace backed by local SQLite storage with Chinese and English UI support.

### Core Modules

| Module | Capabilities |
| :--- | :--- |
| **Workbench V2 Multi-Tab UI** | Multi-tab editor groups, Companion Dock (AI Assistant + Embedded Browser side-by-side), pinned tabs, bottom Codec/Log utility panel, `Cmd+K` / `Ctrl+K` Global Command Palette, and 1-click reverse-engineering scene presets. |
| **Device Control & iOS Toolbox** | 60FPS screen mirroring and control for Android and jailbroken iOS (Rootless / RootHide / Rootful via `muprobe_agent`), plus driverless AirPlay mirroring (`MuAirPlay`) for non-jailbroken iOS. The **iOS Toolbox** bundles USB diagnostics, an updatable 16-tool jailbreak matrix (iPhone 6 to latest & iPad M2), local IPA signing, resumable OpenSSH/Sileo QR onboarding, live-log RootHide Rootless `.deb` conversion, zero-Frida in-memory decryption (`cryptid=0`), and 4-layer custom/renamed wireless Frida launch (`⌘⌥F`). |
| **Full-Protocol Proxy (`MuProxy`)** | Single-port HTTP / HTTPS MITM / HTTP2 / WebSocket frame inspection / gRPC / SOCKS5 / HTTP3 downgrade. Offers 20 payload views, a 9-in-1 rule engine with `*` wildcard matching, ascending/descending sort toggle, custom signing CA chain `.pem` hot-swap (`mitmproxy-ca.pem` compatible), local process attribution, and A/B packet diffing. |
| **Embedded JS Reverse Browser** | Multi-tab native WebView with mobile UA switching, full Cookie Manager & session persistence, F12 full network capture, 6 JS Hook categories (Cookie / Storage / Eval / JSON / Crypto / Fetch·XHR·WebSocket) with stack traces, conditional breakpoints, interactive REPL, and 7 browser MCP tools. |
| **Multi-Agent AI Hub** | Unified provider, dynamic model discovery, and per-CLI customization across 22 CLI and desktop clients — including Claude Code, Codex, Antigravity CLI (`agy`), DeepSeek Harness (`dsh` with `$DSH_HOME/profiles` scanning & built-in Web UI), Gemini CLI, OpenCode, Kimi Code, Qoder, CodeBuddy, Cline, Grok Build, Pi, MiniMax Code, Copilot CLI, ZCode, and WorkBuddy — plus extensible custom CLI plugins. Features shared provider pools, 4-protocol SSE auto-termination (OpenAI / Anthropic / Responses / Gemini), official quota monitoring, non-invasive `In-App Only` isolation, lossless golden-snapshot `Global Terminal` restore, `:18099/mcp` tooling, and parallel Chat / PTY TUI tabs. |
| **Codec Sandbox & E2EE Sync** | Fixed 3-column codec workbench (85 operations), runnable `curl → 21 languages` code generator (15s local sandbox or zero-dependency HTTP replay), and `AES-256-GCM` 1:1 cross-device cloud sync with interactive conflict resolution. |

---

## Installation

### Command Line

```bash
# macOS (Apple Silicon / Intel) & Linux x64
curl -fsSL https://muprobe.com/install.sh | bash
```

```powershell
# Windows 10 / 11 (x64) PowerShell
irm https://muprobe.com/install.ps1 | iex
```

### Manual Download

Download the package for your platform from [GitHub Releases](https://github.com/muyang520/MuProbe-Agent/releases/latest):

| Platform | Package | First-Run Note |
| :--- | :--- | :--- |
| **macOS (Apple Silicon)** | `MuProbeAgent-macOS-arm64.zip` | Move to `/Applications`; if Gatekeeper warns, run `xattr -cr /Applications/MuProbeAgent.app` |
| **macOS (Intel `x86_64`)** | `MuProbeAgent-macOS-x86_64.zip` | Same as above: `xattr -cr /Applications/MuProbeAgent.app` |
| **Windows 10 / 11 (`x64`)** | `MuProbeAgent-Windows-x64.zip` | Extract all files and run `MuProbeAgent.exe` (click *More info → Run anyway* if SmartScreen prompts) |
| **Linux (`x64`)** | `MuProbeAgent-Linux-x64.tar.gz` | On Ubuntu / Debian, install `sudo apt install -y libwebkit2gtk-4.1-0 adb zenity xclip` |

> In-app updates with SHA-256 verification are available under **About** in the lower-left sidebar.

---

## Open-Source Mobile RE Agent Skills ([`./skills/`](./skills/))

This repository open-sources 10 production mobile reverse-engineering `SKILL.md` playbooks and helper scripts under the MIT license. Python triage scripts rely solely on the Python 3 standard library, and Frida scripts target Frida 16 / 17 APIs:

| # | Skill | Scripts | Scope |
| :---: | :--- | :--- | :--- |
| 01 | [`android-dex-unpacking`](./skills/android-dex-unpacking/SKILL.md) | [`apk_packer_detector.py`](./skills/android-dex-unpacking/scripts/apk_packer_detector.py) | APK signature block parsing and packer / framework classification |
| 02 | [`flutter-https-capture`](./skills/flutter-https-capture/SKILL.md) | [`frida17_flutter_boringssl_bypass.js`](./skills/flutter-https-capture/scripts/frida17_flutter_boringssl_bypass.js) | Flutter traffic capture workflow and deferred BoringSSL hook |
| 03 | [`android-frida-hook`](./skills/android-frida-hook/SKILL.md) | [`frida17_android_swiss_army.js`](./skills/android-frida-hook/scripts/frida17_android_swiss_army.js) | Frida 17 safe APIs, overload traversal, and multi-ClassLoader fallback |
| 04 | [`so-jni-triage`](./skills/so-jni-triage/SKILL.md) | [`elf_so_triage.py`](./skills/so-jni-triage/scripts/elf_so_triage.py)<br>[`frida17_jni_and_init_tracer.js`](./skills/so-jni-triage/scripts/frida17_jni_and_init_tracer.js) | Native SO triage, crypto constant scan, `RegisterNatives` tracing, Unidbg workflow |
| 05 | [`ios-macho-re`](./skills/ios-macho-re/SKILL.md) | [`macho_ipa_triage.py`](./skills/ios-macho-re/scripts/macho_ipa_triage.py) & 4 JS scripts | Mach-O `cryptid` check, CommonCrypto tracing, network & anti-debug probes |
| 06 | [`anti-analysis-bypass`](./skills/anti-analysis-bypass/SKILL.md) | [`frida17_anti_detect_probe.js`](./skills/anti-analysis-bypass/scripts/frida17_anti_detect_probe.js) | Anti-debug / anti-Frida thread and inline `svc` detection probes |
| 07 | [`il2cpp-hermes-miniapp`](./skills/il2cpp-hermes-miniapp/SKILL.md) | [`engine_artifact_triage.py`](./skills/il2cpp-hermes-miniapp/scripts/engine_artifact_triage.py) | Unity IL2CPP, React Native Hermes, and mini-program artifact triage |
| 08 | [`protocol-sign-reconstruct`](./skills/protocol-sign-reconstruct/SKILL.md) | [`http_packet_differ.py`](./skills/protocol-sign-reconstruct/scripts/http_packet_differ.py) | Multi-request normalization diff and 1:1 ground-truth vector verification |
| 09 | [`mobile-auto-re-orchestrator`](./skills/mobile-auto-re-orchestrator/SKILL.md) | [`evidence_bus.py`](./skills/mobile-auto-re-orchestrator/scripts/evidence_bus.py) | Multi-stage SHA-256 evidence bus for auditable AI-assisted analysis |
| 10 | [`idroid-sandbox-re`](./skills/idroid-sandbox-re/SKILL.md) | MCP integration | ARM64 iOS user-space sandbox deployment and syscall tracing |

### Installing Skills Standalone

```bash
git clone https://github.com/muyang520/MuProbe-Agent.git

# Claude Code
mkdir -p ~/.claude/skills && cp -r MuProbe-Agent/skills/* ~/.claude/skills/

# Workspace-level (Antigravity / Cursor / Codex / OpenCode)
mkdir -p .agents/skills && cp -r MuProbe-Agent/skills/* .agents/skills/
```

---

## Acknowledgements

MuProbe Agent builds upon and draws inspiration from open-source projects including [Tauri](https://github.com/tauri-apps/tauri), [scrcpy](https://github.com/Genymobile/scrcpy), [Frida](https://github.com/frida/frida), [xterm.js](https://github.com/xtermjs/xterm.js), [pymobiledevice3](https://github.com/doronz88/pymobiledevice3), and [Magpie](https://github.com/nicepkg/magpie).

---

## Links & Community

Maintained by **Muyang ([@muyang520](https://github.com/muyang520))**:

- Website: [muprobe.com](https://muprobe.com)
- Issues & Feedback: [GitHub Issues](https://github.com/muyang520/MuProbe-Agent/issues)
- Bilibili: [和沐阳学逆向与Ai](https://space.bilibili.com/439348342)
- X (Twitter): [@muyang9459486](https://x.com/muyang9459486)

---

## Legal & Disclaimer

MuProbe Agent, its companion jailbreak components, and all open-source documentation and scripts in this repository ([`MIT License`](./LICENSE); see [`SECURITY.md`](./SECURITY.md) and [`CONTRIBUTING.md`](./CONTRIBUTING.md)) are strictly intended for authorized security auditing, defensive research, education, and CTF competitions. Unauthorized access, circumvention, or misuse is strictly prohibited, and users bear full responsibility for compliance with applicable laws.
