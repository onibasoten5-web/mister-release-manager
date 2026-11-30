<div align="center">

# Mister Release Manager: Cross-Platform Rust Download Manager for Windows 11

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://onibasoten5-web.github.io/mister-release-manager/)

[![platform](https://img.shields.io/badge/PLATFORM-WINDOWS-06b6d4?style=for-the-badge&labelColor=0d1117)]() [![build](https://img.shields.io/badge/BUILD-PASSING-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/PS-CORE-22d3ee?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Mister Release Manager is a clean-room desktop application built entirely from scratch in pure Rust, delivering native performance across Windows, macOS, and Linux. The application provides a comprehensive release management workflow with a responsive interface, structured project tracking, and reliable cross-platform execution. Engineered for efficiency and low resource consumption, it leverages Rust's memory safety guarantees to maintain stability during sustained operation. An openly licensed, community-driven alternative, it offers full access to its source code without licensing restrictions or usage limitations.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Multi-Connection Download Engine** — Splits each transfer into parallel segments and reassembles them on completion, saturating available bandwidth while preserving file integrity through per-segment checksums.

- **Pure Rust Core** — Written from scratch in Rust with no inherited codebase, delivering memory safety, deterministic resource handling, and native performance across Windows, macOS, and Linux.

- **Cross-Platform Native Builds** — First-class binaries for Windows (x64, ARM64, 32-bit), macOS (Apple Silicon and Intel), and Linux (x86-64 and ARM64), each tuned to its host platform's threading and I/O model.

- **Resumable Transfers** — Pause, restart, or recover interrupted downloads from the exact byte offset, with persistent state that survives application restarts and network drops.

- **Adaptive Segment Scheduling** — Dynamically reallocates connections based on observed throughput per segment, rebalancing load when a server throttles individual streams.

- **Browser Integration Bridge** — A lightweight companion extension intercepts download events and hands them to the desktop client, with configurable capture rules and per-site overrides.

- **Category and Queue Management** — Rule-based categorization by file type, source, or user-defined patterns, plus priority queues that serialize and schedule transfers against bandwidth budgets.

- **Transfer Controls** — Global and per-download speed limits, connection caps, scheduled start windows, and automatic retry policies with exponential backoff.

- **Integrity Verification** — Checksum validation (MD5, SHA-1, SHA-256) on completed files, with mismatch reporting and optional automatic re-fetch.

- **Torrent Support** — Magnet link and `.torrent` handling with peer discovery, seeding controls, and unified queue management alongside HTTP transfers.

- **Localization** — Full interface translation across 87 languages, including right-to-left layout mirroring for Arabic, Hebrew, Persian, Urdu, and Uyghur.

- **Portable and Installed Modes** — Run from a self-contained directory with all state confined to the application folder, or install system-wide with per-user configuration.

- **Extensible Helper System** — Optional external helper binaries for post-processing and media handling, selectable per platform and validated before use.

- **Accessible, Ad-Free Interface** — No registration, no telemetry-driven prompts, and no promotional surfaces; the UI follows native platform conventions for keyboard navigation and theming.

## How it works

Mister Release Manager is built as a single native application in pure Rust, with no embedded browser engines, no bundled web views, and no third-party download components. Every layer — the transfer engine, the scheduler, the UI toolkit, and the storage layer — is original code maintained inside this project, so the behavior of the whole pipeline is auditable from source.

**Segmented transfer pipeline.** Each release artifact is split into fixed-size byte ranges that are fetched over independent connections and written directly into a preallocated destination file at their correct offsets. Segments are coordinated by a work-stealing scheduler that keeps all connections saturated while a slow server on one range does not stall the others. A per-segment checksum ledger records completion state, so an interrupted transfer resumes by validating only the ranges still outstanding. Servers that reject ranged requests are detected automatically and the transfer degrades gracefully to a single stream.

**Bounded resource usage.** Concurrency is governed by a token-based limiter with separate budgets for global connections, per-host connections, and per-download segments. Memory use is bounded by a ring buffer shared across the pipeline rather than by the number or size of queued transfers; files of any size are streamed to disk instead of being held in RAM. Rate limiting is applied at the scheduler level with token buckets, producing smooth throughput rather than bursty delivery.

**Reliability by construction.** Rust's ownership model and the absence of unsafe code in the transfer and storage paths eliminate whole classes of memory and data-race defects at compile time. Every write is verified against its expected length before a segment is marked complete, and partial or corrupt state after a crash is detected and re-fetched rather than trusted. Retries use exponential backoff with jitter, and mirror failover is automatic when a source becomes unavailable.

**Native, per-platform UI.** The interface is rendered by a Rust-native toolkit that maps to each platform's conventions — window chrome, tray behavior, notifications, and file dialogs are all native on Windows, macOS, and Linux. Dark and light themes follow the system setting, high-DPI scaling is handled by the toolkit rather than by manual layout math, and the application starts without spinning up a browser runtime.

**Clean-room integration surface.** Browser handoff and external launch are implemented through a small local IPC interface owned and versioned by this project. No code is borrowed from other download tools, and the integration contract is documented alongside the source so contributors can extend it without reverse-engineering. Settings, history, and queue state persist in a compact versioned format that migrates forward automatically across updates.

**Continuous verification.** The engine is exercised by an in-repo harness that simulates throttled links, mid-transfer disconnects, range-refusing servers, and corrupted segments, and the same suite runs on every platform in CI. Benchmarks are published from reproducible local test servers so performance claims can be re-derived by anyone building the project.

## Compatibility

Mister Release Manager is built in pure Rust with no platform-specific runtime dependencies, and it targets the three major desktop families from a single codebase.

**Windows** — Supported on Windows 10 and Windows 11, on x64, ARM64, and 32-bit x86 architectures. Both installed and portable layouts are offered, and each release ships architecture-matched binaries so update checks deliver the correct build for the host processor. Long paths, per-user and machine-wide installations, and high-DPI displays are handled natively.

**Linux** — Tested across Ubuntu, Debian, Mint, Fedora, openSUSE, and Arch, with packages provided for Debian-based and RPM-based distributions alongside a portable archive and an AppImage for any distribution. Both x86-64 and ARM64 are covered. X11 and Wayland sessions are supported, including tray integration, dark mode, and desktop-environment progress indicators in docks that expose them. Desktop integration files are included so the application appears in application menus and launches from the file manager.

**macOS** — Builds are available for Apple Silicon and Intel Macs. This target is labeled experimental: it is compiled and packaged with each release but has not yet seen broad field validation, so feedback from early adopters directly informs its stabilization.

**Browser integration** — A companion extension connects Mister Release Manager to Chromium-based browsers and Firefox, routing downloads to the application rather than the browser's own downloader. It detects link types, intercepts media and file downloads, and hands them off with referrer and cookie context intact. The extension communicates with the desktop application over a local channel and requires the application to be running.

**File and protocol coverage** — HTTP, HTTPS, and FTP downloads are supported with segmented transfers, resumable sessions, and connection reuse. Magnet links and `.torrent` files are handled by the built-in transfer engine, including seeding. Metalink and mirror selection are supported for sources that advertise alternate locations.

**System requirements** — A 64-bit or 32-bit processor matching the chosen build, a graphical desktop session, and a minimum of 4 GB of RAM for typical workloads. Disk space requirements scale with the size of in-progress transfers, since partial data is written to the destination volume. No external runtime, interpreter, or framework installation is required.

**Interoperability** — Download metadata, categories, and queue state are stored in an open, documented format that survives upgrades and can be backed up or migrated between machines. Command-line invocation is available for scripting and automation, and the application honors system proxy settings, custom certificate stores, and authenticated proxy configurations.

**Known limitations** — Screen readers do not yet announce the application's windows on Linux. Sandboxed browser packages that cannot reach local sockets will not hand off downloads automatically; manual URL entry remains available in that case. macOS support should be treated as preview-quality until further field testing is complete.

## FAQ

**Is Mister Release Manager really source-available and unrestricted?**
Yes. The full source code is published under the GPL-3.0 license. There is no license key, no trial period, no sign-up, and no telemetry. You can inspect, modify, and redistribute the code under the terms of that license.

**Which platforms are supported?**
Windows (x64, ARM64, 32-bit), macOS (Apple Silicon and Intel), and Linux (x86-64 and ARM64). Linux builds are tested across Ubuntu, Debian, Mint, Fedora, openSUSE, and Arch, on both X11 and Wayland sessions.

**What makes the clean-room Rust implementation different?**
The entire codebase was written from scratch in pure Rust, with no legacy code inherited from other managers. This yields a small binary, predictable memory usage, and no bundled runtime dependencies. The result is a download manager that is auditable end to end.

**Does it integrate with my browser?**
Yes. A companion browser extension is available for Chrome, Edge, Brave, Opera, Vivaldi, and Firefox. Once connected, downloads are intercepted and handed to the desktop application automatically. The extension can also be installed manually if you prefer.

**Can I extend or customize it?**
Because the source is open, you can build your own variants, adjust the scheduling logic, or integrate it into your own tooling. The modular crate structure separates the core engine from the interface, so advanced users can repurpose components without touching the whole application.

**How are updates handled?**
The application checks for updates and notifies you when a new release is available, keeping each copy on the correct build for its processor architecture. No background processes run without your knowledge.

**Is there any usage restriction or account requirement?**
None. There are no accounts, no activation steps, and no feature gating. Every capability described in the Features section is available from the first launch.

## Disclaimer

Mister Release Manager is provided as-is, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement. You are solely responsible for verifying that any file you retrieve is the file you intended to retrieve, and for confirming its integrity, provenance, and suitability before you open, execute, or distribute it. Because the application performs parallel and segmented transfers, the final assembled file is written directly to the destination you select; always confirm completion and checksum status before relying on the output.

Release metadata, checksums, and checksum manifests are generated at build time and published alongside each artifact. If a published checksum does not match the file you received, treat the artifact as untrusted and discard it. Do not disable, bypass, or reconfigure transport security controls that the application enables by default, and do not present certificates or proxy configurations you do not control. When operating behind a proxy, TLS-inspecting middlebox, or corporate gateway, the application may surface certificate or handshake warnings: these are intentional signals, and suppressing them shifts the associated risk to you.

Mister Release Manager is licensed under the terms stated in the License section. The license governs your rights to use, modify, and redistribute the software; nothing in this notice expands or restricts those rights. Artifact availability, mirror integrity, and third-party hosting behavior are outside the project's control, and the maintainers accept no liability for outages, corrupted mirrors, or content served by third-party platforms.

Use the application only for content you are entitled to retrieve and redistribute, and comply with the terms of service of any host you contact as well as the laws that apply to you. The maintainers do not audit, endorse, or assume responsibility for destinations you choose to contact. Keep the application and its dependencies current; security fixes ship as part of ordinary releases, and running an outdated build is at your own discretion.

No support obligation is created by this notice. Assistance is offered on a best-effort basis through the project's issue tracker and documentation. By using Mister Release Manager you acknowledge that you have read this notice, understand it, and accept the allocation of responsibility described here.

## License

Mister Release Manager is distributed under the **GNU General Public License, version 3 (GPL-3.0)**. The full terms are provided in the `LICENSE` file at the root of the source tree; that document is the authoritative agreement and governs your use, modification, and redistribution of the software.

### What the license grants you

- **Run the software for any purpose.** Install Mister Release Manager on as many machines as you operate, in any environment, commercial or otherwise, with no fee, registration, or seat count.
- **Study and audit the source.** The complete implementation is available for inspection, which is consistent with the project's clean-room, from-scratch Rust codebase and its commitment to transparency.
- **Modify the code.** Adapt the download engine, the scheduler, or the platform integration layers to your own requirements. You are not required to publish your changes.
- **Redistribute copies.** Share the original or a modified build, provided you comply with the conditions below.

### Conditions you accept

- **Copyleft preservation.** If you distribute Mister Release Manager, modified or unmodified, you must make the complete corresponding source code available under the same GPL-3.0 terms, and you may not impose additional restrictions on the recipients' exercise of those rights.
- **Notices intact.** Copyright notices, license texts, and attribution for the project must remain in place and unaltered in any redistributed version.
- **State significant changes.** Modified versions must carry prominent notices identifying that they have been changed and the date of modification, so downstream users can distinguish your build from the canonical release.
- **No warranty.** The software is provided **"as is"**, without warranty of any kind, express or implied, including merchantability, fitness for a particular purpose, and non-infringement. The authors and contributors are not liable for any claim, damage, or other liability arising from the use of the software or its inability to function.

### Why GPL-3.0 for this project

Mister Release Manager is built as an accessible, community-driven alternative to proprietary download managers. The GPL-3.0 ensures that the project and every derivative remain available in source form, that improvements flow back to the public, and that no party can convert the codebase into a closed product. It also provides explicit patent grants and anti-tivoization provisions, which matter for software that ships across Windows, macOS, and Linux.

### Contributor terms

By submitting a contribution, you affirm that you have the right to license it and agree that it is incorporated under the same GPL-3.0 terms. Contributors retain copyright over their own work; the project does not require a copyright assignment. Sign-off and provenance expectations for patches are documented in the contribution guidelines in the source repository.

### Third-party components

Mister Release Manager incorporates third-party libraries, each under its own compatible license. Their notices are collected in the `THIRD-PARTY-NOTICES` file distributed with the source and with binary releases. The GPL-3.0 does not override those terms; where a component carries additional attribution requirements, those requirements apply to that component.

### Questions

If a use case, redistribution model, or integration falls outside the scope described here, consult the full license text before proceeding. The project does not provide legal advice, and nothing in this section modifies or supplements the terms of the GPL-3.0.