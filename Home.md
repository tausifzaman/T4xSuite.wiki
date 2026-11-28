<div align="center">

<img src="https://raw.githubusercontent.com/tausifzaman/T4xSuite/main/assets/logo.png" alt="T4xSuite Logo" width="96" height="96" />

# T4xSuite Documentation & Technical Wiki

**Official Knowledge Base, Architecture Guide, and Development Roadmap for T4xSuite**

[![Latest Release](https://img.shields.io/badge/Release-v0.7.0-080A0E?style=flat-square&logo=github&logoColor=D6B56D&color=D6B56D&labelColor=080A0E)](https://github.com/tausifzaman/T4xSuite/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%2010--15%20(API%2029--35)-080A0E?style=flat-square&logo=android&logoColor=D6B56D)](https://github.com/tausifzaman/T4xSuite)
[![Root](https://img.shields.io/badge/Root-Non--Root-080A0E?style=flat-square&color=55C99A)](https://github.com/tausifzaman/T4xSuite)
[![Trackers](https://img.shields.io/badge/Privacy-0%20Trackers-080A0E?style=flat-square&color=78B9E8)](https://github.com/tausifzaman/T4xSuite)

</div>

---

## Welcome to the T4xSuite Wiki

Welcome to the official documentation hub for **T4xSuite** (`dev.t4xsuite`), an open-source, non-root Android HTTP/HTTPS intercepting proxy, multi-tab HTTP/1.1 Repeater, and lightweight **Burp Suite mobile alternative** engineered for security researchers, penetration testers, bug bounty hunters, and mobile developers.

This wiki tracks the current implementation status, system architecture, security boundaries, user guides, and upcoming development roadmap.

---

## Current Project Status (v0.7.0)

| Component | Status | Implementation Details |
| :--- | :--- | :--- |
| **Loopback HTTP/HTTPS Proxy** | Stable | Binds exclusively to `127.0.0.1` on an ephemeral port using AndroidX `ProxyController` (up to 64 concurrent clients, 32 I/O workers, explicit `http/1.1` ALPN negotiation) without VPN or root privileges. |
| **HTTPS MITM Inspection** | Stable | Opt-in host-scoped leaf certificate generation signed by a local RSA-2048 CA stored in Android Keystore AES-GCM. |
| **Android User-CA Verification** | Stable | Programmatically checks `AndroidCAStore` (`user:` aliases) to verify whether `T4X-SUITE-CA.crt` is installed on the device. |
| **Inline Interception Engine** | Stable | Atomic one-shot request and response pausing with raw header/body editing, automatic `Content-Length` repair, and 120s timeout. |
| **Multi-Tab HTTP Repeater & Rotate Split** | Stable | Independent multi-session tabs (`1`, `2`, `+`) with safe close triggers, auto `curl`-to-raw-HTTP conversion, syntax highlighting, instant `Pretty \| Raw \| Hex \| Render` response viewer, full-screen 50/50 Landscape split (`Rotate`), draggable/resizable floating HTTP keypad, and OTG hardware keyboard shortcuts (`Ctrl+Enter` / `F5`). |
| **Security Testing Toolkit** | Stable | Built-in **Decoder & JWT Inspector** (Base64, URL, HTML, Hex, Unicode, Gzip, JWT claim tamperer), **Comparer** (visual line-by-line diff), **Intruder Lite** (`§marker§` Number Range & Wordlist fuzzer), and one-tap **Copy as cURL / Python requests**. |
| **Isolated Testing Browser** | Stable | Animated gold-accented smart URL/Google Search bar with tap-to-focus welcome screen, framed Desktop (`Linux x86_64`) viewport switch, `LOAD_NO_CACHE` policy, and confirmed one-tap **Clear Data** wipe. |
| **Traffic History, Filtering & Sessions** | Stable | Byte-budgeted `10,000`-exchange (`48 MiB`) paged log, wildcard domain/URL include/exclude rules, asset-type hiding, live in-body keyword search, zero-permission SAF `.json` **Save / Load Session**, and offline `.har` audit. |
| **In-App Release Checker** | Stable | Asynchronous GitHub Releases API check comparing semantic tags against the installed APK version. |

---

## Quick Navigation & Guides

### 1. Getting Started & CA Trust Setup
- **Installation:** Download the signed release APK directly from [GitHub Releases](https://github.com/tausifzaman/T4xSuite/releases/latest) (supports Android 10 / API 29 through Android 15 / API 35).
- **Root Certificate Installation:**
  1. Navigate to the **Proxy** tab and tap **Generate CA** (or **Export CA certificate**) to save `T4X-SUITE-CA.crt` in `Download/T4X-SUITE`.
  2. Open Android **Settings > Security & privacy > More security settings > Encryption & credentials > Install a certificate > CA certificate** and select the exported `.crt` file.
  3. Return to **T4xSuite** to confirm the status reads **CA stored & installed in Android**, then enable **HTTPS inspection**.

### 2. Core Workflows
- **Smart Browser Navigation:** Tap the welcome prompt or address bar to enter full `http://` or `https://` URLs directly, type bare domains or `localhost` / IPv4 addresses for automatic protocol resolution, or enter search keywords to query Google Search. Toggle **Desktop** for a framed desktop viewport.
- **Intercepting & Modifying Traffic:** Toggle **Request interception** or **Response interception** in the **Proxy** tab. Paused exchanges appear as inline cards where raw headers and bodies can be inspected, modified, or forwarded unchanged.
- **Replaying & Fuzzing in Repeater:** Tap **Send to Repeater** on any captured HTTP or inspected HTTPS exchange in **History**, paste any raw HTTP request or `curl` command directly into an independent Repeater tab, and inspect responses across **Pretty**, **Raw**, **Hex**, and **Render** modes. Toggle **Rotate** for a full-screen 50/50 side-by-side split workspace with the floating resizable HTTP pad or an external OTG keyboard, or send payloads to **Decoder**, **Comparer**, and **Intruder Lite**.
- **Filtering, Searching & Backing Up Sessions:** Tap the filter icon in **History** to configure wildcard domain include/exclude rules or hide noisy assets (Images, JS/CSS, Fonts, CONNECT tunnels), use the search bar to match keywords inside URLs, headers, or bodies, and use **Save session** / **Load session** to export or restore captured traffic via Android's document picker.

---

## Architecture & Security Boundaries

T4xSuite is built entirely with native Kotlin and Android Views (no third-party UI frameworks, no native C/C++ runtime, and zero analytics SDKs).

- **Minimal Permission Footprint:** Requests only `android.permission.INTERNET`. No broad external storage permissions, foreground services, accessibility services, device administration, or `BIND_VPN_SERVICE` are used. Session exports and imports rely strictly on user-initiated Android Storage Access Framework (`ACTION_CREATE_DOCUMENT` / `ACTION_OPEN_DOCUMENT`) intents.
- **Strict TLS Verification:** Upstream connections validate certificate chains and hostnames using platform trust stores. Certificate pinning and invalid upstream certificates fail closed and are never bypassed.
- **Cryptographic Key Isolation:** The local CA private key is serialized and encrypted at rest in app-private storage (`t4xsuite-ca.enc`) wrapped by a non-exportable Android Keystore AES-GCM key (`t4xsuite.ca.storage.v1`). Only the public DER certificate is exported to Downloads.
- **Bounded In-Memory Session Store:** Live proxy history (up to `10,000` exchanges within a `48 MiB` memory ring buffer) resides in RAM unless explicitly exported by the user via **Save session**. Cloud backups are explicitly disabled (`android:allowBackup="false"`).

---

## Development Roadmap

### Completed & Planned Enhancements
- [x] **Traffic Filtering & Search:** Real-time wildcard domain/URL rules, asset extension hiding, and live in-body keyword search inside the **History** tab.
- [x] **Session Export & Import:** Zero-permission Storage Access Framework `.json` session export and restore alongside offline `.har` review.
- [x] **Scope-Based Display Rules:** Domain wildcard allowlists/exclusions and cURL / Python request export.
- [x] **Repeater Multi-Tab, Split Rotate, Decoder, Comparer & Intruder Lite:** Multi-session Repeater tabs, full-screen landscape split workspace with floating resizable HTTP pad, 4-mode response viewer (`Pretty | Raw | Hex | Render`), JWT/encoding Decoder, visual diff Comparer, and `§marker§` Intruder fuzzer.
- [ ] **WebSocket & HTTP/2 Inspection:** Extend proxy framing beyond HTTP/1.1 to inspect upgraded WebSocket frames and multiplexed streams.
- [ ] **Custom Header & Match/Replace Rules:** Automated live proxy header injection and regex-based request/response replacement rules.
- [ ] **Background CA Generation:** Offload RSA-2048 keypair generation from the UI thread to a dedicated background worker for older devices.

---

## Known Limitations

- **HTTP/1.1 Scope:** Current inline interception targets HTTP/1.1 traffic; chunked request bodies, `Expect: 100-continue`, and protocol upgrades fail closed.
- **Certificate Pinning:** Android 7+ apps enforcing network security configurations or custom certificate pinning will reject user-installed CAs unless tested in authorized debug builds.
- **Activity Lifecycle:** Recreating the activity or rotating system configuration resets the active proxy listener; use **Save session** in **History** beforehand to preserve captured traffic across restarts.

---

## Responsible Use & Legal Notice

T4xSuite is developed strictly for authorized security auditing, educational research, and application debugging on systems you own or have explicit written permission to test.

<div align="center">

Maintained by **[Tausif Zaman](https://tausifzaman.online)** · Founder, **T4X Protection**

[Repository](https://github.com/tausifzaman/T4xSuite) · [Releases](https://github.com/tausifzaman/T4xSuite/releases/latest) · [Report an Issue](https://github.com/tausifzaman/T4xSuite/issues)

</div>