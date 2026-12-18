<a href="https://allisons.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Allison Coleman: agent systems, developer tools, languages and runtimes. OpenAI WebMCP Challenge winner." src="assets/banner-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://allisons.dev"><b>allisons.dev</b></a> ·
  <a href="https://allisons.dev/resume">Résumé</a> ·
  <a href="https://allisons.dev/projects">Projects</a> ·
  <a href="https://allisons.dev/blog">Writing</a> ·
  <a href="https://allisons.dev/contact">Contact</a>
</p>

I'm a software engineer in the Bay Area building **agent systems**, **developer tools**, and **languages & runtimes**. I like agent workflows that are inspectable and reviewable, terminals that stay fast under agent-heavy load, and tools that put the model where the real state already lives. After hours, I maintain the firmware for my own split keyboards.

## 🏆 JupyterLite WebMCP: OpenAI WebMCP Challenge winner

<a href="https://github.com/alliecatowo/jupyterlite-web-mcp"><img src="assets/projects/jupyterlite-webmcp.png" alt="JupyterLite WebMCP: a browser agent proposing a reviewable edit inside a live JupyterLite notebook" width="100%"></a>

**Your notebook is already in the browser. Now your agent can be too.** A JupyterLab extension that gives a browser agent 22 WebMCP tools over the notebook you already have open: the same unsaved cells, selection, running kernel, outputs and review threads, with every change visible and reviewable in place. No server, no API key, no chatbot bolted on. Selected as one of 10 winners of the 2026 OpenAI WebMCP Challenge.

