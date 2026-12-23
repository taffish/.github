# TAFFISH

[English](README.md) | [中文](README.cn.md) · [官网](https://taffish.com)

**Don’t just run it. Reproduce it.**

TAFFISH 把生物信息学工具和轻量流程封装成带版本号的命令，可以直接用于现有的 Shell 脚本、HPC 作业和工作流。

例如，`taf-fastqc-v0.12.1-r1` 同时指定 FastQC `0.12.1` 和 TAFFISH 的第 1 个封装修订。保留这版安装，旧脚本就能在新版本发布后继续调用它。

<a id="目录"></a>

**[浏览 Hub](https://taffish.github.io/zh/) · [安装与试用](#安装与试用) · [使用 AI 助手](#使用-ai-助手) · [完整文档](https://github.com/taffish/taffish-docs/blob/main/README.cn.md) · [阅读论文](https://doi.org/10.1093/bioinformatics/btag825)**

<a id="面向用户"></a>
<a id="flow-门户与案例"></a>

## 从这里开始

<a id="主要入口"></a>

| 我想…… | 从这里进入 |
| --- | --- |
| 运行第一个工具 | [快速开始](https://github.com/taffish/taffish-docs/blob/main/zh/quick-start.cn.md)或[试用下方的 FastQC 示例](#试用-fastqc) |
| 查参数或生成命令草稿 | [试用 Scanpy 1.13.1-r1 的用法指南](https://taffish.github.io/zh/apps/scanpy/1.13.1-r1/) |
| 查看工作流和示例报告 | [工作流目录](https://taffish.github.io/zh/flows/) · [RNA-seq 完整案例](https://taffish.github.io/rnaseq-flows/) |
| 复现一次分析 | [复现指南](https://taffish.github.io/zh/knowledge/) · [FastQC 记录模板](https://taffish.github.io/data/fastqc/0.12.1-r1/record.json) |
| 了解 TAFFISH 的工作原理 | [各部分如何配合](#各部分如何配合) · [核心源码](https://github.com/taffish/taffish) |
| 询问用法或分享工作流 | [GitHub Discussions](https://github.com/taffish/taffish/discussions) |

<a id="安装入口"></a>
<a id="试用一个工具"></a>

## 安装与试用

选择 [GitHub](#github)、[Gitee](#gitee) 或[本地离线安装](https://github.com/taffish/taffish/blob/main/README-CN.md#本地或离线安装)。
官方安装包包含 `taf`、`taffish` 和 `taffish-mcp`。安装和验证这三个命令无需另装 Lisp 或容器后端。

| 支持平台 | 在线安装要求 |
| --- | --- |
| Apple Silicon Mac，macOS 15 及以上 | `curl` |
| Linux x86-64，glibc 2.17 及以上 | `curl`、`tar`、`gzip` 和[启动进程所需的内核支持](https://github.com/taffish/taffish/blob/main/install/README-CN.md#依赖) |

**个人安装**请从下方选择一段完整运行。两段命令均从 `main` 获取安装器，版本随发布变化。可直接下载 [0.13.0 平台包](https://github.com/taffish/taffish/releases/tag/v0.13.0)。需要固定版本或共享部署时请看[安装说明](https://github.com/taffish/taffish/blob/main/README-CN.md#快速安装)。

**Linux 用户**请先阅读对应包的 [LispWorks 运行时条款](https://github.com/taffish/taffish/blob/main/licenses/LISPWORKS-RUNTIME.txt)。0.13.0 第 2 版条款规定，安装或使用即表示接受，安装器告知后会直接继续。不同意时请勿安装或使用。旧包可能需要显式确认。

**0.13.0 随包 Skill** 在标准个人安装时默认链接到 `~/.agents/skills/` 和 `~/.claude/skills/`。若要跳过，在 `--user` 后加 `--no-skill`。同一安装后续升级会沿用这一选择。

### GitHub

```sh
(
  installer=$(mktemp "${TMPDIR:-/tmp}/taffish-install.XXXXXXXX") || exit 1
  trap 'rm -f "$installer"' EXIT
  curl -fsSL -o "$installer" https://raw.githubusercontent.com/taffish/taffish/main/install/install-taffish.sh &&
    sh "$installer" --user
)
```

<a id="中国地区使用-gitee"></a>

### Gitee

GitHub 下载较慢时可用此镜像。首次创建配置时，安装器会选用中国区索引。

```sh
(
  installer=$(mktemp "${TMPDIR:-/tmp}/taffish-install.XXXXXXXX") || exit 1
  trap 'rm -f "$installer"' EXIT
  curl -fsSL -o "$installer" https://gitee.com/taffish-org/taffish/raw/main/install/install-taffish.gitee.sh &&
    sh "$installer" --user
)
```

<a id="个人安装仅供当前用户使用"></a>
<a id="整台设备供所有用户使用"></a>
<a id="让新终端也能找到命令"></a>

### PATH 与安装验证

按安装方式选一行。下面的 FastQC 示例采用个人安装，因此两种配置都让个人 App 命令优先于共享版本。

- **个人安装**：`export PATH="$HOME/.local/bin:$HOME/.local/share/taffish/bin:$PATH"`
- **系统级安装**：`export PATH="$HOME/.local/share/taffish/bin:/usr/local/bin:$PATH"`

用 `command -v taf` 和 `taf --version` 核对路径和版本。若要在新终端中保留设置，
请把同一行命令写入 Shell 启动文件，安装器不会自动修改它。

其他安装方式与维护细节见[本地离线安装](https://github.com/taffish/taffish/blob/main/README-CN.md#本地或离线安装)、
[固定版本](https://github.com/taffish/taffish/blob/main/install/README-CN.md#安装入口)、
[升级说明](https://github.com/taffish/taffish/blob/main/install/README-CN.md#升级和移除)和
[校验与验签](https://github.com/taffish/taffish/blob/main/install/README-CN.md#发布验签)。

### 试用 FastQC

试用容器化工具还需要 Git、网络连接，以及 Docker、Podman 或 Apptainer 中任意一个
可用后端。无论上面选择哪种核心安装方式，下面的示例都**仅为当前账号安装** FastQC，
再查看版本号，不需要准备输入数据。

```sh
taf doctor --init --user
taf update --user
taf install --user fastqc 0.12.1-r1
taf-fastqc-v0.12.1-r1 -- --version
```

第一行补建个人目录，包括 Apptainer 的 SIF 缓存。首次将容器镜像转换为 SIF 时还需要 `mksquashfs`。

第一个 `--` 把 `--version` 传给容器里的 FastQC，预期输出 `FastQC v0.12.1`。首次运行可能需要下载镜像。去掉 `--` 可查看封装版本，包含修订号 `r1`。

系统级安装核心不会让后续 `taf` 命令自动使用系统范围。若要共享这个 App，应由管理员
改用 `sudo taf update --system` 和 `sudo taf install --system fastqc 0.12.1-r1`；
普通用户随后正常运行已安装命令即可。后端和缓存权限见
[共享安装指南](https://github.com/taffish/taffish-docs/blob/main/zh/system-administration.cn.md)。

实际分析时，在存有你自己的 `reads.fq.gz` 的目录中，可以先查看将要执行的命令：

```sh
taf-fastqc-v0.12.1-r1 --compile fastqc reads.fq.gz
```

紧跟在封装命令名后的 `--compile` 会输出生成的 shell，包括容器镜像、挂载和工具参数，
不会运行 FastQC 或下载镜像。去掉 `--compile`，才会执行分析，并在输入文件旁生成
FastQC 报告：

```sh
taf-fastqc-v0.12.1-r1 fastqc reads.fq.gz
```

同一条带版本的命令也可以放进 shell 脚本或工作流系统。
编译预览用于检查执行方式，不代表数据或分析结果已经通过验证。

<a id="taffish-提供什么"></a>
<a id="taffish-hub-如何运行"></a>

## 各部分如何配合

1. **App 封装工具或工作流。** `.taf` 源码描述执行过程，`taffish.toml` 记录版本、封装修订号和依赖。
   工作流（Flow）可以组合多条带版本的命令。
2. **[Index](https://github.com/taffish/taffish-index) 关联每个发行版及其资源。** Hub 与命令行共用同一份版本目录。
   若该版有推荐的结构化描述（`help-v1`），Index 会指定随包文件或 [Interface Catalog](https://github.com/taffish/interface-catalog) 中的对应修订。0.13.0 可以单独更新参数资料，保留原有 App 版本。
3. **在 Hub 准备命令。** [按任务或参数搜索](https://taffish.github.io/zh/tasks/)，选择对应版本、试填参数并复制命令草稿。
   各版本的收录情况不同，未列出的参数请查该版原始帮助。网页不执行分析。
4. **在自己的环境中运行。** `taf` 安装选定版本，`taffish` 编译器将 TAF 源码转换为 Shell 命令。
   容器化命令按 App 支持情况使用 Docker、Podman 或 Apptainer。

[系统架构](https://github.com/taffish/taffish/blob/main/docs/architecture/README.zh-CN.md) · [Hub 网页源码](https://github.com/taffish/taffish.github.io)

### 使用 AI 助手

> 我的脚本里有一条 `taf-fastqc-v0.12.1-r1 fastqc reads.fq.gz`。
> 它固定了哪个工具版本和封装修订号？要让别人复现这份报告，我还需要记录什么？

- **查公开资料。** 能访问网页的 AI 助手可以从 [Hub 的 AI 阅读入口](https://taffish.github.io/llms.txt)
  找到[对应版本](https://taffish.github.io/ai/fastqc/0.12.1-r1/index.md)和[空白复现记录模板](https://taffish.github.io/data/fastqc/0.12.1-r1/record.json)，无需在本机安装 TAFFISH 或连接 MCP。
- **用随包 Skill 整理记录。** [*Reproducible Bioinformatics*](https://github.com/taffish/taffish-docs/blob/main/zh/agent-skill.cn.md) 引导兼容的助手逐项核对命令、输入文件校验值、
  运行环境和预期输出。先在客户端确认加载了随包副本。仅凭命令相同，还不能确认两次结果一致。
- **用 MCP 核对本机。** [`taffish-mcp` 服务](https://github.com/taffish/taffish-docs/blob/main/zh/taffish-mcp.cn.md)通过模型上下文协议（MCP）
  让助手检查已安装版本、预览调用。只需查看时，请显式选择 `readonly`。默认的 `classic` 模式允许管理写入，关闭分析执行。
  要运行符合条件的计划，需另行配置 `execute` 连接，并由用户在独立终端逐次核对批准。

## 主要能力与指南

| 能力 | 可以做什么 | 详细说明 |
| --- | --- | --- |
| App 管理 | 查找、安装和升级工具，在脚本中使用明确版本。 | [Hub 使用指南](https://github.com/taffish/taffish-docs/blob/main/zh/taffish-hub.cn.md) |
| App 接口 | 按版本查看命令入口、参数类型和用法示例。 | [用法词典](https://taffish.github.io/zh/tasks/) · [App 接口指南](https://github.com/taffish/taffish-docs/blob/main/zh/app-interfaces.cn.md) |
| AI 助手 | 用 Skill 复核分析记录，用 MCP 核对本机安装。 | [AI 阅读入口](https://taffish.github.io/llms.txt) · [MCP 指南](https://github.com/taffish/taffish-docs/blob/main/zh/taffish-mcp.cn.md) · [客户端配置](https://github.com/taffish/taffish-docs/blob/main/zh/mcp-clients.cn.md) |
| TAF 脚本 | 在 `.taf` 源码中描述和组合命令，再编译为 shell。 | [TAF 教程](https://github.com/taffish/taffish-docs/blob/main/zh/taf-script-tutorial.cn.md) |
| 容器后端 | 使用 Docker、Podman 或 Apptainer 运行容器化 App，具体支持情况以该 App 为准。 | [后端配置](https://github.com/taffish/taffish-docs/blob/main/zh/quick-start.cn.md#容器后端) |
| Flow 与报告 | 将带版本的 App 组合成工作流，查看示例报告。 | [Flow 指南](https://github.com/taffish/taffish-docs/blob/main/zh/taf-flow-developer-guide.cn.md) |
| 交互式 App | 部分 App 提供浏览器界面或桌面会话；后端、端口和访问要求见各 App 帮助。 | [示例：Cytoscape](https://github.com/taffish/cytoscape/blob/v3.10.5-r1/docs/help.md) |
| 验证信息 | 查看已记录的源码提交、镜像摘要和各后端 smoke 结果；这些检查不等于科学验证。 | [安全与信任模型](https://github.com/taffish/taffish-docs/blob/main/zh/security-model.cn.md) |
| 部署与诊断 | 配置个人或共享安装、镜像源和缓存，用 `taf doctor` 检查本地问题。 | [系统管理](https://github.com/taffish/taffish-docs/blob/main/zh/system-administration.cn.md) · [故障排查](https://github.com/taffish/taffish-docs/blob/main/zh/troubleshooting.cn.md) |

[文档总览](https://github.com/taffish/taffish-docs/blob/main/README.cn.md)提供完整用户与开发指南；
具体版本的变化见[核心发布记录](https://github.com/taffish/taffish/releases)。

<a id="面向-app-开发者"></a>

## 开发与参与

封装工具请读 [App 开发指南](https://github.com/taffish/taffish-docs/blob/main/zh/app-developer-guide.cn.md)，
组合流程请读 [Flow 开发指南](https://github.com/taffish/taffish-docs/blob/main/zh/taf-flow-developer-guide.cn.md)。
开发和使用自己的 App 不要求先发布到官方 Hub。

官方 Hub 目前由组织成员管理发布。推荐收录软件或讨论参与维护，请联系
[support@taffish.com](mailto:support@taffish.com)。软件问题请在对应仓库反馈；
核心问题可提交到 [taffish/taffish](https://github.com/taffish/taffish/issues)。

<a id="论文"></a>
<a id="项目状态"></a>

## 论文与开源

Kaiyuan Han 等：[TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825)。
*Bioinformatics*. 2026;42(12):btag825.

核心实现以 [Apache License 2.0](https://github.com/taffish/taffish/blob/main/LICENSE) 开源；
封装的第三方工具保留各自的许可证。
TAFFISH 全称为 **Tools And Flows Framework Intensify SHell**。
