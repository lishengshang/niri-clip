# 贡献指南

## 开发环境

使用稳定版 Rust（含 rustfmt、Clippy）和 C 编译器。GUI 构建需要 libxkbcommon 开发文件，Ubuntu CI 安装 `libxkbcommon-dev` 和 `libxkbcommon-x11-dev`。运行时依赖、niri 快捷键和服务配置见[使用说明](README.md)。

在仓库根目录构建。

```sh
cargo build --workspace --locked
```

<a id="local-checks"></a>

## 本地门禁

```sh
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
```

行为变更应覆盖实际使用的入口。涉及剪贴板、权限或旧库时，使用合成数据和独立的 XDG 目录。在 PR 描述中说明本地检查和实际桌面验收的范围。基准复测与手动大库测试见[性能记录](docs/benchmarks/README.md)，自动检查定义见 [CI](.github/workflows/ci.yml)。

## 分支、提交与 PR

- 从 `main` 创建主题分支，命名为 `<type>/<任务号或主题>`，例如 `fix/oversize-image-gate`。所有变更走 PR，避免直推 `main`。紧急修复可用 `hotfix/<主题>`，同样通过 CI。
- 一次提交和一个 PR 各聚焦一个主题。长任务可拆为能独立验证的 PR。PR 写清改动、验收结果和仍待验证项。有路线图条目或 issue 时附上链接。
- 提交与 squash 标题使用 `<英文 type>(<scope>): <中文标题>`，例如 `fix(daemon): 修复超限图片捕获`。标题尽量在 50 显示列内，上限 72 列（中日韩宽字符计两列）。正文默认省略。关键取舍确需说明时尽量在 60 字以内。重大兼容性变更使用 `!` 和 `BREAKING CHANGE:`。
- 合并前核对格式、Clippy、测试、冒烟和基准的 CI 结果。长稳测试由维护者按需触发。合并采用 squash 保持 `main` 历史线性。

<a id="documentation"></a>

## 文档维护

| 发生了什么 | 记录在哪里 |
|---|---|
| 安装、用法、键位或配置变化 | [README](README.md) 和对应的[配置示例](config/config.toml.example) |
| 用户可感知的新功能、修复、兼容性或安全变化 | [CHANGELOG 的 Unreleased](docs/CHANGELOG.md#unreleased)，按升级影响写一两句 |
| 组件边界、存储或运行机制变化 | [架构](docs/ARCHITECTURE.md) |
| 影响后续设计的技术取舍 | [ADR](docs/ADR.md)，写清背景、决策、备选和代价。修订已有决策时保留关键历史 |
| 已跑的审计或性能测量 | [安全审计](docs/SECURITY-AUDIT.md)或[性能记录](docs/benchmarks/README.md)，附范围、环境、命令、原始数据或取样限制 |
| 近期计划、里程碑或验收进度变化 | [路线图](docs/ROADMAP.md)记录优先级、验收条件和剩余工作。实现细节与验证记录放关联 PR |

仅调整文档结构、内部实现或测试时，在 PR 描述交代即可。已发布的更新日志作为版本历史保留。文档迁移时检查 README、其他文档和 CI 对旧路径及锚点的引用。

## 发布

1. 确定版本、目标提交和要发布的渠道。核对实际纳入该提交的 `Unreleased` 条目，归入 `## v版本 - YYYY-MM-DD`，重新留出 `## Unreleased`。CI 按此标题在 `docs/CHANGELOG.md` 中定位版本。
2. 在获批的发布 PR 中同步版本和打包元数据，跑本地门禁及 CI。对照 tag 与 Cargo 版本后，从获批提交推送标签。
3. GitHub 工作流重新验证版本、提交与产物摘要，上传 Linux x86_64 的 CLI、GUI 和 `SHA256SUMS`。发布后下载核对归档，并检查版本日志链接。[发布工作流](.github/workflows/ci.yml)
4. AUR 和 crates.io 分开验收。AUR 源码包基于固定 tag 更新摘要，预编译包使用已校验归档的摘要，在各包仓库生成 `.SRCINFO`，上架后验证安装。crates.io 先发布 core，再发布 CLI 和 GUI，从 registry 验证安装。路线图只记录各渠道实际达到的状态。
