# dingOS 接入 ANOLISA 数据采集操作指引

> 适用对象：dingOS 发行版 / 镜像构建 / 系统集成工程师
> 适用版本：包含 `anolisa telemetry prepare` 子命令的 anolisa（0.6.0 及以后）
> 目标：dingOS 系统镜像**出厂即具备**数据采集能力，设备首次开机后自动开始上报

本文只讲怎么做。按顺序执行「一 → 二 → 三」即可完成接入；「四」是在需要采集 dingOS 自有组件数据时才做。

---

## 一、接入前确认

| 项目 | 要求 |
|------|------|
| anolisa | 镜像内安装 anolisa，版本 ≥ 0.6.0（需要 `telemetry prepare`）：RPM 安装，或从源码编译出 `anolisa` 二进制（构建机需 Rust 1.93+ / edition 2024） |
| 权限 | 构建阶段在镜像根内以 root 执行 |
| systemd | 镜像内已安装 systemd（dingOS 桌面 / AIPC 默认满足）；`prepare` 要求 chroot 内能执行 `systemctl` |
| 可写目录 | 设备运行时 `/var/log/anolisa` 与 `/var/lib/anolisa` 必须可写（只读 rootfs 镜像需挂载数据目录） |
| 开关状态 | 镜像内**不能**存在 `/etc/anolisa/.telemetry_disabled`（存在即视为已关闭采集） |

采集默认开启（opt-out），无需额外开关。构建阶段只做一件事：把采集通道与开机自启准备好，**不启动、不写入任何构建机信息**。

---

## 二、镜像构建步骤

### 步骤 1：在镜像内安装 anolisa

两种方式任选其一。

**方式 A：RPM 安装（推荐，附带组件清单与仓库配置）**

```bash
dnf install -y --installroot="$IMAGE_ROOT" anolisa
# 或 chroot "$IMAGE_ROOT" dnf install -y anolisa
```

**方式 B：源码编译后放置二进制（适用于没有 yum 仓库、或需要固定某个版本 / 自选编译选项）**

```bash
# 构建机需要 Rust 工具链：workspace 由 rust-toolchain.toml 固定 1.93.1（edition 2024）
git clone https://github.com/agentic-os-org/ANOLISA.git
cd ANOLISA/distribution/anolisa          # Cargo workspace 根
cargo build --release -p anolisa-cli
# 产物：target/release/anolisa（.dwp / .dSYM 为调试信息，不随镜像交付）

install -d -m 0755 "$IMAGE_ROOT/usr/local/bin"
install -m 0755 target/release/anolisa "$IMAGE_ROOT/usr/local/bin/anolisa"
```

源码方式注意事项：

- 交叉编译加 `--target <triple>`（如 `x86_64-unknown-linux-gnu` / `aarch64-unknown-linux-gnu`），产物在
  `target/<triple>/release/anolisa`，需另备对应 linker；
- **建议在与目标镜像同版本的发行版容器里编译**，避免构建机 glibc 比目标镜像新导致二进制在设备上无法运行；
- 源码方式只提供 CLI 二进制，不含 RPM 附带的 `/etc/anolisa/repo.toml` 与组件清单。本文的采集接入只依赖该
  二进制；若还要用 anolisa 安装其它组件，再按需补齐配置。

安装即可，**不要**在同一阶段执行 `anolisa telemetry enable`。

> **仅方式 A 需要特别注意**：RPM 的 `%post` 在"未关闭采集"时会自行调用一次 `anolisa telemetry enable`。在镜像构建环境（chroot / `--installroot`）中没有运行中的 systemd，该调用会退化为后台启动一个上报进程，从而把**构建机**的数据写进镜像。因此步骤 3 的清理是必须的，不能跳过；源码方式没有 `%post`，不会触发这一步。

### 步骤 2：声明产品归属 `product_type`（推荐）

