# Contributing to Company Agent / 贡献指南

欢迎向 **Company Agent** 提交 Bug 报告、功能建议、文档改进或 Pull Request！

## 1. 贡献者许可协议（Contributor License Agreement / CLA）

为了保障本项目在开源演进及未来可能的协议调整与商业双授权中的版权清晰，向本仓库（`https://github.com/Lanzxr/agent-workspace`）提交任何代码、文档、脚本或配置变更（以下统称 **Contribution**）时，即表示您确认并同意以下条款：

1. **原创与授权资格**：您确认所提交的 Contribution 为您原创，或您已获得合法授权将其提交至本项目，且不侵犯任何第三方的知识产权或商业秘密。
2. **版权许可授予**：您授予本项目版权所有者 **Lanzxr** 一项全球性、永久性、不可撤销、免费、非独占的版权与专利许可，允许 Lanzxr 在本项目当前开源协议（见根目录 `LICENSE`）以及**未来变更后的开源协议或商业授权协议**下使用、复制、修改、公开展示、分发和再许可您的 Contribution。
3. **无秘密与凭据泄露**：严禁在任何提交中包含真实的 API Key、机器人凭据、内网 IP/URL、员工或客户隐私数据。

> **English Summary (CLA):** By submitting a Pull Request or any Contribution to `https://github.com/Lanzxr/agent-workspace`, you certify that you have the legal right to submit the work and grant the Copyright Holder (**Lanzxr**) a perpetual, worldwide, non-exclusive, royalty-free, irrevocable copyright and patent license to use, modify, redistribute, and relicense your Contribution under both the repository's current open-source license (`LICENSE`) and any future open-source or commercial licenses.

## 2. 开发与提交规范

1. **先本地运行自动化测试**（Linux/WSL 下需将 `TMPDIR` 置于 `/tmp` 之外以满足 `bubblewrap` 沙箱边界校验）：
   ```bash
   mkdir -p ~/.cache/company-agent-test-tmp
   TMPDIR=~/.cache/company-agent-test-tmp python -m unittest discover -s tests -v
   ```
2. **明确区分模拟测试与真实联调**：
   - 在 PR 描述中注明改动范围、已通过的单元测试，以及是否在真实渠道/沙箱环境下完成联调验收。
   - 不要绕过控制面权限校验（`ControlPlane`）、沙箱断网隔离（`--unshare-net`）或凭据脱敏边界。
3. **保持最小聚焦 PR**：一个 PR 聚焦解决一个问题或实现一个特性，附上清晰的中文或英文说明。
