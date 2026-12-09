# JoshRob

Systems and automation. I build and maintain CLI and LLM tooling, parse undocumented binary formats, and run a Linux homelab. Claims in my projects are measured, not assumed.

Most of this is built with AI assistance under human direction: I specify, test, and reject what does not hold. The tests and the measurements are the evidence.

## Projects

| Repository | What it is |
|---|---|
| [opencode-antigravity-auth](https://github.com/JoshRob297/opencode-antigravity-auth) | Google Antigravity OAuth plugin for OpenCode: multi-account pool, entitlement-aware rotation, dual-window quota. MIT, CI, 1,200+ tests. |
| [rpf9-research](https://github.com/JoshRob297/rpf9-research) | Reverse engineering of the RPF9 container used by GTA VI (Xbox Series): header, table of contents, name table, reproducible tooling. |
| [opencode-commandcode](https://github.com/JoshRob297/opencode-commandcode) | OpenCode plugin for Command Code: dynamic model discovery, stability hooks, quota telemetry. |
| [php2shell-research](https://github.com/JoshRob297/php2shell-research) | Technical verification of CVE-2026-109618 and CVE-2026-109619: ASLR boundaries, memory defaults, reproducible checks. |
| [moto-firmware-downloader](https://github.com/JoshRob297/moto-firmware-downloader) | CLI to fetch Motorola factory firmware and fastboot rescue tools on devices I own. |
| [halo-ce-server](https://github.com/JoshRob297/halo-ce-server) | Headless Halo: Combat Evolved dedicated server for OpenCE: Docker, systemd, bare metal. |

## Focus

- **LLM / CLI tooling:** provider plugins, OAuth, quota accounting, streaming protocol translation.
- **Binary format reverse engineering:** containers, tables of contents, name resolution; evidence over assumptions.
- **Linux infrastructure:** Proxmox/LXC, network isolation, VPN egress, automation bots.
- **Android and firmware research:** bootloader unlock and firmware workflows, strictly on hardware I own.

Most of my work is in private repositories; the projects above are the maintained public subset. Write-ups and measurements live in each repository's `docs/`.
