## Hi, I'm GrinZero 👋

I created and maintain [**node-network-devtools**](https://github.com/GrinZero/node-network-devtools) so developers can inspect outbound Node.js requests in Chrome DevTools. I'm its primary maintainer. I shared the prototype in the [first Node.js network inspection PR](https://github.com/nodejs/node/pull/53593#issuecomment-2191963009) and later [added HTTP request body inspection to Node.js core](https://github.com/nodejs/node/pull/64369).

The two npm packages I maintain, **node-network-devtools** and **dpdm-fast**, recorded **2.88M combined downloads** from December 2025 through November 2026.

[node-network-devtools](https://github.com/GrinZero/node-network-devtools) · [Docs](https://grinzero.github.io/node-network-devtools/) · [Website](https://bugyaluwang.vercel.app/) · [Writing in Chinese](https://juejin.cn/user/1645288319627576/posts) · [Merged Upstream PRs](https://github.com/search?q=author%3AGrinZero+is%3Apr+is%3Amerged+is%3Apublic+-user%3AGrinZero&type=pullrequests) · [Email](mailto:bugyaluwang@qq.com)

| Role / Area | Project & work | Status & evidence |
| --- | --- | --- |
| **Primary Maintainer** | [**node-network-devtools**](https://github.com/GrinZero/node-network-devtools): Chrome DevTools Network panel for Node.js (native + legacy backends, CLI, HAR, replay, mock) | [1,016,625 npm downloads](https://api.npmjs.org/downloads/point/2025-12-01:2026-11-30/node-network-devtools) (Dec 2025–Nov 2026) · [27 releases](https://github.com/GrinZero/node-network-devtools/releases) · [v2.0.0](https://github.com/GrinZero/node-network-devtools/releases/tag/v2.0.0) |
| **Primary Maintainer** | [**dpdm-fast**](https://github.com/GrinZero/dpdm-fast): Rust port of `dpdm` for detecting circular dependencies in TypeScript projects | [1,860,695 npm downloads](https://api.npmjs.org/downloads/point/2025-12-01:2026-11-30/dpdm-fast) (Dec 2025–Nov 2026) · [Adopted by LobeHub](https://github.com/lobehub/lobehub/pull/4389) · [v2.0.2](https://github.com/GrinZero/dpdm-fast/releases/tag/v2.0.2) |
| **Node.js Core** | [Enabled inspection of HTTP text request bodies](https://github.com/nodejs/node/pull/64369) · [Fixed duplicated hosts in absolute URLs](https://github.com/nodejs/node/pull/62955) | Shipped in [v27 alpha](https://github.com/nodejs/node/blob/e3f4eb22b868d343fac2114f60da3f41755fbe21/doc/changelogs/CHANGELOG_V27.md#L125) & [v26.1.0](https://github.com/nodejs/node/blob/e3f4eb22b868d343fac2114f60da3f41755fbe21/doc/changelogs/CHANGELOG_V26.md#L3408) |
| **Node.js & Undici** | [JSON request body UTF-8 fix](https://github.com/nodejs/node/pull/68445) · [Built-in WebSocket inspection](https://github.com/nodejs/node/pull/68159) via [Undici diagnostic channels](https://github.com/nodejs/undici/pull/6369) · [HTTP upgrade inspection](https://github.com/nodejs/node/pull/62933) | Open PRs, including a draft · [DevTools demo](https://github.com/nodejs/node/pull/68159#issuecomment-7588615365) |
| **Chromium Inspector Protocol** | [Reported 6-significant-digit timestamp precision bug](https://issues.chromium.org/issues/596263616) in the reference JSON writer | Merged ([CL 8972956](https://chromium-review.googlesource.com/c/deps/inspector_protocol/+/8972956), commit [`8ae35e14c2`](https://chromium.googlesource.com/deps/inspector_protocol/+/8ae35e14c26e9b69b4f2f296a22ae47039b47b42)) · awaiting Node.js roll |

### Maintaining node-network-devtools

I started building `node-network-devtools` in May 2024. Since then, the project has had [27 releases](https://github.com/GrinZero/node-network-devtools/releases), including [v2.0.0](https://github.com/GrinZero/node-network-devtools/releases/tag/v2.0.0) in December 2026.

I maintain two backends in v2. The CLI (`npx nnd dev`) uses Node’s native inspector when available. The compatibility backend supports Node.js 18.18 and later and adds WebSocket frame inspection, Fetch SSE messages, and request mocking. Both backends support session recording, HAR export, and replay.

- **Real-world adoption:** [RSSHub integrated `node-network-devtools`](https://github.com/DIYgod/RSSHub/pull/17308) in its development workflow for two years (Nov 2024–Dec 2026) before [migrating to Node's native inspector](https://github.com/DIYgod/RSSHub/commit/6886ddff36ad3ba4bd3da265a26c1379a6783dfe).
- **Cross-version regression testing:** Before releasing v2, I [fixed a regression](https://github.com/GrinZero/node-network-devtools/pull/66) where requests from a Koa app bundling its own copy of Undici disappeared from the Network panel, and verified the release in Chrome with [76 DevTools checks across five Node.js major versions](https://github.com/GrinZero/node-network-devtools/blob/508352b8ef9a6935c5926a10fd5af055f66c396a/docs/test-evidence/v2/devtools-fixes/README.md).
- **Issue triage & upstream escalation:** When a Next.js user [reported a DevTools protocol error](https://github.com/GrinZero/node-network-devtools/issues/40), I [raised it upstream with Chromium](https://github.com/GrinZero/node-network-devtools/issues/40#issuecomment-2939182056), and [shipped a fix in v1.0.27](https://github.com/GrinZero/node-network-devtools/issues/40#issuecomment-2986448608).
- **Community PR stewardship:** The project has merged [11 pull requests from 5 external contributors](https://github.com/GrinZero/node-network-devtools/pulls?q=is%3Apr+is%3Amerged+-author%3AGrinZero), including [Server-Sent Events support](https://github.com/GrinZero/node-network-devtools/pull/60), [WebSocket inspection](https://github.com/GrinZero/node-network-devtools/pull/19), and [cookie capture](https://github.com/GrinZero/node-network-devtools/pull/32).

### From a userland tool to Node.js core & Chromium

Maintaining `node-network-devtools` in userland surfaced edge cases across HTTP clients, Chrome DevTools Protocol (CDP), and runtimes that I have worked to fix upstream:

1. **Early design input (2024):** In June 2024, I [shared a working prototype of `node-network-devtools`](https://github.com/nodejs/diagnostics/issues/75#issuecomment-2148974505) with the Node.js Diagnostics Working Group. Three weeks later, when `@cola119` opened the first native implementation PR, I [shared how I captured request bodies and traced requests back to source](https://github.com/nodejs/node/pull/53593#issuecomment-2191963009), and [was invited to contribute further input](https://github.com/nodejs/node/pull/53593#issuecomment-2194004312). ([How the original CDP server worked](https://bugyaluwang.vercel.app/writing/devtools-node-cdp-server/))
2. **Async request bodies in Node.js core:** One [problem I raised in 2024](https://github.com/nodejs/node/pull/53593#issuecomment-2272550120) returned when I implemented built-in HTTP request body inspection: the original call stack needs to be saved when the request is created, because the app may write the body asynchronously. [My patch](https://github.com/nodejs/node/commit/57ec13bc10) records the original stack at creation and waits until body presence is known before notifying DevTools, preserving call sites in [Node.js v27 alpha](https://github.com/nodejs/node/pull/64369).
3. **WebSocket tracing & Chromium precision bug:** While [testing WebSocket handshakes](https://github.com/nodejs/node/pull/62933#discussion_r4898976803), I hit a 4,175.877-second timestamp jump, reproduced it outside Node.js, traced it to six-significant-digit formatting in Chromium's reference JSON writer, [filed the bug](https://issues.chromium.org/issues/596263616), and landed the fix upstream ([CL 8972956](https://chromium-review.googlesource.com/c/deps/inspector_protocol/+/8972956), commit [`8ae35e14c2`](https://chromium.googlesource.com/deps/inspector_protocol/+/8ae35e14c26e9b69b4f2f296a22ae47039b47b42)).

**Active upstream follow-ups**

- Track Node.js's automated `deps/inspector_protocol` roll for [commit `8ae35e14c2`](https://chromium.googlesource.com/deps/inspector_protocol/+/8ae35e14c26e9b69b4f2f296a22ae47039b47b42) and verify WebSocket handshake timestamps survive a round trip in Node.js.
- Address `@nodejs/inspector` review on [`nodejs/node#68445`](https://github.com/nodejs/node/pull/68445), which defaults `application/json` request bodies without an explicit `charset` to UTF-8.
- Land [Undici WebSocket diagnostics channels](https://github.com/nodejs/undici/pull/6369) into Node.js, remove the temporary dependency from [my Node.js WebSocket draft](https://github.com/nodejs/node/pull/68159), and re-verify text and binary frames in Chrome DevTools.

### Other open-source work

- [**dpdm-fast**](https://github.com/GrinZero/dpdm-fast) · Rust port of [dpdm](https://github.com/acrazing/dpdm) for fast circular-dependency checks in TypeScript projects ([1.86M npm downloads](https://api.npmjs.org/downloads/point/2025-12-01:2026-11-30/dpdm-fast) from Dec 2025–Nov 2026, [adopted by LobeHub](https://github.com/lobehub/lobehub/pull/4389), [`v2.0.2`](https://github.com/GrinZero/dpdm-fast/releases/tag/v2.0.2) supply-chain hardening).
- **Broader upstream contributions** · [36 merged PRs](https://github.com/search?q=author%3AGrinZero+is%3Apr+is%3Amerged+is%3Apublic+-user%3AGrinZero&type=pullrequests) across external projects including [longbridge/nsh](https://github.com/longbridge/nsh/pulls?q=is%3Apr+author%3AGrinZero+is%3Amerged) (14 merged PRs covering iOS/Android dev host, Rust watcher, runtime extension hot-install/upgrade, Android APK self-updater, and VM init failure cleanup), [expo/expo](https://github.com/expo/expo/pull/30207), [DIYgod/RSSHub](https://github.com/DIYgod/RSSHub/pull/17308), and [lobehub/lobehub](https://github.com/lobehub/lobehub/pull/4389). Related Rust ecosystem work includes the cross-platform [**nsh-calendar**](https://github.com/GrinZero/nsh-calendar) crate ([crates.io](https://crates.io/crates/nsh-calendar), [`longbridge/nsh-showcases#137`](https://github.com/longbridge/nsh-showcases/pull/137)), a merged Android `ndk-context` fix in [`SuperNSH/secure-storage#5`](https://github.com/SuperNSH/secure-storage/pull/5), and an open FFI `links` fix in [`quickjs-jit/quickjs-jit#65`](https://github.com/quickjs-jit/quickjs-jit/pull/65).
- **Developer & AI agent tooling** · [**Open Game Studio**](https://github.com/GrinZero/open-game-studio) (local game production workbench for Codex with visual canvases and MCP Apps), [**tripo-studio-plugin**](https://github.com/GrinZero/tripo-studio-plugin) (Codex plugin for 3D asset generation and Blender workflows), and [**Super LOOI**](https://github.com/GrinZero/super-looi) (on-device voice & Linux-tool AI desk companion).

### How I maintain & verify

I use [Orca](https://github.com/stablyai/orca) and coding agents in my maintenance workflow to reproduce issues, run multi-version compatibility checks, and validate releases. I'm focused on verifying fixes inside the real tools developers use, like live Chrome DevTools sessions across Node.js major versions.

<details>
<summary>GitHub stats</summary>

<div align="center">
<a href="https://ghfind.com/u/grinzero?ref=badge">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://ghfind.com/api/card/mini/grinzero?variant=radar&theme=dark&lang=en" />
    <img src="https://ghfind.com/api/card/mini/grinzero?variant=radar&theme=light&lang=en" alt="GitHub Roast score card" width="720" />
  </picture>
</a>
</div>

<div align="center">
<img src="https://github-readme-stats-eight-pink-11.vercel.app/api/top-langs/?username=GrinZero&layout=compact&langs_count=8&theme=dracula&role=OWNER,COLLABORATOR" alt="Top Langs" height="185px"/><img src="https://github-readme-stats-eight-pink-11.vercel.app/api?username=GrinZero&theme=dracula" alt="My github stats" height="185px"/>
</div>

![Visitors](https://api.visitorbadge.io/api/visitors?path=https%3A%2F%2Fgithub.com%2FGrinZero&label=visitor&countColor=%237fa1f7)

</details>

<!-- invite code: aHR0cHM6Ly9naXRodWIuY29tL3VzZXItYXR0YWNobWVudHMvZmlsZXMvMTczNjA5NDQvaW52aXRlLnppcA== -->
<!-- psd: https://github.com/user-attachments/assets/450b51b4-6916-4be7-9416-fb269f20bbaf -->
