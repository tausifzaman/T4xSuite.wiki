<div align="center">

<img src="https://raw.githubusercontent.com/tausifzaman/T4xSuite/main/assets/logo.png" alt="T4xSuite Logo" width="96" height="96" />

# T4xSuite Documentation & Technical Wiki

**Official Knowledge Base, Architecture Guide, and Development Roadmap for T4xSuite**

[![Latest Release](https://img.shields.io/badge/Release-v0.5.0-080A0E?style=flat-square&logo=github&logoColor=D6B56D&color=D6B56D&labelColor=080A0E)](https://github.com/tausifzaman/T4xSuite/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%2010--15%20(API%2029--35)-080A0E?style=flat-square&logo=android&logoColor=D6B56D)](https://github.com/tausifzaman/T4xSuite)
[![Root](https://img.shields.io/badge/Root-Non--Root-080A0E?style=flat-square&color=55C99A)](https://github.com/tausifzaman/T4xSuite)
[![Trackers](https://img.shields.io/badge/Privacy-0%20Trackers-080A0E?style=flat-square&color=78B9E8)](https://github.com/tausifzaman/T4xSuite)

</div>

---

## Welcome to the T4xSuite Wiki

Welcome to the official documentation hub for **T4xSuite** (`dev.t4xsuite`), an open-source, non-root Android HTTP/HTTPS intercepting proxy, raw HTTP/1.1 Repeater, and lightweight **Burp Suite mobile alternative** engineered for security researchers, penetration testers, bug bounty hunters, and mobile developers.

This wiki tracks the current implementation status, system architecture, security boundaries, user guides, and upcoming development roadmap.

---

## Current Project Status (v0.5.0)

| Component | Status | Implementation Details |
| :--- | :--- | :--- |
| **Loopback HTTP/HTTPS Proxy** | Stable | Binds exclusively to `127.0.0.1` on an ephemeral port using AndroidX `ProxyController` without VPN or root privileges. |
| **HTTPS MITM Inspection** | Stable | Opt-in host-scoped leaf certificate generation signed by a local RSA-2048 CA stored in Android Keystore AES-GCM. |
| **Android User-CA Verification** | Stable | Programmatically checks `AndroidCAStore` (`user:` aliases) to verify whether `T4X-SUITE-CA.crt` is installed on the device. |
| **Inline Interception Engine** | Stable | Atomic one-shot request and response pausing with raw header/body editing, automatic `Content-Length` repair, and 120s timeout. |
| **Standalone Raw HTTP Repeater** | Stable | Direct socket-based HTTP/1.1 client (`Proxy.NO_PROXY`) with strict TLS validation, chunked/content-length framing, and cancellation. |
| **Isolated Testing Browser** | Stable | Smart URL/Google Search bar, Mobile/Desktop User-Agent toggle, `LOAD_NO_CACHE` policy, and confirmed one-tap **Clear Data** wipe. |
| **Traffic History & HAR Audit** | Stable | 500-entry newest-first in-memory exchange log, sensitive header redaction, one-tap **Send to Repeater**, and offline `.har` review. |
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
- **Smart Browser Navigation:** Enter full `http://` or `https://` URLs directly, type bare domains or `localhost` / IPv4 addresses for automatic protocol resolution, or enter search keywords to query Google Search.
- **Intercepting & Modifying Traffic:** Toggle **Request interception** or **Response interception** in the **Proxy** tab. Paused exchanges appear as inline cards where raw headers and bodies can be inspected, modified, or forwarded unchanged.
- **Replaying Requests in Repeater:** Tap **Send to Repeater** on any captured HTTP or inspected HTTPS exchange in **History**, or craft raw HTTP/1.1 requests manually in the **Repeater** tab to test endpoints independently of the browser proxy.

---

## Architecture & Security Boundaries

T4xSuite is built entirely with native Kotlin and Android Views (no third-party UI frameworks, no native C/C++ runtime, and zero analytics SDKs).

- **Minimal Permission Footprint:** Requests only `android.permission.INTERNET`. No external storage permissions, foreground services, accessibility services, device administration, or `BIND_VPN_SERVICE` are used.
- **Strict TLS Verification:** Upstream connections validate certificate chains and hostnames using platform trust stores. Certificate pinning and invalid upstream certificates fail closed and are never bypassed.
- **Cryptographic Key Isolation:** The local CA private key is serialized and encrypted at rest in app-private storage (`t4xsuite-ca.enc`) wrapped by a non-exportable Android Keystore AES-GCM key (`t4xsuite.ca.storage.v1`). Only the public DER certificate is exported to Downloads.
- **Zero Persistence by Default:** Live proxy history (up to 500 exchanges) resides strictly in RAM and clears when the session ends. Cloud backups are explicitly disabled (`android:allowBackup="false"`).

---

## Development Roadmap

### Planned Enhancements
- [ ] **WebSocket & HTTP/2 Inspection:** Extend proxy framing beyond HTTP/1.1 to inspect upgraded WebSocket frames and multiplexed streams.
- [ ] **Traffic Filtering & Search:** Add real-time host, status code, HTTP method, and keyword filtering inside the **History** tab.
- [ ] **Session Export & Import:** Allow exporting captured live proxy sessions as sanitized `.har` or raw request bundles for desktop analysis.
- [ ] **Scope-Based Capture Rules:** Define target domain allowlists and exclusion filters to focus interception on authorized hosts.
- [ ] **Custom Header & Match/Replace Rules:** Automated header injection and regex-based request/response replacement rules.
- [ ] **Background CA Generation:** Offload RSA-2048 keypair generation from the UI thread to a dedicated background worker for older devices.

---

## Known Limitations

- **HTTP/1.1 Scope:** Current inline interception targets HTTP/1.1 traffic; chunked request bodies, `Expect: 100-continue`, and protocol upgrades fail closed.
- **Certificate Pinning:** Android 7+ apps enforcing network security configurations or custom certificate pinning will reject user-installed CAs unless tested in authorized debug builds.
- **Session Lifecycle:** Rotating the device or destroying the activity resets the active proxy listener and in-memory history.

---

## Responsible Use & Legal Notice

T4xSuite is developed strictly for authorized security auditing, educational research, and application debugging on systems you own or have explicit written permission to test.

<div align="center">

Maintained by **[Tausif Zaman](https://tausifzaman.online)** · Founder, **T4X Protection**

[Repository](https://github.com/tausifzaman/T4xSuite) · [Releases](https://github.com/tausifzaman/T4xSuite/releases/latest) · [Report an Issue](https://github.com/tausifzaman/T4xSuite/issues)

</div>