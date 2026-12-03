---
title: 使用 Apple Container 实现连接自动连接 VPN 并更新内网知识库的一次性容器
published: 2026-12-02
pinned: true
description: 一次基于 Apple Container 的工程化实践复盘：利用其轻量级原生运行时与独立内核隔离特性，封装集成了 OpenVPN 与 Git 同步逻辑的短生命周期容器，详述从宿主机配置校验、容器内路由与 DNS 回调到原子快照切换的完整架构设计与安全边界。
tags: ['Apple Container', 'MacOS', 'AI Agent']
category: 容器
draft: false
---

# 介绍

##  1. 背景
在如今这个 AI 时代，相信很多人都接触过内网知识库，比如公司提供的关于产品知识库，或者仅仅是自己远程 VPS 中提供的知识库，这些知识库以 Git 代码仓库的形式存在，普遍需要在连接 VPN 后才能拉取；
包括我在内的许多人会配置定时任务，让 AI Agent 自动执行更新，然而如果使用 Codex 这类本身依靠宿主机执行的的 Agent 来说，如果用户不在执行前打开 VPN，那么任务必定会失败；然而如果每次都需要用户在特定的时间提前打开 VPN，那就不算一个真正实现了无人值守的 Agent 定时任务，为了解决这个痛点，我开发了这个 AI 流程，或者说 Skill 也可以，这个项目也作为我学习 Apple Container 之后，第一个工程化的项目

## 2. 关于 Apple Container
一句话总结，Apple Container 是苹果官方开发的可以原生在 MacOS 上运行的容器，兼容标准的 Docker 镜像，可以使用标准格式的 Dockerfile 构建镜像。  
Apple Container 和 Docker 最大的不同是：Apple Container 在多容器运行时，不共享同一内核，而是每个容器都有自己的 Linux 内核，这些内核是可替换的，可手动编译的，因此只是不同容器使用不同内核来运行，可以更好的调试容器在不同内核中的运行状态。  
此外，Apple Container 中还内置了一个 `container machine` 子命令，该命令允许用户运行一种轻量级虚拟机（前提是你需要在基础镜像上安装一切你所需的软件包并重新构建为镜像）  
总之，Apple Container 作为原生 MacOS 容器管理程序，对于从事开发或者运维的用户来说，是一种非常便利的工具，也非常适合作为 AI Agent 执行任务时的沙箱容器。

# 项目说明

## 1. 项目怎样完成一次同步
项目让 macOS 宿主机启动一个 Linux 容器，在容器内连接 OpenVPN，再通过 SSH 读取 Git 仓库。宿主机目录挂载进容器，因此 Git 在容器内执行，更新后的文件直接保留在宿主机上，之后，Codex 等 AI Agent 可以使用保存下来的文件更新自己工区的文档。

## 2. 所有项目文件说明
### 2.1 文档与 Agent Skill

| 文件 | 作用 | 谁使用它 |
| --- | --- | --- |
| [README.md](README.md) | 环境要求、准备文件、选择镜像、启动参数、仓库清单格式、结果位置和 CI 说明。 | 用户和 Agent 的日常操作入口。 |
| [ARCHITECTURE.md](ARCHITECTURE.md) | 本文：项目文件职责、Python 逻辑、调用关系和维护定位。 | 需要理解实现的读者。 |
| [skills/SKILL.md](skills/SKILL.md) | 英文 Agent 操作说明，采用标准技能文件名。从 macOS、架构和 Container 检查开始，规定文件准备和运行验收流程。 | Agent 读取后调用项目脚本；本文件本身不执行命令。 |
| [skills/skill-cn.md](skills/skill-cn.md) | 中文 Agent 操作说明，承担同样的操作指导职责。 | 中文使用场景。 |

### 2.2 macOS 上使用的入口脚本

