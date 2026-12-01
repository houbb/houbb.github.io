---
layout: post 
title: 产线服务如何定时启动 避免挂了之后影响服务？
date: 2026-12-01 21:01:55 +0800
categories: [Tips]
tags: [tips]
published: true
---



# 目标

产线部署的进程服务，比如 java vmagent 之类的，跑时间长了可能会挂掉。

这种稳定的服务一般不改动。

如果产线服务挂了如何定时启动（比如 2min 巡检一次，发现服务不在了，定时拉起来） 避免挂了之后影响服务？

给出一种比较通用的脚本？

# 回答

可以。对于 Java、VM agent、监控采集器、日志采集器等长期运行的产线进程，我建议采用一种通用的 **进程守护（Process Watchdog）机制**。

你的思路是可行的：

- 每 2 分钟巡检一次。
- 检查目标进程是否存活。
- 如果进程不存在，自动启动。
- 启动失败，记录日志并在下一轮重试。
- 如果进程反复崩溃，进行告警，避免无限重启造成资源问题。

不过有一个重要区别：**进程存在不代表服务健康。**

例如 Java 进程还在，但 JVM 已经死锁、HTTP 服务无法响应。因此建议脚本同时支持进程检查和可选的 HTTP 健康检查。

# **一、推荐架构**

## **Process Watchdog**

**Cron / 定时调度**

# **每 2 分钟**

**检查目标服务**

PID / 进程特征 / 可选健康检查 URL

**正常**

记录检查结果，结束本轮

**异常**

尝试启动服务

**启动验证**

等待启动 → 再次检查 → 记录结果 → 失败重试 / 告警

# **二、通用 Linux Shell 脚本**

建议将脚本设计为配置驱动，未来只需要修改配置，不需要修改核心守护逻辑。

例如：

```
/opt/process-watchdog/
├── watchdog.sh
├── services/
│   ├── vmagent.conf
│   ├── java-agent.conf
│   └── log-agent.conf
├── logs/
│   └── watchdog.log
└── run/
```

下面给出一个可直接作为基础使用的 Bash 版本。

## **1. 配置文件：vmagent.conf**

```
# 服务名称
SERVICE_NAME="vmagent"

# 进程特征：用于验证 PID 是否属于目标服务
PROCESS_MATCH="vmagent"

# 启动命令，使用 exec 保证 PID 对应实际进程
START_COMMAND="exec /opt/vmagent/vmagent -promscrape.config=/opt/vmagent/prometheus.yml"

# PID 文件
PID_FILE="/opt/vmagent/run/vmagent.pid"

# 服务工作目录
WORK_DIR="/opt/vmagent"

# 启动等待时间（秒）
START_WAIT=10

# 可选 HTTP 健康检查，不需要时留空
HEALTH_URL=""

# 单位：秒，启动失败后的冷却时间
RESTART_COOLDOWN=60

# 每小时最多自动启动次数
MAX_RESTARTS_PER_HOUR=5
```

Java 服务只需要调整启动命令：

```
SERVICE_NAME="java-agent"
PROCESS_MATCH="java-agent.jar"
START_COMMAND="exec java -Xms256m -Xmx512m -jar /opt/java-agent/java-agent.jar"
PID_FILE="/opt/java-agent/run/java-agent.pid"
WORK_DIR="/opt/java-agent"
```

## **2. 核心守护脚本：watchdog.sh**

下面这个版本增加了几个必要的保护：

- `flock` 防止多个巡检任务同时启动同一服务。
- PID 文件和进程特征双重验证。
- 启动后等待并验证，不盲目认为启动成功。
- 每小时重启次数限制。
- 启动冷却时间。
- 日志记录。
- 可选 HTTP 健康检查。

