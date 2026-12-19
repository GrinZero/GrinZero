## Hi, I'm GrinZero 👋

I maintain [**node-network-devtools**](https://github.com/GrinZero/node-network-devtools) and contribute to the **Node.js Network Inspector**. npm recorded [**1,016,625 downloads of node-network-devtools**](https://api.npmjs.org/downloads/point/2025-12-01:2026-11-30/node-network-devtools) from December 2025 through November 2026.

| Project | My work | Status |
| --- | --- | --- |
| Node.js core | [Enabled inspection of HTTP text request bodies](https://github.com/nodejs/node/pull/64369) | [v27 alpha](https://github.com/nodejs/node/blob/e3f4eb22b868d343fac2114f60da3f41755fbe21/doc/changelogs/CHANGELOG_V27.md#L125) |
| Node.js core | [Fixed duplicated hosts in absolute URLs](https://github.com/nodejs/node/pull/62955) | [v26.1.0](https://github.com/nodejs/node/blob/e3f4eb22b868d343fac2114f60da3f41755fbe21/doc/changelogs/CHANGELOG_V26.md#L3408) |
| Node.js & Undici | [Trace WebSocket handshakes and frames](https://github.com/nodejs/node/pull/68159) using [new diagnostic events](https://github.com/nodejs/undici/pull/6369) | Draft integration · [DevTools demo](https://github.com/nodejs/node/pull/68159#issuecomment-7588615365) |
| Chromium Inspector Protocol | [Found a timestamp precision bug](https://issues.chromium.org/issues/596263616) in the reference JSON writer | [Patch submitted](https://chromium-review.googlesource.com/c/deps/inspector_protocol/+/8972956) |

[Website](https://bugyaluwang.vercel.app/) · [Writing in Chinese](https://juejin.cn/user/1645288319627576/posts) · [Email](mailto:bugyaluwang@qq.com) · [More contributions](https://github.com/search?q=author%3AGrinZero+is%3Apr+is%3Amerged+is%3Apublic+-user%3AGrinZero&type=pullrequests)

### From a working prototype to Node.js core

In June 2024, I [shared a working version of node-network-devtools](https://github.com/nodejs/diagnostics/issues/75#issuecomment-2148974505) with the Node.js Diagnostics Working Group. It intercepted HTTP calls and spoke the Chrome DevTools Protocol so the Network panel could show traffic from a Node.js app. Three weeks later, when @cola119 opened the first native implementation PR, I [shared how I captured request bodies and traced requests back to source](https://github.com/nodejs/node/pull/53593#issuecomment-2191963009). [The author invited further input](https://github.com/nodejs/node/pull/53593#issuecomment-2194004312).

One [problem I raised in 2024](https://github.com/nodejs/node/pull/53593#issuecomment-2272550120) came back when I added request bodies to Node.js. **Where did this request start, and what did it send?** The call stack is available when the app creates the request. The body may arrive later, across several writes. [My patch](https://github.com/nodejs/node/commit/57ec13bc10) saves the original stack at creation and waits until it knows whether a body exists before notifying DevTools. That preserves the call site even when the app writes the body asynchronously.

[How the original CDP server worked](https://bugyaluwang.vercel.app/writing/devtools-node-cdp-server/)

While [testing WebSocket handshakes](https://github.com/nodejs/node/pull/62933#discussion_r4898976803), I saw a timestamp jump by 4,175.877 seconds. I reproduced the problem outside Node.js and traced it to the six significant digits used by the reference JSON writer.

**Next steps**

- Follow up on the Chromium review and verify that handshake timestamps survive a round trip through the updated library in Node.js.
- If the Undici changes land in Node.js, remove the temporary dependency from my draft and recheck text and binary frames in DevTools.

### Maintaining node-network-devtools

I released [v2](https://github.com/GrinZero/node-network-devtools/releases/tag/v2.0.0) in December 2026.

[RSSHub used my package](https://github.com/DIYgod/RSSHub/pull/17308) in development from November 2024 until it [switched to native inspection](https://github.com/DIYgod/RSSHub/commit/6886ddff36ad3ba4bd3da265a26c1379a6783dfe) in December 2026. I maintain both a native backend and a compatibility backend for older Node.js versions and features like WebSocket frame inspection.

Before shipping v2, I [fixed a regression](https://github.com/GrinZero/node-network-devtools/pull/66) where requests from a Koa app using its own copy of Undici never appeared in the Network panel. I verified the fix in Chrome and published [results from 76 DevTools checks across five Node.js major versions](https://github.com/GrinZero/node-network-devtools/blob/508352b8ef9a6935c5926a10fd5af055f66c396a/docs/test-evidence/v2/devtools-fixes/README.md).

When a Next.js user [reported a DevTools error](https://github.com/GrinZero/node-network-devtools/issues/40), I [raised it with Chromium](https://github.com/GrinZero/node-network-devtools/issues/40#issuecomment-2939182056) and [shipped a fix in v1.0.27](https://github.com/GrinZero/node-network-devtools/issues/40#issuecomment-2986448608). I also [reviewed and merged a contributor's Server-Sent Events support](https://github.com/GrinZero/node-network-devtools/pull/60).

### More of my work

- [**dpdm-fast**](https://github.com/GrinZero/dpdm-fast) · A Rust port of [dpdm](https://github.com/acrazing/dpdm) for finding circular dependencies in TypeScript projects. [LobeHub adopted it to speed up linting](https://github.com/lobehub/lobehub/pull/4389). [1.86M npm downloads](https://api.npmjs.org/downloads/point/2025-12-01:2026-11-30/dpdm-fast) from December 2025 through November 2026.
- [**Super LOOI**](https://github.com/GrinZero/super-looi) · Turns a phone into a voice-enabled desk companion with an on-device agent, Linux tools, and Bluetooth control of a LOOI dock.
- [**Open Game Studio**](https://github.com/GrinZero/open-game-studio) · A local workspace for building games with Codex. It includes a visual canvas for organizing assets and iterating on characters.

### How I work

I use [Orca](https://github.com/stablyai/orca) to coordinate coding agents in my own workflow. I'm especially interested in how agents can reproduce bugs and verify fixes in the tools people actually use.

<details>
<summary>GitHub stats</summary>

<div align="center">
<a href="https://ghfind.com/u/grinzero?ref=badge">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://ghfind.com/api/card/mini/grinzero?variant=radar&theme=dark&lang=zh" />
    <img src="https://ghfind.com/api/card/mini/grinzero?variant=radar&theme=light&lang=zh" alt="GitHub Roast score card" width="720" />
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