| 文件 | 作用 | 后续调用 |
| --- | --- | --- |
| [prepare-files.sh](prepare-files.sh) | 很薄的命令入口，定位项目目录并把参数交给 Python。 | `scripts/prepare_files.py`。 |
| [run-repos.sh](run-repos.sh) | 多仓库启动器。解析工作目录、配置别名、清单和仓库位置，离线检查后组装只读凭据挂载和可写目录挂载，启动容器。 | `scripts/prepare_files.py`；`container run`。 |
| [run-sync.sh](run-sync.sh) | 单仓库快照启动器。接收仓库 URL 和分支，检查文件后启动快照模式的容器。 | `scripts/prepare_files.py`；`container run`。 |
| [pull-image.sh](pull-image.sh) | 拉取 CI 已发布的 `linux/arm64` 镜像。接受 `latest`、8 位镜像摘要标签或完整 SHA-256 摘要。 | `container image pull`。不执行同步。 |
| [build.sh](build.sh) | 本地构建入口。准备临时构建上下文、运行宿主机离线测试和 Shell 语法检查，再构建镜像并保存构建日志。 | `scripts/prepare-build-context.sh`；测试；`container build`。 |

两个同步启动器的 `--dry-run` 仍会检查输入文件，但只打印最终启动命令，不启动容器，也不创建缓存和输出目录。

### 2.3 容器程序与 Python 工具

| 文件 | 主要作用 | 运行位置 |
| --- | --- | --- |
| [entrypoint.sh](entrypoint.sh) | 容器内总入口。准备凭据、连接 VPN、等待就绪、选择同步模式，退出时关闭 VPN。 | 容器内。 |
| [sync_repos.py](sync_repos.py) | 仓库 URL 与 TXT 清单解析、多仓库 clone / 快进更新、逐仓库结果报告。 | 实际同步在容器内；部分函数也在宿主机被导入，用于离线检查。 |
| [vpn_helpers.py](vpn_helpers.py) | OpenVPN 配置兼容处理、VPN DNS 文本生成、快照文件哈希清单生成。 | 运行时在容器内，也被离线测试导入。 |
| [dns-hook.py](dns-hook.py) | OpenVPN 的事件回调。应用或恢复容器 DNS，并维护路由就绪标记。 | 容器内，由 OpenVPN 调用。 |
| [scripts/prepare_files.py](scripts/prepare_files.py) | 创建用户指定的工作目录，校验真实配置、清单、SSH 密钥和主机密钥记录。 | 宿主机；不放入运行镜像。 |
| [scripts/check_public_files.py](scripts/check_public_files.py) | 检查 Git 跟踪文件是否属于公开文件白名单、是否包含部分已知格式的敏感内容，并确认根目录配置仍为示例。 | 开发者本机或 CI；不放入运行镜像。 |

### 2.4 镜像构建与 CI

| 文件 | 作用 |
| --- | --- |
| [Dockerfile](Dockerfile) | 基于 `debian:trixie-slim` 安装 OpenVPN、Git、OpenSSH、网络工具和 Python 等；复制容器程序、执行镜像内离线测试，以 `tini` 管理入口进程。裸启动默认显示帮助。 |
| [scripts/prepare-build-context.sh](scripts/prepare-build-context.sh) | 向全新的空目录复制允许构建的源码和两份容器测试，再经 HTTPS 下载公开 CA bundle。`build.sh` 和 CI 共用它。 |
| [scripts/publish-image-tags.sh](scripts/publish-image-tags.sh) | 根据已经推送的镜像完整 SHA-256 摘要生成前 8 位标签及 `latest`，验证标签指向原摘要，并输出 CI 摘要。使用 Docker Buildx，主要供 CI 调用。 |
| [.github/workflows/build-image.yml](.github/workflows/build-image.yml) | GitHub Actions 编排。PR 执行检查、测试和镜像构建；`main` 推送或在 `main` 手动运行时，验证通过后发布 GHCR。使用原生 ARM64 runner。 |
| [.dockerignore](.dockerignore) | Docker 构建上下文的过滤规则，默认排除所有文件，只允许指定程序、测试与公开 CA bundle。它与 Git 忽略规则各自独立。 |
| [.gitignore](.gitignore) | 排除私有配置、仓库工作区、缓存、日志、镜像归档等本机数据；只对根目录公开配置示例作例外处理。 |

