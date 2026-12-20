<div align="center">

<img src="https://raw.githubusercontent.com/tausifzaman/T4xSuite/main/assets/logo.png" alt="T4xSuite Logo" width="84" height="84" />

# T4xSuite Documentation & Technical Wiki

**Official Knowledge Base, Architecture Guide, and Feature Reference for T4xSuite**

[![Latest Release](https://img.shields.io/badge/Release-v1.5.0-080A0E?style=flat-square&logo=github&logoColor=D6B56D&color=D6B56D&labelColor=080A0E)](https://github.com/tausifzaman/T4xSuite/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%2010--15%20-080A0E?style=flat-square&logo=android&logoColor=D6B56D)](https://github.com/tausifzaman/T4xSuite)
[![Root](https://img.shields.io/badge/Root-Non--Root-080A0E?style=flat-square&color=55C99A)](https://github.com/tausifzaman/T4xSuite)
[![Trackers](https://img.shields.io/badge/Privacy-0%20Trackers-080A0E?style=flat-square&color=78B9E8)](https://github.com/tausifzaman/T4xSuite)

</div>

---

## Welcome to the T4xSuite Wiki

Welcome to the official documentation hub for **T4xSuite** (`dev.t4xsuite`), an open-source, non-root native Android HTTP/HTTPS intercepting proxy with **HTTP/2, WebSocket, SSE & gRPC** support, a per-app local VPN traffic capture engine, multi-tab HTTP/1.1 Repeater, modular **`.t4x` Hub Workbench**, and **Native AI Security Assistant** engineered for bug bounty hunters, penetration testers, security researchers, and mobile developers.

This wiki provides a complete reference covering every feature, workflow, system architecture layer, security boundary, technical limit, and roadmap milestone.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Complete Feature Catalog](#2-complete-feature-catalog)
   - [2.1 Native AI Security Assistant](#21-native-ai-security-assistant)
   - [2.2 Dual-Mode HTTP/HTTPS Proxy (No-VPN & Per-App Local VPN)](#22-dual-mode-httphttps-proxy-no-vpn--per-app-local-vpn)
   - [2.3 Opt-In HTTPS Inspection, Match & Replace & Inline Interception](#23-opt-in-https-inspection-match--replace--inline-interception)
   - [2.4 Live Sitemap Discovery](#24-live-sitemap-discovery)
   - [2.5 Multi-Tab HTTP/1.1 Repeater, Rotate Split & Floating HTTP Keypad](#25-multi-tab-http11-repeater-rotate-split--floating-http-keypad)
   - [2.6 Offline Security Testing Toolkit (Decoder, Comparer, Intruder & Exports)](#26-offline-security-testing-toolkit-decoder-comparer-intruder--exports)
   - [2.7 Disk-Spooled Traffic History, Protocol Pills, Split Filters & SAF Sessions](#27-disk-spooled-traffic-history-protocol-pills-split-filters--saf-sessions)
   - [2.8 Modular HUB Workbench & GitHub `.t4x` Store](#28-modular-hub-workbench--github-t4x-store)
   - [2.9 Isolated Testing Browser & Cookie Editor](#29-isolated-testing-browser--cookie-editor)
   - [2.10 Isolated About & In-App OBSIDIAN Release Updater](#210-isolated-about--in-app-obsidian-release-updater)
3. [Step-by-Step User Guides](#3-step-by-step-user-guides)
4. [System Architecture & Data Flow](#4-system-architecture--data-flow)
5. [Security Boundaries, Privacy & Technical Limits](#5-security-boundaries-privacy--technical-limits)
6. [Known Limitations & Development Roadmap](#6-known-limitations--development-roadmap)
7. [Responsible Use & Legal Notice](#7-responsible-use--legal-notice)

---

## 1. Overview

| Subsystem | Architecture & Capabilities |
| :--- | :--- |
| **Native AI Security Assistant** | In-app OBSIDIAN modal with `@history`, `@repeater`, and `@proxy` context mentions; BYOK multi-provider profiles (**OpenAI** Responses/Chat, **OpenAI-Compatible**, **Anthropic** Messages); `/models` discovery; Android Keystore `AES-GCM` key storage; `Mask Auth`; native Markdown & scrollable table rendering; non-sending Repeater drafting. |
| **Dual-Mode Traffic Capture** | **In-App Browser Mode** (`127.0.0.1` loopback proxy with `128` clients / `128` workers, `>1 MiB` streaming uploads up to `256 MiB`, staggered IPv4-first connect racing, deadline-bounded verified TLS failover, and HTTP/2 (`h2`) / HTTP/1.1 ALPN negotiation) and **External Apps Mode** (consented per-app local `VpnService` backed by native Rust `libt4x_core.so` + Kotlin NIO engine, single unified foreground notification in VPN mode, in-process Fake-IP DNS, IPv6 `::/0` fast-fallback, and automatic QUIC-to-TCP fallback). |
| **HTTPS MITM, Rules & Inline Interception** | Opt-in host-scoped leaf certificate generation signed by a local RSA-2048 CA encrypted in Android Keystore `AES-GCM`; **HTTP/2, WebSocket, SSE & gRPC** live capture; Burp-style **7-type Match & Replace rules**; dedicated **Request** tab with FIFO `#N` paused cards, compressed response previews (`Gzip`/`Deflate`/`Brotli`/`Zstd`), **Drop All / Forward All** bulk controls, and customizable **Intercept Rules**. |
| **Live Sitemap Discovery** | Opt-in progressive endpoint tree inside **Proxy** mining live/existing History metadata, `robots.txt` directives, soft-404 baseline calibration, live search/filters, and one-tap unsent Repeater drafts. |
| **8-Tab Repeater & Floating KB** | Up to `8` independent tabs with safe close buttons; auto `cURL`-to-HTTP conversion; bracketed IPv6 URL support (`http://[::1]/`); instant `Pretty \| Raw \| Hex \| Render` response viewer with native Rust **Brotli (`br`)**, **Zstd**, Gzip, and Deflate decompression + `64 KiB` windowed chunk loading; 50/50 Landscape split (`Rotate`); draggable/resizable **Floating HTTP Keypad**; OTG shortcuts (`Ctrl+Enter`, `F5`, `Ctrl+Tab`). |
| **Offline Workbench Tools** | **Decoder & JWT Inspector/Tamperer**, linear-space line-by-line/side-by-side **Comparer**, sequential **Intruder Lite** (`§marker§` Number Range & Wordlist fuzzer up to 500 requests), and 1-tap **Copy as cURL / Python requests**. |
| **Disk-Spooled History & Split Filter** | Bounded `64 MiB` A/B rotating `cacheDir` body spool (`16 MiB` per-body streaming cap, `64 KiB` windowed reader) + `10,000` exchanges / `48 MiB` metadata ring; **`All \| HTTP \| WebSocket \| SSE \| gRPC`** protocol filter pills; **swipe-to-delete** rows and a new **Clear** button; automatic pruning of superseded `CONNECT` entries on decrypted inner HTTP capture; async `30`-card paging; split `Request \| Response` detail inspector with full unmasked headers (`Set-Cookie`, `Cookie`, `Authorization`); **Include / Exclude** split filter modal; SAF **Save** (`.json`) and **Load** (`.json`, HAR `.har/.json`, Burp `.xml`, Postman `.json`, raw `.http/.txt`). |
| **Modular HUB & GitHub `.t4x` Store** | Fifth dock tab with built-in-first chronological ordering featuring native **Tools** (`http_probe`, 3-source `regex_extract`, and sandboxed `html_app` mini-apps including Subdomain Finder and Store `ffuf`-style Web Fuzzer with `window.T4x` bridge), **Payloads**, **Wiki**, SAF `.t4x` import, and ETag-cached GitHub Store updates. |
| **Isolated Testing Browser & Cookie Editor** | Obsidian dark-glass welcome home, compact **Google / DuckDuckGo / Brave** search engine switcher with unified URL vs. keyword routing, built-in **Cookie Editor**, **Live DOM Source** viewer, native `HTTP(S)`/`data:`/`blob:` downloads into `Download/T4X-SUITE`, `<input type="file">` uploads, icon-only `LOAD_NO_CACHE` **Refresh**, automatic non-Google cookie pruning on launch preserving Google trust/CAPTCHA cookies, `Mobile view / Desktop view` toggle, and full-wipe **Clear Data**. |
| **About & OBSIDIAN Updater** | Sandboxed local `about.html` (`blockNetworkLoads = true`) with native external link routing, manual **Check update**, and a **7-day auto-update check** that runs when you open the app (not in the background) and stays silent when offline or on errors. |

---

## 2. Complete Feature Catalog

### 2.1 Native AI Security Assistant
- **In-App OBSIDIAN Overlay Modal:**
  - Triggered directly from the **History** header (`@history`) and **Repeater** toolbar (`@repeater`), with `@proxy` support for paused inline exchanges.
  - Centered with automatic IME/keyboard resize handling—no overlay permissions or WebViews used.
  - Closing or tapping outside hides the modal while keeping the live session alive in RAM (including across screen rotation).
- **Context Mentions & Smart Quick-Action Cards:**
  - Automatically attaches a removable champagne-gold context pill (`@history`, `@repeater`, `@proxy`) above the composer without cluttering raw input text.
  - Supports inline typed autocomplete and guarded gold/bold highlighting for `@history`, `@history#<id>`, `@repeater`, `@repeater#1..8`, and `@proxy`.
  - Context-aware empty-state hero with immediate-send action cards tailored to Repeater (explain request, find vulnerabilities, suggest payloads, rewrite request) or History/Proxy (summarize traffic, find auth/IDOR issues, spot sensitive data, audit endpoints).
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
  - Binds strictly to `127.0.0.1` on an ephemeral port (handling up to `128` concurrent clients and `128` I/O workers, `>1 MiB` streaming uploads up to `256 MiB`, `Expect: 100-continue` negotiation, **HTTP/2 (`h2`) / HTTP/1.1 ALPN negotiation**, live **WebSocket, SSE & gRPC** stream handling, staggered IPv4-first connection racing, and deadline-bounded verified TLS failover) and routes only T4xSuite's internal WebView via AndroidX `ProxyController`—requiring zero VPN profile or root access.
- **Mode 2 — External Apps (Non-Root Per-App Local VPN):**
  - Captures, decrypts, inspects, and modifies HTTP/HTTPS traffic from external browsers (**Brave**, **Chrome**, **Firefox**, **Kiwi**, **Opera**, **Edge**) and user-selected third-party APKs without root.
  - **Target App Picker & Chrome CA Warning:** Discovers launchable user apps via `<queries>` (`MAIN/LAUNCHER`, avoiding `QUERY_ALL_PACKAGES`), pins browsers at the top, and provides live name/package search plus a `Show system apps` toggle. Selecting Google Chrome (`com.android.chrome` / beta / dev / canary) displays an inline warning noting that Android 7+ Chrome does not trust user-installed CA certificates and recommends **Brave Browser** for HTTPS inspection.
  - **Dual-Route Local `VpnService` (`10.215.173.1/30` + `fd00:7434:78::1/128`, MTU `1500`):** Routes only the user-selected app allowlist (`addAllowedApplication`), captures IPv4 traffic, and intercepts IPv6 (`::/0`) with `0 ms` fast-reject (`TCPv6 RST+ACK` and `ICMPv6 Type 1 Code 4 Port Unreachable`) so selected apps never leak raw IPv6 literals or hang before falling back to captured IPv4 Fake-IP flows.
  - **In-Process Fake-IP DNS, Dual-Stack Upstream & QUIC Auto-Downgrade:** Synthesizes deterministic `198.18.0.10`–`198.19.255.254` IPv4 mappings (`16,384` native / `4,096` fallback entries) with EDNS0 `OPT` tolerance, dials upstream hosts IPv4-first with seamless IPv6 server fallback (`LocalProxy`), answers `use-application-dns.net` with `NXDOMAIN` (disabling browser DoH), resets TCP/853 `SYN` packets with `RST+ACK` (falling back Android Private DNS to UDP/53), and replies to UDP/443 with RFC 792 **ICMP Port Unreachable (`Type 3, Code 3`)** so Chromium/Brave fall back from QUIC/HTTP3 to TCP HTTPS.
  - **Native Rust & Non-Blocking NIO Packet Engine (`libt4x_core.so` + `t4xsuite-vpn-nio`):** Multiplexes up to `256` TCP and `256` UDP flows on a native Rust `mio::Poll` engine (with a single-thread Kotlin NIO `Selector` fallback) featuring multi-packet `8 KiB / 500ms` ClientHello/SNI assembly, RFC 7323 Window Scaling, out-of-order segment reassembly, Fast Retransmit, Zero-Window Probes, clean post-EOF `FIN+ACK` handling, and `bind()`-before-`protect()` unbound socket protection.
- **Persistent Process Runtime (`ProxyRuntime` + `T4xProxyService`):**
  - Keeps the proxy listener, history, and interception queues alive across Activity recreation and app switching, backed by a silent `specialUse` foreground notification with live status counters and a one-tap **Stop** action. In VPN mode, the separate Proxy and VPN notifications are merged into a **single unified notification card**.

---

### 2.3 Opt-In HTTPS Inspection, Match & Replace & Inline Interception
- **Local Keystore-Backed CA:**
  - Generates an RSA-2048 Certificate Authority (`SHA256withRSA`, 10-year validity) encrypted at rest in `t4xsuite-ca.enc` via Android Keystore `AES-GCM` (`t4xsuite.ca.storage.v1`), and exports the public `.crt` certificate (`T4X-SUITE-CA.crt`) to `Download/T4X-SUITE` via MediaStore without storage permissions.
  - HTTPS inspection remains strictly opt-in via an explicit toggle in the **Proxy** tab after you manually install `T4X-SUITE-CA.crt` in Android Settings.
- **Burp-Style Match & Replace Rules:**
  - Located in **Proxy > Config**, supporting up to `64` persistent rules (`t4x_match_replace` SharedPreferences) with one-tap `On/Off` toggles, inline editing, and deletion confirmation.
  - Supports all **7 Burp rule types**: `Request header`, `Request body`, `Response header`, `Response body`, `Request param name`, `Request param value`, and `Request first line`.
  - Supports literal text or pre-validated Regex matching (`4M` char-access / `100ms` cooperative budget), blank-match header appending (e.g., `X-Forwarded-For: 127.0.0.1`), CR/LF header-injection protection, safe UTF-8 query/form parameter re-encoding, and automatic `Content-Length` recalculation.
  - Ships with 3 disabled-by-default starter examples (`X-Forwarded-For: 127.0.0.1`, iPhone `User-Agent`, and `Strict-Transport-Security` header stripping).
- **Dedicated Request Tab, Intercept Rules & Bulk Controls:**
  - Toggle **HTTPS inspection**, **Request interception**, and **Response interception** in **Proxy > Config**, and configure custom **Intercept Rules** (URL, host, MIME, extension, HTTP method, and regex include/exclude filters) in **Proxy > Request**.
  - Paused messages appear in FIFO `#N` queue order with **Drop All / Forward All** bulk actions, compressed response previews (`Gzip`/`Deflate`/`Brotli`/`Zstd` up to `512 KiB` full decode or `256 KiB` prefix preview), `Edit`, and `Forward`.
  - Expanding `Edit` opens a monospace editor supporting LF/CRLF line endings and automatic `Content-Length` recalculation while locking the original scheme and authority; decisions are atomic (`120s` timeout).

---

### 2.4 Live Sitemap Discovery
- **Opt-In Progressive Endpoint Tree:**
  - Starts **OFF** on every launch and runs inside **Proxy** without leaving the tab.
  - Mines existing and live History metadata alongside bounded `1 MiB` positional body prefixes (HTML attributes, `Location` headers, query/form/JSON parameters, and quoted JS/JSON paths) into a recursive host/folder/endpoint tree (`4,096` endpoint cap).
- **Verified `robots.txt` Probing & Soft-404 Calibration:**
  - Fetches the target origin's `robots.txt` directly (`Proxy.NO_PROXY`, `6s`/`8s` timeouts, up to `64` paths), calibrates against a random missing-path soft-404 baseline, and probes candidate paths at `120ms` pacing while keeping History and Robots status observations distinct.
- **Live Search, Filters & Repeater Drafts:**
  - Supports instant keyword search, status-family filters, and quick toggles (**Hide static**, **Hide JS**, **Has Params**, **Hide History 404**), plus one-tap **Copy URL** and unsent **Send to Repeater** drafts.

---

### 2.5 Multi-Tab HTTP/1.1 Repeater, Rotate Split & Floating HTTP Keypad
- **Multi-Session Tabs (`1` to `8`) & Bracketed IPv6 URLs:**
  - Run up to `8` independent Repeater tabs (`1`, `2`, `3`, `+`) with separate request drafts, schemes (`HTTP` / `HTTPS`), disk-spooled response caches (`RepeaterBodySpool`), and non-overlapping `48dp` select/close (`×`) targets.
  - Supports hostnames, IPv4 addresses, and bracketed IPv6 literal targets (e.g., `http://[2606:4700:4700::1111]/`), automatically stripping `Proxy-Connection`, setting `Connection: close`, normalizing missing trailing blank lines after headers, and connecting directly via `Socket(Proxy.NO_PROXY)` with strict platform TLS verification.
- **Auto `cURL`-to-Raw-HTTP Import:**
  - Paste single-line or multiline `curl` commands (with backslash continuations, ANSI-C quoting, `-X`, `-H`, `-d`/`--data-raw`, `-F`, `-A`, `-e`, `-b`, `-u`, `-I`, `-G`) directly into the editor for automatic conversion into clean HTTP/1.1 requests.
- **Instant 4-Mode Response Viewer (`Pretty | Raw | Hex | Render`) & `64 KiB` Windowed Reader:**
  - Precomputes projections on a background worker and streams multi-megabyte bodies (`16 MiB` capture spool) in `64 KiB` scroll-on-demand chunks inside a `256 Ki` UTF-16 sliding `TextView` window to prevent JVM heap spikes:
    - **Pretty:** Syntax-highlighted headers plus display-only dechunking, native Rust **Brotli (`br`)** and **Zstd (`zstd`)** decompression alongside `gzip`/`deflate` (`2 MiB` bomb-safe output ceiling), streaming `256 KiB` prefix decompression for `> 512 KiB` compressed responses, and iterative indented JSON formatting (`262,144` char cap).
    - **Raw:** Exact captured ISO-8859-1 wire text (`16 MiB` spool cap, `64 KiB` windowed scrolling) with full selection support.
    - **Hex:** `64 KiB` demand pages of wire bytes with 8-digit offsets, 32-byte grouped hex columns, and ASCII sidebar (with automatic Hex fallback for corrupt or oversized small compressed streams).
    - **Render:** Native `fitCenter` image preview (PNG, JPEG, WebP, GIF, BMP, ICO, sampled safely to `≤2048px` / `1M` pixels) over a dark checkerboard, safe stripped HTML/SVG text preview, or binary fallback notice.
- **Landscape 50/50 Split Workspace (`Rotate`):**
  - Tap **Rotate** to lock landscape orientation, hide global header/dock chrome, and display **Request (Left)** and **Response (Right)** side-by-side in a 50/50 split workspace.
- **Draggable & Resizable Floating HTTP Keypad (`Float KB`):**
  - Dedicated top-level transparent overlay keypad tailored for rapid HTTP crafting without blocking panes:
    - **Keys & Layout:** 8 equal-height rows with proportional `9–14sp` keys (`QWERTY`/`Shift`, digits, `/ : ? & = { } [ ] " ' \ - _`, `Space`, `Tab`, `Enter`, `Backspace`, `Paste`, and confirmed `Clear`) feeding a batched `InputConnection`.
    - **Drag & Resize:** Move freely across the inset-safe Repeater viewport via the top drag handle and resize dynamically (`240–1200dp` width × `144–640dp` height) via corner drag handles or `Width −/+` and `Height −/+` controls.
    - **Hardware OTG Shortcuts:** Full support for external USB/Bluetooth keyboards (`Ctrl+Enter` or `F5` to Send, `Ctrl+Tab` / `Ctrl+Shift+Tab` to cycle tabs, `Esc` to dismiss keypad).

---

### 2.6 Offline Security Testing Toolkit (Decoder, Comparer, Intruder & Exports)
- **Decoder & JWT Inspector / Tamperer:**
  - Encode and decode UTF-8 text across **Base64**, **URL**, **HTML entities**, **Hex**, **Unicode (`\uXXXX`)**, and **Gzip** (Base64 wire representation).
  - Automatically detects three-part `eyJ...` **JWT** tokens, pretty-prints JSON Header and Payload claims, evaluates numeric `exp` expiration status, and allows editing claims to generate unsigned (`alg:none` or preserved-header empty-signature) test tokens.
- **Comparer:**
  - Load any two captured or drafted requests/responses into **Slot A** and **Slot B** from History or Repeater and run a linear-space background LCS diff (`≤2,000` lines/side) in **Line-by-Line** or **Side-by-Side** mode with emerald additions, coral removals, and byte/status deltas.
- **Intruder Lite:**
  - Wrap `1` to `16` payload positions with `§marker§`, choose **Number Range** (`From / To / Step`) or **Wordlist** (multiline text or SAF `.txt` file up to `256 KiB`), and run up to `500` sequential preflight-validated requests (`150–300ms` pacing) while inspecting `Payload | Status | Length | Time (ms)` results live.
- **One-Tap Code Exports:**
  - Export any request from Repeater or History as a shell-escaped **`cURL`** command (`--data-raw`, path/globbing disabled) or a **`Python requests`** snippet (`timeout=30`, `allow_redirects=False`).

---

### 2.7 Disk-Spooled Traffic History, Protocol Pills, Split Filters & SAF Sessions
- **Zero-ANR Bounded Disk-Spooled Ring Buffer:**
  - Offloads heavy request/response bodies up to `16 MiB` per exchange (`8 KiB` streaming writer) into a bounded `64 MiB` (`2 × 32 MiB`) A/B rotating spool in `cacheDir/t4x_history_spool` while keeping up to `10,000` newest-first metadata snapshots in a `48 MiB` memory ring.
  - Automatically prunes a tunnel's superseded `CONNECT` entry as soon as its first decrypted inner HTTP request is recorded, keeping captured bodies inspectable even after stopping the proxy or VPN until **Clear** or next proxy start; renders `30` cards initially (`+100` on **Load older**) and displays full unmasked headers (`Set-Cookie`, `Cookie`, `Authorization`) in **`Request | Response`** details with `64 KiB` chunked scrolling and native Brotli/Zstd/Gzip/Deflate decoding.
- **Protocol Filter Pills, Swipe-to-Delete & Clear Button:**
  - Filter live streams in one tap across **`All | HTTP | WebSocket | SSE | gRPC`** protocol pills.
  - **Swipe right** on any History row to delete individual entries quickly, or use the dedicated **Clear** button for fast cleanup.
- **Split Include / Exclude Filter Modal & Full-Body Search:**
  - Floating OBSIDIAN dialog featuring **Include** and **Exclude** tabs with instant-preview toggle chips and latest-wins mutual exclusion across overlapping status codes (`1xx`–`5xx`) and MIME types (`JS`, `JSON`).
  - **Independent Manual `Hide CONNECT` Control:** `Hide CONNECT` defaults to `false` per session and is never overridden by CA installation or deletion, allowing manual toggling alongside wildcard domain/URL rules, MIME filters (`JS`, `JSON`, `GRAPHQL`), asset/noise toggles (`Images`, `Trackers` [38-domain list], `Fonts`, `CSS`, `JS`, `CONNECT`, `Media`, `HTML`, `JSON`), custom extensions, full-body keyword search, and an offline `.har` audit viewer.
- **Zero-Permission SAF Session Save & Multi-Format Import:**
  - **Load Session** imports **T4xSuite `.json`, HAR `.har/.json`, Burp `.xml`, Postman `.json`, and raw HTTP `.http/.txt`** into live History via Android's Storage Access Framework (`ACTION_OPEN_DOCUMENT`), validating the full file within the `10,000`-exchange / `48 MiB` budget, resetting the protocol filter to `All`, and never sending requests or altering interception settings.
  - **Save Session** exports retained exchanges (unredacted URLs, headers, cookies, and bodies) as `t4xsuite-session.json` via `ACTION_CREATE_DOCUMENT` without requesting storage permissions.

---

### 2.8 Modular HUB Workbench & GitHub `.t4x` Store
- **Native 3-Section OBSIDIAN Hub (`Tools` · `Payloads` · `Wiki`):**
  - Accessible from the fifth dock tab (`Hub`), displaying built-in tools first in canonical order followed by installed Store/custom modules, featuring gold-accented segment pills, live full-width metadata search, 2-column **Gold-Smoke Obsidian** cards (native square SVG/raster icons, bottom-anchored author/version credits, and private module deletion), plus a direct footer link to contribute modules on GitHub.
  - **Zero-Execution Import:** Importing a `.t4x` file (`t4x-module-v1` schema, max `1 MiB` UTF-8) validates JSON types, depth (`≤24`), regex syntax, and safe SVG/Base64 icons before atomically storing the module in app-private storage (`filesDir/t4x_hub/modules/<id>.t4x`). Nothing executes until explicitly launched.
- **Three Bounded Tool Runner Engines:**
  - **`html_app` (Sandboxed HTML/CSS/JS Mini-Apps + `window.T4x` Bridge):** Runs self-contained mini-apps in an isolated WebView (`default-src 'none'` CSP, blocked page network/navigation, verified platform TLS) with access to bounded native bridge APIs:
    - `fetchCrtSubdomains(domain)` — queries `crt.name` first (returning immediately on HTTP 200 with valid names) with automatic `crt.sh` fallback, streaming up to `50,000` sorted, deduplicated subdomains (`64 MiB` input cap, up to `20` completed lookups per runner).
    - `httpRequest(method, url, headersJson, body)` & `fuzz(configJson)` — direct `Proxy.NO_PROXY` HTTP(S) requests and native multi-threaded fuzzing with SAF wordlists (`pickWordlistFile`), wildcard calibration, smart directory recursion, and WAF/429 handling (powering both custom probes and the GitHub Store's **Native `ffuf`-Style Web Fuzzer**).
    - `listHistoryJs()` & `readHistoryJsBody(id)` — offline read-only inspection of captured JavaScript files from Proxy History (newest `250` items, automatic `gzip`/`deflate` decompression capped at `1 MiB` per file).
    - `toRepeater(rawRequest)` / `draftToRepeater(rawRequest)`, `copy(text)`, `saveTextFile(filename, content)` (SAF export up to `16 MiB`), and `getAppInfo()`.
  - **`http_probe` (Sequential Endpoint Scanner):** Probes `1–500` same-origin `GET`/`HEAD` paths sequentially (`120ms` pacing, `6s`/`8s` timeouts, no redirects) with live status matches and one-tap **Send to Repeater**.
  - **`regex_extract` (Multi-Source Pattern Extractor):** Runs up to `64` budgeted regex rules (`4M` char-access / `2s` limit) across **Website URL** (auto-crawling HTML + up to `25` external/inline scripts), **JS URL List**, or **From History** offline captures.
- **Payloads, Wiki & ETag-Cached GitHub Store:**
  - **Payloads:** Bundled **OWASP SQLi** starters and custom packs support per-item `Copy`, cursor-aware `To Repeater` insertion, `Copy all`, and direct `Load in Intruder` wordlist handoff without auto-sending.
  - **Wiki:** Native Spannable Markdown reader with one-tap `Copy` on fenced code blocks, including the bundled `.t4x` authoring specification (`T4X_MODULE_GUIDE`).
  - **GitHub Store:** Fetches `store/index.json` over direct verified HTTPS with `ETag` / `If-None-Match` caching (avoiding GitHub REST API rate limits), surfaces `Update` badges, and performs strict post-download reparsing and atomic installation.

---

### 2.9 Isolated Testing Browser & Cookie Editor
- **Obsidian Home, Search Engine Switcher & Live DOM Source:**
  - Launches offline (`about:blank`) over the native obsidian wallpaper with **T4X BROWSER**, tap-to-focus search bar, and live `JS Engine Ready` indicator.
  - Includes a compact **Google / DuckDuckGo / Brave** search engine switcher in the Browser bar with unified URL vs. keyword routing (navigating directly to full `http://`/`https://` URLs, bare domains, `localhost`, or IPv4/IPv6 hosts while routing keywords to the active engine).
  - **Live DOM Source Viewer:** Captures a one-shot top-level DOM snapshot (`outerHTML`) with bounded indentation, syntax highlighting, case-insensitive search, copy, and unsent **Send to Repeater** handoff without any persistent WebView JavaScript bridge.
- **Built-in Cookie Editor:**
  - View and edit cookies directly inside the app without leaving your testing session.
- **In-App Downloads, File Uploads & Smart Cookie/Cache Control:**
  - Supports native `HTTP(S)` (`≤100 MiB`), `data:` (`≤32 MiB`), and `blob:` (`≤16 MiB`) downloads into `Download/T4X-SUITE`, `<input type="file">` uploads via Android's document picker, icon-only `LOAD_NO_CACHE` **Refresh**, and a **`Mobile view / Desktop view`** (`Linux x86_64`) toggle.
  - Automatically prunes non-Google tracking/session cookies on fresh launch while preserving Google trust and CAPTCHA cookies, while confirmed **Clear Data** wipes 100% of cookies, cache, `WebStorage`, form autocomplete, and navigation history.

---

### 2.10 Isolated About & In-App OBSIDIAN Release Updater
- **Sandboxed About View:**
  - Loads bundled `file:///android_asset/about.html` inside a transparent full-width WebView with `blockNetworkLoads = true`, `javaScriptEnabled = false`, and an exact asset allowlist (`about.html`, `pic.jpg`, `ic_t4xsuite.svg`), routing external links safely to the system browser.
- **OBSIDIAN Release Checker & 7-Day Auto-Update Check:**
  - Checks for the latest GitHub release once every **7 days** when you open the app (not in the background) and displays the OBSIDIAN update dialog if a newer version is available, staying completely silent when offline or on errors.
  - Tapping **Check update** in **About** runs the check on demand and presents a scrollable native Markdown changelog viewer with a one-tap **Download APK** action (`T4xSuite.apk`).

---

## 3. Step-by-Step User Guides

### A. Installing the Local CA for HTTPS Inspection
1. Open **T4xSuite** and switch to the **Proxy** tab.
2. Tap **Generate CA** (or **Export CA certificate**) to save `T4X-SUITE-CA.crt` into `Download/T4X-SUITE`.
3. Open Android **Settings > Security & privacy > More security settings > Encryption & credentials > Install a certificate > CA certificate** (menu wording varies by OEM) and select `T4X-SUITE-CA.crt`.
4. Return to **T4xSuite**, open **Proxy > Config**, and toggle **HTTPS Inspection** ON.

### B. Capturing Traffic (In-App Browser vs. External Apps)
- **In-App Browser (No VPN):** Keep **In-App Browser** selected in the **Proxy** tab, tap **Start proxy**, and browse in the **Browser** tab (or type a URL/query directly in **Browser** and confirm **Start & continue**).
- **External Browsers & APKs (Per-App VPN):** Switch to **External Apps (VPN)** in the **Proxy** tab, tap **Select Apps** to pick **Brave** (recommended for Android 7+ user CA inspection) or any target APK, tap **Start VPN & proxy**, and approve Android's local VPN prompt.

### C. Using the HUB, Store & Custom `.t4x` Modules
1. Open the **Hub** tab (fifth dock icon) and browse **Tools**, **Payloads**, or **Wiki**.
2. Tap **Store** in the top-right header to sync the GitHub catalog and install/update community modules, or tap **Import `.t4x`** to load a local `.t4x` file from `Download`.
3. Author your own tools, payload lists, or Markdown playbooks using the **[T4xSuite `.t4x` Module Guide](https://github.com/tausifzaman/T4xSuite/blob/main/T4X_MODULE_GUIDE.md)** and contribute via **[CONTRIBUTING.md](https://github.com/tausifzaman/T4xSuite/blob/main/CONTRIBUTING.md)**.

### D. Analyzing Traffic with the AI Security Assistant
1. Open the **History** or **Repeater** tab and tap the champagne-gold **AI sparkle** button.
2. Tap the model selector in the modal header (or **Settings**) to add your **OpenAI**, **OpenAI-Compatible**, or **Anthropic** API key and select a model.
3. Ask a question or tap one of the quick-action cards—`@history` or `@repeater` is automatically attached (and sanitized with **Mask Auth**).
4. Tap **Send to Repeater** on any AI-generated HTTP snippet to load it into a clean Repeater tab for manual verification.

---

## 4. System Architecture & Data Flow

```text
ProxyRuntime / T4xProxyService / T4xVpnService (Process Singleton Scope, Unified VPN Notification)
  ├─ LocalProxy (127.0.0.1:<ephemeral>, 128 clients, 128 workers, HTTP/2 (h2) / HTTP/1.1 ALPN, staggered IPv4-first + IPv6 dual-stack upstream)
  │    ├─ HTTP/1.1 & HTTP/2 → parse → ordered Match & Replace → Intercept Rules / FIFO pause (#N) → upstream
  │    ├─ WebSocket, SSE & gRPC → live stream capture & protocol tagging
  │    ├─ HTTPS (inspection off) → opaque CONNECT TCP tunnel
  │    ├─ HTTPS (inspection on) → verified upstream TLS (≤3 addrs / 8s) + host leaf CA → Match & Replace → pause/History
  │    └─ Bodies → cacheDir/t4x_history_spool (64 MiB A/B rotating spool, 16 MiB/body cap, 10,000-row / 48 MiB ring)
  └─ External Apps Mode → Consented TUN (10.215.173.1/30 + fd00:7434:78::1/128) → libt4x_core.so (Rust) / TunPacketEngine
       ├─ IPv6 ::/0 → 0 ms fast-reject (TCPv6 RST+ACK / ICMPv6 Type 1 Code 4 Port Unreachable → IPv4 fallback)
       ├─ UDP/53 → In-process Fake-IP DNS (198.18.0.10–198.19.255.254, DoH canary NXDOMAIN)
       ├─ TCP/853 SYN → Immediate RST+ACK (Android Private DNS fallback to UDP/53)
       ├─ IPv4 UDP/443 → RFC 792 ICMP Type 3 Code 3 Port Unreachable (QUIC → TCP fallback)
       └─ TCP/UDP Flows → Native Rust mio::Poll / Kotlin NIO Selector (256 TCP / 256 UDP protected channels)
            ├─ TLS (8 KiB/500ms ClientHello/Fake-IP/SNI) → loopback CONNECT → LocalProxy
            ├─ Plain HTTP → origin-to-absolute rewrite → LocalProxy
            └─ Raw TCP / Other UDP → direct protected channels

ProxyActivity (Main UI Thread — T4X OBSIDIAN Native Views)
  ├─ Browser Tab → Search engine switcher, Cookie Editor, Live DOM Source, Downloads/Uploads & AndroidX ProxyController → 127.0.0.1:<port>
  ├─ Proxy Tab → Config (Mode, Match & Replace, CA lab) / Request (Intercept Rules, Bulk & FIFO cards) / Live Sitemap
  ├─ History Tab → All | HTTP | WebSocket | SSE | gRPC pills + Swipe-to-delete + Clear + Multi-format Session Import + Split filter modal
  ├─ Repeater Tab → 8-tab editor, 64 KiB windowed viewer + Rust Brotli/Zstd decoder, Rotate 50/50 split & Offline Tools
  ├─ Hub Tab (HubUiController) → Daemon worker → Built-in-first Tools (http_probe / regex_extract / html_app + T4x bridge) / Payloads / Wiki / Store
  ├─ AI Modal (AiWindowController) → Daemon worker → OpenAI / OpenAI-Compatible / Anthropic (Direct TLS, Mask Auth)
  └─ About Tab → Sandboxed asset-only WebView + 7-day open-only & manual GitHub release updater
```

---

## 5. Security Boundaries, Privacy & Technical Limits

### Security & Privacy Architecture
- **Minimal Permission Footprint:** Declares only `INTERNET`, `ACCESS_NETWORK_STATE`, `FOREGROUND_SERVICE` (`specialUse`), `POST_NOTIFICATIONS`, and signature-protected `BIND_VPN_SERVICE`. Never requests storage permissions, `QUERY_ALL_PACKAGES`, Accessibility Services, Device Admin, Location, Camera, Contacts, or root.
- **Cryptographic Key Isolation:** Both the local RSA-2048 CA private key (`t4xsuite-ca.enc`) and AI provider API keys (`t4x_ai/profiles.enc`) are encrypted at rest with `AES-GCM` using non-exportable Android Keystore keys (`t4xsuite.ca.storage.v1` and `t4xsuite.ai.storage.v1`).
- **Strict Upstream TLS Verification & WebView Isolation:** Neither LocalProxy, Repeater, Hub runners, nor the AI client ever disables certificate chain or hostname verification. Hub `html_app` mini-apps run in a dedicated WebView with restrictive CSP, blocked network loads/navigation, no DOM/file access, and bounded `window.T4x` bridge quotas; Browser and About receive zero Hub bridge access.
- **No Cloud Backup or Telemetry:** `android:allowBackup="false"` prevents sensitive keys/sessions from syncing to cloud backups, and the APK includes **0 analytics or crash-tracking SDKs**.

### Operational & Memory Limits

| Subsystem | Limit / Guardrail |
| :--- | :--- |
| **Loopback Proxy** | `127.0.0.1` only; `128` max active clients; `128` I/O workers; `128`-task bounded queue; `256 MiB` streamed upload cap (`1 MiB` manual/body-rule cap); `16` max pending requests/responses; `120s` interception decision timeout |
| **Match & Replace** | Up to `64` rules (`t4x_match_replace`); `512` / `2,048` / `120` char match/replace/comment limits; `4M` char-access / `100ms` regex guard; `1 MiB` body cap |
| **Live Sitemap** | `4,096` method/path endpoints; `128` parameters/endpoint; `512` candidate links/body; `250` newest History bodies mined (`1 MiB` prefix cap); `64` `robots.txt` paths at `120ms` pacing |
| **History & Body Spool** | Bounded `64 MiB` (`2 × 32 MiB`) A/B rotating `cacheDir` spool; `16 MiB` per-body streaming cap; `64 KiB` scroll chunks (`256 Ki` UTF-16 sliding window); `10,000` metadata exchanges / `48 MiB` metadata ring; `30` initial cards (`+100` Load older) |
| **Native Decompression (`libt4x_core.so`)** | Pure-Rust Brotli (`br`) & Zstd (`zstd`) + JVM Gzip/Deflate; `512 KiB` full-decode threshold (`2 MiB` max decompressed output, `2 MiB` Zstd window, `8 MiB` Brotli workspace); `256 KiB` streaming prefix decode for `> 512 KiB` responses |
| **SAF Session Export/Import** | Export: `t4xsuite-session.json` (`10,000` records / `48 MiB` budget); Import: T4xSuite `.json`, HAR `.har/.json`, Burp `.xml`, Postman `.json`, raw `.http/.txt` with full pre-load validation |
| **Repeater & Floating Pad** | `8` independent tabs; `16 MiB` disk-spooled wire capture per response (`64 KiB` windowed reader); `64 KiB` paged Hex dump; Floating Pad `240–1200dp` × `144–640dp` (`9–14sp` keys) |
| **Offline Tools** | Decoder/Comparer `256 Ki` chars (`≤2,000` diff lines/side); Intruder Lite `≤500` requests, `1–16` markers, `150–300ms` delay |
| **Browser Downloads & Source** | `HTTP(S)` `≤100 MiB` (`≤5` redirects), `data:` `≤32 MiB`, `blob:` `≤16 MiB`; Live DOM Source `≤524,288` chars (`128 Ki` syntax highlight cap) |
| **Hub & `.t4x` Bridge** | `.t4x` max `1 MiB` (`html_content` `≤512 KiB`, `icon_svg` `≤16 KiB`); `25` HTTP calls (`512 KiB` resp), `20` CRT lookups (`50,000` names), `250` History JS items (`1 MiB` decoded body cap), `100,000` fuzzer request budget, `16 MiB` SAF export |
| **Per-App VPN & Fake-IP DNS** | MTU `1500`; IPv4 capture + IPv6 `::/0` `0 ms` fast-reject (`TCPv6 RST+ACK` / `ICMPv6 Type 1 Code 4`); `256` TCP + `256` UDP flows on native Rust `mio::Poll` / Kotlin NIO `Selector`; `256 KiB` flow buffers / `2 MiB` scaled window; `16,384` native / `4,096` fallback Fake-IP domains |
| **AI Context & Safety** | `@history` max `60` rows / `25` collapsed lines; `40`-message / `180,000`-char prompt budget; max `4` tool rounds; `Mask Auth` on by default |

---

## 6. Known Limitations & Development Roadmap

### Known Limitations
- **Certificate Pinning & System CA Policies:** Apps enforcing custom certificate pinning or Android 7+ Network Security Configurations that exclude user-installed CAs (such as stock Google Chrome) will reject MITM inspection unless tested with Brave Browser or authorized debug builds.
- **VPN Transport Scope:** External VPN mode captures IPv4 TCP/UDP for explicitly selected apps while fast-rejecting IPv6 (`::/0`) to trigger immediate IPv4 fallback (`fake_dns_v6` is disabled by default in production); fragmented IPv4 packets and non-TCP/UDP protocols are dropped rather than forwarded.

### Roadmap
- [x] **Dual-Mode Per-App Local VPN Engine (`v0.9.0`):** Capture external browsers (Brave, Chrome, Firefox) and third-party APKs without root via single-thread NIO `Selector` and Fake-IP DNS.
- [x] **Disk-Spooled Zero-ANR History & Split Inspector (`v0.9.0`):** Offload bodies to `cacheDir` with split `Request | Response` inspection.
- [x] **Native AI Security Assistant (`v1.0.0`):** Multi-provider BYOK AI modal (`@history`, `@repeater`, `@proxy`), Keystore encryption, Markdown tables, and safe Repeater drafting.
- [x] **Split Include / Exclude History Filter (`v1.0.0`):** Live emerald/coral toggle tabs, tracker blocking, and MIME/status filtering.
- [x] **Automated Match & Replace Rules (`v1.1.0`):** 7-type regex/literal header, parameter, first-line, and body rewrite rules for live proxy traffic.
- [x] **Modular HUB Workbench & GitHub `.t4x` Store (`v1.1.0`):** Native Tools (`http_probe`, `regex_extract`, sandboxed `html_app` + `window.T4x` bridge), Payloads, Wiki, and ETag Store catalog.
- [x] **Native Rust Core (`libt4x_core.so`), FIFO Intercept Queue & `ffuf` Store Fuzzer (`v1.2.0`):** Rust `mio::Poll` packet engine, FIFO `#N` inline intercept ordering, built-in-first chronological Hub sorting, and native `ffuf`-style web fuzzer module.
- [x] **16 MiB Streaming Spool, Native Brotli/Zstd & IPv6 Fast-Fallback (`v1.3.0`):** Bounded `64 MiB` A/B disk spool with `64 KiB` windowed viewer, bomb-safe Rust `br`/`zstd` decompression + streaming prefix previews, unmasked History headers, and `::/0` IPv6 fast-reject with dual-stack upstream dialing.
- [x] **Live Sitemap, Proxy Request Tab, Live DOM Source & Search Engine Switcher (`v1.4.0`):** Dedicated Proxy **Request** tab with **Intercept Rules** & **Drop All / Forward All**, opt-in **Sitemap** discovery, **128-worker** `LocalProxy` with `256 MiB` streaming uploads & staggered failover, **Live DOM Source** viewer, native downloads/uploads, **Google / DuckDuckGo / Brave** switcher, and Google trust-cookie preservation.
- [x] **HTTP/2, WebSocket/SSE/gRPC, Cookie Editor, Swipe-to-Delete & Public Source (`v1.5.0`):** Full HTTP/2 (`h2`) / HTTP/1.1 ALPN support, live WebSocket/SSE/gRPC capture with History protocol pills, built-in Cookie Editor, swipe-to-delete History rows, new Clear button, unified VPN foreground notification, 7-day open-only GitHub release check, and open-source repository release.
- [x] **Multi-Format Session Import (`.har`, Burp `.xml`, Postman `.json`, `.http/.txt`):** Load external HTTP archives and collections directly into live Proxy History with full pre-load validation (`10,000`-exchange / `48 MiB` budget) and no auto-sending.
- [ ] **Full Dual-Stack IPv6 Packet Routing & Fake-IPv6 DNS (`AAAA`):** Enable end-to-end IPv6 capture alongside IPv4 in production (`fake_dns_v6` is currently disabled by default).
- [ ] **`.har` & Burp `.xml` Session Export:** Export retained History sessions directly as `.har` or Burp XML in addition to the existing `t4xsuite-session.json` export.
- [ ] **OpenAI File & Multimodal Attachment Support:** Upload `.har`, `.json`, `.js`, and raw HTTP dump files directly into AI Assistant prompts for large-context security analysis.
- [ ] **Community-Requested Workflow Enhancements:** Expand custom `.t4x` Store extensions, bulk Repeater/Intruder automations, and user-requested testing features.
- [ ] **Off-Thread RSA CA Key Generation:** Move initial 2048-bit keypair generation off the main UI thread for older devices.

---

## 7. Responsible Use & Legal Notice

**T4xSuite** is developed strictly for authorized penetration testing, security auditing, educational research, and debugging applications or infrastructure that you own or have explicit written permission to test. Unauthorized interception or testing of third-party systems is prohibited.

<div align="center">

Maintained by **[Tausif Zaman](https://tausifzaman.com)** · Founder, **T4X Protection**

[Repository](https://github.com/tausifzaman/T4xSuite) · [Releases](https://github.com/tausifzaman/T4xSuite/releases/latest) · [Report an Issue](https://github.com/tausifzaman/T4xSuite/issues)

</div>