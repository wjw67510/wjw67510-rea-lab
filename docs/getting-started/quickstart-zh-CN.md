# REA 中文快速开始

REA（Reverse Engineer Anything）是一个通过命令行和 MCP 为 AI 助手提供逆向分析能力的本地工具。它可以围绕网页、JavaScript/Electron 应用、Android 应用、原生二进制文件及记录的运行/网络活动收集证据，帮助分析功能实现。它不是“一键还原任意软件源代码”的工具。

## 运行要求

- 支持的 Node.js：22.x（至少 22.23.4）、24.x（至少 24.22.1），或 26.12.1 及以上。
- 需要 npm。
- REA 本身不等于所有分析引擎：原生二进制深度反编译可能还需要 Hopper、Ghidra、IDA 或 Kuna；这些工具的系统要求和许可各不相同。
- REA 的安装程序不会替你安装或升级 Node.js、npm、Java、Ghidra 等无关软件。

## 安装并连接 AI 助手

在受支持的电脑终端中运行：

```bash
npx rea-agents@latest setup
```

按提示选择要连接的 AI 客户端，检查它准备修改的配置路径和内容，然后明确批准。安装器会预览配置变更；不要跳过审查。完成后，按照提示重启相关 AI 客户端。

如只想临时运行一次命令、不注册 MCP，可在可信工作目录中运行：

```bash
npx rea-agents@latest inspect-artifact /绝对路径/文件.zip --json
```

## 检查是否就绪

运行：

```bash
npx rea-agents@latest doctor --json
```

根据报告检查目标类型所需的工具是否可用。没有配置 Ghidra、IDA 或 Hopper 时，部分原生程序深度分析能力可能不可用；这不代表所有其他分析功能都不可用。

## Codex 与 MCP

仓库包含 Codex 插件及 MCP 配置。优先使用安装向导注册客户端；如果需要手动配置，请以仓库中的 `.codex-plugin/mcp.json`、`mcp.json` 和安装文档为准，不要猜测本机配置路径或覆盖已有客户端设置。

## 能力边界与安全

- 分析结果是带来源的证据、观察、推导或推测；未知项应继续标记为未知，不能当成事实。
- 服务器端私有算法、私有数据库或未提供给本机的代码，不会因为使用 REA 就自动变得可见。
- 只分析你拥有、获授权或依法可以研究的程序和数据。不要用它绕过访问控制、窃取凭据或复制受保护的商业实现。
- 不要把未知来源的可执行文件当作安全文件运行。REA 不是恶意软件沙箱。
- 不要提交 API 密钥、访问令牌、私有样本或个人数据到 Git 仓库。

## 本仓库开发验证

项目使用仓库固定的 Node.js/npm 版本。开发者可按顺序运行：

```bash
npm ci
npm run check:fast
```

完整测试范围和不同验证通道以 `docs/development/testing.md` 与 `CONTRIBUTING.md` 为准。CI 是否实际运行，以 GitHub Actions 中的具体运行记录及其结论为准，不能仅凭工作流文件存在就认定测试通过。

## 官方资料

- [原版 README](https://github.com/morluto/rea/blob/main/README.md)
- [安装与设置（英文）](../getting-started/installation.md)
- [支持的目标与要求（英文）](../reference/supported-targets.md)
- [MCP 运行契约（英文）](../reference/mcp-contracts.md)
- [贡献指南](https://github.com/morluto/rea/blob/main/CONTRIBUTING.md)
- [REA 官方网站](https://rea.tools/)