### 2.5 公开配置示例

| 文件 | 表达什么 | 实际运行时使用的文件 |
| --- | --- | --- |
| [repositories.txt](repositories.txt) | 仓库清单格式示例，只含示例域名。 | 用户工作目录中的 `repo.txt`；兼容旧文件名 `repositories.txt`，两者同时存在时优先 `repo.txt`。 |
| [openvpn-cn.conf](openvpn-cn.conf) | `cn` 配置别名的 OpenVPN 示例，包含服务器和证书占位符。 | 用户工作目录中的同名真实配置。 |
| [openvpn-jp.conf](openvpn-jp.conf) | `jp` 配置别名的另一份示例。 | 用户工作目录中的同名真实配置。只需准备本次选择的配置。 |
| [vpn.auth](vpn.auth) | VPN 认证文件格式：两行，用户名与密码；公开版本是占位符。 | 用户工作目录中的真实 `vpn.auth`。 |
| [known_hosts.example](known_hosts.example) | 提示用户准备已核实的 SSH 服务器公共主机密钥，不含真实主机记录。 | 用户工作目录中的 `known_hosts`，或 `KNOWN_HOSTS_PATH` 指定的文件。 |

`cn`、`jp` 只是选项名称，不决定 VPN 服务器所在国家。SSH 私钥由 `SSH_KEY_PATH` 指定，默认在用户家目录的 `.ssh/id_ed25519`，没有对应的公开私钥示例。

### 2.6 测试文件

| 文件 | 主要验证什么 | 在哪里执行 |
| --- | --- | --- |
| [tests/test_helpers.py](tests/test_helpers.py) | 旧 VPN 配置处理、加密算法配置保留、DNS 解析及显式覆盖、快照哈希和符号链接记录。 | 宿主机 / CI；也复制到构建上下文，在镜像构建中执行。 |
| [tests/test_sync_repos.py](tests/test_sync_repos.py) | 清单解析、URL 限制、本地测试仓库首次克隆和快进更新、本地改动保护、拒绝分叉与符号链接、单仓库失败后继续。 | 宿主机 / CI；也在镜像构建中执行。 |
| [tests/test_prepare_files.py](tests/test_prepare_files.py) | 目录创建且保留原文件、缺失文件汇总、占位符阻止启动、挂载路径、旧清单与参数覆盖。用临时密钥和替代 `container` 命令隔离实际环境。 | 宿主机 / CI，不复制到镜像构建上下文。 |
| [tests/test_image_scripts.py](tests/test_image_scripts.py) | 完整摘要拉取、从镜像摘要生成标签、发布参数校验。用替代 `container` / `docker` 命令检查调用。 | 宿主机 / CI，不复制到镜像构建上下文。 |

## 3. Python 脚本之间的关系

图中实线表示启动程序或事件调用，虚线表示导入函数或调用模块能力。`entrypoint.sh` 还负责 VPN 启动、同步分支和最终清理。

```mermaid
flowchart TD
    prepare["prepare-files.sh（宿主机）"] --> files["scripts/prepare_files.py"]
    launcher["run-repos.sh / run-sync.sh（宿主机）"] --> files
    files -. "导入 canonical_url / parse_list" .-> sync["sync_repos.py"]
    launcher --> ctr["container run"]
    ctr --> entry["tini → entrypoint.sh（容器内）"]
    entry -. "normalize / write_manifest" .-> helpers["vpn_helpers.py"]
    entry --> ovpn["OpenVPN"]
    ovpn -->|"route-up / route-pre-down / down"| hook["dns-hook.py"]
    hook -. "导入 dns_config" .-> helpers
    entry -->|"多仓库模式，VPN 就绪后"| sync
    sync --> git["git / ssh / getent / ip 等系统命令"]
    check["scripts/check_public_files.py（本机 / CI）"] --> tracked["检查公开源码与示例文件"]
```

