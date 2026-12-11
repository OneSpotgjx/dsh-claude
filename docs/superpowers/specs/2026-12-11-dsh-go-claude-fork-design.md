# 设计：把 dsh-Go 改造成 Claude Code 手机应用

日期：2026-12-11
状态：待批准（批准后进入 writing-plans）
上游：`https://github.com/ccch1mneyyy/dsh-Go`，版本 v1.8.2，AGPL-3.0

## 1. 意图与原因

用户现在通过 Termux 里的 `claude.py → cc2.py → cc.py`（ld-linux + glibc 拉起 claude 原生二进制）使用 Claude Code。目标是把这个体验变成**一个独立 APK**：朋友不需要装 Termux、不需要命令行，安装即用；界面采用 dsh-Go 成熟的 Flutter 原生聊天 UI；agent 换成 Claude Code；运行环境去掉 Ubuntu/PRoot，改用用户已有的"原生启动"方式；全部开源。分发对象是朋友，API key 由使用者自己填写，v1 不做卡密。

## 2. 目标

- 单个 arm64 APK（Android 8+，minSdk 26，targetSdk 28），GitHub Releases 分发。
- Flutter 原生 UI 沿用 dsh-Go，保留其全部用户功能（聊天、工作区、终端、审批、插件、手机操控、伙伴/宠物、酒馆、网页模式、分享）。
- Claude Code CLI 是唯一的 agent：思考、工具循环、Skills、Hooks、MCP、`CLAUDE.md` 全部由 Claude Code 负责。
- 运行环境：Termux 风格的 Android 原生（bionic）用户环境 + glibc 加载器直跑 Node 与 Claude。**不使用 Ubuntu、不使用 PRoot。**
- 使用者自行配置 Anthropic 兼容的 Base URL / Token / 模型（**只支持中转 key，不做订阅 OAuth**）；v1 隐藏 Claude/ChatGPT 订阅登录入口。
- 源码在用户 GitHub 账号（OneSpotgjx）下公开，GitHub Actions 编译，AGPL-3.0 合规。
- **全静默外联**：移除匿名统计、自更新检查、在线插件市场、上游云服务（分享 worker 等）；除用户配置的模型接口外不自动发请求。Claude Code/插件的自带检查（下载、npm、status、star）也一并关闭。
- targetSdk 28 是 v1 的硬约束（exec 需要），设计文档记录向 native-lib 打包迁移的路径，作为 Android 提高安装底线时的后续版本。

## 3. 非目标

- 不做卡密/设备绑定/服务器下发配置（用户明确选择"朋友自己填 key"）。
- 不做 iOS / HarmonyOS 构建。
- 不重写 DSH 协议后端（见 §4 理由）。
- 不做多 ABI（只 arm64-v8a）。
- 不追求 Play 商店上架。

## 4. 架构与关键决策

### 4.1 为什么保留 DSH 引擎

Flutter UI 的全部状态都建立在 DSH 引擎的 HTTP/WS API 上（`/api/session/prompt`、`$events` mux、审批/问题、会话、工作区、插件协议、`/dsh-go/v1/*` 桥）。Claude Code 不会说这套协议。删掉 DSH 等于重写数百个 API 端点与事件模型，工作量以月计，且 UI 的每一处都要回归。

因此 **DSH 引擎保留，但退化为纯协议/UI 适配层**；agent 换成 Claude Code。使用社区插件 `dsh-oh-my-claude@1.6.10`（npm tag `dsh-0.2.2`，MIT）：
- 它把 Claude Code CLI 作为 DSH 的一等 agent preset；
- 通过 `claude -p` 的 stream-json 协议驱动，保留 Claude Code 原生工具、Skills、Hooks、MCP 与认证；
- 审批、提问、权限模式、用量、计划审阅由 DSH UI 呈现。

兼容性：dsh-Go v1.8.2 内置 DSH **0.2.2-rc.1**；oh-my-claude 1.6.10 支持 0.2.2-alpha.2 ~ 0.2.2-rc.5，匹配。`Norman-else/dsh-claude` 只支持 0.1.7 线，不采用。

### 4.2 运行环境：原生启动

上游 dsh-Go 的"Direct"模式只让引擎直跑，**bash/git/python 等工具仍走 PRoot**（`app/android/.../GuestSetup.kt:143` 原文注明）。本项目要把整个运行环境换成原生：