[**Repo**](https://github.com/alliecatowo/jupyterlite-web-mcp) · [**Live demo**](https://alliecatowo.github.io/jupyterlite-web-mcp/) · [**Write-up**](https://allisons.dev/projects/jupyterlite-webmcp) · [**Devpost**](https://devpost.com/software/jupyterlite-webmcp)

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/alliecatowo/lumen"><img src="assets/projects/lumen.png" alt="Lumen playground" width="100%"></a>
      <br><b><a href="https://github.com/alliecatowo/lumen">Lumen</a></b> · <sub>Rust · Cranelift · WASM</sub>
      <br>Markdown-native, statically typed language for agent workflows: typed tools, capability grants, effect rows, deterministic mode.
      <br><sub><a href="https://alliecatowo.github.io/lumen/">Docs &amp; playground</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/alliecatowo/ticket-master"><img src="assets/projects/ticket-master.png" alt="Ticketmaster terminal UI reviewing a worker's ticket" width="100%"></a>
      <br><b><a href="https://github.com/alliecatowo/ticket-master">Ticketmaster</a></b> · <sub>Rust · Tokio · axum</sub>
      <br>Coding-agent runtime: chat in the terminal, hand work to background workers as tickets, then review and accept it. State is an append-only event log.
      <br><sub><a href="https://alliecatowo.github.io/ticket-master/">Docs</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/alliecatowo/glassy"><img src="assets/projects/glassy.png" alt="Glassy terminal emulator" width="100%"></a>
      <br><b><a href="https://github.com/alliecatowo/glassy">Glassy</a></b> · <sub>Rust · wgpu · WGSL</sub>
      <br>Lean GPU terminal emulator: instanced rendering, damage-only redraws, no idle frames. Built to run Claude Code.
      <br><sub><a href="https://alliecatowo.github.io/glassy/">Site</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/alliecatowo/patches"><img src="assets/projects/patches.png" alt="Patches terminal timeline" width="100%"></a>
      <br><b><a href="https://github.com/alliecatowo/patches">Patches</a></b> · <sub>TypeScript · Ink · React</sub>
      <br>A chronological social network you use from the terminal: TUI, web PWA, E2EE DMs, a federation lab, no ranking algorithm.
      <br><sub><a href="https://patches-site.pages.dev">Site</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/alliecatowo/puml"><img src="assets/projects/puml.png" alt="puml in-browser editor rendering a class diagram" width="100%"></a>
      <br><b><a href="https://github.com/alliecatowo/puml">puml</a></b> · <sub>Rust · WebAssembly</sub>
      <br>PlantUML-compatible diagrams with no Java or Graphviz: its own layout engine, SVG/PNG/PDF output, CLI, LSP and in-browser WASM.
      <br><sub><a href="https://alliecatowo.github.io/puml/">Docs &amp; editor</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/alliecatowo/shoal"><img src="assets/projects/shoal.png" alt="Shoal structured shell" width="100%"></a>
      <br><b><a href="https://github.com/alliecatowo/shoal">Shoal</a></b> · <sub>Rust</sub>
      <br>A structured shell for humans and agents: typed values, content-addressed tool resolution, capability sandboxing, an MCP-native surface.
      <br><sub><a href="https://alliecatowo.github.io/shoal/">Manual</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/alliecatowo/morbstack"><img src="assets/projects/morbstack.png" alt="Morbstack: a Docker Desktop replacement for macOS" width="100%"></a>
      <br><b><a href="https://github.com/alliecatowo/morbstack">Morbstack</a></b> · <sub>Swift · Virtualization.framework</sub>
      <br>Native macOS Docker Desktop replacement: unmodified upstream Docker Engine in one lightweight VM. No account, no telemetry.
      <br><sub><a href="https://alliecatowo.github.io/morbstack/">Site</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/alliecatowo/k9k"><img src="assets/projects/k9k.png" alt="k9k Kubernetes manager" width="100%"></a>
      <br><b><a href="https://github.com/alliecatowo/k9k">k9k</a></b> · <sub>SwiftUI · Go</sub>
      <br>Native macOS Kubernetes manager with K9s-style depth: a SwiftUI app plus a bundled client-go helper.
      <br><sub><a href="https://alliecatowo.github.io/k9k/">Site</a></sub>
    </td>
  </tr>
</table>

**Also:**
[GitHub Stories](https://github.com/alliecatowo/gh-stories) (24-hour Stories for GitHub, in the browser and in `gh`) ·
[pgarbor](https://github.com/alliecatowo/pgarbor) (single-file, branch-native Postgres in Rust, pre-alpha) ·
[Daggler](https://github.com/alliecatowo/daggler) (a semantic workbench for GitHub Actions) ·
[patchrun](https://github.com/alliecatowo/patchrun) (run any command in a throwaway worktree, keep the patch) ·
[git-why](https://github.com/alliecatowo/git-why) (semantic archaeology for Git)

**More WebMCP:**
[Storybook WebMCP](https://github.com/alliecatowo/storybook-webmcp) ·
[OpenAPI WebMCP](https://github.com/alliecatowo/openapi-web-mcp) ·
[Strudel WebMCP](https://github.com/alliecatowo/strudel-webmcp) ·
[Careers WebMCP](https://github.com/alliecatowo/careers-webmcp)

→ [Everything on allisons.dev/projects](https://allisons.dev/projects)

## Tools I reach for

| | |
|---|---|
| **Languages** | Rust · TypeScript · Python · Swift · Go |
| **Agents** | WebMCP · MCP · Claude Code · Codex · JupyterLab extensions |
| **Systems** | Tokio · wgpu · Cranelift · WebAssembly · Virtualization.framework |
| **Web** | Nuxt · Vue · React · Next.js |
| **Keyboards** | QMK · Vial · ZMK |

## Get in touch

I'm interested in agent systems, developer tooling, human-in-the-loop AI, and language/runtime design. Tell me what you're working on.

[**allisons.dev/contact**](https://allisons.dev/contact) · [me@allisons.dev](mailto:me@allisons.dev) · [LinkedIn](https://linkedin.com/in/allie-cat) · [X @AllieCatOwO](https://x.com/AllieCatOwO)

<sub>she/her · Bay Area, CA</sub>
