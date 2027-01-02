<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nelomr/nelomr/main/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nelomr/nelomr/main/assets/banner-light.svg" />
  <img alt="Nelo M. — Product Engineer: SaaS, Web3 &amp; Spec-Driven Development" src="https://raw.githubusercontent.com/nelomr/nelomr/main/assets/banner-light.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://nolishido.com"><kbd>&nbsp;Nolishido&nbsp;</kbd></a>&nbsp;
  <a href="https://criptonlabs.com"><kbd>&nbsp;Criptonlabs&nbsp;</kbd></a>&nbsp;
  <a href="https://criptofolio.criptonlabs.com/"><kbd>&nbsp;Criptofolio&nbsp;</kbd></a>&nbsp;
  <a href="https://nelomr.github.io/components-kit/"><kbd>&nbsp;Storybook hub&nbsp;</kbd></a>
</p>

Product Engineer with ~10 years of experience architecting production SaaS interfaces, dual-framework design systems, high-throughput visualization engines, and local-first software.

> [!NOTE]
> **Currently building:**
> - [**Nolishido**](https://github.com/nelomr/nolishido): a modular desktop application in Rust and Tauri v2, built on a shell library (tray states, single instance, deny-by-default IPC) with UI and pack packages.
> - [**Criptonlabs Agent APIs**](https://api.criptonlabs.com): read-only XRP Ledger and Solana data for AI agents, with optional x402 pay-per-call.
> - [**Agent APIs SDK**](https://github.com/criptonlabs/agent-apis-sdk): typed TypeScript tools over MCP, Vercel AI SDK, Mastra and ElizaOS.
> - [**Agent APIs starter**](https://github.com/criptonlabs/agent-apis-starter): a template agent that shows its plan and cost before any request.
> - and [**criptofolio**](https://github.com/nelomr/criptofolio): headless telemetry rendering and local-first crypto tax accounting.

## Selected work

<table>
<tr>
<td width="50%" valign="top">

**[trace-kit](https://github.com/nelomr/trace-kit)**

<sub>[![version](https://img.shields.io/github/v/release/nelomr/trace-kit?style=flat-square&logo=github&label=version)](https://github.com/nelomr/trace-kit/releases/latest) [![License: MPL 2.0](https://img.shields.io/badge/license-MPL_2.0-blue?style=flat-square)](https://github.com/nelomr/trace-kit/blob/main/LICENSE)</sub>

Headless visualization engine for time-series and physical signals, built to pan and zoom 10⁵–10⁶ points at 60 FPS. Canvas2D and WebGL2 renderers, zero-copy Web Worker transport, LTTB and Min-Max decimation. Vue and React bindings are planned.

`TypeScript` `WebGL2` `Canvas2D` `Web Workers` `Turborepo`

</td>
<td width="50%" valign="top">

**[criptofolio](https://github.com/nelomr/criptofolio)**

<sub>[![version](https://img.shields.io/github/v/release/nelomr/criptofolio?style=flat-square&logo=github&label=version)](https://github.com/nelomr/criptofolio/releases/latest) [![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue?style=flat-square)](https://github.com/nelomr/criptofolio/blob/main/LICENSE)</sub>

Privacy-first crypto portfolio with a FIFO tax engine for the Spanish AEAT. Hexagonal architecture, SQLite and DuckDB engines, an AES-256-GCM local vault and a read-only AI advisor (Ollama or cloud).

`TypeScript` `Vue 3` `SQLite` `DuckDB` `Local-first`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[components-kit](https://github.com/nelomr/components-kit)**

<sub>[![version](https://img.shields.io/github/v/tag/nelomr/components-kit?style=flat-square&logo=github&label=version)](https://github.com/nelomr/components-kit/tags) [![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/nelomr/components-kit/blob/main/LICENSE) [![live Storybook](https://img.shields.io/badge/live-Storybook-ff4785?style=flat-square&logo=storybook&logoColor=white)](https://nelomr.github.io/components-kit/)</sub>

Dual-framework UI library: 14 Vue 3 and 14 React 19 components built from single-source SCSS, WCAG 2.1 AA compliant and fully tree-shakeable.

`Vue 3` `React 19` `Vite+ (Rolldown)` `Storybook 10` `Nx`

</td>
<td width="50%" valign="top">

**[agent-apis-sdk](https://github.com/criptonlabs/agent-apis-sdk)**

<sub>[![@criptonlabs/agent-apis-core](https://img.shields.io/npm/v/@criptonlabs/agent-apis-core?style=flat-square&logo=npm&logoColor=white&label=core)](https://www.npmjs.com/package/@criptonlabs/agent-apis-core) [![@criptonlabs/agent-apis-xrpl](https://img.shields.io/npm/v/@criptonlabs/agent-apis-xrpl?style=flat-square&logo=npm&logoColor=white&label=xrpl%20kit)](https://www.npmjs.com/package/@criptonlabs/agent-apis-xrpl) [![@criptonlabs/agent-apis-solana](https://img.shields.io/npm/v/@criptonlabs/agent-apis-solana?style=flat-square&logo=npm&logoColor=white&label=solana%20kit)](https://www.npmjs.com/package/@criptonlabs/agent-apis-solana) [![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](https://github.com/criptonlabs/agent-apis-sdk/blob/main/LICENSE)</sub>

TypeScript SDK that lets AI agents query XRP Ledger and Solana data through MCP, Vercel AI SDK, Mastra and ElizaOS tools, with opt-in x402 stablecoin payments in RLUSD, USDC and EURC.

`TypeScript` `MCP` `XRPL` `Solana` `x402`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[agent-apis-starter](https://github.com/criptonlabs/agent-apis-starter)**

<sub>[![version](https://img.shields.io/github/v/release/criptonlabs/agent-apis-starter?style=flat-square&logo=github&label=version)](https://github.com/criptonlabs/agent-apis-starter/releases/latest) [![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](https://github.com/criptonlabs/agent-apis-starter/blob/main/LICENSE)</sub>

A template for an AI agent that answers questions about the XRP Ledger and Solana with data from the [Criptonlabs Agent APIs](https://api.criptonlabs.com). It uses the [`@criptonlabs/agent-apis-xrpl`](https://github.com/criptonlabs/agent-apis-sdk/tree/main/packages/xrpl) and [`@criptonlabs/agent-apis-solana`](https://github.com/criptonlabs/agent-apis-sdk/tree/main/packages/solana) kits, shows its plan and cost before any request, works with any OpenAI-compatible LLM, and, by default, pays nothing and signs nothing. The full guide is on the [documentation site](https://criptonlabs.com/sdk/docs/).

`TypeScript` `MCP` `XRPL` `Solana` `x402`

</td>
<td width="50%" valign="top">

**[claude-mods](https://github.com/nelomr/claude-mods)**

<sub>[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/nelomr/claude-mods/blob/main/LICENSE)</sub>

Local-first plugin marketplace for Claude Code (`kolen-plugins`). Its `kolen-sdd-progress` mod tracks OpenSpec phases and blockers in real time with zero token overhead.

`TypeScript` `Claude Code` `OpenSpec`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[Nolishido Core](https://github.com/nelomr/nolishido)**

<sub>[![crates.io](https://img.shields.io/crates/v/nolishido-shell?style=flat-square&logo=rust)](https://crates.io/crates/nolishido-shell) [![License: MPL-2.0](https://img.shields.io/badge/license-MPL--2.0-blue?style=flat-square)](https://github.com/nelomr/nolishido/blob/main/LICENSE)</sub>

A desktop app that lives in the system tray needs the same groundwork every time. This core provides it once, as a Rust library crate, so an app only supplies its icons, its Tauri context and its own commands.

A neutral Tauri desktop shell library, with the UI and pack packages that go with it.

`TypeScript` `Rust` `Tauri v2.0`

</td>
</tr>
</table>

## Recent activity

<!-- ACTIVITY:START -->
| Repository | Updated | Latest commit or release |
| :--- | :--- | :--- |
| [`criptonlabs/agent-apis-sdk`](https://github.com/criptonlabs/agent-apis-sdk) | `2027-01-02` | [`@criptonlabs/agent-apis-xrpl@0.8.0`](https://github.com/criptonlabs/agent-apis-sdk/releases/tag/%40criptonlabs/agent-apis-xrpl%400.8.0) [docs: explain the 402 on a spent free quota and refresh the OpenAPI…](https://github.com/criptonlabs/agent-apis-sdk/commit/d4db123e0513a881308400cef81d2e0c780b6128) |
| [`nelomr/criptofolio`](https://github.com/nelomr/criptofolio) | `2026-12-23` | [`v0.6.0`](https://github.com/nelomr/criptofolio/releases/tag/v0.6.0) [chore(release): version packages (v0.6.0) (#5)](https://github.com/nelomr/criptofolio/commit/6820dc62d6c5eeebfce2462dffddfed36b75e00c) |
| [`nelomr/trace-kit`](https://github.com/nelomr/trace-kit) | `2026-12-07` | [`v1.1.1`](https://github.com/nelomr/trace-kit/releases/tag/v1.1.1) [chore(release): version packages \[skip ci\]](https://github.com/nelomr/trace-kit/commit/1d8c527607499e5ca49c8bd51390ab4aaf6ec567) |
| [`nelomr/claude-mods`](https://github.com/nelomr/claude-mods) | `2026-10-25` | [chore: drop types field from plugin manifest](https://github.com/nelomr/claude-mods/commit/94b2a05025cd37019398a4883f4cc4d2df5aec25) |
| [`nelomr/components-kit`](https://github.com/nelomr/components-kit) | `2026-10-24` | [feat(monorepo): introduce multi-framework architecture with vue 3 a…](https://github.com/nelomr/components-kit/commit/9f9a53795356617a11067ff3827f998ec8f4ab50) |

<sub>Updated daily by GitHub Actions. Last change: 2027-01-02 (UTC).</sub>
<!-- ACTIVITY:END -->

## Engineering principles

- **Spec-driven development.** Contracts, OpenSpec artifacts and deterministic quality gates come before implementation, especially when AI coding agents write the code.
- **Clean, hexagonal boundaries.** Domain logic stays decoupled from frameworks, storage engines and transport layers.
- **Performance as a feature.** Zero-copy typed buffers, off-main-thread Web Workers and predictable rendering pipelines over premature abstractions.
- **Local-first by default.** Sensitive operational and financial data belongs on the user's machine with verifiable encryption, not inside third-party clouds.

<details>
<summary><b>Stack and toolchain</b></summary>
<br />

| Area | Tools |
| :--- | :--- |
| Frontend and UI | `Vue 3` `Pinia` `Pinia Colada` `React 19` `TypeScript` `Tailwind CSS` `SCSS (BEM)` `Storybook 10` |
| Graphics and data viz | `WebGL2` `Canvas2D` `Web Workers` `TypedArrays` `LTTB` `Min-Max decimation` |
| Data and local-first | `SQLite` `DuckDB` `Parquet` `AES-256-GCM` `Hexagonal architecture` |
| Monorepos and quality | `pnpm workspaces` `Turborepo` `Lerna` `Nx` `Vite+ (Rolldown)` `Vitest` `Visual regression` `Commitlint` `Gitleaks` |
| AI and Web3 | `Claude Code plugins` `OpenSpec` `MCP` `Vercel AI SDK` `XRP Ledger` `Solana` `x402` |

</details>

## GitHub stats and languages

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nelomr/nelomr/main/assets/metrics-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nelomr/nelomr/main/assets/metrics-light.svg" />
  <img alt="GitHub stats, most used languages and an isometric calendar of the last 26 weeks of contributions" src="https://raw.githubusercontent.com/nelomr/nelomr/main/assets/metrics-light.svg" width="100%" />
</picture>
