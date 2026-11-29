<div align="center">

# Company Agent

**面向企业微信 / QQ 的安全自主执行 Agent 中枢**  
自带 Linux 断网沙箱 · 零明文凭据保险库 · 三级群聊“房间天花板”隔离 · **对话现场铸造 MCP 工具并审批热挂载（Tool Forge）**

[![License](https://img.shields.io/badge/License-Apache--2.0%20with%20Additional%20Conditions-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB.svg)](pyproject.toml)
[![Channels](https://img.shields.io/badge/Channels-WeCom%20WSS%20%7C%20QQ-07C160.svg)](docs/user-manual.md)
[![Sandbox](https://img.shields.io/badge/Sandbox-bubblewrap%20--unshare--net-orange.svg)](contracts/agent-workspace.md)
[![Protocol](https://img.shields.io/badge/Protocol-MCP%20Streamable%20HTTP-6B46C1.svg)](docs/mcp-manual.md)

**简体中文** | [English](README.en.md)

</div>

---

## 为什么做 Company Agent？

绝大多数开源 Agent 只适合个人单机玩具，一旦放进**企业微信群或 QQ 群**就会暴露四大硬伤：
1. **权限串线**：把公司内部制度、报价表或高权限工具泄露给外部客户群；
2. **密钥裸奔**：把 API Key 塞进 Prompt 或环境变量，一句 Prompt Injection 就能被套出明文；
3. **只能动嘴不能干活**：停留在静态 FAQ 客服问答，无法在隔离环境跑代码处理大附件并把成品 `.xlsx`/文档发回群里；
4. **扩展工具成本高**：每对接一个企业内部 API 都要工程师改代码、发版、重启服务。

**Company Agent** 从第一性原理把**控制面（Control Plane）**与**执行面（Sandbox）**彻底解耦：**大语言模型只提出计划与调用意图，所有身份鉴权、群聊天花板、密钥注入、外网白名单、工具上架审批和对外发布全部由后端确定性代码强管控。**

---

## 与其他开源方案的区别

| 对比维度 | 普通 FAQ / 知识库客服 Bot | 个人本地智能体（如 n8n Nod / OpenClaw） | **Company Agent** |
| :--- | :--- | :--- | :--- |
| **目标场景** | 单纯问答回复 | 单人机主（Single-Player）个人电脑自动化 | **企业多人多群聊（Multi-Player）安全数字员工中枢** |
| **安全与权限边界** | 靠 Prompt 软约束 | 机主 vs 外部不可信网页两层隔离 | **L1 客户群 / L2 内部员工群 / L3 管理员三层硬隔离 + 房间天花板** |
| **凭据与密钥托管** | 常驻环境变量或配置明文 | 服务端 Vault 隔离 | **宿主机 `0600` 凭据保险库 + `{{ALIAS}}` 占位注入 + 响应自动 `[REDACTED]` + `bwrap --unsetenv`** |
| **动手执行与交付** | 仅输出文本 | 本地容器/浏览器操作 | **Linux `bubblewrap` 离线沙箱跑脚本，原件哈希校验投递，生成 `.xlsx`/文档分片直传回群聊** |
| **工具扩展方式** | 人工编码写死插件 | 预置技能 / 外部 MCP | **Tool Forge：管理员私聊用自然语言探测 API、写工具、试跑、审批后热挂载至三级 MCP** |
| **IM 交互与本土生态** | 不 `@` 不响应，偏海外渠道 | 桌面端为主，Telegram/WhatsApp | **原生企业微信 WSS 长连接（免公网域名）+ QQ 群/私聊 + 群聊静默旁听三态分流 + 中文 OCR 知识库** |

---

## 系统架构全景

```mermaid
flowchart TB
    subgraph Channels["IM 渠道与运维入口"]
        WeCom["企业微信机器人<br/>(WSS 长连接 / AES 媒体解密 / 分片上传)"]
        QQ["QQ 开放平台<br/>(群聊 / 私聊 / 静默旁听分流)"]
        Console["Web 管理控制台 :28765<br/>(模型与渠道热重载 / 审批 / 审计 / 追踪)"]
    end

    subgraph ControlPlane["Company Agent 控制面（确定性权限边界 · SQLite）"]
        Auth["Identity & 三级权限<br/>(L1 客户群 / L2 内部群 / L3 管理员)"]
        Vault["0600 凭据保险库 & 外网域名白名单<br/>(零明文入库 · 响应自动 REDACTED)"]
        ForgeMCP["Tool Forge MCP :28768<br/>(/mcp/forge · /mcp/internal · /mcp/common)"]
        KBAPI["受控知识库桥接 :28766<br/>(服务端 RBAC 过滤 · 原件 SHA-256 校验)"]
        WebGate["受控联网网关 :28767<br/>(审计 · SearXNG 隔离搜索)"]
        Scheduler["定时续接调度器 & Outbox 幂等投递"]
    end

    subgraph Brain["编排判断层"]
        DSS["DSSuperAgent :28769<br/>(观察 · 语义分流 · 意图计划 · 能力缺口发现)"]
    end

    subgraph Exec["隔离执行面（无密钥 · 物理断网）"]
        DSH["DSH Headless Worker<br/>(主备模型自动故障转移 · 会话续接)"]
        Bwrap["Linux bubblewrap 沙箱 (--unshare-net)<br/>(Agent Workspace · 15天产物留存 · shared-tools)"]
    end

    WeCom & QQ --> Auth
    Console --> ControlPlane
    Auth <--> DSS
    DSS -->|只读短期授权| KBAPI
    DSS -->|受控审批计划| DSH
    DSH --> Bwrap
    DSH <-->|Streamable HTTP + 分级 Bearer Token| ForgeMCP
    DSH <-->|受控检索| WebGate
    ForgeMCP --> Vault
    KBAPI --> AnythingLLM["自托管 AnythingLLM<br/>(文档解析 / 中文 OCR / 向量检索)"]
```

---

## 核心能力亮点

### 1. Tool Forge：对话现场造工具，零明文密钥 + 审批热挂载
管理员在本人私聊中直接用自然语言描述需求，AI 在 `forge_admin` MCP 内完成全生命周期闭环（无需重启服务，亦支持离线 `python_plugin` / `shared_script` 与联网 `http_api`）：

```text
管理员私聊配置白名单与凭据（明文自动抹除，仅落盘宿主机 0600 保险库）：
  /forge-domain add api.example.com
  /forge-secret set ERP_TOKEN sk-live-xxxxxxxx

管理员自然语言提需求：
  “帮内部团队写一个查远端仓库库存的工具，先探测接口再测试提交审批。”
    ↓
AI 自动调用 forge_list_capabilities -> forge_probe_http（自动注入 {{ERP_TOKEN}}，响应自动脱敏为 [REDACTED]）
    ↓
AI 自动生成代码/Schema/适用与禁止场景说明 -> forge_test_tool 隔离试跑 -> forge_submit_release 生成提案 fprop-xxxx
    ↓
管理员私聊回复 `/forge-approve fprop-xxxx`（或在 Web 控制台点批准）
    ↓
工具秒级热挂载至 `/mcp/internal` -> 内部群员工用自然语言提问，AI 自动选型调用完成业务闭环！
```

### 2. 三级权限模型与“房间天花板”隔离
- **L1 客户隔离群**：默认全部新群均为 L1，分配独立工作区，只能读本群文件与 `common` 公共工具，严禁访问公司内部资料与 `/forge-*` 指令。
- **L2 内部员工群 / 员工私聊**：支持共享公司内部知识库、内部 `shared-tools` 脚本与 `internal` 级动态 MCP 工具。
- **L3 管理员**：仅管理员本人私聊可执行域名白名单、凭据保险库配置与工具上线终审；即便管理员在 L1 客户群发言，也严格受“房间天花板”限制不泄密。

### 3. Linux `bubblewrap` 离线沙箱与文件成品回传
- 每次任务运行在隔离的 Linux Agent Workspace 内，通过 `bubblewrap --unshare-net` 物理断网，并用 `--unsetenv` 擦除所有平台与 MCP 密钥。
- 支持接收最高目标 500 MiB 的文档/表格/图片附件，经 SHA-256 哈希校验后投递至 `work/inputs/`，DSH 处理生成的 `.xlsx`/报表存入 `work/outputs/` 后由控制面通过企微/QQ 分片接口直接上传发回群聊。

### 4. 群聊静默旁听与三态语义分流
- 私聊或 `@机器人` 立即响应；普通群聊消息经 DSSuperAgent 判定为 `direct` / `ongoing_discussion`（默认 300s 遇冷防抖）/ `chatter`（纯闲聊保持安静）。
- 当识别到团队遇阻但当前缺少对应脚本或接口权限时，静默记录到 Web 控制台**「能力缺口看板」**，不打扰群聊。

### 5. Web 中控台可视化热配置 & 主备模型容灾
- 本地回环认证控制台（默认 `http://127.0.0.1:28765`）支持**在线修改主/备模型端点、API Key、QQ / 企业微信连接凭据并多进程热重载**，支持在线连通性测试、实时会话时间线追踪、任务排障日志、定时续接管理与工具审批。
- 支持主模型故障时自动切换备用模型（Fallback），服务重启后自动回收孤儿 `running`/`queued` 任务。

---

## 快速开始

> 本项目由控制面（本仓库 `company-agent`）与编排器适配器（[`dsh-superagent-prototype`](https://github.com/Lanzxr/dsh-superagent-prototype)）协作运行，支持 **WSL2（Ubuntu 24.04）** 与 **独立 Linux 服务器 / 云主机** 部署。

### 1. 准备配置与依赖
```bash
git clone https://github.com/Lanzxr/agent-workspace.git company-agent
cd company-agent

# 复制私有运行配置模板（默认端口段 28765-28771，可一键平移）
cp runtime.env.example ~/.config/company-agent/runtime.env
chmod 600 ~/.config/company-agent/runtime.env
```

### 2. 本地运行单元测试（零外部依赖即可验证核心控制面）
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
mkdir -p ~/.cache/company-agent-test-tmp
TMPDIR=~/.cache/company-agent-test-tmp python -m unittest discover -s tests -v
```

### 3. 生产/开发完整部署
请按 [**部署手册**](docs/deployment-manual.md) 顺序完成 Node 24、DSH、AnythingLLM（可选资料库）、SearXNG（可选受控联网）与 `systemd` 服务安装，随后访问 `http://127.0.0.1:28765` 打开 Web 控制台。

---

## 完整文档导航

### 一、使用手册
- [Company Agent 使用手册](docs/user-manual.md)（L1/L2/L3 权限分级、QQ 与企业微信全量指令、Tool Forge 对话造工具与审批、Web 控制台功能详解）

### 二、部署手册
- [Company Agent 部署手册](docs/deployment-manual.md)（WSL2 与独立 Linux 云主机部署全流程、端口规划、Docker 搜索与资料库、SSH 隧道安全访问、升级与回滚）

### 三、导入 MCP 与工具工坊手册
- [导入 MCP 与 Tool Forge 扩展手册](docs/mcp-manual.md)（外部 `stdio`/`streamable-http`/`wsl-host` MCP 挂载、Tool Forge 锻造规范、密钥托管与 DSH JSON Schema 约束）

### 四、架构与技术文档
- **项目基线与领域建模**：[领域语言](CONTEXT.md) · [项目边界](PROJECT_BOUNDARY.md) · [技术基线](PROJECT_BASELINE.md) · [技术决策](DECISIONS.md)
- **架构设计与模块状态**：[架构说明](docs/01-architecture.md) · [实施步骤](docs/02-implementation-plan.md) · [模块状态映射](docs/06-module-map-current-status.md) · [管理模块说明](docs/08-management-modules.md) · [上游事实核验表](docs/00-upstream-fact-sheet.md) · [Step 0 调研报告](docs/step0-upstream-research-agent.md)
- **决策记录（ADR）**：[自定义模型 Provider Route](docs/adr/0002-custom-model-provider-route.md) · [GitHub Source 可选边界](docs/adr/0003-github-source-is-optional.md) · [重置说明](docs/03-reset-note.md)
- **契约与补丁**：[工作环境契约](contracts/agent-workspace.md) · [控制面契约](contracts/control-plane.md) · [DSSuperAgent 适配契约](contracts/dssuperagent-adapter.md) · [DSH 执行契约](contracts/dsh-execution.md) · [DSSuperAgent Step 4 补丁](patches/dssuperagent-company-agent-step4.patch) · [资料库检索补丁](patches/dssuperagent-knowledge-bridge.patch)
- **子系统与验收记录**：[Step 3 DSH 接入](docs/04-step3-dsh.md) · [Step 4 DSSuperAgent 接入](docs/05-step4-dssuperagent.md) · [Step 5 QQ 渠道](docs/07-step5-qq.md) · [受控 Web 检索](docs/09-controlled-web-search.md) · [长期资料库与 AnythingLLM](docs/09-knowledge-base.md) · [原始需求归档](source/README.md)

---

## Roadmap（演进计划）

- [x] QQ / 企业微信（WSS 长连接 + AES 媒体解密分片上传）双渠道接入与群聊静默旁听分流
- [x] Tool Forge 动态工具工坊（离线 `python_plugin` / `shared_script` 与联网 `http_api`）自然语言全链路闭环
- [x] Web 控制台可视化热配置（主备模型、QQ/企微凭据）与孤儿任务自动回收
- [x] **分层知识库物理分库（Multi-Workspace Sharding）**：消除单向量库下高权限文档对低权限群聊的 Top-K 召回挤占
- [ ] **结构化防投毒长期记忆（Scoped Structured Memory）**：分区沉淀团队业务口径、偏好与历史纠错教训，隔离外部不可信文本
- [ ] **写入型动态工具（`mutating`）执行前二次确认卡**与渐进式 SOP 技能披露
- [ ] **一键 Docker Compose 编排封装**与更细粒度的 cgroup 沙箱资源配额

---

## 开源协议与商业授权

本项目采用 [**Company Agent Open Source License（Apache-2.0 附加商用与版权保护条款）**](LICENSE)，版权归 **Lanzxr** 所有（详情见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)）：

- **免费使用与开源二开**：欢迎个人学习、学术研究、**单一企业/组织内部自托管部署**，以及在保留 `LICENSE`、`NOTICE` 与原始版权标识前提下的二次修改与开源衍生分发。
- **需要获取商业授权的场景**：未经版权所有者 **Lanzxr** 书面商业授权，禁止将本项目用于多租户商业 SaaS/云托管服务、商业转售或收费代部署、以及移除或篡改 Web 控制台项目名称与版权标识进行 OEM 贴牌。
- **参与贡献**：欢迎提交 Issue 与 Pull Request，提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)（包含贡献者许可协议 CLA）。
- **商业授权 / 定制代建 / 交流合作**：请通过 [GitHub Issues](https://github.com/Lanzxr/agent-workspace/issues) 或仓库主页联系版权所有者 **Lanzxr**。