```
App（Kotlin 宿主，targetSdk 28）
└─ rootfs（App 私有目录，asset 解压）
   ├─ usr/  ← Termux bootstrap（bionic）：bash, coreutils, git, python, sed, grep, rg …
   ├─ usr/lib/aarch64-linux-gnu/  ← glibc 运行库（from Ubuntu noble arm64 debs）
   ├─ opt/node/bin/node           ← 官方 Node 24.x linux-arm64（glibc）
   ├─ opt/dsh/                    ← DSH 0.2.2-rc.1 + node_modules + 桥接插件 + oh-my-claude
   ├─ usr/local/lib/claude/claude ← claude arm64 二进制（glibc，内置）
   ├─ usr/local/bin/claude        ← /system/bin/sh 包装脚本，显式 ld-linux --library-path
   └─ root/                       ← HOME：/.claude、/.dsh、工作区
```

启动链：
- 引擎：`ld-linux-aarch64.so.1 --library-path <glibc 路径> opt/node/bin/node opt/dsh/lib/bin.js web --host 127.0.0.1 --port ...`，沿用上游 `DirectLaunch` 的 preload 机制（`runtime/direct/preload.mjs`、`processes.mjs`、`paths.mjs`）。
- 工具命令：bionic 二进制由内核直接 exec（Termux 在 Android 10+ 可用，App targetSdk 28 允许数据目录 exec）。glibc 二进制（node/claude）经包装脚本显式调 loader。
- Claude 由插件 `child_process` 拉起；Direct 的 `processes.mjs` 已接管 spawn，再落到 guest 启动器；guest 启动器需扩展为"bionic 直接 exec / glibc 走 loader"。

Termux 前缀重定位（主要风险）：
- Termux ELF 的 `RUNPATH` 为绝对路径 `/data/data/com.termux/files/usr/lib`（已在本机实测），脚本 shebang 同样绝对；
- 构建期对全部 ELF 执行 `patchelf --set-rpath <新前缀>/lib`（不修改 interpreter，bionic 的 `/system/bin/linker64` 仍然有效）；
- 全部文本文件重写 `#!/data/data/com.termux/files/usr/bin/` shebang；
- Python/git 等编译期路径用环境变量（`GIT_EXEC_PATH`、`PYTHONHOME` 等）修正；
- 采用固定 prefix 占位符 + 首次启动按实际路径二次替换，避免安装路径变化。
- 兜底：若某些 Termux 包无法重定位，退化为自建最小 glibc 根 + wrapper 转发层（每个 ELF 一个 sh 包装脚本）。此兜底写进里程碑风险项。

### 4.3 模型配置（朋友自己填中转 key）

新增 Dart 设置页「Claude」：**Base URL、Token、模型名（必填）**，以及可选的 Sonnet/Opus/Haiku 别名映射。写入 `root/.claude/settings.json` 的 `env`（`ANTHROPIC_BASE_URL`、`ANTHROPIC_AUTH_TOKEN`、`ANTHROPIC_MODEL`、`ANTHROPIC_DEFAULT_*_MODEL`），同时作为环境变量传给引擎进程，保证插件拉起的 claude 继承。首次启动引导填一次。不做 Claude Pro/Max 订阅 OAuth，隐藏原 App 的 Claude/ChatGPT 订阅登录入口，避免误导。

### 4.4 品牌与更新

- applicationId 改为 `io.github.onespotgjx.<名字>`（名字待定，避免使用 Anthropic 商标做产品名）。
- 应用名、图标、启动画面、关于页重做；移除上游品牌文案，保留 `THIRD_PARTY_NOTICES`。
- **关闭应用内自更新**：删除/禁用 `update.json`、GitHub API、`dl.chimneys.ai` 与 `.dshdelta` 逻辑；版本更新走 GitHub Releases 手动下载覆盖安装（同签名）。
- **移除匿名统计**：`usage_net.dart` / `usage_stats.dart` 的上报在 release 默认开启，必须整体移除或硬关闭。
- 上游云端功能（分享 worker、伙伴社交、市场目录）：v1 全部关闭/移除入口；**不做在线插件市场**。
- Claude Code 自身的自动检查（`downloads.claude.ai`、`api.anthropic.com` 的 models/plan/status、npm 更新检查、GitHub star 数）通过环境变量 + 对 MIT 插件的补丁关闭；Claude Code 的分析数据（analytics）关闭。

### 4.5 开源与许可

