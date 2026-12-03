# 安全审计与复核

本记录覆盖本地文件权限、捕获与 GUI 日志、桌面通知和 systemd 用户服务。历史库、图片及导出含明文。过滤与权限降低误捕获和跨用户访问的风险，能访问当前账户或备份的进程仍可读取历史。[当前使用说明](../README.md#配置与数据) · [加密历史方案](ADR.md#adr-006)

## ① 文件权限

| 对象 | 权限与复核要点 |
|---|---|
| 状态目录、数据库 | 打开数据库时尝试将状态目录收紧到 `0700`、数据库收紧到 `0600`。在同次捕获中一起检查 SQLite 的 WAL/SHM 文件。[存储连接](../crates/niri-clip-core/src/store/mod.rs) |
| 图片目录与载荷 | 目录收紧为 `0700`，图片临时文件创建时使用 `0600`，写完后发布到图片目录。[图片入库实现](../crates/niri-clip-core/src/store/mod.rs) |
| NDJSON 和 SQLite 导出 | 在目标目录中创建 `0600` 临时文件，缺失的父目录按 `0700` 创建。已有父目录保留其权限，已有目标路径报错。[备份实现](../crates/niri-clip-core/src/backup.rs) |
| 文本指纹迁移快照 | v3→v4 迁移前保留受限的 SQLite 快照，复核权限时将它作为数据库副本检查。[迁移实现](../crates/niri-clip-core/src/migrate.rs) |
| 锁文件、`pending_delete`、`current` | 位于私有状态目录，记录锁、条目 ID 和时间戳或内容指纹。用户服务通过 `UMask=0077` 收紧服务中新建的文件，一次性 CLI 路径的实际模式还取决于调用者的 umask。 |

权限复核使用源码构建的 CLI 和合成数据，并由 Python 建立独立的临时 XDG 目录。命令输出应分别为目录 `0700`、文件 `0600`。

```sh
cargo build --locked -p niri-clip
python3 - <<'PY'
import os
import subprocess
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as temp:
    root = Path(temp)
    env = dict(os.environ, XDG_STATE_HOME=str(root / 'state'),
               XDG_CONFIG_HOME=str(root / 'config'), XDG_CACHE_HOME=str(root / 'cache'))
    cli = 'target/debug/niri-clip'
    backup = root / 'backup/history.ndjson'
    subprocess.run([cli, 'store'], env=env, input=b'audit sample', check=True)
    subprocess.run([cli, 'export', backup], env=env, check=True)
    state = root / 'state/niri-clip'
    for path in (state, state / 'db.sqlite', backup.parent, backup):
        print(f'{path.stat().st_mode & 0o777:04o} {path.relative_to(root)}')
PY
cargo test --locked -p niri-clip-core export_preserves_existing_targets_and_directory_permissions
```

## ② 日志与通知

| 路径 | 审计结论 | 回归验证 |
|---|---|---|
| `store` 的未知二进制输入 | stderr 仅记录载荷大小 | `non_utf8_diagnostic_contains_only_the_size` |
| GUI 的 `NIRI_CLIP_DEBUG` | 事件日志保留消息名和选中 ID，省略按键值、搜索词与条目内容 | `debug_events_omit_keys_queries_and_history` |
| 捕获通知 | 正常入库保持静默，超限通知只报限额 | [通知测试](../crates/niri-clip/tests/notify_redaction.rs) |

用 `cargo test --locked` 复核这些合成数据用例。命令显式请求的查询、预览和导出会输出内容，分享命令输出前应按历史数据处理。

## ③ systemd 用户服务沙箱

[服务模板](../assets/niri-clip.service)是生效指令的来源。用户服务及其子进程需要访问 Wayland socket 和通知总线。单元只放行 `AF_UNIX`，限制系统调用、命名空间和设备权限，将用户目录设为只读，由 `StateDirectory=niri-clip` 为历史目录提供写入例外。用户级 `StateDirectory=` 要求 systemd ≥248，并随用户管理器的 `XDG_STATE_HOME` 解析路径。

| 取舍 | 结论 |
|---|---|
| `StateDirectory=` | 由 systemd 创建状态目录并授予写入权限，避免引入必须事先存在的硬编码路径 |
| `IPAddressDeny=`、`PrivateNetwork=` | 当时环境的用户管理器因缺少管理 IP 防火墙所需权限而警告。服务采用 `RestrictAddressFamilies=AF_UNIX` 约束 socket 类型 |
| `PrivateUsers=` | 待独立验证。UID 映射可能与 Wayland 合成器核对连接身份的逻辑冲突 |
| `ProtectProc=`、`MemoryDenyWriteExecute=` 等强化项 | 保留为逐项复测候选，当前服务模板记录实际启用的指令 |

### 审计结果

- 加固前的单元来自 `5b413cd`。2026-10-06 收尾记录中的离线分数是 **9.4 → 1.9**，2026-10-21 的离线记录仍为 1.9。2026-12-03 用下方命令在 Arch Linux、systemd 262.2 上复核，结果同为 **9.4 → 1.9**。
- 2026-10-06 收尾记录中的用户会话得分为 **1.6**。当时以 drop-in 验证 Wayland 捕获和状态路径，未观察到 seccomp 或 EPERM 错误。离线检查按系统单元计算的部分条目与用户管理器运行结果不同，分数只在同一口径内比较。
- 捕获和 GUI 日志于 2026-11-21 复核。上述历史实机记录覆盖当时的 Wayland 路径，X11 实际应用验收另见[路线图](ROADMAP.md#当前里程碑v10)。

### 复核命令

```sh
python3 - <<'PY'
import subprocess
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as temp:
    baseline = Path(temp) / 'niri-clip.service'
    baseline.write_bytes(subprocess.check_output(['git', 'show', '5b413cd:assets/niri-clip.service']))
    for unit in (baseline, Path('assets/niri-clip.service')):
        subprocess.run(['systemd-analyze', 'security', '--offline=true', unit], check=True)
PY
```

使用支持 `--offline` 的 systemd 版本。已安装的测试单元可另用 `systemd-analyze --user security niri-clip.service` 检查。桌面实测用隔离会话、合成内容和测试单元，覆盖捕获、重新复制、超限通知和状态目录解析。