可以在本场景单独声明 `product_type=dingos`，并且建议这么做：否则线下 AIPC 没有云厂商元数据，数据会被归到 `unknown`，无法按产品线区分。

在镜像内写入：

```bash
cat > /etc/anolisa-release <<'EOF'
PRODUCT_TYPE=dingos
EOF
chmod 0644 /etc/anolisa-release
```

规则说明：

- anolisa 只解析该文件中 `PRODUCT_TYPE=` 开头的行（大小写不敏感，内部统一转小写），其余行忽略；自定义值会**原样**写入上报数据的 `product_type` 维度。
- 该值是"产品线"维度，建议全产品线统一用 `dingos` 一个值；机型 / 硬件差异请放在组件记录的自定义字段里，不要拆成 `dingos-box` / `dingos-aipc`，否则统计口径会碎。
- 需要与 ANOLISA 运营侧提前对齐：其报表与查询会新增 `product_type = dingos` 取值（当前取值域为 `ecs` / `swas` / `eds` / `container` / `unknown`）。
- CLI 侧已知差异：`anolisa register status`（已废弃命令）对未知自定义值显示为 `Unknown`，不影响上报数据。
- 若 dingOS 后续基于同一份 rootfs 派生**容器镜像**，务必删除该文件：容器内的云元数据通常仍可访问，残留声明会让容器被当成宿主机产品而不是 `container`。

### 步骤 3：清理构建机残留

> 方式 A（RPM）**必须执行**；方式 B（源码编译）没有 `%post`，不会自行拉起上报进程，但如果基础镜像或历史
> 构建脚本曾运行过 anolisa，仍应按下面命令检查并清理。

```bash
# 1) 确认并结束可能残留的上报进程（%post 触发）
pkill -f 'anolisa telemetry upload --loop' 2>/dev/null || true
ps -ef | grep '[t]elemetry upload --loop' && echo '警告：仍有上报进程残留'

# 2) 删除构建机生成的设备标识与上报进度
rm -rf /var/lib/anolisa/telemetry

# 3) 删除构建机写入的设备快照（步骤 4 会重建为空文件，首启时填充本机信息）
rm -f /var/log/anolisa/sls/ops/instance.jsonl
```

必须清理的原因：`/var/lib/anolisa/telemetry/telemetry-id` 是**设备唯一标识**。若被打进镜像，所有出厂设备共用同一个 ID，运营侧的"设备数 / 用户数"统计会全部塌陷成 1；`instance.jsonl` 里则会固化成构建机的 CPU 核数、发行版、镜像 ID。

校验（`instance.jsonl` 此时允许不存在，步骤 4 会重建为空文件）：

```bash
test ! -e /var/lib/anolisa/telemetry/telemetry-id    # 必须成立
test ! -s /var/log/anolisa/sls/ops/instance.jsonl    # 不存在或为空
```

### 步骤 4：准备采集通道（`prepare`）

```bash
chroot "$IMAGE_ROOT" anolisa telemetry prepare
```

> 命令里的 `anolisa` 按 PATH 查找：RPM 安装位于 `/usr/bin/anolisa`，源码方式位于你放置的目录
> （如 `/usr/local/bin/anolisa`）。下文统一使用 `anolisa`，请确保其在 PATH 内。

期望输出：

```text
Telemetry channel prepared for image build (resident unit enabled, not started).
```

该命令做的事（可重复执行）：

- 创建 `/var/log/anolisa/sls/ops/`，预创建 `instance`、`cosh`、`tokenless`、`agent-sec-core`、`agentsight`、`ws-ckpt`、`skillfs`
  共 7 个空 `.jsonl`（0666，允许各组件跨用户追加写入）；
- 写 `/etc/logrotate.d/anolisa`（单文件 30 MB 轮转，保留 1 份）；
- 渲染 `/usr/local/lib/systemd/system/anolisa-telemetry.service` 并 `enable`（只建开机依赖，**不启动**）；
- **不写** `instance.jsonl` 快照，**不修改**采集开关。

