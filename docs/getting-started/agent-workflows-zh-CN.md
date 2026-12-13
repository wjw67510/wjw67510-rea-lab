# REA：把能力串成可执行工作流（中文）

这份指南说明如何把 REA 的分析能力与 Codex/其他 Agent 的外部工具连接起来。目标不是罗列插件，而是让每个任务经过“识别—选工具—执行—复核—交付”。

## 一、先分清三层能力

- **REA 自身能力**：CLI、MCP、Evidence、目标分析器、分析视图和比较工作流。以当前安装版本的 CLI help、MCP tools/list 和 supported-targets 为准。
- **Agent 连接能力**：GitHub、文件、浏览器、表格、演示文稿、设计、部署等连接器。只有当前会话确实出现对应工具并提供可用 schema，才算可用。
- **外部分析引擎**：Ghidra、IDA、Hopper、JADX、Rizin 等。必须确认引擎已安装、路径可用，并且对应 REA 操作报告 provider available。

插件或 Skill 只是工作指引，不等于已经安装 MCP 服务、分析引擎或账号连接。不要因为某个工具出现在清单里，就声称当前会话能操作它。

## 二、统一执行流程

`用户任务 → 任务简报 → 工具发现 → 目标路由 → 分阶段分析 → 证据复核 → 交付`

1. **任务简报**：确认目标文件或网址、要回答的问题、授权范围和交付格式。目标缺失时只问一个关键问题。
2. **工具发现**：读取当前 Agent 的实际工具清单和参数 schema，确认 REA MCP、GitHub、文件、浏览器及其他连接器是否可用。不要每一步都重复 setup/doctor。
3. **目标路由**：
   - APK：先静态检查包清单、签名、元数据和文件。设备或模拟器运行分析必须具备授权设备和 ADB。
   - Electron/ASAR/JavaScript：使用 REA JavaScript 应用分析，再从 Evidence 选择模块、文件和功能轨迹。
   - 网站：只有浏览器或捕获工具实际连接时才做实时页面观察；已有文件使用对应静态分析。
   - 原生二进制：先检查布局和基本信息；只有 Ghidra/IDA/Hopper/Kuna/Rizin 对应 provider 可用时才反编译。
   - 其他格式：按 supported-targets 和具体指南选择内置静态解析器。
   - 表格、PPT、Figma、部署：交给实际已连接的外部工具；这些不是 REA 自身自动具备的能力。
4. **分阶段执行**：先摘要和清单，再选择相关对象，最后对关键部分深入分析。大型结果优先保存完整 Evidence，再读取摘要或分页视图。
5. **证据复核**：核对退出码、覆盖范围、来源、限制、未知项，以及运行时/静态证据类型。不要把 CI 通过等同于目标分析完整。
6. **交付**：说明检查了什么、得到什么、哪些仍未知，以及报告或 PR 在哪里。只报告工具实际确认成功的操作。

## 三、按任务使用的典型路径

### 网站 / Web 应用

- 有实时浏览器连接：用浏览器采集页面与交互证据，必要时再交给 REA 支持的 Web 工作流。
- 只有源码或构建产物：直接使用仓库工具或 REA 对应静态分析；不要伪称访问了线上页面。
- 表单提交、发布内容、登录、购买、修改账号设置等有外部影响的操作，先取得用户确认。

### Android APK

- 先做 APK 文件静态检查，记录包身份、签名/证书、清单和可见组件。
- JADX 等工具按当前 provider 状态使用。
- ADB、模拟器、真机观察是独立能力。没有设备连接，就不能声称完成运行时验证。

### Electron / JavaScript

- 使用 `analyze-javascript-application` 分析目录或 ASAR。
- 保存完整 Evidence；使用 `inspect-analysis-view` 获取摘要、模块页或选定事实。
- 比较版本时，确保两边 Evidence 的目标和覆盖范围兼容。

### 原生程序

- 先检查文件格式、段、符号、字符串和布局。
- 需要伪代码或反汇编时，先确认对应分析引擎可用。不可用时，交付已完成的静态事实并明确说明限制。

### GitHub 代码维护

- 建立独立分支，修改聚焦文件，并运行仓库测试。
- 检查失败日志并修复根因；CI 全部通过后再评估合并。
- 合并后再检查 main 分支运行结果。PR 已创建不代表已合并，CI 通过也不代表生产功能已验证。

