# niri-clip 架构

niri-clip 将剪贴板采集、历史存储和选择器分开运行。SQLite 和图片目录是各进程共享的历史数据。安装、配置和常用命令见[使用说明](../README.md)。

## 1. 总览

```mermaid
flowchart LR
    W["Wayland 剪贴板和 PRIMARY"] --> D["daemon 与采集子进程"]
    D --> S["SQLite WAL 与图片目录"]
    S --> U["原生窗口、fzf、fuzzel"]
    U --> C["复制所选条目到 Wayland"]
```

| 组件 | 职责 |
|---|---|
| [niri-clip-core](../crates/niri-clip-core/src/lib.rs) | 采集、配置、历史与迁移、备份、删除确认、预览数据和进程锁 |
| [niri-clip](../crates/niri-clip/src/main.rs) | 命令入口、服务安装与诊断、后端选择、终端及 fzf/fuzzel 进程编排 |
| [niri-clip-gui](../crates/niri-clip-gui/src/main.rs) | 原生窗口、输入响应、渲染、异步搜索和预览 |

删除确认等共享语义放在 core。CLI 和 GUI 各自负责输入与呈现。daemon 使用单线程 Tokio 监督采集进程，选择器按需启动。

## 2. 剪贴板采集

- **Wayland。** 优先使用 `wl-paste --watch`。普通剪贴板始终开启，PRIMARY 可选，两个监听分别监督。每次捕获有超时限制。缺少 `wl-paste` 时，使用 Wayland 原生接口每 500 ms 轮询普通剪贴板，两次轮询之间的变化可能遗漏。[采集入口](../crates/niri-clip-core/src/daemon.rs)
- **文本与图片。** `store` 先读取足以识别 PNG、JPEG、WebP 的头部，再按格式限额继续读。文本使用文本限额和正则过滤，图片使用独立的单图限额与全库配额。已标为敏感或清空的 Wayland 事件跳过读取，文本过滤规则无效时暂停文本入库。遇到未知格式可通过 Wayland 回读尝试捕获。
- **当前项 `▶`。** 普通 Wayland 内容入库或去重时刷新标记，从历史复制也会刷新。普通剪贴板发生已观察到的清空或未保留的变更时，在短锁内核对修订再清除标记，避免抹去并发复制刚写入的标记。PRIMARY 只写历史。

## 3. 存储