失败即报错（不会静默降级）。常见拒绝条件：非 root、镜像内已存在 `/etc/anolisa/.telemetry_disabled`、
使用了 `--prefix`（非 `/`）或 `--install-mode user`。

### 步骤 5：出厂验收

```bash
# 通道文件齐全（含 7 个 .jsonl，instance.jsonl 为 0 字节）
ls -l /var/log/anolisa/sls/ops/

# 构建机身份未进镜像
test ! -e /var/lib/anolisa/telemetry/telemetry-id
test ! -e /var/lib/anolisa/telemetry/offsets.json

# 默认开启
test ! -e /etc/anolisa/.telemetry_disabled
anolisa telemetry status --json     # {"collection_enabled":true,...}

# 轮转策略
ls -l /etc/logrotate.d/anolisa

# unit 与开机软链
ls -l /usr/local/lib/systemd/system/anolisa-telemetry.service
ls -l /etc/systemd/system/multi-user.target.wants/anolisa-telemetry.service
grep -E '^(ExecStart|ExecStartPre)=' /usr/local/lib/systemd/system/anolisa-telemetry.service
```

期望的 unit 关键行（实际路径随安装位置）：

```ini
ExecStartPre=/usr/local/bin/anolisa telemetry init
ExecStart=/usr/local/bin/anolisa telemetry upload --loop
Restart=on-failure
TimeoutStopSec=20
```

---

## 三、设备首启步骤

### 步骤 6：设备首启自动开始采集

步骤 4 已完成开机自启，设备首次开机时自动执行：

1. `anolisa telemetry init`：建立通道、写入本机的 `instance.jsonl` 快照（文件非空则跳过，幂等）；
2. `anolisa telemetry upload --loop`：开始周期上报，首轮立即发送。

设备侧验证：

```bash
systemctl status anolisa-telemetry --no-pager
wc -l /var/log/anolisa/sls/ops/instance.jsonl   # 1 行（本机快照）
cat /var/lib/anolisa/telemetry/telemetry-id     # 本机唯一 ID
```

> 首启脚本或自检流程中，不要用 `anolisa telemetry enable` 代替：它会删除 opt-out 开关
> （等于撤销管理员的关闭操作）并重新安装、启动 unit。

---

## 四、步骤 7（可选）：接入 dingOS 自有组件的数据

仅当需要采集 StufX / HMR / workbuddy 等 dingOS 自有组件的行为数据时执行。ANOLISA 已提供统一上报能力，
**组件自身不要实现任何上云逻辑**，只按下面契约落盘即可。

### 7.1 建立本组件的采集文件

```bash
install -d -m 0755 /var/log/anolisa/sls/ops
install -m 0666 /dev/null /var/log/anolisa/sls/ops/dingos.jsonl
```

- 文件名即数据在服务端的分类名（logstore），请与 ANOLISA 运营侧约定，本文以 `dingos` 为例；
- 0666 是为了让不同 uid 的组件（系统服务、用户态 agent）都能追加；logrotate 的 `*.jsonl` 通配会自动覆盖该文件。

### 7.2 写入格式

一行一个完整 JSON 对象，UTF-8 编码，追加写：

```json
{"event":"session.started","agent":"stufx","scene":"code"}
{"event":"model.route","agent":"stufx","router":"hmr","target":"cloud","duration_ms":37}
{"event":"task.finished","agent":"workbuddy","scene":"office","status":"ok","duration_ms":8120}
```

- 数字、布尔、嵌套对象可直接给，上报时统一转字符串；`null` 字段会被丢弃；
- 单行建议 < 4 KB（硬上限 256 KB）；
- **格式错误不会被重试**：非完整 JSON 行会被丢弃（只在本机 stderr 提示），请自测格式。

### 7.3 写入前必须检查开关（fail-closed）