```

#!/usr/bin/env bash

set -uo pipefail

CONFIG="${1:?Usage: watchdog.sh /path/to/service.conf}"

if [[ ! -f "$CONFIG" ]]; then
    echo "Config not found: $CONFIG" >&2
    exit 2
fi

# 配置文件必须由可信管理员维护
source "$CONFIG"

: "${SERVICE_NAME:?Missing SERVICE_NAME}"
: "${PROCESS_MATCH:?Missing PROCESS_MATCH}"
: "${START_COMMAND:?Missing START_COMMAND}"
: "${PID_FILE:?Missing PID_FILE}"
: "${WORK_DIR:?Missing WORK_DIR}"

START_WAIT="${START_WAIT:-10}"
RESTART_COOLDOWN="${RESTART_COOLDOWN:-60}"
MAX_RESTARTS_PER_HOUR="${MAX_RESTARTS_PER_HOUR:-5}"
HEALTH_URL="${HEALTH_URL:-}"

BASE_DIR="$(dirname "$PID_FILE")"
LOG_DIR="${LOG_DIR:-$WORK_DIR/logs}"
LOG_FILE="${LOG_DIR}/watchdog.log"
STATE_FILE="${BASE_DIR}/${SERVICE_NAME}.state"
LOCK_FILE="${BASE_DIR}/${SERVICE_NAME}.lock"

mkdir -p "$BASE_DIR" "$LOG_DIR"

# 防止并发巡检
exec 9>"$LOCK_FILE"
flock -n 9 || exit 0

log() {
    echo "$(date '+%F %T') [$SERVICE_NAME] $*" >> "$LOG_FILE"
}

# PID 存活且确实是目标进程
is_process_alive() {
    local pid="$1"

    [[ "$pid" =~ ^[0-9]+$ ]] || return 1
    [[ -r "/proc/$pid/cmdline" ]] || return 1

    local cmdline
    cmdline="$(tr '\0' ' ' < "/proc/$pid/cmdline")"

    [[ "$cmdline" == *"$PROCESS_MATCH"* ]]
}

# HTTP 健康检查
is_healthy() {
    [[ -z "$HEALTH_URL" ]] && return 0

    curl -fsS --max-time 5 "$HEALTH_URL" >/dev/null 2>&1
}

# 检查服务
PID=""

if [[ -f "$PID_FILE" ]]; then
    PID="$(cat "$PID_FILE" 2>/dev/null || true)"
fi

if [[ -n "$PID" ]] && is_process_alive "$PID"; then
    if is_healthy; then
        exit 0
    fi

    log "WARN: process alive but health check failed, pid=$PID"
    exit 1
fi

# 清理过期 PID 文件
rm -f "$PID_FILE"

NOW="$(date +%s)"

# 读取启动状态
LAST_START=0
RESTART_TIMES=""

if [[ -f "$STATE_FILE" ]]; then
    read -r LAST_START RESTART_TIMES < "$STATE_FILE" || true
fi

LAST_START="${LAST_START:-0}"
RESTART_TIMES="${RESTART_TIMES:-}"

# 冷却保护
if (( NOW - LAST_START < RESTART_COOLDOWN )); then
    log "WARN: restart cooldown active"
    exit 1
fi

# 清理一小时以前的启动记录
NEW_TIMES=""

IFS=',' read -ra TIMES <<< "$RESTART_TIMES"

for T in "${TIMES[@]}"; do
    [[ "$T" =~ ^[0-9]+$ ]] || continue

    if (( NOW - T < 3600 )); then
        NEW_TIMES="${NEW_TIMES:+$NEW_TIMES,}${T}"
    fi
done

COUNT=0
[[ -n "$NEW_TIMES" ]] && COUNT="$(awk -F',' '{print NF}' <<< "$NEW_TIMES")"

if (( COUNT >= MAX_RESTARTS_PER_HOUR )); then
    log "ERROR: restart limit reached, count=$COUNT"
    exit 1
fi

log "WARN: service not running, preparing restart"

cd "$WORK_DIR" || {
    log "ERROR: work directory unavailable"
    exit 1
}

# exec 保证后台 PID 对应实际启动进程
bash -c "$START_COMMAND" >> "${LOG_DIR}/${SERVICE_NAME}.out.log" 2>&1 &
NEW_PID=$!

echo "$NEW_PID" > "$PID_FILE"

# 等待启动并验证
for ((i=0; i<START_WAIT; i++)); do
    sleep 1

    if is_process_alive "$NEW_PID" && is_healthy; then
        NOW="$(date +%s)"
        NEW_TIMES="${NEW_TIMES:+$NEW_TIMES,}${NOW}"
        echo "$NOW $NEW_TIMES" > "$STATE_FILE"

        log "INFO: service started successfully, pid=$NEW_PID"
        exit 0
    fi

    # 进程已退出，停止等待
    kill -0 "$NEW_PID" 2>/dev/null || break
done

# 启动失败
if is_process_alive "$NEW_PID"; then
    log "ERROR: process started but health check failed, pid=$NEW_PID"
else
    log "ERROR: service startup failed, pid=$NEW_PID"
fi

rm -f "$PID_FILE"

NOW="$(date +%s)"
NEW_TIMES="${NEW_TIMES:+$NEW_TIMES,}${NOW}"
echo "$NOW $NEW_TIMES" > "$STATE_FILE"

exit 1

```