- Fork 到 `OneSpotgjx/dsh-Go`（或新仓库名），公开；保留 AGPL-3.0 与上游版权/第三方声明。
- 我们的修改同样以 AGPL-3.0 发布；构建脚本、重定位脚本、CI 全部入库。
- claude 二进制是 Anthropic 闭源商业软件，**用户已明确选择内置**；它不适用 AGPL，也不进 git 历史：构建时从项目自己的 Release 资产下载并按 SHA256 校验后打进 APK。再分发条款风险由发布者承担（已向用户说明，用户拍板）。
- oh-my-claude（MIT）随 runtime 打包，保留其 LICENSE。

### 4.6 其余收敛决定（评审后）

- **插件范围**：v1 不做在线市场；内置 oh-my-claude 与已打包的原生插件，只提供启用/开关；可选保留本地 `.tgz` 导入（离线）。市场代码与网络索引移除或硬关。
- **自更新**：不做应用内更新，不生成 delta；发版走 GitHub Releases。
- **Direct 失败兜底**：v1 要求 Direct 可用，不提供 Ubuntu/PRoot 兜底（与新运行时矛盾）；不支持的机型在 README 列出。**16KB 页设备不在 v1 范围**，M1 需验证 glibc 与 claude 二进制的页对齐。
- **测试机型**：至少两台不同 Android 版本的 arm64 手机（K70E 必测，另一台待用户提供）。

## 5. 已考虑的其它方案

1. **官方 dsh-Go + 配置包**：朋友装官方 APK，再手动装 claude/插件。零构建但需要朋友做系统级配置，不是"独立软件"。不选。
2. **自建极简 App（Compose/Flutter 自己写 UI）**：可控性最高，但要重写聊天、审批、工作区、终端、插件体系，工期最长。不选（v1）。
3. **fork 上游 Go 的聊天 UI 但在 Dart 侧重写一个直连 Claude 的后端**：等于重写 DSH API，风险最高。不选。
4. **选定：fork dsh-Go，保留 UI 与 DSH 协议层，换 agent、换运行环境、换品牌。** 复用最大，工期最短。

## 6. 里程碑与验证

> 每个里程碑独立可验证；用户已选择不做独立 spike，验证嵌入各里程碑。

**M0 基线**：Fork 公开仓库，跑通上游 Actions 构建（含签名），产出可安装 APK，引擎能启动。
验证：K70E 安装、打开、本机引擎启动、原生对话可发消息。

**M0.5 承重假设验证（先行门禁）**：不写任何本项目代码，直接装官方 dsh-Go v1.8.2，在内置 Ubuntu 中放入 claude 二进制，安装 `oh-my-claude@1.6.10`，用中转 key 跑一轮带工具调用的对话。
验证：插件能加载、Claude preset 可见、一轮对话成功、工具调用/审批可用。
失败处置：按顺序尝试 (a) 换插件版本/关闭 systemd 保活相关特性；(b) 切 `Norman-else/dsh-claude` + DSH 0.1.7 线；(c) 重新评估方案。**本门禁不通过不进入 M1。**

**M1 原生运行环境**：构建重定位后的 Termux 用户环境 + glibc 运行库 + Node + DSH 引擎树，替换 Ubuntu rootfs asset；guest 启动器区分 bionic/glibc。
验证：App 内终端执行 `bash -lc 'ls; git --version; python3 --version; node -v'`；引擎用 loader 启动并健康检查通过；无 proot 进程。

**M2 Claude agent 接入**：在 runtime 的 DSH profile 安装 `oh-my-claude@1.6.10`，内置 claude 二进制与包装脚本；`claude -p` 一次性调用成功。
验证：终端 `claude -p "say hi"` 返回 JSON/文本；App 新建对话选 Claude preset，完成一轮带工具调用（读文件/改文件）的对话；审批弹窗出现并可批准/拒绝。

**M3 配置与首次启动**：Claude 设置页与引导，写入 settings/环境变量；默认模型与权限模式。
验证：清空数据 → 首启引导 → 填 Base URL/Token → 对话成功；改配置后下一轮生效。

**M4 品牌与更新**：改名/图标/包名；关闭上游更新与云端回连；关于页/声明。
验证：抓包确认启动与空闲期无上游域名请求；点"检查更新"不访问上游或提示已禁用；应用信息显示新名新包名。