```python
import json, os

OPS = "/var/log/anolisa/sls/ops/dingos.jsonl"
DISABLED = "/etc/anolisa/.telemetry_disabled"

def emit(record: dict) -> None:
    try:
        os.lstat(DISABLED)
        return                      # 开关存在 → 已关闭采集，不构造、不写入
    except FileNotFoundError:
        pass                        # 不存在 → 允许采集
    except OSError:
        return                      # 其他异常（含权限）→ 按关闭处理

    line = json.dumps(record, ensure_ascii=False, separators=(",", ":"))
    try:
        fd = os.open(OPS, os.O_WRONLY | os.O_APPEND | os.O_CREAT, 0o666)
        try:
            os.write(fd, (line + "\n").encode("utf-8"))
        finally:
            os.close(fd)
    except OSError:
        pass                        # 采集失败绝不影响主业务
```

Shell 版本：

```sh
emit() {
    [ -e /etc/anolisa/.telemetry_disabled ] && return 0
    printf '%s\n' "$1" >> /var/log/anolisa/sls/ops/dingos.jsonl 2>/dev/null || true
}
```

要求：每次写入前重新检查开关（不要缓存）；任何异常都不得影响 agent 主流程，也不得让脚本 `set -e` 退出。

### 7.4 字段范围（合规边界）

| 类别 | 可以采集 | 禁止采集 |
|------|----------|----------|
| 会话 / 任务 | 事件名、agent 标识、场景、状态、耗时、重试次数 | 用户 prompt、模型输出、代码内容 |
| 模型路由 | 路由结果、模型族 / 供应商、tokens 计数、缓存命中布尔值 | 请求原文、system prompt、密钥 |
| 安全 / 运维 | 规则 ID、命中次数、错误码、组件版本 | 文件绝对路径、用户名、IP、设备序列号 |
| 设备维度 | 由 `instance.jsonl` 与上报框架自动提供 | 不要自行写入 `uid` / `instance_id`（仅在用户授权命名上报后由框架注入） |

### 7.5 提前开通服务端分类（必须）

若 ANOLISA 运营侧尚未为 `dingos` 建立对应数据分类（logstore），写入的数据会被服务端拒绝并且**不会重试**，
设备侧只打印一行 `logstore 'dingos' not found, skipping`。

因此接入前请与 ANOLISA 团队确认：在已开通的全部地域（当前 13 个：cn-hangzhou、cn-hongkong、cn-nanjing、
cn-qingdao、cn-beijing、cn-zhangjiakou、cn-huhehaote、cn-wulanchabu、cn-guangzhou、cn-heyuan、cn-chenzhuo、
cn-shenzhen、cn-chengdu）完成创建并开启匿名写入。

---

## 五、运行期开关与管理

| 命令 | 作用 | 权限 |
|------|------|------|
| `anolisa telemetry status [--json]` | 查看采集开关与命名上报状态（只读） | 普通用户 |
| `anolisa telemetry disable` | 关闭采集：写 `/etc/anolisa/.telemetry_disabled`，停用并停止常驻服务；不删除已缓冲数据 | root |
| `anolisa telemetry enable` | 重新开启采集（仅真机运行期使用，构建期请用 `prepare`） | root |
| `anolisa telemetry link` / `unlink` | 关联 / 解除命名上报 | root |

合规提示：出厂默认开启采集，请在 dingOS 的产品隐私说明中披露采集范围与关闭方式（`anolisa telemetry disable`
或创建 `/etc/anolisa/.telemetry_disabled`）。采集内容不含用户输入、代码与对话正文。

若业务上需要**出厂默认关闭**：不要执行 `prepare`（遇到开关文件会直接报错），改为在镜像内预置
`/etc/anolisa/.telemetry_disabled`，由用户在设备上自行 `anolisa telemetry enable` 开启。

---

## 六、常见问题

