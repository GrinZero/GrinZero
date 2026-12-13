## Hi, I'm GrinZero 👋

I build developer tools and on-device AI agents. I often end up working on the runtime behind a tool I use.

[Website](https://bugyaluwang.vercel.app/) · [Writing in Chinese](https://juejin.cn/user/1645288319627576/posts) · [Email](mailto:bugyaluwang@qq.com)

### From Chrome DevTools to Node.js core

I wanted to see the requests my Node.js apps were making in the same Network panel I used for browser debugging. That led me to build [**node-network-devtools**](https://github.com/GrinZero/node-network-devtools), which [RSSHub uses in development](https://github.com/DIYgod/RSSHub/pull/17308).

Two of my changes landed in the **Node.js Network Inspector**. I [fixed how it handles absolute URLs](https://github.com/nodejs/node/pull/62955) and [added support for inspecting HTTP request bodies](https://github.com/nodejs/node/pull/64369).

Today I maintain [two backends](https://github.com/GrinZero/node-network-devtools/releases/tag/v2.0.0) so developers can use the native inspector where available and still debug older Node.js apps. I [check for regressions in Chrome DevTools](https://github.com/GrinZero/node-network-devtools/pull/66) and [work with contributors on features like SSE](https://github.com/GrinZero/node-network-devtools/pull/60).

### More of my work

- [**dpdm-fast**](https://github.com/GrinZero/dpdm-fast) · A Rust port of [dpdm](https://github.com/acrazing/dpdm) for finding circular dependencies in TypeScript projects. [LobeHub adopted it to speed up linting](https://github.com/lobehub/lobehub/pull/4389).
- [**Super LOOI**](https://github.com/GrinZero/super-looi) · Turns a phone into a voice-enabled desk companion with an on-device agent, Linux tools, and Bluetooth control of a LOOI dock.
- [**Open Game Studio**](https://github.com/GrinZero/open-game-studio) · A local workspace for building games with Codex. It includes a visual canvas for organizing assets and iterating on characters.

From January through November 2026, npm recorded [905k downloads of node-network-devtools](https://api.npmjs.org/downloads/point/2026-01-01:2026-11-30/node-network-devtools) and [1.72M downloads of dpdm-fast](https://api.npmjs.org/downloads/point/2026-01-01:2026-11-30/dpdm-fast).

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
