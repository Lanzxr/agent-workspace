<div align="center">

# Company Agent

**Security-First Multi-User Autonomous Execution Agent Control Plane for Enterprise IM (WeCom & QQ)**  
Offline Linux `bubblewrap` Sandbox · Zero-Secret-Exposure `0600` Vault · 3-Tier Room-Ceiling RBAC · **Live Natural-Language MCP Tool Forge**

[![License](https://img.shields.io/badge/License-Apache--2.0%20with%20Additional%20Conditions-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB.svg)](pyproject.toml)
[![Channels](https://img.shields.io/badge/Channels-WeCom%20WSS%20%7C%20QQ-07C160.svg)](docs/user-manual.md)
[![Sandbox](https://img.shields.io/badge/Sandbox-bubblewrap%20--unshare--net-orange.svg)](contracts/agent-workspace.md)
[![Protocol](https://img.shields.io/badge/Protocol-MCP%20Streamable%20HTTP-6B46C1.svg)](docs/mcp-manual.md)

[简体中文](README.md) | **English**

</div>

---

## What Is Company Agent?

Most open-source AI agents are built either as passive RAG FAQ chatbots or single-player local desktop assistants. Putting them inside real **multi-user enterprise group chats** (mixing external clients, employees, and administrators) immediately breaks down due to permission leaks, prompt-injected secret exfiltration, and rigid hard-coded integrations.

**Company Agent** enforces a strict architectural separation between a **deterministic server-side Control Plane** and an **unprivileged, network-isolated execution sandbox**:

- **Policy lives in the server, never in the LLM prompt**: Models only observe untrusted events and propose plans. Identity binding, group isolation ceilings, credential injection, outbound domain allowlists, approval gates, and outbound IM publication are enforced deterministically in Python.
- **Zero-Secret-Exposure Vault (`0600`)**: API keys and external service tokens never enter the LLM context window, SQLite, or the sandbox environment (`bwrap --unsetenv`). Outbound responses are automatically scrubbed (`[REDACTED]`).
- **Tool Forge (Self-Evolving MCP Tools)**: An L3 Admin can ask the agent in plain language to probe an allowlisted external HTTPS API, draft a reusable `http_api` / `python_plugin` / `shared_script` tool, run isolated tests, and submit a release proposal. Once approved (`/forge-approve <id>`), the tool hot-mounts immediately onto tier-isolated MCP endpoints (`/mcp/common`, `/mcp/internal`, `/mcp/forge`) with zero restarts.

---

## How It Compares

| Dimension | Typical FAQ / RAG Bot | Personal Local Agents (e.g. n8n Nod / OpenClaw) | **Company Agent** |
| :--- | :--- | :--- | :--- |
| **Target Model** | Q&A responder | Single-player personal computer automation | **Multi-player enterprise IM agent control plane** |
| **Access Isolation** | Soft prompt instructions | Owner vs. untrusted external content | **3-tier RBAC (`L1 Client` / `L2 Internal` / `L3 Admin`) + strict Room Ceiling** |
| **Secret Handling** | Often exposed in env/prompts | Server-side encrypted Vault | **Host `0600` Vault + `{{ALIAS}}` injection + `[REDACTED]` scrubbing + `--unsetenv`** |
| **Execution & Deliverables** | Text replies only | Local container / browser | **Offline `bubblewrap` Linux workspace; SHA-256 input staging & generated file upload back to chat** |
| **Tool Extensibility** | Hard-coded developer plugins | Prebuilt skills / MCP | **Tool Forge: natural-language API probe → draft → test → admin approve → live MCP hot-mount** |
| **Enterprise IM & Ops** | Mention-only | Desktop-first, Telegram/WhatsApp | **Native WeCom WSS (no public callback domain needed) + QQ + ambient group listening + hot-reload Web Console** |

---

## Architecture Overview

```mermaid
flowchart TB
    subgraph Channels["Enterprise IM & Admin Console"]
        WeCom["WeCom Bot<br/>(WSS Long-Conn / AES Media Decrypt / Chunked Upload)"]
        QQ["QQ Bot<br/>(Groups / DMs / Ambient Triage)"]
        Console["Loopback Admin Console :28765<br/>(Hot-Reload Model & Bot Config / Approvals / Audit)"]
    end

    subgraph ControlPlane["Company Agent Control Plane (Deterministic Boundary · SQLite)"]
        Auth["Identity & 3-Tier Room Ceiling<br/>(L1 Client / L2 Internal / L3 Admin)"]
        Vault["0600 Secrets Vault & Domain Allowlist<br/>(SSRF & DNS-Rebinding Guard · Auto Redaction)"]
        ForgeMCP["Tool Forge MCP :28768<br/>(/mcp/forge · /mcp/internal · /mcp/common)"]
        KBAPI["Scoped Knowledge Bridge :28766<br/>(Server-Side RBAC · SHA-256 Original Delivery)"]
        WebGate["Controlled Web Gate :28767<br/>(Audited SearXNG Search)"]
        Scheduler["Durable Scheduled Resume & Idempotent Outbox"]
    end

    subgraph Brain["Orchestrator"]
        DSS["DSSuperAgent :28769<br/>(Observe · Triage · Plan · Capability Gap Tracking)"]
    end

    subgraph Exec["Isolated Execution (No Secrets · Network-Isolated)"]
        DSH["DSH Headless Worker<br/>(Primary/Fallback Model Failover · Session Resume)"]
        Bwrap["Linux bubblewrap Sandbox (--unshare-net)<br/>(Agent Workspace · 15-Day Retention · shared-tools)"]
    end

    WeCom & QQ --> Auth
    Console --> ControlPlane
    Auth <--> DSS
    DSS -->|Short-Lived Read Grant| KBAPI
    DSS -->|Control-Plane Approved Plan| DSH
    DSH --> Bwrap
    DSH <-->|Streamable HTTP + Tiered Bearer Token| ForgeMCP
    DSH <-->|Controlled Search| WebGate
    ForgeMCP --> Vault
    KBAPI --> AnythingLLM["Self-Hosted AnythingLLM<br/>(Parsing / OCR / Vector Search)"]
```

---

## Tool Forge End-to-End Closed Loop

1. **Admin configures outbound guardrails in Admin DM** (plaintext is scrubbed before hitting SQLite or upstream context):
   - `/forge-domain add api.example.com`
   - `/forge-secret set SERVICE_API_KEY <secret>`
2. **Admin describes a tool in natural language**:
   - The agent checks allowlisted domains and secret aliases via `forge_list_capabilities`, probes the live HTTPS endpoint via `forge_probe_http` (`{{SERVICE_API_KEY}}` injected host-side; echoed secrets scrubbed to `[REDACTED]`), drafts the tool with JSON Schema and `when_to_use` / `when_not_to_use` boundaries (`forge_draft_tool`), verifies it in an isolated test runner (`forge_test_tool`), and submits a release proposal (`forge_submit_release`).
3. **Admin approves activation**:
   - `/forge-approve <proposal_id>` (or one click in the Web Console).
4. **Immediate multi-user adoption**:
   - The approved tool hot-appears on `/mcp/internal` (or `/mcp/common`) without restarting any service. Employees in L2 internal groups simply ask in natural language, and the agent automatically selects and invokes the newly forged tool.

---

## Quick Start & Tests

Run the full self-contained unit test suite (no external API keys required):

```bash
git clone https://github.com/Lanzxr/agent-workspace.git company-agent
cd company-agent
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
mkdir -p ~/.cache/company-agent-test-tmp
TMPDIR=~/.cache/company-agent-test-tmp python -m unittest discover -s tests -v
```

For full production deployment on **Ubuntu 24.04 / WSL2 / Linux VPS** (including [dsh-superagent-prototype](https://github.com/Lanzxr/dsh-superagent-prototype), AnythingLLM, SearXNG, and `systemd` services), see the documentation manuals (currently in Chinese):

- [User Manual (`docs/user-manual.md`)](docs/user-manual.md)
- [Deployment Manual (`docs/deployment-manual.md`)](docs/deployment-manual.md)
- [MCP & Tool Forge Manual (`docs/mcp-manual.md`)](docs/mcp-manual.md)
- [Module Map & Current Status (`docs/06-module-map-current-status.md`)](docs/06-module-map-current-status.md)

---

## Roadmap

- [x] Dual enterprise IM channels (WeCom WSS + QQ) with ambient group listening and chunked file delivery
- [x] Tool Forge end-to-end closed loop for offline `python_plugin` / `shared_script` and networked `http_api` tools
- [x] Loopback Web Console with hot-reload model/channel settings and primary/fallback model failover
- [x] **Multi-Workspace Knowledge Sharding**: physical vector workspace isolation per permission tier to eliminate Top-K starvation
- [ ] **Prompt-Injection-Resistant Structured Long-Term Memory**: scoped persistent memory buckets updated strictly from trusted instructions/corrections
- [ ] **Per-Call Confirmation Gates for `mutating` Tools** and progressive SOP skill disclosure
- [ ] **One-Click Docker Compose Packaging** & cgroup resource quotas for sandboxes

---

## License & Commercial Use

Copyright © 2026 **Lanzxr**.

This repository is licensed under the **Company Agent Open Source License (Apache License 2.0 with Additional Conditions)** — see [LICENSE](LICENSE) and [NOTICE](NOTICE):

- **Permitted Free Use**: Personal use, research, single-organization internal self-hosting, modification, and open-source derivative works (retaining `LICENSE`, `NOTICE`, and attribution notices).
- **Commercial License Required**: Multi-tenant commercial SaaS/hosted services, commercial resale or paid deployment services, and OEM white-labeling (removing or altering built-in project names or copyright notices) require a separate written commercial license from **Lanzxr**.
- **Contributing**: Please review the Contributor License Agreement (CLA) in [CONTRIBUTING.md](CONTRIBUTING.md) before opening a Pull Request.