`sync_repos.py` 被宿主机导入时，只提供函数，不自动开始拉取；真正的同步由命令行入口 `main()` 触发。`dns-hook.py` 则在顶层读取 OpenVPN 环境变量并处理事件，设计用途是回调可执行文件。

## 4. 两种同步模式的完整执行顺序

### 4.1 多仓库模式：保留完整 Git 工作区

```mermaid
sequenceDiagram
    participant H as macOS 启动器
    participant P as prepare_files.py
    participant E as 容器 entrypoint.sh
    participant V as OpenVPN
    participant D as dns-hook.py
    participant S as sync_repos.py
    participant R as 宿主机 repos/ 挂载
    H->>P: 离线检查配置和 repo.txt
    P-->>H: 检查通过
    H->>E: container run + 挂载 + NET_ADMIN
    E->>E: 检查清单、准备凭据、兼容处理 VPN 配置
    E->>V: 启动选中的 VPN
    V->>D: route-up
    D-->>E: 设置容器 DNS，创建 routes-ready
    E->>E: 等待 OpenVPN 初始化完成
    E->>S: --list /run/config/repositories.txt --root /repos
    loop 按清单顺序处理
        S->>S: 主机验证 + 工作区检查
        S->>R: git clone 或 git pull --ff-only
    end
    S-->>E: 写入 /out/repos/latest.json，返回退出码
    E->>V: 退出清理时终止 VPN
```

默认结果是 `$WORK_DIR/repos/<仓库目录>/`，包含 `.git`。容器退出并被 `--rm` 删除后，这些挂载文件仍在宿主机。

### 4.2 单仓库快照模式：导出文件，不包含 .git

`run-sync.sh` 与多仓库模式共用 VPN 连接过程。入口在连接前复用 `sync_repos.canonical_url()` 规范化 URL，不调用多仓库的 `run_batch()`；VPN 就绪后执行：

1. 验证主机 IPv4 路由经过 `tun0`，用 `git ls-remote` 验证指定分支可读。
2. 在 `/cache/repository.git` 维护 bare 仓库，浅 fetch 指定分支；缓存属于其他仓库时拒绝继续。
3. 用 `git archive` 将精确提交导出到 `/out/.staging-*` 临时目录。
4. 通过 `vpn_helpers.write_manifest()` 生成文件哈希清单。
5. 移动到 `/out/snapshots/<运行标识>/`，再用内嵌 Python 原子替换 `/out/latest` 符号链接。

宿主机输出为 `$WORK_DIR/output/latest/repository/` 和相邻的 `manifest.json`。旧成功快照保留；新的完整导出成功后才更新 `latest`。这一模式的 Git fetch 和 archive 编排主要写在 Shell 中。

`entrypoint.sh` 中几段很短的 `python3 - <<'PY'` 代码还有明确用途：校验并写入两行认证副本、调用 manifest 函数、替换 `latest` 链接。另有 `python3 -c` 复用 URL 解析。它们与独立 `.py` 文件一起构成实际 Python 调用链。

| 比较项 | `run-repos.sh` | `run-sync.sh` |
| --- | --- | --- |
| 输入 | `repo.txt`，可列多个仓库 | 一个 URL 和分支；默认分支参数为 `main` |
| Git 工作位置 | `/repos/<目录>` 普通工作区 | `/cache/repository.git` bare 缓存 |
| 主执行逻辑 | `sync_repos.py` | `entrypoint.sh` 的快照分支 |
| 持久产物 | 包含 `.git` 的工作区、逐仓库 JSON 报告 | 无 `.git` 的文件快照、manifest、快照历史 |
| 后续更新 | 原工作区快进拉取 | 再次 fetch 后生成新快照 |
| 适用需求 | 直接维护宿主机上的多个资料仓库 | 需要纯文件副本和逐文件哈希记录 |

# 项目地址
- [codex-knowledge-update](https://github.com/chunyiw8080/codex-knowledge-update)

# 使用指南
下载这份 [SKILL.md](https://github.com/chunyiw8080/codex-knowledge-update/blob/main/skills/SKILL.md)，交给你的 Agent，让他帮你部署就可以。