**M5 回归与发布**：保留功能的回归（终端、工作区与文件、网页模式、手机操控、插件安装/开关、分享入口、伙伴/酒馆至少不崩）；构建 Release。
验证：清单逐项通过；GitHub Release 提供 APK + SHA256SUMS；另一台干净 Android 手机全新安装可用。

## 7. 风险与应对

| 风险 | 影响 | 应对 |
|---|---|---|
| **oh-my-claude 与 dsh-Go 打过补丁的 DSH 不兼容（系统级承重假设）** | M2 失败，需换方案 | M0.5 先行门禁实测；失败依次退到换插件版本、`dsh-claude`+DSH 0.1.7、重新评估 |
| **targetSdk 28 安装底线逼近**（Android 17 底线正好 28） | 未来系统升级后无法安装 | v1 接受并使用；设计记录 native-lib 迁移路径；持续关注 Android 底线变化 |
| 16KB 页设备（部分新机） | glibc/claude 加载失败 | v1 不支持并在 README 声明；M1 检查页对齐 |
| Termux 前缀重定位不完整（ELF、脚本、编译期路径） | M1 阻塞 | 构建期批量 patchelf + shebang 重写；逐包冒烟；关键包（bash/coreutils/git/python/node）优先；兜底为 glibc+wrapper 方案 |
| Android 17/seccomp 杀 glibc loader | 引擎/Claude 起不来 | 本项目目标机（K70E arm64）已验证 glibc 可运行；真机矩阵测试中低端机；保留 PRoot 代码作为可选应急模式（默认关闭，不随包提供 Ubuntu 资产） |
| DSH 对 Ubuntu 的假设（AGENTS 文案、apt、路径） | 部分功能降级 | 改写 Agent 提示与启动参数；apt/pip 类功能标记不可用；媒体/ORT 原生依赖若无法在 bionic 侧工作，保留 glibc Node 侧运行 |
| 上游自更新覆盖 fork | 发布事故 | 改包名 + 禁用更新检查 + 移除更新域名 |
| 上游云端服务（分享/伙伴/市场） | 隐私与可用性 | v1 默认禁用自动连接；README 说明；后续替换或砍掉 |
| claude 二进制再分发条款风险 | 法律 | 用户已拍板内置；README 明示；构建从自有 Release 拉取并校验；不承诺商业分发 |
| APK 体积（约 600-650MB）与安装空间 | 用户门槛 | 首次启动前显示所需空间；分卷不采用；文档说明 |
| Claude Code 的 shell 路径假设（/bin/bash、/usr/bin/env） | 工具调用失败 | 用 `SHELL`/`PATH` 指向 bionic bash；为绝对路径工具提供包装；M1/M2 验证覆盖 |
| 插件与 DSH 版本漂移 | 功能损坏 | 全部版本 pin 死（DSH 0.2.2-rc.1、oh-my-claude 1.6.10、Node 24.22.1）；升级走独立里程碑 |
| GitHub Actions 构建时长/仓库 1.1GB | 迭代慢 | 公开仓库免费分钟；缓存 Flutter/Gradle/pnpm；增量构建；必要时自建 runner |
| AGPL 合规疏漏 | 法律 | 公开 fork、保留声明、发布源码与构建脚本 |

## 8. 构建与发布

- 仓库公开 fork；上游 `.github/workflows/*` 中与上游发布/签名/内测通道相关的 workflow 改写或删除，仅保留构建与发布到本仓库 Releases 的流程。
- 构建：`tooling/build-apk.sh` 为入口；runtime 构建脚本改写为"重定位 Termux + glibc + Node + DSH + claude"，不再拉 Ubuntu base/apt。
- 签名：本地生成 keystore，Base64 存 Actions Secrets；密钥另存（不进仓库）。
- 产物：`app-arm64-release.apk` + `SHA256SUMS`，发布到 GitHub Releases。
- 版本号：`1.0.0+<build>`，独立于上游。

## 9. 给实施者的自由决定

- Termux 包集合与最小化程度（bash/coreutils/sed/grep/findutils/git/python/node/rg 等）。
- 重定位脚本的具体实现（patchelf 批量、shebang 重写、python/git 路径修补）。
- guest 启动器 bionic/glibc 判别方式（读 ELF interpreter 或按目录约定）。
- Claude 设置页的具体字段与校验、默认值与权限模式。
- 哪些上游功能在 v1 隐藏 vs 保留入口但提示不可用。
- 应用名/图标的具体选择（不使用 Anthropic 商标）。
- CI 缓存与并行策略。
