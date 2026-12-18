---
layout: post
title: 夜莺 Nightingale 本地部署实战：Docker 一键启动 + 登录 + 效果验证
date: 2026-12-18 11:30:00 +0800
categories: [Monitor]
tags: [monitor, nightingale, docker, deploy]
published: true
---

# 目标

[ccfos/nightingale](https://github.com/ccfos/nightingale)（夜莺）是一款国产开源的云原生监控告警平台，可以把 Prometheus / VictoriaMetrics / Elasticsearch / ClickHouse / Loki 等作为数据源接入，重点做「告警引擎 + 告警事件处理 + 告警分发」，类似 Grafana 的数据源集成方式，但更侧重告警。

本文记录一次完整的**本地部署过程**，目标是让一个没接触过这个项目的新人，照着做就能：

- 用 Docker Compose 把夜莺 + MySQL + Redis + VictoriaMetrics + Categraf 全套跑起来；
- 用默认账号登录成功；
- 看到真实的监控数据（设备列表、指标查询、仪表盘曲线）。

文末附上本次部署踩到的两个坑（端口冲突、官方镜像拉不下来）及解决办法，这两个坑在国内本地环境大概率都会遇到。

> 本次验证版本：夜莺 `v9.4.0`，部署方式为 Docker Compose，操作系统为 Windows 10 + Docker Desktop。

# 一、环境准备

先确认本机是否具备这些工具：

```bash
docker --version          # Docker version 28.x
docker compose version    # Docker Compose version v2.x
git --version
```

如果没有 Docker，请先安装 [Docker Desktop](https://www.docker.com/products/docker-desktop/)（Windows/Mac）或使用 Linux 上的 docker engine。

> 注意：Docker Desktop 启动后，命令行能连上 daemon 才代表就绪。可以用 `docker ps` 验证，第一次启动可能要等 1 分钟左右。

# 二、克隆代码

```bash
git clone --depth 1 https://github.com/ccfos/nightingale.git
cd nightingale
```

仓库里 `docker/` 目录下有多套编排方案，直接可用的是这几个：

```
docker/
├── compose-bridge/                      # 默认 bridge 网络，最常用（本文使用）
├── compose-host-network/                # host 网络模式
├── compose-host-network-metric-log/     # host 网络 + 指标日志
└── compose-postgres/                    # 使用 PostgreSQL 的版本
```

本文使用 `compose-bridge`，它包含 5 个服务：

| 服务 | 镜像 | 作用 |
|------|------|------|
| mysql | `mysql:8` | 元数据库（用户、规则、仪表盘等配置） |
| redis | `redis:6.2` | 缓存 / JWT 存储 |
| victoriametrics | `victoriametrics/victoria-metrics:v1.79.12` | 时序库，存监控指标 |
| nightingale | `flashcatcloud/nightingale:latest` | 夜莺主服务（对外端口 17000 / 20090） |
| categraf | `flashcatcloud/categraf:latest` | 采集器，上报主机指标 |

默认账号在初始化 SQL 里写死：`root` / `root.2020`。

# 三、标准启动方式

理论上一行命令搞定：

```bash
cd docker/compose-bridge
docker compose up -d
```

正常情况下，等几分钟（首次要拉镜像），5 个容器都会处于 `Up` 状态：

```bash
docker compose ps
```

然后浏览器打开 [http://127.0.0.1:17000](http://127.0.0.1:17000) 即可看到登录页。

**但是**，如果你和我一样是在一台「已经有本地 MySQL / Redis」的机器上操作，或者在国内网络环境下，直接 `up` 很可能起不来。我实际遇到的两个坑见下一节。

# 四、两个必踩的坑（重要）

## 坑 1：宿主机端口 3306 / 6379 被占用

`compose-bridge` 会把 MySQL、Redis、VictoriaMetrics 的端口映射到宿主机（`3306:3306`、`6379:6379`、`8428:8428`）。如果本机已经装了 MySQL、Redis，就会报：

```
Error response from daemon: ports are not available: exposing port TCP 0.0.0.0:3306 -> ...
bind: Only one usage of each socket address ... is normally permitted.
```

**解决思路**：本地演示根本不需要从宿主机直连这些依赖，它们只需要在 Docker 网络内部互通即可。新增一个 `docker-compose.override.yaml`（Docker Compose 会自动叠加），把这些依赖服务的端口发布全部重置掉。

在 `docker/compose-bridge/` 下新建 `docker-compose.override.yaml`：

```yaml
# 本地演示用 override
# 宿主机 3306/6379/8428 已被本机 MySQL/Redis 占用，
# 依赖服务不再发布到宿主机端口，夜莺自身仍暴露 17000
services:
  mysql:
    ports: !reset []

  redis:
    ports: !reset []

  victoriametrics:
    ports: !reset []
```

> `!reset []` 是 Compose 的语法，表示把该字段清空，覆盖掉基础文件里的 `ports`。

## 坑 2：官方镜像 `flashcatcloud/nightingale` 拉不下来

国内直连 Docker Hub 经常 EOF：

```
Error response from daemon: Get "https://registry-1.docker.io/v2/": EOF
```

镜像加速器有时也不稳定。稳妥的办法是**绕过镜像，直接用官方 Release 的二进制包自己构建一个本地镜像**（功能和官方镜像完全一致，因为官方镜像本身也只是把 n9e 二进制 + 配置打包进容器）。

**步骤 A：下载官方 Release 包**

```bash
# 最新版本号可到 https://github.com/ccfos/nightingale/releases 查看
curl -L -o n9e-v9.4.0-linux-amd64.tar.gz \
  https://github.com/ccfos/nightingale/releases/download/v9.4.0/n9e-v9.4.0-linux-amd64.tar.gz
```

如果 GitHub 直连很慢，前面加个代理前缀即可，例如 `https://gh-proxy.com/https://github.com/...`。

**步骤 B：解压**

```bash
mkdir -p n9e-pkg
tar xzf n9e-v9.4.0-linux-amd64.tar.gz -C n9e-pkg
ls n9e-pkg
# agents  cli  docker  etc  integrations  n9e  n9e-cli  n9e-edge  n9e.sql
```

其中 `n9e` 是 Linux amd64 的可执行文件，`etc/` 是默认配置，`n9e.sql` 是初始化脚本。

**步骤 C：写一个 Dockerfile 构建镜像**

新建 `build/Dockerfile`：

```dockerfile
FROM debian:12-slim

WORKDIR /app

COPY n9e /app/n9e
COPY etc /app/etc
COPY integrations /app/integrations
COPY n9e.sql /app/n9e.sql

RUN chmod +x /app/n9e && mkdir -p /app/logs

EXPOSE 17000 20090

CMD ["/app/n9e"]
```

构建（`n9e-pkg` 是上面解压的目录）：

```bash
docker build -f build/Dockerfile -t n9e-local:v9.4.0 n9e-pkg
```

**步骤 D：让 compose 使用本地镜像**

在刚才的 `docker-compose.override.yaml` 里追加一段：

```yaml
  nightingale:
    image: n9e-local:v9.4.0
```

最终的 override 文件长这样：

```yaml
services:
  mysql:
    ports: !reset []

  redis:
    ports: !reset []

  victoriametrics:
    ports: !reset []

  nightingale:
    image: n9e-local:v9.4.0
```

> 这样 MySQL / Redis / VictoriaMetrics / Categraf 仍然用官方镜像（这些一般能拉到或本地已有），只有夜莺主程序用我们自己构建的镜像。

# 五、正式启动

```bash
cd docker/compose-bridge
docker compose up -d
```

看状态：

```bash
docker compose ps
```

期望结果（5 个容器全部 `Up`）：

```
NAME              IMAGE                                       STATUS          PORTS
categraf          flashcatcloud/categraf:latest               Up
mysql             mysql:8                                     Up              3306/tcp
nightingale       n9e-local:v9.4.0                            Up              0.0.0.0:17000->17000/tcp
redis             redis:6.2                                   Up              6379/tcp
victoriametrics   victoriametrics/victoria-metrics:v1.79.12   Up              8428/tcp
```

首次启动 MySQL 初始化需要一点时间（会自动执行 `docker/initsql/` 下的 `a-n9e.sql` 建库建表并插入 root 用户）。可以用日志确认：

```bash
docker logs nightingale | tail -20
```

看到下面这两行就代表启动成功：

```
please view n9e at  http://<容器IP>:17000
username/password: root/root.2020
http server listening on: 0.0.0.0:17000
rpc.listening: 0.0.0.0:20090
```

# 六、登录

浏览器打开 [http://127.0.0.1:17000](http://127.0.0.1:17000)，会自动跳到 `/login`：

- 用户名：`root`
- 密码：`root.2020`

登录后进入欢迎首页，左侧是一级菜单，顶部显示版本 `v9.4.0`。

也可以先用命令行验证接口是否正常（方便自动化 / 排障）：

```bash
curl -s -X POST http://127.0.0.1:17000/api/n9e/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"root","password":"root.2020"}'
```

返回里有 `access_token` 和 `user` 就说明账号密码正确、服务健康。

# 七、效果验证

登录后按下面几步验证，每一步都能看到真实数据，而不是空壳页面。

## 1. 数据源（VictoriaMetrics）

`集成中心 → 数据源`，能看到一条 `Prometheus` 类型、名为 `VictoriaMetrics` 的数据源，关联告警引擎为 `default`、状态启用。

如果列表为空，可以手动新增一条：类型选 Prometheus，地址填 `http://victoriametrics:8428`（容器内网地址），保存即可。

## 2. 设备列表（Categraf 采集器）

`基础设施 → 设备列表`，切到「全部机器」，能看到 `categraf01` 主机有心跳，显示内核、CPU 核数、Agent 版本（如 `v0.5.28`）。

一个常见坑：默认筛选是「未归组机器」，机器可能不显示；点一下左侧「全部机器」就能看到。

## 3. 指标查询（PromQL）

`数据查询 → 指标`，数据源选 `VictoriaMetrics`，在查询框输入：

```promql
cpu_usage_active
```

点「查询」，表格里会返回 CPU 使用率的时序序列和数值（例如 `1.321384`），说明「采集器 → 夜莺 → 时序库 → 查询」整条链路是通的。

> 小贴士：这里的查询框是 Monaco 编辑器，自动化操作（如用 Playwright 驱动）时直接点 `textarea.inputarea` 可能被覆盖层挡住，需要先 `focus()` 再输入；手动操作则没有这个问题。

## 4. 仪表盘（可视化大盘）

最简单的做法是从内置模板导入：

1. `集成中心 → 模板中心`，搜索 `Linux`；
2. 打开 `Linux` 模板，切到「仪表盘」标签；
3. 在「机器常用指标（使用 Categraf 作为采集器）」这一行点「导入业务组」，选择 `Default Busi Group`，点「克隆」；
4. 回到 `数据查询 → 仪表盘`（或 `仪表盘`），就能看到刚导入的大盘。

打开大盘后能看到：存活机器数量、启动时长、CPU 使用率历史趋势、IO 使用率、内存使用率、swap、OOM 次数等面板，并且有真实曲线。

> 如果刚打开时面板是空的 / 显示 `No data`，等几秒或刷新一下页面，等变量（数据源、机器）加载完即可。

# 八、常用管理命令

```bash
cd nightingale/docker/compose-bridge

docker compose ps                    # 查看容器状态
docker compose logs -f nightingale   # 实时看夜莺日志
docker compose logs -f categraf      # 看采集器日志
docker compose restart nightingale   # 重启夜莺
docker compose down                  # 停止并删除容器（保留数据卷）
docker compose down -v               # 连数据一起清掉（慎用）
```

# 九、FAQ

**Q1：17000 打不开 / 连接被拒绝？**
先 `docker compose ps` 看 nightingale 是否 `Up`，再看 `docker logs nightingale`。多半是 MySQL 还没初始化完，等 1~2 分钟或重启一下 nightingale。

**Q2：设备列表一直是 0 台？**
检查 categraf 容器日志有没有 `choose server: nightingale:20090`；同时确认页面左侧选的是「全部机器」而不是「未归组机器」。

**Q3：仪表盘全是 No data？**
确认数据源地址是容器内网 `http://victoriametrics:8428`；确认 categraf 已经在往夜莺写数据（指标查询能查到 `cpu_usage_active` 就说明数据在）。

**Q4：不想用 Docker，能不能本地直接跑二进制？**
可以。官方 Release 包里的 `n9e` 就是可执行文件，默认配置 `etc/config.toml` 用的是内置 `sqlite`（`DSN = "n9e.db"`），无需 MySQL/Redis 就能单机跑起来，适合快速体验。生产再换成 MySQL/PostgreSQL。

**Q5：为什么不用官方 `flashcatcloud/nightingale` 镜像？**
不是不能用，是本地拉取不稳定。能稳定拉到就直接用官方镜像，最省事；拉不动再按第四节的方案自建。

# 十、小结

整个部署路径其实就三步：**拉代码 → 处理端口/镜像两个环境问题 → `docker compose up -d`**。跑起来之后，用默认账号 `root/root.2020` 登录，再依次验证「数据源 → 设备 → 指标查询 → 仪表盘」，就能确认整套监控链路是通的。

对于新人，建议先按第三节的标准方式走一遍；如果卡在端口或镜像，再对照第四节补 override。跑通之后，这套环境就可以当作学习夜莺告警规则的练手环境了。

# 参考资料

* [ccfos/nightingale](https://github.com/ccfos/nightingale)
* [夜莺官方文档](https://n9e.github.io/)
* [Categraf 采集器](https://github.com/flashcatcloud/categraf)
* [Docker Compose 官方文档](https://docs.docker.com/compose/)
{:toc}