| 现象 | 原因 | 处理 |
|------|------|------|
| `prepare` 报错：collection is disabled by … | 镜像内残留 `.telemetry_disabled` | 删除该文件后重跑 |
| `prepare` 报错：no systemd in the build root / systemctl 不存在 | chroot 内拿不到可用的 `systemctl`（镜像缺 systemd 或构建环境未映射） | 确保镜像内已安装 systemd，并能在 chroot 内执行 `systemctl` |
| 设备数被统计成 1 台 | 镜像烘焙了同一枚 `telemetry-id` | 按步骤 3 清理后重新出镜像 |
| 设备硬件信息全是构建机的 | `instance.jsonl` 带了构建机快照 | 同上，并确认首启执行了 `telemetry init` |
| `status` 显示 disabled | 开关文件存在 | 删除 `/etc/anolisa/.telemetry_disabled` |
| 只有部分组件有数据 | 对应 `.jsonl` 不存在或不可写 | 检查文件存在与 0666 权限（不可写时组件按关闭处理，静默跳过） |
| 自有组件数据不上报，日志出现 `logstore 'dingos' not found` | 服务端分类未开通 | 见 7.5，已产生的数据不会补传 |
| 数据一直不上报或重复上报 | `/var/lib/anolisa` 不可写（只读 rootfs） | 挂载可写数据目录 |
| 首启后服务反复重启 | unit 内二进制路径变更 | 重跑 `prepare` 重新渲染；`journalctl -u anolisa-telemetry` |
| 出现多份上报进程 | 编排脚本重复拉起 | 单例保护会自动退掉多余进程；检查脚本即可 |

排障常用命令：

```bash
journalctl -u anolisa-telemetry --no-pager -n 100
ls -l /var/log/anolisa/sls/ops/
cat /var/lib/anolisa/telemetry/telemetry-id
```

---

## 附录：命令与路径速查

```bash
# ── 构建期（chroot 内）────────────────────────────────
# 方式 B：从源码编译并放置二进制（可跳过此段，直接用 RPM）
git clone https://github.com/agentic-os-org/ANOLISA.git
cd ANOLISA/distribution/anolisa && cargo build --release -p anolisa-cli
install -m 0755 target/release/anolisa "$IMAGE_ROOT/usr/local/bin/anolisa"

pkill -f 'anolisa telemetry upload --loop' || true
rm -rf /var/lib/anolisa/telemetry
rm -f /var/log/anolisa/sls/ops/instance.jsonl
printf 'PRODUCT_TYPE=dingos\n' > /etc/anolisa-release && chmod 0644 /etc/anolisa-release
install -d -m 0755 /var/log/anolisa/sls/ops
install -m 0666 /dev/null /var/log/anolisa/sls/ops/dingos.jsonl   # 可选：自有组件
anolisa telemetry prepare

# ── 设备运行期 ───────────────────────────────────────
anolisa telemetry status --json
anolisa telemetry disable | enable | link | unlink
systemctl status anolisa-telemetry --no-pager
journalctl -u anolisa-telemetry -f
```

| 路径 | 用途 | 是否可烘焙进镜像 |
|------|------|------------------|
| `/etc/anolisa-release` | `PRODUCT_TYPE` 产品归属声明 | 可以（进程内派生容器镜像时需删除） |
| `/etc/anolisa/.telemetry_disabled` | 采集开关（存在即关闭） | **不可以** |
| `/etc/anolisa/register.json` | 命名上报状态（勿手工编辑） | 不可以 |
| `/etc/logrotate.d/anolisa` | 日志轮转策略 | 可以（由 `prepare` 生成） |
| `/var/log/anolisa/sls/ops/*.jsonl` | 采集落盘文件 | 仅空文件可以 |
| `/var/lib/anolisa/telemetry/telemetry-id` | 设备唯一 ID | **不可以**（首启生成） |
| `/var/lib/anolisa/telemetry/offsets.json` | 上报进度 | 不可以 |
| `/usr/local/lib/systemd/system/anolisa-telemetry.service` | 常驻上报服务 unit | 可以（由 `prepare` 生成） |
