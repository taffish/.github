# TAFFISH

[English](https://github.com/taffish) · [中文](https://github.com/taffish/.github/blob/main/profile/README.cn.md) · [官网](https://taffish.com/)

**Don’t just run it. Reproduce it.**

TAFFISH 把生物信息学工具和轻量流程封装成带版本号的 Shell 命令。装好 FastQC 后，用一行命令就能检查当前目录中的测序文件。

```sh
taf-fastqc-v0.12.1-r1 fastqc reads.fq.gz
```

同事拿到脚本，一眼就能读出 FastQC 版本（`0.12.1`）和 TAFFISH 封装修订号（`r1`）。只要保留这版安装，装了新版后仍能调用原来的命令。你可以继续使用熟悉的 Shell 脚本、HPC 作业和工作流。

<a id="目录"></a>

**[浏览 Hub](https://taffish.github.io/zh/) · [安装与试用](#安装与试用) · [完整文档](https://github.com/taffish/taffish-docs/blob/main/README.cn.md) · [使用 AI 助手](#使用-ai-助手) · [容器镜像](#面向开发者的容器镜像) · [阅读论文](#论文与开源)**

<a id="面向用户"></a>
<a id="flow-门户与案例"></a>

## 从这里开始

<a id="主要入口"></a>

| 我想做什么 | 从这里进入 |
| --- | --- |
| 不准备数据，先试跑一个工具 | [试用 FastQC](#试用-fastqc) · [快速开始](https://github.com/taffish/taffish-docs/blob/main/zh/quick-start.cn.md) |
| 查参数、生成命令草稿 | [按任务搜索](https://taffish.github.io/zh/tasks/) · [试用 Scanpy 1.13.1-r1](https://taffish.github.io/zh/apps/scanpy/1.13.1-r1/) |
| 看多条命令怎样组成一次分析 | [工作流目录](https://taffish.github.io/zh/flows/) · [RNA-seq 完整案例](https://taffish.github.io/rnaseq-flows/) |
| 和同事分享命令、输入和设置 | [复现指南](https://taffish.github.io/zh/knowledge/) · [FastQC 记录模板](https://taffish.github.io/data/fastqc/0.12.1-r1/record.json) |

<a id="安装入口"></a>
<a id="试用一个工具"></a>

## 安装与试用

**选择安装范围**

- <a id="个人安装仅供当前用户使用"></a>**个人安装（推荐）** 仅供当前账户使用，无需管理员权限。下方 GitHub 和 Gitee 命令任选一条，均从 `main` 下载安装器。
- <a id="整台设备供所有用户使用"></a>**系统级安装** 供整台设备上的所有用户使用，需要管理员权限。请按[主仓库的全局安装步骤](https://github.com/taffish/taffish/blob/main/README-CN.md#标准安装)操作，或查看[系统管理员指南](https://github.com/taffish/taffish-docs/blob/main/zh/system-administration.cn.md#系统级安装-taffish)。

即使核心程序已全局安装，`taf` 仍默认管理个人 App。管理共享 App 时请显式加上 `--system`。

[固定版本](https://github.com/taffish/taffish-docs/blob/main/zh/quick-start.cn.md#install) · [离线安装](https://github.com/taffish/taffish/blob/main/README-CN.md#本地或离线安装)

- **Apple Silicon Mac** 需要 macOS 15 或更新版本和 `curl`。
- **Linux x86-64** 需要 glibc 2.17 或更新版本、`curl`、`tar`、`gzip` 和[相应内核支持](https://github.com/taffish/taffish/blob/main/install/README-CN.md#依赖)。请先阅读 [LispWorks 运行时条款](https://github.com/taffish/taffish/blob/main/licenses/LISPWORKS-RUNTIME.txt)。按第 2 版条款，安装或使用即表示接受。不同意时请勿安装或使用。

从 0.13.1 起，标准个人安装会在交互式 Bash 或 Zsh 中按需[设置 PATH](https://github.com/taffish/taffish/blob/main/install/README-CN.md#path)，并默认链接[随包 Skill](https://github.com/taffish/taffish-docs/blob/main/zh/agent-skill.cn.md)。在末尾的 `)` 前加 `--dry-run` 可预览。加 `--no-modify-path` 或 `--no-skill` 可分别跳过对应步骤。

### GitHub

```sh
(f=$(mktemp) && trap 'rm -f "$f"' EXIT && curl -fsSL -o "$f" https://raw.githubusercontent.com/taffish/taffish/main/install/install-taffish.sh && sh "$f" --user)
```

<a id="中国地区使用-gitee"></a>

### Gitee

此镜像为首次创建的配置选用中国区索引，已有配置会保留。

```sh
(f=$(mktemp) && trap 'rm -f "$f"' EXIT && curl -fsSL -o "$f" https://gitee.com/taffish-org/taffish/raw/main/install/install-taffish.gitee.sh && sh "$f" --user)
```

<a id="让新终端也能找到命令"></a>

### PATH 与安装验证

打开新终端，或按安装器提示设置当前终端的 PATH。用 `command -v taf` 和 `taf --version` 核对路径与版本。若只有索引刷新失败（`update=warning`），检查网络后按原安装范围重试。个人安装运行 `taf update --user`，系统级安装由管理员运行 `sudo taf update --system`。[故障排查](https://github.com/taffish/taffish-docs/blob/main/zh/troubleshooting.cn.md#post-install)

### 试用 FastQC

以下示例为当前账户安装 FastQC。若核心程序已全局安装，请先将[个人 App 目录加入 PATH](https://github.com/taffish/taffish-docs/blob/main/zh/system-administration.cn.md#系统与用户混合部署)。

请先准备 Git、网络连接，以及 Docker、Podman 或 Apptainer 中的一个可用后端。最后一行首次运行时可能需要下载镜像。已安装此版 FastQC 时跳过安装行。

```sh
taf doctor --init --user
taf update --user
taf install --user fastqc 0.12.1-r1
taf-fastqc-v0.12.1-r1 -- --version
```

预期输出为 `FastQC v0.12.1`。分隔符 `--` 把版本查询交给 FastQC，去掉它则查看封装版本。想先看看页首示例将使用的镜像、挂载和参数，可以预览生成的 Shell，整个过程不会执行 FastQC。

```sh
taf-fastqc-v0.12.1-r1 --compile fastqc reads.fq.gz
```

<a id="taffish-提供什么"></a>
<a id="taffish-hub-如何运行"></a>

## 各部分如何配合

1. 在 [Hub](https://taffish.github.io/zh/) 浏览 App。使用 0.13.1 或更新版本时，也可用 `taf search 'quality control' --compact` 在本地[索引](https://github.com/taffish/taffish-index)里按用途搜索。用 `taf update` 刷新本地副本。
2. 选定版本。若有对应的[参数资料](https://github.com/taffish/taffish-docs/blob/main/zh/app-interfaces.cn.md)，索引会推荐随包文件或 [Interface Catalog](https://github.com/taffish/interface-catalog) 中的修订。资料可独立更新，各版本的覆盖范围可能不同。
3. 用 `taf` 安装，`taffish` 编译器将 App 的 TAF 源码转换成 Shell。Hub 可以生成命令草稿，是否执行由你决定，分析在自己的环境里运行。

### 使用 AI 助手

> 这条命令固定了哪个发行版？要让同事复现这份报告，我还需要记录什么？

助手可以从[公开版本记录](https://taffish.github.io/ai/fastqc/0.12.1-r1/index.md)开始，或按 [Skill](https://github.com/taffish/taffish-docs/blob/main/zh/agent-skill.cn.md) 核对输入和配置。只查看本机情况时，用 `readonly` 模式[连接 MCP](https://github.com/taffish/taffish-docs/blob/main/zh/mcp-clients.cn.md)。默认 `classic` 模式允许管理写入，关闭分析执行。运行符合条件的计划需要 `execute` 连接，并由你逐次独立批准。[MCP 指南](https://github.com/taffish/taffish-docs/blob/main/zh/taffish-mcp.cn.md) · [AI 阅读入口](https://taffish.github.io/llms.txt)

## 主要能力与指南

| 仓库 | 可以找到什么 |
| --- | --- |
| [TAFFISH Core](https://github.com/taffish/taffish) | 命令行工具、编译器、MCP 服务和[发布版本](https://github.com/taffish/taffish/releases) |
| [TAFFISH Docs](https://github.com/taffish/taffish-docs/blob/main/README.cn.md) | [TAF 教程](https://github.com/taffish/taffish-docs/blob/main/zh/taf-script-tutorial.cn.md)、[App 管理](https://github.com/taffish/taffish-docs/blob/main/zh/taffish-hub.cn.md)与[安全模型](https://github.com/taffish/taffish-docs/blob/main/zh/security-model.cn.md) |
| [Hub 网页](https://github.com/taffish/taffish.github.io) | App 浏览、参数指南与命令预览的实现 |

## 面向开发者的容器镜像

TAFFISH Hub 收录的所有版本化工具镜像均发布于 [GitHub Container Registry](https://github.com/orgs/taffish/packages)，并同步至 [Docker Hub](https://hub.docker.com/u/taffish)。

欢迎开发者直接使用这些镜像构建自己的应用、工作流和容器镜像，无需安装 TAFFISH。

```sh
# GitHub Container Registry
docker pull ghcr.io/taffish/fastqc:0.12.1-r1

# Docker Hub
docker pull taffish/fastqc:0.12.1-r1
```

建议使用明确的版本标签，便于复现工具环境。第三方软件保留各自的原始许可证。

<a id="面向-app-开发者"></a>

## 开发与参与

你可以[封装工具](https://github.com/taffish/taffish-docs/blob/main/zh/app-developer-guide.cn.md)或[把多条命令组合成 Flow](https://github.com/taffish/taffish-docs/blob/main/zh/taf-flow-developer-guide.cn.md)，留在本地使用。官方 Hub 由组织成员审核收录。推荐 App 请联系 [support@taffish.com](mailto:support@taffish.com)。

[提问或分享工作流](https://github.com/taffish/taffish/discussions) · [反馈核心问题](https://github.com/taffish/taffish/issues)

<a id="论文"></a>
<a id="项目状态"></a>

## 论文与开源

Kaiyuan Han 等：[TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825)。
*Bioinformatics*. 2026;42(12):btag825.

核心实现以 [Apache License 2.0](https://github.com/taffish/taffish/blob/main/LICENSE) 开源；
封装的第三方工具保留各自的许可证。
TAFFISH 全称为 **Tools And Flows Framework Intensify SHell**。
