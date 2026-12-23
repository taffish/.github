# TAFFISH

[English](README.md) | [中文](README.cn.md) · [Website](https://taffish.com)

**Don’t just run it. Reproduce it.**

TAFFISH packages bioinformatics tools and lightweight workflows as versioned commands
for your existing shell scripts, HPC jobs and workflow systems.

For example, `taf-fastqc-v0.12.1-r1` pins both FastQC `0.12.1` and TAFFISH packaging
revision `r1`. Keep that release installed and an older script can still use it after an upgrade.

<a id="table-of-contents"></a>

**[Browse the Hub](https://taffish.github.io/en/) · [Install and try](#install-and-try) · [Use an AI assistant](#working-with-an-ai-assistant) · [Documentation](https://github.com/taffish/taffish-docs) · [Read the paper](https://doi.org/10.1093/bioinformatics/btag825)**

<a id="for-users"></a>
<a id="flow-portal-and-examples"></a>

## Start Here

| I want to… | Start with |
| --- | --- |
| Run my first tool | [Quick Start](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md) or [try FastQC below](#try-fastqc) |
| Check a parameter or draft a command | [Try the Scanpy 1.13.1-r1 guide](https://taffish.github.io/en/apps/scanpy/1.13.1-r1/) |
| Explore workflows and example reports | [Flows](https://taffish.github.io/en/flows/) · [RNA-seq case study](https://taffish.github.io/rnaseq-flows/) |
| Reproduce an analysis | [Reproduction guide](https://taffish.github.io/en/knowledge/) · [FastQC record template](https://taffish.github.io/data/fastqc/0.12.1-r1/record.json) |
| Understand how TAFFISH works | [How it fits together](#how-it-fits-together) · [Core source](https://github.com/taffish/taffish) |
| Ask a question or share a workflow | [GitHub Discussions](https://github.com/taffish/taffish/discussions) |

<a id="installation"></a>
<a id="try-a-tool"></a>

## Install and Try

Choose [GitHub](#github), [Gitee](#gitee) or [local/offline installation](https://github.com/taffish/taffish/blob/main/README.md#local-or-offline-install).
The official packages include `taf`, `taffish` and `taffish-mcp`. Installing and checking
these commands requires neither a separate Lisp installation nor a container backend.

| Platform | Requirements for online installation |
| --- | --- |
| Apple Silicon Mac, macOS 15 or later | `curl` |
| Linux x86-64, glibc 2.17 or later | `curl`, `tar`, `gzip` and [kernel support for process startup](https://github.com/taffish/taffish/blob/main/install/README.md#requirements) |

For a **personal install**, run one complete block below. Both fetch the installer from `main`, so the version can change. See [0.13.0 packages](https://github.com/taffish/taffish/releases/tag/v0.13.0) or check the [installation options](https://github.com/taffish/taffish#quick-install) for a fixed version or shared deployment.

**On Linux**, read the package’s [LispWorks runtime terms](https://github.com/taffish/taffish/blob/main/licenses/LISPWORKS-RUNTIME.txt) first. Under revision 2 in 0.13.0, installation or use means acceptance. The installer displays a notice and continues. If you disagree, do not install or use the software. Older packages may prompt for confirmation.

**The bundled Skill in 0.13.0** is linked into `~/.agents/skills/` and `~/.claude/skills/` by default for a standard personal installation. To skip it, add `--no-skill` after `--user`. The installer remembers this choice for upgrades of the same installation.

### GitHub

```sh
(
  installer=$(mktemp "${TMPDIR:-/tmp}/taffish-install.XXXXXXXX") || exit 1
  trap 'rm -f "$installer"' EXIT
  curl -fsSL -o "$installer" https://raw.githubusercontent.com/taffish/taffish/main/install/install-taffish.sh &&
    sh "$installer" --user
)
```

<a id="china--gitee"></a>

### Gitee

Use this mirror if GitHub downloads are slow. It selects the China Index for a new configuration.

```sh
(
  installer=$(mktemp "${TMPDIR:-/tmp}/taffish-install.XXXXXXXX") || exit 1
  trap 'rm -f "$installer"' EXIT
  curl -fsSL -o "$installer" https://gitee.com/taffish-org/taffish/raw/main/install/install-taffish.gitee.sh &&
    sh "$installer" --user
)
```

<a id="for-your-account-only"></a>
<a id="for-all-users-on-the-machine"></a>
<a id="keep-path-available-in-new-terminals"></a>

### PATH and Verification

Choose the line for your installation. Both put your personal App commands first for the FastQC example below.

- **Personal:** `export PATH="$HOME/.local/bin:$HOME/.local/share/taffish/bin:$PATH"`
- **System-wide:** `export PATH="$HOME/.local/share/taffish/bin:/usr/local/bin:$PATH"`

Check `command -v taf` and `taf --version`. To keep the setting in new terminals,
add the same export to your shell startup file. The installer does not edit it.

For other installation methods and maintenance, see
[local/offline installation](https://github.com/taffish/taffish/blob/main/README.md#local-or-offline-install),
[pinned versions](https://github.com/taffish/taffish/blob/main/install/README.md#install-from-raw-installer),
[upgrades](https://github.com/taffish/taffish/blob/main/install/README.md#upgrade-and-removal) and
[verification](https://github.com/taffish/taffish/blob/main/install/README.md#release-verification).

### Try FastQC

To try a containerized tool, also have Git, network access and a working Docker,
Podman or Apptainer backend. With either core installation above, the following
installs FastQC **for your account only** and prints its version, without input data.

```sh
taf doctor --init --user
taf update --user
taf install --user fastqc 0.12.1-r1
taf-fastqc-v0.12.1-r1 -- --version
```

The first line creates missing personal directories, including the Apptainer SIF cache. Converting a container image to SIF for the first time also requires `mksquashfs`.

The first `--` passes `--version` to FastQC. Expect `FastQC v0.12.1`. The first run may download the container image. Omit `--` to see the wrapper version, including `r1`.

Installing the core system-wide does not change later `taf` commands to system
scope. To share this App, an administrator instead uses `sudo taf update --system`
and `sudo taf install --system fastqc 0.12.1-r1`; users then run the installed
command normally. See the [shared-installation guide](https://github.com/taffish/taffish-docs/blob/main/en/system-administration.en.md)
for backend and cache permissions.

For a real analysis, work in a directory containing your own `reads.fq.gz`.
You can inspect the command before running it:

```sh
taf-fastqc-v0.12.1-r1 --compile fastqc reads.fq.gz
```

`--compile`, placed immediately after the wrapper name, prints the generated
shell, including the container image, mounts and tool arguments. It does not run
FastQC or download its image. To perform the analysis and write the FastQC
reports beside the input file, omit `--compile`:

```sh
taf-fastqc-v0.12.1-r1 fastqc reads.fq.gz
```

The same versioned command can be used in a shell script or a workflow system.
Compiling lets you review execution; it does not validate your data or results.

<a id="what-taffish-provides"></a>
<a id="how-taffish-hub-works"></a>

## How It Fits Together

1. **An App packages a tool or a Flow.** Its `.taf` source describes what to run.
   `taffish.toml` records the version, packaging revision and dependencies.
   A Flow can combine several versioned commands.
2. **The [Index](https://github.com/taffish/taffish-index) connects each release to its resources.**
   The Hub and the CLI use the same release records. Where available, the Index
   selects a structured description (`help-v1`) bundled with the App or supplied
   by the [Interface Catalog](https://github.com/taffish/interface-catalog). With 0.13.0 you can update that help independently while keeping the same App release.
3. **The Hub helps you prepare a command.** [Search by task or parameter](https://taffish.github.io/en/tasks/),
   select the exact release, fill in a form and copy a draft. Coverage varies by release.
   For options not listed, check that release’s original help. The website does not run your analysis.
4. **You run the command in your environment.** `taf` installs the selected release.
   The `taffish` compiler translates TAF source into shell. Containerized commands
   use Docker, Podman or Apptainer, depending on the App.

[System architecture](https://github.com/taffish/taffish/blob/main/docs/architecture/README.en.md) · [Hub website source](https://github.com/taffish/taffish.github.io)

### Working with an AI assistant

> My script runs `taf-fastqc-v0.12.1-r1 fastqc reads.fq.gz`. Which tool version
> and packaging revision does this pin? What else should I record so someone can reproduce the report?

- **Public help.** An assistant with web access can follow the [Hub’s AI reading guide](https://taffish.github.io/llms.txt)
  to find the [exact release](https://taffish.github.io/ai/fastqc/0.12.1-r1/index.md) and a [blank record template](https://taffish.github.io/data/fastqc/0.12.1-r1/record.json).
  This requires neither a local TAFFISH installation nor an MCP connection.
- **Bundled Skill.** [*Reproducible Bioinformatics*](https://github.com/taffish/taffish-docs/blob/main/en/agent-skill.en.md)
  gives compatible assistants a checklist for reviewing the command, input checksums,
  runtime environment and expected outputs. Check which Skill copy your client loads. Matching commands alone do not prove identical results.
- **Local checks.** The [`taffish-mcp` server](https://github.com/taffish/taffish-docs/blob/main/en/taffish-mcp.en.md)
  lets assistants inspect installed versions and preview calls via the Model Context Protocol (MCP).
  Choose `readonly` for inspection. The default `classic` mode permits management writes and disables execution.
  Running an eligible plan requires a configured `execute` connection and your approval in a separate terminal for each run.

## Capabilities and Guides

| Capability | What it provides | Learn more |
| --- | --- | --- |
| App management | Discover, install and upgrade tools; keep explicit versions for scripts. | [Using the Hub](https://github.com/taffish/taffish-docs/blob/main/en/taffish-hub.en.md) |
| App interfaces | Check entry points, typed parameters and examples for a specific release. | [Usage dictionary](https://taffish.github.io/en/tasks/) · [App interface guide](https://github.com/taffish/taffish-docs/blob/main/en/app-interfaces.en.md) |
| AI assistants | Use the Skill to review an analysis record and MCP to check a local installation. | [AI reading guide](https://taffish.github.io/llms.txt) · [MCP guide](https://github.com/taffish/taffish-docs/blob/main/en/taffish-mcp.en.md) · [Client setup](https://github.com/taffish/taffish-docs/blob/main/en/mcp-clients.en.md) |
| TAF scripting | Describe commands and combine them in `.taf` source, compiled to shell. | [TAF tutorial](https://github.com/taffish/taffish-docs/blob/main/en/taf-script-tutorial.en.md) |
| Container backends | Run containerized Apps with Docker, Podman or Apptainer, depending on the App. | [Backend setup](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#container-backends) |
| Flows and reports | Compose versioned Apps into a workflow and explore example reports. | [Flow guide](https://github.com/taffish/taffish-docs/blob/main/en/taf-flow-developer-guide.en.md) |
| Interactive Apps | Some Apps provide browser interfaces or desktop sessions; their help describes backend, port and access requirements. | [Example: Cytoscape](https://github.com/taffish/cytoscape/blob/v3.10.5-r1/docs/help.md) |
| Verification information | Inspect recorded source commits, image digests and backend smoke results. These checks are not scientific validation. | [Security and trust model](https://github.com/taffish/taffish-docs/blob/main/en/security-model.en.md) |
| Deployment and diagnosis | Configure personal or shared installations, mirrors and caches; inspect local problems with `taf doctor`. | [Administration](https://github.com/taffish/taffish-docs/blob/main/en/system-administration.en.md) · [Troubleshooting](https://github.com/taffish/taffish-docs/blob/main/en/troubleshooting.en.md) |

The [documentation index](https://github.com/taffish/taffish-docs) links the full
user and developer guides. For version-specific changes, see the
[core releases](https://github.com/taffish/taffish/releases).

<a id="for-app-developers"></a>

## Develop and Contribute

Use the [App Developer Guide](https://github.com/taffish/taffish-docs/blob/main/en/app-developer-guide.en.md)
to package a tool, or the [Flow Developer Guide](https://github.com/taffish/taffish-docs/blob/main/en/taf-flow-developer-guide.en.md)
to combine commands into a flow. You can develop and use Apps without publishing
them to the official Hub.

Official Hub publication is currently managed by organization members.
To propose an App or discuss contributing, contact [support@taffish.com](mailto:support@taffish.com).
Report software issues in the relevant repository; core issues go to
[taffish/taffish](https://github.com/taffish/taffish/issues).

<a id="paper"></a>
<a id="project-status"></a>

## Paper and Open Source

Kaiyuan Han et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825).
*Bioinformatics*. 2026;42(12):btag825.

The core implementation is open source under [Apache License 2.0](https://github.com/taffish/taffish/blob/main/LICENSE).
Packaged third-party tools retain their own licenses.
TAFFISH stands for **Tools And Flows Framework Intensify SHell**.
