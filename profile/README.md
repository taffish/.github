# TAFFISH

[English](https://github.com/taffish) · [中文](https://github.com/taffish/.github/blob/main/profile/README.cn.md) · [Website](https://taffish.com/)

**Don’t just run it. Reproduce it.**

TAFFISH packages bioinformatics tools and lightweight workflows as versioned shell commands. After installing FastQC, you can check a file in your working directory with one line.

```sh
taf-fastqc-v0.12.1-r1 fastqc reads.fq.gz
```

A colleague reading your script can see the FastQC version (`0.12.1`) and the TAFFISH packaging revision (`r1`). Keep that release installed and the command still selects that release when you add a newer version. Use it in a shell script, an HPC job or a workflow you already run.

<a id="table-of-contents"></a>

**[Browse the Hub](https://taffish.github.io/en/) · [Install and try](#install-and-try) · [Documentation](https://github.com/taffish/taffish-docs) · [AI assistance](#working-with-an-ai-assistant) · [Container Images](#container-images-for-developers) · [Paper](#paper-and-open-source)**

<a id="for-users"></a>
<a id="flow-portal-and-examples"></a>

## Start Here

| What would you like to do? | Start here |
| --- | --- |
| Run a tool without preparing data | [Try FastQC](#try-fastqc) · [Quick Start](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md) |
| Look up a parameter and draft a command | [Search by task](https://taffish.github.io/en/tasks/) · [Try Scanpy 1.13.1-r1](https://taffish.github.io/en/apps/scanpy/1.13.1-r1/) |
| See how commands fit into an analysis | [Flow directory](https://taffish.github.io/en/flows/) · [RNA-seq case study](https://taffish.github.io/rnaseq-flows/) |
| Share a command with its inputs and settings | [Reproduction guide](https://taffish.github.io/en/knowledge/) · [FastQC record template](https://taffish.github.io/data/fastqc/0.12.1-r1/record.json) |

<a id="installation"></a>
<a id="try-a-tool"></a>

## Install and Try

**Choose an installation scope**

- <a id="for-your-account-only"></a>**Personal install (recommended)** covers your account only and requires no administrator privileges. Choose either the GitHub or Gitee command below. Both download the installer from `main`.
- <a id="for-all-users-on-the-machine"></a>**System-wide install** makes TAFFISH available to everyone on the machine and requires administrator privileges. Follow the [system-wide instructions in the Core repository](https://github.com/taffish/taffish/blob/main/README.md#standard-install) or the [system administrator guide](https://github.com/taffish/taffish-docs/blob/main/en/system-administration.en.md#install-taffish-system-wide).

Even when the core is installed system-wide, `taf` manages your personal Apps by default. Specify `--system` to manage shared Apps.

[Install a fixed version](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install) · [Install offline](https://github.com/taffish/taffish/blob/main/README.md#local-or-offline-install)

- **Apple Silicon Mac** with macOS 15 or later requires `curl`.
- **Linux x86-64** requires glibc 2.17 or later, `curl`, `tar`, `gzip` and [kernel support](https://github.com/taffish/taffish/blob/main/install/README.md#requirements). Read the [LispWorks runtime terms](https://github.com/taffish/taffish/blob/main/licenses/LISPWORKS-RUNTIME.txt) first. Installation or use constitutes acceptance under revision 2. If you disagree, do not install or use the package.

Starting with 0.13.1, standard personal installs can [set PATH](https://github.com/taffish/taffish/blob/main/install/README.md#path) in interactive Bash or Zsh and link the [bundled Skill](https://github.com/taffish/taffish-docs/blob/main/en/agent-skill.en.md) by default. Add `--dry-run` before the final `)` to preview, or `--no-modify-path` or `--no-skill` to skip the corresponding step.

### GitHub

```sh
(f=$(mktemp) && trap 'rm -f "$f"' EXIT && curl -fsSL -o "$f" https://raw.githubusercontent.com/taffish/taffish/main/install/install-taffish.sh && sh "$f" --user)
```

<a id="china--gitee"></a>

### Gitee

This mirror uses the China Index for new configurations and preserves existing settings.

```sh
(f=$(mktemp) && trap 'rm -f "$f"' EXIT && curl -fsSL -o "$f" https://gitee.com/taffish-org/taffish/raw/main/install/install-taffish.gitee.sh && sh "$f" --user)
```

<a id="keep-path-available-in-new-terminals"></a>

### PATH and Verification

Open a new terminal or follow the installer’s PATH instructions. Check the path and version with `command -v taf` and `taf --version`. If only the Index refresh failed (`update=warning`), check connectivity and retry in the original scope. Run `taf update --user` for a personal install. For a system-wide install, an administrator runs `sudo taf update --system`. [Troubleshooting](https://github.com/taffish/taffish-docs/blob/main/en/troubleshooting.en.md#post-install)

### Try FastQC

This example installs FastQC for your account. If the core is installed system-wide, [add your personal App directory to PATH](https://github.com/taffish/taffish-docs/blob/main/en/system-administration.en.md#mixed-system-and-user-deployments) first.

You’ll need Git, network access and a working Docker, Podman or Apptainer backend. The last command may download an image on first use. Skip the install line if you already have this release.

```sh
taf doctor --init --user
taf update --user
taf install --user fastqc 0.12.1-r1
taf-fastqc-v0.12.1-r1 -- --version
```

Expect `FastQC v0.12.1`. The separator `--` passes the version request to FastQC. Omit it to see the wrapper version. To inspect the image, mounts and arguments for the example above without running FastQC, preview the generated shell.

```sh
taf-fastqc-v0.12.1-r1 --compile fastqc reads.fq.gz
```

<a id="what-taffish-provides"></a>
<a id="how-taffish-hub-works"></a>

## How It Fits Together

1. Find an App on the [Hub](https://taffish.github.io/en/) or search your local [Index](https://github.com/taffish/taffish-index) by task with `taf search 'quality control' --compact` (0.13.1 or later). Use `taf update` to refresh that copy.
2. Choose a release. Where available, the Index recommends a [parameter guide](https://github.com/taffish/taffish-docs/blob/main/en/app-interfaces.en.md) bundled with that release or supplied by the [Interface Catalog](https://github.com/taffish/interface-catalog). You can update the guide independently. Coverage varies by version.
3. Install with `taf`. The `taffish` compiler turns the App’s TAF source into shell. You run the command in your own environment. The Hub prepares drafts, and you decide what to run.

### Working with an AI assistant

> Which release does this command use? What else should I record so someone can reproduce the report?

An assistant can start from the [public release record](https://taffish.github.io/ai/fastqc/0.12.1-r1/index.md) or use the [Skill](https://github.com/taffish/taffish-docs/blob/main/en/agent-skill.en.md) to review your inputs and settings. For local checks, [connect MCP](https://github.com/taffish/taffish-docs/blob/main/en/mcp-clients.en.md) in `readonly` mode. The default `classic` mode permits management writes and disables execution. Running an eligible plan requires an `execute` connection and your independent approval for each run. [MCP guide](https://github.com/taffish/taffish-docs/blob/main/en/taffish-mcp.en.md) · [AI reading guide](https://taffish.github.io/llms.txt)

## Capabilities and Guides

| Repository | What you’ll find |
| --- | --- |
| [TAFFISH Core](https://github.com/taffish/taffish) | Command-line tools, compiler, MCP server and [releases](https://github.com/taffish/taffish/releases) |
| [TAFFISH Docs](https://github.com/taffish/taffish-docs) | [TAF tutorial](https://github.com/taffish/taffish-docs/blob/main/en/taf-script-tutorial.en.md), [App management](https://github.com/taffish/taffish-docs/blob/main/en/taffish-hub.en.md) and [security model](https://github.com/taffish/taffish-docs/blob/main/en/security-model.en.md) |
| [Hub website](https://github.com/taffish/taffish.github.io) | Source for the App browser, parameter guides and command previews |

## Container Images for Developers

All versioned tool images in the TAFFISH Hub are published on [GitHub Container Registry](https://github.com/orgs/taffish/packages) and mirrored to [Docker Hub](https://hub.docker.com/u/taffish).

Developers are welcome to use these images directly in their own applications, workflows and container builds. No TAFFISH installation is required.

```sh
# GitHub Container Registry
docker pull ghcr.io/taffish/fastqc:0.12.1-r1

# Docker Hub
docker pull taffish/fastqc:0.12.1-r1
```

We recommend using explicit version tags for reproducibility. Third-party software retains its original license.

<a id="for-app-developers"></a>

## Develop and Contribute

[Package a tool](https://github.com/taffish/taffish-docs/blob/main/en/app-developer-guide.en.md) or [combine commands into a Flow](https://github.com/taffish/taffish-docs/blob/main/en/taf-flow-developer-guide.en.md). You can use both privately. Organization members review submissions to the official Hub. To propose an App, contact [support@taffish.com](mailto:support@taffish.com).

[Ask a question or share a workflow](https://github.com/taffish/taffish/discussions) · [Report a Core issue](https://github.com/taffish/taffish/issues)

<a id="paper"></a>
<a id="project-status"></a>

## Paper and Open Source

Kaiyuan Han et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825).
*Bioinformatics*. 2026;42(12):btag825.

The core implementation is open source under [Apache License 2.0](https://github.com/taffish/taffish/blob/main/LICENSE).
Packaged third-party tools retain their own licenses.
TAFFISH stands for **Tools And Flows Framework Intensify SHell**.