连接以 SQLite WAL、`synchronous=NORMAL` 和 5 秒忙等待打开。主表 `clips` 保存文本、MIME、时间、星标、指纹和图片位置。文本使用 BLAKE3，图片使用带 `img:` 前缀的 FNV 指纹。普通入库在 `BEGIN IMMEDIATE` 中做去重和插入，以便多个进程交替写入。[存储实现](../crates/niri-clip-core/src/store/mod.rs) · [去重决策](ADR.md#adr-003)

图片写入同目录临时文件后发布。孤儿清理持有 SQLite 写锁，避免与尚未提交的写入竞争。淘汰先提交行删除，再回收文件。超过正数容量上限时，按时间从旧到新淘汰，保留星标与当前项。取消星标时更新时间，使条目回到普通历史顶部。

菜单使用索引直接取最近历史，最多 300 条。全库查询使用与 `clips` 同步的外部内容 FTS5 表。三字符起走 trigram 的字面短语搜索，按相关性、时间和 ID 排序。更短的查询使用转义通配符的 LIKE 扫描。[搜索决策](ADR.md#adr-002)

状态目录是 `${XDG_STATE_HOME:-~/.local/state}/niri-clip/`。

| 路径 | 内容与处理 |
|---|---|
| `db.sqlite`、`-wal`、`-shm` | 数据库与 SQLite 协调文件，由 SQLite 管理 |
| `images/<id>.bin` | 主库引用的图片原始字节，备份或移动历史时随库保留 |
| `current` | 普通 Wayland 剪贴板对应的历史指纹。缺失时不显示当前项 |
| `daemon.lock`、`gui.lock`、`migration.lock`、`current.lock` | flock 对应的文件。锁随进程或文件描述符释放，运行时保留路径 |
| `pending_delete` | 星标删除确认使用的条目 ID 和时间戳，由 core 判断有效期。[ADR-005](ADR.md#adr-005) |
| `window-position.json` | 原生浮窗上次正常关闭时的位置 |
| `fzf.version`、`tui.log` | fzf 版本门控缓存、无 TTY 启动时的终端日志 |

## 4. 选择器

`tui_backend = "auto"` 按原生窗口、fzf、fuzzel 的顺序选择。显式选择原生窗口但找不到 GUI 时也可降级。fzf 需要 0.71 或更高版本及可用终端，版本过低或无法取得终端时可回退到 fuzzel。[后端实现](../crates/niri-clip/src/tui.rs)

`list-raw` 以制表符分隔序号、当前标记、星标、ID 和预览。fzf 只匹配第五列，选择及预览使用第四列的 ID。修改列表后用 `reload-sync` 重读，`--track --id-nth=4` 保持当前条目。fuzzel 选中后直接复制退出。fzf 图片预览依赖终端能力和 chafa，使用所选条目的图片文件。当前键位见 [README](../README.md#搜索与预览)。

## 5. 配置

配置来自 `${XDG_CONFIG_HOME:-~/.config}/niri-clip/config.toml`。默认值由 [core 配置模块](../crates/niri-clip-core/src/config.rs) 定义，缺字段时使用默认值。[配置示例](../config/config.toml.example)

daemon 启动时读取监听设置（如 PRIMARY 和 X11），修改这些选项后重启 daemon。事件驱动的单次捕获重新读取配置，选择器每次打开也读取其所需字段。GUI 待机唤醒时重读菜单配置；同一次打开复用已读取的排序策略。捕获和诊断入口负责编译及检查过滤规则。

## 6. 打包

CLI 和 GUI 分别构建和分发。core 的源码归档包含服务模板和配置样例，可在工作区外独立构建。GitHub CI 为分支产出预览包，为版本 tag 校验并发布 CLI、GUI 和 SHA-256 清单。AUR 维护源码、git、预编译 CLI 及独立 GUI 配方，crates.io 分别发布各 crate。[维护与发布](../CONTRIBUTING.md#发布)

## 7. 迁移、导出与导入

- **旧库搬迁。** 会检测旧的缓存目录，用 `VACUUM INTO` 创建一致性副本并保留源库。搬迁和 schema 迁移共用 `migration.lock`，已升级的新库走普通连接。cliphist 只作为 `migrate` 的一次性导入来源。
- **Schema。** `PRAGMA user_version` 跟踪迁移。v1 建基表，v2 增加图片路径，v3 建全文索引，v4 迁移文本指纹并合并重复，v5 增加时间索引，v6 重建旧库 FTS 以修复重复索引记录。[迁移实现](../crates/niri-clip-core/src/migrate.rs)
- **备份。** NDJSON 在读事务中按行输出，可内嵌图片。SQLite 快照只复制数据库文件。文件导出在目标目录生成私有临时文件，写完后发布，要求目标路径尚未存在。
- **恢复。** NDJSON 导入重算指纹校验条目，按指纹合并并保留时间和星标，结束后按配置裁剪。导入保留当前项标记。预检只读已有历史，缺库时按空库估算。[格式与边界](ADR.md#adr-004)

## 8. 安全边界

当前历史数据库、图片和备份以明文保存。目录和文件权限、捕获过滤、日志脱敏、systemd 服务限制分别覆盖本地访问、误捕获和运行权限。[安全审计](SECURITY-AUDIT.md) · [待实现的加密方案](ADR.md#adr-006)

<a id="performance"></a>

## 9. 性能与开销

CI 以一万条合成历史取 300 条为查询负载，检查完整列表、复用连接的 SQLite 查询和 FTS 查询三个指标。阈值由 [CI 工作流](../.github/workflows/ci.yml) 执行。桌面侧继续跟踪空闲进程总开销和实际快捷键到首个搜索字符的延迟。测量环境、数据、命令和结果集中在[性能记录](benchmarks/README.md)。

<a id="gui-standby"></a>

- [窗口冷启动、待机重开与待机占用](benchmarks/README.md#gui-standby)

<a id="selector-config"></a>

- [选择器配置读取复测](benchmarks/README.md#selector-config)

## 10. 原生窗口

原生 GUI 使用 iced、winit 的常规 xdg 窗口与 tiny-skia 软件渲染。niri 根据 app-id `niri-clip-gui` 应用浮动、位置和阴影规则，winit 接收输入法事件。[选型与修订](ADR.md#adr-001) · [窗口规则](../assets/niri-clip.kdl)

- **启动与单实例。** CLI 依次从 PATH、CLI 同目录和 `~/.cargo/bin` 找 GUI。GUI 持有 `gui.lock`。启用待机时，在私有的 `XDG_RUNTIME_DIR` 监听 Unix socket，地址由锁文件的设备号和 inode 决定。CLI 收到事件循环确认后返回。端点不可用时走常规启动，冲突时可经 niri IPC 聚焦现有窗口。
- **关闭与待机。** 默认关闭即退出。设置 `gui_idle_timeout_secs` 后，关闭销毁窗口并释放列表、查询和缩略图引用。限期内重开读取新历史并创建新窗口。窗口 ID 隔离旧窗口的异步结果和超时事件，限期届满后退出进程。
- **位置恢复。** 正常关闭前记录浮窗所在输出和逻辑坐标，原子替换状态文件。同一输出重开时，在窗口登记后按窗口 ID 相对移动。首次、换输出、平铺或关闭此选项时沿用合成器规则。
- **渲染和预览。** 等高历史行只布局视口附近，用占位维持滚动范围。SQLite、复制和图片解码由按需创建的阻塞线程执行。图片依次解码，缩略图以等比缩小和有界缓存控制开销，解码临时内存仍取决于源分辨率。
- **搜索。** 输入时先呈现当前列表的本地匹配，后台串行查询 SQLite 全库，按最新输入和列表版本筛选异步结果。搜索框和结果可独立聚焦，文本预览可用键盘滚动。删除请求共用 core 确认逻辑，搜索框剪切和按键自动重复保留各自的语义。