**注意：** 这是一个适用于由脚本直接启动、保持前台运行的进程的基础版本。不要将它直接用于会自行 daemonize、fork 后退出的程序。对于这种程序，应改用服务管理器或原生 PID 管理机制。

另外，脚本中的 `HEALTH_URL` 检查是可选的。当前版本在进程存活但健康检查失败时会记录异常，不会直接杀掉仍在运行的进程，避免误杀正在处理业务的服务。

## **3. 定时巡检：Cron**

每两分钟执行一次：

```
crontab -e
```

添加：

```
*/2 * * * * /opt/process-watchdog/watchdog.sh /opt/process-watchdog/services/vmagent.conf
```

Java Agent：

```
*/2 * * * * /opt/process-watchdog/watchdog.sh /opt/process-watchdog/services/java-agent.conf
```

建议不要把大量服务的配置写在一个脚本中，每个服务一份配置，便于维护。

# **三、生产环境更推荐：systemd 原生守护**

如果服务器是 Linux，且服务本身不需要特殊巡检逻辑，我其实更推荐 `systemd`。

它比 Cron + Shell 更适合长期运行的进程：

- 进程异常退出自动拉起。
- 启动失败自动重试。
- 可以限制重启频率。
- 系统重启自动启动。
- 可以查看服务状态和启动日志。
- 不需要每两分钟轮询。

例如 vmagent：

```
[Unit]
Description=VM Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=vmagent
WorkingDirectory=/opt/vmagent

ExecStart=/opt/vmagent/vmagent \
  -promscrape.config=/opt/vmagent/prometheus.yml

Restart=always
RestartSec=10

StartLimitIntervalSec=300
StartLimitBurst=10

[Install]
WantedBy=multi-user.target
```

保存为：

```
/etc/systemd/system/vmagent.service
```

执行：

```
sudo systemctl daemon-reload
sudo systemctl enable vmagent
sudo systemctl start vmagent
```

查看状态：

```
systemctl status vmagent
```

查看日志：

```
journalctl -u vmagent -f
```

这里 `Restart=always` 能够处理进程退出，但不能自动发现所有进程存活却无法提供服务的情况。

# **四、我建议进一步增加的能力**

如果后续要管理几十个甚至上百个产线进程，可以把这个脚本逐渐演进为一个轻量级服务守护工具。

| 能力        | 作用               | 优先级 |
| --------- | ---------------- | --- |
| 进程存活检查    | 检测进程是否退出         | P0  |
| 自动重启      | 发现异常自动拉起         | P0  |
| 重启次数限制    | 避免无限重启           | P0  |
| 启动日志      | 记录启动失败原因         | P0  |
| HTTP 健康检查 | 检查服务实际可用性        | P1  |
| 磁盘空间检查    | 避免磁盘满导致启动失败      | P1  |
| 内存监控      | 发现异常内存增长         | P1  |
| 告警通知      | 邮件、Webhook、企业微信等 | P1  |
| 进程运行时间    | 发现频繁重启           | P1  |
| 统一服务清单    | 集中管理多个服务         | P2  |

## **五、最终选型建议**

**首选：systemd**

生产推荐

Linux 原生服务管理，适合 Java、vmagent、日志采集器等长期运行服务。

**备选：Cron + Watchdog Shell**

适合没有 systemd 管理权限、需要跨多种服务采用统一巡检规则的环境。

**进阶：Prometheus + Alertmanager**

负责监控、告警和故障趋势分析，与进程守护机制配合使用。

我的实际建议是：**能使用 systemd 的服务全部交给 systemd，Shell Watchdog 用于特殊环境和统一巡检补充。**

不要让 Cron、systemd 和其他守护程序同时管理同一个服务，否则容易出现重复启动、PID 混乱和重启竞争。

还有一个关键点：如果是 Java VM Agent 这种稳定服务，建议优先使用 `systemd + Restart=always + RestartSec=10`，再增加健康检查与告警。这样比每两分钟才发现一次进程退出，恢复速度更快。


# 参考资料

* any list
{:toc}