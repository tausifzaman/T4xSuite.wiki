<div align="center">

<img src="https://raw.githubusercontent.com/tausifzaman/T4xSuite/main/assets/logo.png" alt="T4xSuite Logo" width="84" height="84" />

# T4xSuite Documentation & Technical Wiki

**Official Knowledge Base, Architecture Guide, and Feature Reference for T4xSuite**

[![Latest Release](https://img.shields.io/badge/Release-v1.0.0-080A0E?style=flat-square&logo=github&logoColor=D6B56D&color=D6B56D&labelColor=080A0E)](https://github.com/tausifzaman/T4xSuite/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%2010--15%20(API%2029--35)-080A0E?style=flat-square&logo=android&logoColor=D6B56D)](https://github.com/tausifzaman/T4xSuite)
[![Root](https://img.shields.io/badge/Root-Non--Root-080A0E?style=flat-square&color=55C99A)](https://github.com/tausifzaman/T4xSuite)
[![Trackers](https://img.shields.io/badge/Privacy-0%20Trackers-080A0E?style=flat-square&color=78B9E8)](https://github.com/tausifzaman/T4xSuite)

</div>

---

## Welcome to the T4xSuite Wiki

Welcome to the official documentation hub for **T4xSuite** (`dev.t4xsuite`), an open-source, non-root native Android HTTP/HTTPS intercepting proxy, per-app local VPN traffic capture engine, multi-tab HTTP/1.1 Repeater, and **Native AI Security Assistant** engineered for bug bounty hunters, penetration testers, security researchers, and mobile developers.

This wiki provides a complete reference covering every feature, workflow, system architecture layer, security boundary, technical limit, and roadmap milestone as of **v1.0.0 (`versionCode 10`)**.

---

## Table of Contents

1. [Current Release Overview (`v1.0.0`)](#1-current-release-overview-v100)
2. [Complete Feature Catalog](#2-complete-feature-catalog)
   - [2.1 Native AI Security Assistant](#21-native-ai-security-assistant)
   - [2.2 Dual-Mode HTTP/HTTPS Proxy (No-VPN & Per-App Local VPN)](#22-dual-mode-httphttps-proxy-no-vpn--per-app-local-vpn)
   - [2.3 Opt-In HTTPS Inspection & Inline Interception](#23-opt-in-https-inspection--inline-interception)
   - [2.4 Multi-Tab HTTP/1.1 Repeater, Rotate Split & Floating HTTP Keypad](#24-multi-tab-http11-repeater-rotate-split--floating-http-keypad)
   - [2.5 Offline Security Testing Toolkit (Decoder, Comparer, Intruder & Exports)](#25-offline-security-testing-toolkit-decoder-comparer-intruder--exports)
   - [2.6 Disk-Spooled Traffic History, Split Include/Exclude Filters & SAF Sessions](#26-disk-spooled-traffic-history-split-includeexclude-filters--saf-sessions)
   - [2.7 Isolated Testing Browser](#27-isolated-testing-browser)
   - [2.8 Isolated About & In-App OBSIDIAN Release Updater](#28-isolated-about--in-app-obsidian-release-updater)
3. [Step-by-Step User Guides](#3-step-by-step-user-guides)
4. [System Architecture & Data Flow](#4-system-architecture--data-flow)
5. [Security Boundaries, Privacy & Technical Limits](#5-security-boundaries-privacy--technical-limits)
6. [Known Limitations & Development Roadmap](#6-known-limitations--development-roadmap)
7. [Responsible Use & Legal Notice](#7-responsible-use--legal-notice)

---

## 1. Current Release Overview (`v1.0.0`)

| Subsystem | Status | Architecture & Capabilities |
| :--- | :--- | :--- |
| **Native AI Security Assistant** | Stable (`v1.0.0`) | Floating 85% OBSIDIAN modal with `@history`, `@repeater`, and `@proxy` context mentions; BYOK multi-provider profiles (**OpenAI** Responses/Chat, **OpenAI-Compatible**, **Anthropic** Messages); `/models` discovery; Android Keystore `AES-GCM` key storage; `Mask Auth`; native Markdown & scrollable table rendering; non-sending Repeater drafting. |
| **Dual-Mode Traffic Capture** | Stable (`v1.0.0`) | **In-App Browser Mode** (`127.0.0.1` loopback proxy, zero VPN) and **External Apps Mode** (consented per-app IPv4 `VpnService`, single-thread NIO `Selector` bridge, in-process Fake-IP DNS, and automatic QUIC-to-TCP fallback for Brave, Chrome, Firefox, and custom APKs). |
| **HTTPS MITM & Inline Editor** | Stable (`v1.0.0`) | Opt-in host-scoped leaf certificate generation signed by a local RSA-2048 CA encrypted in Android Keystore `AES-GCM`; live Android `UserCA` detection; inline raw request/response pausing & editing with automatic `Content-Length` repair. |
| **8-Tab Repeater & Floating KB** | Stable (`v1.0.0`) | Up to 8 independent tabs with safe close buttons; auto `cURL`-to-HTTP conversion; instant `Pretty \| Raw \| Hex \| Render` response viewer; full-screen 50/50 Landscape split (`Rotate`); draggable/resizable **Floating HTTP Keypad**; physical OTG keyboard shortcuts (`Ctrl+Enter`, `F5`, `Ctrl+Tab`). |
| **Offline Workbench Tools** | Stable (`v1.0.0`) | **Decoder & JWT Inspector/Tamperer**, line-by-line/side-by-side **Comparer**, sequential **Intruder Lite** (`§marker§` Number Range & Wordlist fuzzer up to 500 requests), and 1-tap **Copy as cURL / Python requests**. |
| **Disk-Spooled History & Split Filter** | Stable (`v1.0.0`) | App-private `cacheDir` body spooling (`10,000` exchanges / `48 MiB` metadata ring); async `30`-card paging; split `Request \| Response` detail inspector; **Include / Exclude** split filter modal with live auto-apply chips, 38-domain tracker exclusion, GraphQL/MIME/status filters, and SAF `.json` Save/Load. |
| **Isolated Testing Browser** | Stable (`v1.0.0`) | Obsidian dark-glass welcome home with `42×42` gold globe emblem, smart URL/Google Search capsule, `Mobile / Desktop` (`Linux x86_64`) viewport toggle, `LOAD_NO_CACHE` policy, and confirmed **Clear Data** wipe. |
| **About & OBSIDIAN Updater** | Stable (`v1.0.0`) | Sandboxed local `about.html` (`blockNetworkLoads = true`) with native external link routing and a scrollable OBSIDIAN GitHub release dialog featuring Markdown changelog rendering and direct `T4xSuite.apk` download. |

---

## 2. Complete Feature Catalog

### 2.1 Native AI Security Assistant
- **Floating OBSIDIAN Overlay Modal:**
  - Triggered directly from the **History** header (`@history`) and **Repeater** toolbar (`@repeater`), with `@proxy` support for paused inline exchanges.
  - Centered at `90%` width and `85%` inset-safe height with automatic IME/keyboard resize handling—no overlay permissions or WebViews used.
  - Closing or tapping outside hides the modal while keeping the live session alive in RAM (including across screen rotation).
- **Context Mentions & Smart Quick-Action Cards:**
  - Automatically attaches a removable champagne-gold context pill (`@history`, `@repeater`, `@proxy`) above the composer without cluttering raw input text.
  - Supports inline typed autocomplete and guarded gold/bold highlighting for `@history`, `@history#<id>`, `@repeater`, `@repeater#1..8`, and `@proxy`.
  - Context-aware empty-state hero with a **2×2 grid of immediate-send action cards** tailored to Repeater (explain request, find vulnerabilities, suggest payloads, rewrite request) or History/Proxy (summarize traffic, find auth/IDOR issues, spot sensitive data, audit endpoints).
- **Multi-Provider & Multi-Model Profiles (BYOK):**
  - Supports **OpenAI** (stateless `/v1/responses` SSE/JSON with automatic `/v1/chat/completions` fallback), **OpenAI-Compatible** gateways (auto-detecting Responses-only endpoints per base URL), and **Anthropic** (`/v1/messages` with ephemeral prompt caching).
  - Manage multiple profiles (`Add`, `Edit`, `Clone`, `Delete`, `Set Active`), fetch available models in one tap via `/models` with searchable multi-select confirmation, and customize user instructions (`agent.md`, up to `32 KiB`) alongside the built-in system guide (`assets/ai/app.md`).
- **Zero-Junk Lazy Context & Privacy Guardrails:**
  - Unconditionally excludes opaque `CONNECT` tunnels, static assets, and 38 tracker domains from `@history` context while collapsing duplicate polling requests.
  - **Mask Auth** defaults to `ON` (redacting `Authorization`, `Cookie`, and sensitive headers before sending to any AI provider), and API keys are encrypted at rest via Android Keystore `AES-GCM` (`t4xsuite.ai.storage.v1`).
  - AI responses can draft HTTP requests directly into an empty or new Repeater tab (`draftToRepeater`)—**never auto-sending** network traffic without explicit user confirmation.
- **Native Markdown & Scrollable Table Rendering:**
  - Renders headings, bold/italic emphasis, bullet lists, inline monospace code, fenced code blocks with **Copy** and **Send to Repeater** actions, and completed Markdown pipe tables inside horizontally scrollable native `TableLayout` cards.

---

### 2.2 Dual-Mode HTTP/HTTPS Proxy (No-VPN & Per-App Local VPN)
- **Mode 1 — In-App Browser (Zero-VPN Loopback Proxy):**
  - Binds strictly to `127.0.0.1` on an ephemeral port (handling up to `64` concurrent clients and `32` I/O workers with explicit `http/1.1` ALPN negotiation) and routes only T4xSuite's internal WebView via AndroidX `ProxyController`—requiring zero VPN profile or root access.
- **Mode 2 — External Apps (Non-Root Per-App Local VPN):**
  - Captures, decrypts, inspects, and modifies HTTP/HTTPS traffic from external browsers (**Brave**, **Chrome**, **Firefox**, **Kiwi**, **Opera**, **Edge**) and user-selected third-party APKs without root.
  - **Target App Picker:** Discovers launchable user apps via `<queries>` (`MAIN/LAUNCHER`, avoiding `QUERY_ALL_PACKAGES`), pins browsers at the top, provides live name/package search, a `Show system apps` toggle, and a rotating gold Font Awesome spinner during background discovery.
  - **IPv4-Only Local `VpnService` (`10.215.173.1/30`, MTU `1500`):** Routes only the user-selected app allowlist (`addAllowedApplication`) and omits IPv6 routes so browsers do not leak over uncaptured IPv6 paths.
  - **In-Process Fake-IP DNS & QUIC Auto-Downgrade:** Synthesizes deterministic `198.18.0.10`–`198.19.255.254` IPv4 mappings with EDNS0 `OPT` tolerance, answers `use-application-dns.net` with `NXDOMAIN` (signaling browsers to disable DoH), resets TCP/853 `SYN` packets with `RST+ACK` (falling back Android Private DNS to UDP/53), and replies to IPv4 UDP/443 with RFC 792 **ICMP Port Unreachable (`Type 3, Code 3`)** so Chromium/Brave seamlessly fall back from QUIC/HTTP3 to TCP HTTPS.
  - **Single-Thread Non-Blocking NIO Engine (`t4xsuite-vpn-nio`):** Multiplexes up to `256` TCP and `256` UDP flows on one daemon `Selector` (`select(1000L)` for minimal idle CPU/battery usage) with RFC 7323 Window Scaling, out-of-order segment reassembly, Fast Retransmit, Zero-Window Probes, clean post-EOF `FIN+ACK` handling, and `bind()`-before-`protect()` unbound socket protection.
- **Persistent Process Runtime (`ProxyRuntime` + `T4xProxyService`):**
  - Keeps the proxy listener, history, and interception queues alive across Activity recreation and app switching, backed by a silent `specialUse` foreground notification with live status counters and a one-tap **Stop** action.

---

### 2.3 Opt-In HTTPS Inspection & Inline Interception
- **Local Keystore-Backed CA:**
  - Generates an RSA-2048 Certificate Authority (`SHA256withRSA`, 10-year validity) encrypted at rest in `t4xsuite-ca.enc` via Android Keystore `AES-GCM` (`t4xsuite.ca.storage.v1`), and exports the public `.crt` certificate (`T4X-SUITE-CA.crt`) to `Download/T4X-SUITE` via MediaStore without storage permissions.
  - Automatically inspects `AndroidCAStore` (`user:` aliases) to display live trust status (**CA stored & installed in Android**) and auto-enables HTTPS inspection on proxy start when installed.
- **Inline Request & Response Interception:**
  - Toggle **HTTPS inspection**, **Request interception**, and **Response interception** independently in the **Proxy** tab.
  - Paused messages appear as inline rectangular cards showing method, truncated target URL, `Edit`, and `Forward`.
  - Expanding `Edit` opens a monospace editor supporting LF/CRLF line endings and automatic `Content-Length` recalculation while locking the original scheme and authority; decisions are atomic (`120s` timeout).

---

### 2.4 Multi-Tab HTTP/1.1 Repeater, Rotate Split & Floating HTTP Keypad
- **Multi-Session Tabs (`1` to `8`):**
  - Run up to `8` independent Repeater tabs (`1`, `2`, `3`, `+`) with separate request drafts, schemes (`HTTP` / `HTTPS`), response caches, and non-overlapping `48dp` select/close (`×`) targets.
  - Sending an origin-form or absolute-URL request automatically strips `Proxy-Connection`, sets `Connection: close`, normalizes missing trailing blank lines after headers, and connects directly via `Socket(Proxy.NO_PROXY)` with strict platform TLS verification.
- **Auto `cURL`-to-Raw-HTTP Import:**
  - Paste single-line or multiline `curl` commands (with backslash continuations, ANSI-C quoting, `-X`, `-H`, `-d`/`--data-raw`, `-F`, `-A`, `-e`, `-b`, `-u`, `-I`, `-G`) directly into the editor for automatic conversion into clean HTTP/1.1 requests.
- **Instant 4-Mode Response Viewer (`Pretty | Raw | Hex | Render`):**
  - Precomputes all projections on a background worker so switching modes is instantaneous:
    - **Pretty:** Syntax-highlighted headers plus display-only dechunking, bounded `gzip`/`deflate` decompression, and iterative indented JSON formatting (`262,144` char cap).
    - **Raw:** Exact captured ISO-8859-1 wire text (`2 MiB` capture cap) with full selection support.
    - **Hex:** Classic 8-digit offset, hex columns, and ASCII sidebar dump for the first `16 KiB` of wire bytes.
    - **Render:** Native `fitCenter` image preview (PNG, JPEG, WebP, GIF, BMP, ICO, sampled safely to `≤2048px` / `1M` pixels) over a dark checkerboard, safe stripped HTML/SVG text preview, or binary fallback notice.
- **Landscape 50/50 Split Workspace (`Rotate`):**
  - Tap **Rotate** to lock landscape orientation, hide global header/dock chrome, and display **Request (Left)** and **Response (Right)** side-by-side in a 50/50 split workspace.
- **Draggable & Resizable Floating HTTP Keypad (`Float KB`):**
  - Dedicated top-level transparent overlay keypad tailored for rapid HTTP crafting without blocking panes:
    - **Keys & Layout:** 8 equal-height rows with proportional `9–14sp` keys (`QWERTY`/`Shift`, digits, `/ : ? & = { } [ ] " ' \ - _`, `Space`, `Tab`, `Enter`, `Backspace`, `Paste`, and confirmed `Clear`) feeding a batched `InputConnection`.
    - **Drag & Resize:** Move freely across the inset-safe Repeater viewport via the top drag handle and resize dynamically (`240–1200dp` width × `144–640dp` height) via corner drag handles or `Width −/+` and `Height −/+` controls.
    - **Hardware OTG Shortcuts:** Full support for external USB/Bluetooth keyboards (`Ctrl+Enter` or `F5` to Send, `Ctrl+Tab` / `Ctrl+Shift+Tab` to cycle tabs, `Esc` to dismiss keypad).

---

### 2.5 Offline Security Testing Toolkit (Decoder, Comparer, Intruder & Exports)
- **Decoder & JWT Inspector / Tamperer:**
  - Encode and decode UTF-8 text across **Base64**, **URL**, **HTML entities**, **Hex**, **Unicode (`\uXXXX`)**, and **Gzip** (Base64 wire representation).
  - Automatically detects three-part `eyJ...` **JWT** tokens, pretty-prints JSON Header and Payload claims, evaluates numeric `exp` expiration status, and allows editing claims to generate unsigned (`alg:none` or preserved-header empty-signature) test tokens.
- **Comparer:**
  - Load any two captured or drafted requests/responses into **Slot A** and **Slot B** from History or Repeater and run a background LCS diff (`≤2,000` lines/side) in **Line-by-Line** or **Side-by-Side** mode with emerald additions, coral removals, and byte/status deltas.
- **Intruder Lite:**
  - Wrap `1` to `16` payload positions with `§marker§`, choose **Number Range** (`From / To / Step`) or **Wordlist** (multiline text or SAF `.txt` file up to `256 KiB`), and run up to `500` sequential preflight-validated requests (`150–300ms` pacing) while inspecting `Payload | Status | Length | Time (ms)` results live.
- **One-Tap Code Exports:**
  - Export any request from Repeater or History as a shell-escaped **`cURL`** command (`--data-raw`, path/globbing disabled) or a **`Python requests`** snippet (`timeout=30`, `allow_redirects=False`).

---

### 2.6 Disk-Spooled Traffic History, Split Include/Exclude Filters & SAF Sessions
- **Zero-ANR Disk-Spooled Ring Buffer:**
  - Offloads heavy request/response bodies to `cacheDir/t4x_history_spool/bodies.bin` on a background writer while keeping up to `10,000` newest-first metadata snapshots in a `48 MiB` memory ring.
  - Renders `30` cards initially (`+100` on **Load older**), masks sensitive headers (`Set-Cookie`, `WWW-Authenticate`) in summaries, and opens a split **`Request | Response`** lazy inspector on **Details +**.
- **Split Include / Exclude Filter Modal & Full-Body Search:**
  - Floating OBSIDIAN dialog featuring **Include** (emerald) and **Exclude** (coral) tabs with live auto-apply slim toggle chips and latest-wins mutual exclusion across overlapping status codes (`1xx`–`5xx`) and MIME types (`JS`, `JSON`).
  - Supports wildcard domain/URL include/exclude rules, MIME filters (`JS`, `JSON`, `GRAPHQL`), asset/noise toggles (`Images`, `Trackers` [38-domain list], `Fonts`, `CSS`, `JS`, `CONNECT tunnels` hidden by default, `Media`, `HTML`, `JSON`), custom extensions, case-insensitive keyword search across URLs/headers/bodies, and an offline `.har` audit viewer.
- **Zero-Permission SAF Session Save / Load:**
  - Export or restore complete capture sessions as versioned `.json` files via Android's Storage Access Framework (`ACTION_CREATE_DOCUMENT` / `ACTION_OPEN_DOCUMENT`) without requesting storage permissions.

---

### 2.7 Isolated Testing Browser
- **Modern Obsidian Home & Smart Address Bar:**
  - Launches offline (`about:blank`) over the native obsidian wallpaper with a `42×42` champagne-gold globe emblem, **T4X BROWSER** title, interactive tap-to-focus search capsule, and live `JS Engine Ready` indicator.
  - Automatically distinguishes full `http://`/`https://` URLs, bare domains or `localhost`/IPv4 hosts (defaulting to HTTPS), and keyword queries (routed to Google Search).
- **Mobile / Desktop Viewport & Clear Data:**
  - Switch between standard Mobile mode and a framed **Desktop (`Linux x86_64`)** viewport in one tap during an active session.
  - Enforces `LOAD_NO_CACHE` and provides a confirmed **Clear Data** action that wipes WebView cache, cookies, `WebStorage`, form autocomplete, and navigation history.

---

### 2.8 Isolated About & In-App OBSIDIAN Release Updater
- **Sandboxed About View:**
  - Loads bundled `file:///android_asset/about.html` inside a transparent full-width WebView with `blockNetworkLoads = true`, `javaScriptEnabled = false`, and an exact asset allowlist (`about.html`, `pic.jpg`, `ic_t4xsuite.svg`), routing external links safely to the system browser.
- **OBSIDIAN Release Checker & Direct APK Download:**
  - Tapping **Check update** queries GitHub's latest release API on a background worker and presents an OBSIDIAN dialog with installed/latest version badges, a scrollable native Markdown changelog viewer, and a one-tap **Download APK** action (`T4xSuite.apk`).

---

## 3. Step-by-Step User Guides

### A. Installing the Local CA for HTTPS Inspection
1. Open **T4xSuite** and switch to the **Proxy** tab.
2. Tap **Generate CA** (or **Export CA certificate**) to save `T4X-SUITE-CA.crt` into `Download/T4X-SUITE`.
3. Open Android **Settings > Security & privacy > More security settings > Encryption & credentials > Install a certificate > CA certificate** (menu wording varies by OEM) and select `T4X-SUITE-CA.crt`.
4. Return to **T4xSuite**—the status will automatically update to **CA stored & installed in Android**.

### B. Capturing Traffic (In-App Browser vs. External Apps)
- **In-App Browser (No VPN):** Keep **In-App Browser** selected in the **Proxy** tab, tap **Start proxy**, and browse in the **Browser** tab (or type a URL directly in **Browser** and confirm **Start & continue**).
- **External Browsers & APKs (Per-App VPN):** Switch to **External Apps (VPN)** in the **Proxy** tab, tap **Select Apps** to pick **Brave**, **Chrome**, or any target APK, tap **Start VPN & proxy**, and approve Android's local VPN prompt.

### C. Analyzing Traffic with the AI Security Assistant
1. Open the **History** or **Repeater** tab and tap the champagne-gold **AI sparkle** button.
2. Tap the model selector in the modal header (or **Settings**) to add your **OpenAI**, **OpenAI-Compatible**, or **Anthropic** API key and select a model.
3. Ask a question or tap one of the **2×2 quick-action cards**—`@history` or `@repeater` is automatically attached (and sanitized with **Mask Auth**).
4. Tap **Send to Repeater** on any AI-generated HTTP snippet to load it into a clean Repeater tab for manual verification.

---

## 4. System Architecture & Data Flow

```text
ProxyRuntime / T4xProxyService / T4xVpnService (Process Singleton Scope)
  ├─ LocalProxy (127.0.0.1:<ephemeral>, 64 clients, 32 workers)
  │    ├─ HTTP/1.1 → strict parse → optional inline pause → upstream TCP
  │    ├─ HTTPS (inspection off) → opaque CONNECT TCP tunnel
  │    ├─ HTTPS (inspection on) → verified upstream TLS + host leaf CA → inline pause/History
  │    └─ Bodies → cacheDir/t4x_history_spool/bodies.bin (10,000-row / 48 MiB metadata ring)
  └─ External Apps Mode → Consented IPv4 TUN (10.215.173.1/30) → TunPacketEngine
       ├─ UDP/53 → In-process Fake-IP DNS (198.18.0.10–198.19.255.254, DoH canary NXDOMAIN)
       ├─ TCP/853 SYN → Immediate RST+ACK (Android Private DNS fallback to UDP/53)
       ├─ IPv4 UDP/443 → RFC 792 ICMP Type 3 Code 3 Port Unreachable (QUIC → TCP fallback)
       └─ TCP/UDP Flows → Single t4xsuite-vpn-nio Selector (256 TCP / 256 UDP protected channels)
            ├─ TLS (ClientHello/Fake-IP/SNI) → loopback CONNECT → LocalProxy
            ├─ Plain HTTP → origin-to-absolute rewrite → LocalProxy
            └─ Raw TCP / Other UDP → direct protected channels

ProxyActivity (Main UI Thread — T4X OBSIDIAN Native Views)
  ├─ Browser Tab → AndroidX ProxyController → 127.0.0.1:<port>
  ├─ Proxy Tab → Dual-Mode switcher, AppScopeStore picker, inline paused cards & CA lab
  ├─ History Tab → Async worker filter/search + 30-card paging + Split Include/Exclude modal
  ├─ Repeater Tab → 8-tab editor, Rotate 50/50 split, Floating HTTP Pad & Decoder/Comparer/Intruder
  ├─ AI Modal (AiWindowController) → Daemon worker → OpenAI / OpenAI-Compatible / Anthropic (Direct TLS)
  └─ About Tab → Sandboxed asset-only WebView + GitHub release API checker
```

---

## 5. Security Boundaries, Privacy & Technical Limits

### Security & Privacy Architecture
- **Minimal Permission Footprint:** Declares only `INTERNET`, `ACCESS_NETWORK_STATE`, `FOREGROUND_SERVICE` (`specialUse`), `POST_NOTIFICATIONS`, and signature-protected `BIND_VPN_SERVICE`. Never requests storage permissions, `QUERY_ALL_PACKAGES`, Accessibility Services, Device Admin, Location, Camera, Contacts, or root.
- **Cryptographic Key Isolation:** Both the local RSA-2048 CA private key (`t4xsuite-ca.enc`) and AI provider API keys (`t4x_ai/profiles.enc`) are encrypted at rest with `AES-GCM` using non-exportable Android Keystore keys (`t4xsuite.ca.storage.v1` and `t4xsuite.ai.storage.v1`).
- **Strict Upstream TLS Verification:** Neither LocalProxy, Repeater, nor the AI client ever disables certificate chain or hostname verification. Certificate pinning and invalid upstream certificates fail closed.
- **No Cloud Backup or Telemetry:** `android:allowBackup="false"` prevents sensitive keys/sessions from syncing to cloud backups, and the APK includes **0 analytics or crash-tracking SDKs**.

### Operational & Memory Limits

| Subsystem | Limit / Guardrail |
| :--- | :--- |
| **Loopback Proxy** | `127.0.0.1` only; `64` max active clients; `32` I/O workers; `64`-task bounded queue; `120s` interception decision timeout |
| **History & Body Spool** | `10,000` metadata exchanges / `48 MiB` metadata ring; raw bodies spooled in `cacheDir`; `30` initial cards (`+100` Load older) |
| **SAF Session Export/Import** | Version-1 UTF-8 JSON (`Base64` byte fields); `96 MiB` max file size; `10,000` records max; atomic swap on valid import |
| **Repeater & Floating Pad** | `8` independent tabs; `2 MiB` wire capture per response; `16 KiB` UI Hex dump; Floating Pad `240–1200dp` × `144–640dp` (`9–14sp` keys) |
| **Offline Tools** | Decoder/Comparer `256 Ki` chars (`≤2,000` diff lines/side); Intruder Lite `≤500` requests, `1–16` markers, `150–300ms` delay |
| **Per-App VPN & Fake-IP DNS** | IPv4-only MTU `1500`; `256` TCP + `256` UDP flows on 1 NIO `Selector`; `256 KiB` flow buffers / `2 MiB` scaled window; `4,096` Fake-IP domains |
| **AI Context & Safety** | `@history` max `60` rows / `25` collapsed lines; `40`-message / `180,000`-char prompt budget; max `4` tool rounds; `Mask Auth` on by default |

---

## 6. Known Limitations & Development Roadmap

### Known Limitations
- **HTTP/1.1 Interception Scope:** Inline interception supports HTTP/1.1 messages; HTTP/2 multiplexing, raw WebSocket frame editing, and `Expect: 100-continue` upgrades fail closed.
- **Certificate Pinning & System CA Policies:** Apps enforcing custom certificate pinning or Android 7+ Network Security Configurations that exclude user-installed CAs will reject MITM inspection unless tested in authorized debug builds.
- **VPN Transport Scope:** External VPN mode routes IPv4 TCP/UDP for explicitly selected apps only; fragmented IPv4 packets and non-TCP/UDP protocols are dropped rather than forwarded.

### Roadmap
- [x] **Dual-Mode Per-App Local VPN Engine (`v0.9.0`):** Capture external browsers (Brave, Chrome, Firefox) and third-party APKs without root via single-thread NIO `Selector` and Fake-IP DNS.
- [x] **Disk-Spooled Zero-ANR History & Split Inspector (`v0.9.0`):** Offload bodies to `cacheDir` with split `Request | Response` inspection.
- [x] **Native AI Security Assistant (`v1.0.0`):** Multi-provider BYOK AI modal (`@history`, `@repeater`, `@proxy`), Keystore encryption, Markdown tables, and safe Repeater drafting.
- [x] **Split Include / Exclude History Filter (`v1.0.0`):** Live emerald/coral toggle tabs, tracker blocking, and MIME/status filtering.
- [ ] **WebSocket & HTTP/2 Frame Inspection:** Extend proxy framing beyond HTTP/1.1 to inspect WebSocket messages and multiplexed streams.
- [ ] **Automated Match & Replace Rules:** Regex-based header and body rewrite rules for live proxy traffic.
- [ ] **Off-Thread RSA CA Key Generation:** Move initial 2048-bit keypair generation off the main UI thread for older devices.

---

## 7. Responsible Use & Legal Notice

**T4xSuite** is developed strictly for authorized penetration testing, security auditing, educational research, and debugging applications or infrastructure that you own or have explicit written permission to test. Unauthorized interception or testing of third-party systems is prohibited.

<div align="center">

Maintained by **[Tausif Zaman](https://tausifzaman.online)** · Founder, **T4X Protection**

[Repository](https://github.com/tausifzaman/T4xSuite) · [Releases](https://github.com/tausifzaman/T4xSuite/releases/latest) · [Report an Issue](https://github.com/tausifzaman/T4xSuite/issues)

</div>