### 表格 / PPT / Figma / Vercel

这些任务需要相应连接器或服务账号。先确认工具存在，再执行；保留原始数据或设计，并检查导出文件、计算结果或部署状态。任何需要付费、密钥或公开发布的步骤，都必须明确告知并取得授权。

## 四、Evidence 使用规则

- 能使用 retained Evidence ID 时，不要重复传输庞大的完整结果。
- 大型结果先读 summary/page，不要默认读取整个图谱。
- 只有剩余数据与问题相关时，才继续分页。
- 静态分析不能证明运行时行为；运行时观察也不能自动证明所有路径都已覆盖。
- 进程退出码为 0，不等于分析完整；必须查看 coverage、limitations、unknowns 和 provenance。
- 连接器超时、没有返回结果或 provider unavailable，都不能写成“成功”。

## 五、免费与手机使用边界

- 优先采用 REA 内置静态分析、免费开源 CLI，以及 GitHub Actions 免费额度范围内的流程。
- GitHub Actions 不是无限免费服务。超出账号额度或私有仓库限制可能产生费用；不要设计无限循环或高频无效任务。
- Ghidra、JADX、Rizin 等工具的安装与运行取决于主机系统、架构和依赖。Android 手机上能打开 GitHub，不代表手机本机能运行完整 Linux 分析栈。
- 对手机用户优先使用云端仓库操作和可下载报告。涉及设备运行分析时，明确说明需要兼容设备或模拟器，不要包装成手机已原生支持。

## 六、当前验收标准

一次工作流只有同时满足以下条件，才算真正可交付：

- [ ] 能识别任务类型并选择当前真实可用的工具
- [ ] 缺少工具或 provider 时能说明原因并走可行替代路径
- [ ] 能保存并复用 Evidence，不重复做昂贵分析
- [ ] 能检查失败、覆盖范围、限制和未知项
- [ ] 输出可复查的报告、文件或 PR
- [ ] 不把未运行的步骤、未连接的插件或未验证的部署说成已完成

## 七、可直接运行的云端分析工作流

### JavaScript / Electron

仓库的 `.github/workflows/rea-target-analysis.yml` 可通过 GitHub Actions 手动运行：

1. 把已授权的 JavaScript/Electron 应用目录或 `.asar` 文件放进仓库。不要提交密钥、个人数据或未获授权的软件。
2. 打开仓库 **Actions → REA target analysis → Run workflow**。
3. 在 `target_path` 填写仓库内相对路径，例如 `build/my-app` 或 `artifacts/app.asar`。
4. 工作流验证路径位于 checkout 目录内，安装固定版本 REA 并执行静态分析。
5. 在运行结果的 Artifacts 下载 `rea-target-analysis`，查看 `analysis.json`、`analysis.stderr` 和 `exit-code.txt`。

### Android APK

仓库的 `.github/workflows/rea-apk-analysis.yml` 可手动执行 APK 静态分析：

1. 将已获授权且**不含敏感信息**的 APK 放入仓库。当前仓库是公开仓库，提交的 APK 会公开可见；敏感或受限制 APK 不要使用此流程。
2. 打开 **Actions → REA APK static analysis → Run workflow**。
3. 在 `target_path` 填写仓库内 APK 相对路径，例如 `artifacts/sample.apk`。
4. 工作流限制 APK 最大 512 MiB，安装 JDK 21，下载固定版本 JADX MCP 引擎并校验 SHA-256，再安装固定版本 REA 执行 `inspect_android_package`。
5. 在 Artifacts 下载 `rea-apk-static-analysis`，查看 `analysis.json`、`analysis.stderr`、`exit-code.txt` 和 `input.sha256`。

### 共同边界

- 两个流程都只做静态分析，不执行目标应用；APK 流程需要下载 JDK/JADX，JavaScript 流程不需要目标应用运行时。
- 不需要用户 API Key 或 GitHub Secrets；GitHub Actions 仍受账号额度、仓库政策和运行时长限制。
- 报告可能包含目标路径、URL、包名、类名和应用信息；Artifact 默认保留 7 天。
- 退出码为 0，仍需检查 coverage、limitations、unknowns 和 parse failures，不能单凭绿色状态认定分析完整。
- APK 流程仅检查 APK 包信息与清单，不等于完整 Java/Kotlin 反编译、运行时行为分析、网络抓包或安全审计。
