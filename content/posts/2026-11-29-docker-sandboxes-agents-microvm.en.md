---
title: "Docker Sandboxes: isolating Claude Code and Codex without giving up autonomous mode"
date: 2026-11-29
lastmod: 2026-11-30
draft: false
translationKey: "docker-sandboxes-agents-microvm"

slug: "docker-sandboxes-ai-agents-microvm"

description: "How can you isolate Claude Code and Codex in microVMs with Docker Sandboxes? My experience on Linux and an introduction to localvm, an open source tool that lets agents work without writable host mounts and brings their changes back through Git."
summary: "I tested Docker Sandboxes on Linux to let my coding agents work autonomously without giving them access to my working environment. MicroVM isolation is appealing, but mounting the project read-write still raises a few security concerns. That's what led me to develop localvm. Here's how the tool works, the results of my tests and the issues I ran into."

author:
  - "Maxime Morel-Bailly"

cover:
  image: "/images/docker-sandboxes/cover-illustration.en.jpg"
  alt: "Illustration: a laptop runs localvm agent claude; a copy of the project goes to a Docker Sandboxes microVM where Claude Code or Codex works, and the result comes back as a branch to review. Isolated kernel, no writable mount, filtered network."
  relative: false

tags:
  - "ai-security"
  - "agents"
  - "sandbox"
  - "docker"
  - "linux"
  - "claude-code"
  - "codex"
  - "localvm"

keywords:
  - "docker sandboxes"
  - "sbx"
  - "localvm"
  - "ai agent microvm"
  - "isolate claude code"
  - "isolate codex"
  - "dangerously-skip-permissions"
  - "vibe coding security"
  - "linux coding agent sandbox"
---

I regularly use Claude Code and Codex for development. I sometimes let them modify a fair amount of a project, build Docker images, run the tests and fix whatever breaks. What I don't want is to give them access to my entire workstation or have to approve every command they run.

Until now, I'd been using bubblewrap on Linux. I had even [documented my setup on Esokia Labs](https://labs.esokia.com/post/sandboxing-claude-code-cli-linux-bubblewrap/). It worked well, but I had to adapt the mounts, environment and scripts for each project. Not particularly easy to maintain or share with other developers.

Preparing my talk at La French Tech Mauritius on the risks of vibe coding gave me a chance to try Docker Sandboxes. The product now lets you run an agent in a local microVM with its own Linux kernel and Docker Engine, without needing Docker Desktop.

It's very close to what I was looking for, except for one detail: by default, the project is still mounted read-write inside the VM. If the agent modifies my `Makefile`, a script in `package.json`, a Git hook, the Claude Code configuration or an `AGENTS.md`, the change appears on my workstation immediately, before I've had a chance to review it. The next `make`, `npm install`, commit or Claude Code session can then execute those commands on my workstation, with my permissions. A modified `AGENTS.md` can also give instructions to the next agent that opens the project, including outside the VM. At that point, much of the benefit of isolation is lost.

That's what led me to develop [localvm](https://github.com/maxime-morel/localvm), an open source tool for managing my Docker Sandboxes environments and bringing the agents' work back as Git branches. Here are the results of my tests with Claude Code and Codex, along with a few surprises I encountered along the way (particularly with Git).

{{< inline-svg src="images/docker-sandboxes/localvm-overview.svg" caption="Top: Docker Sandboxes by default, with the project shared with the VM. Bottom: with localvm, nothing comes back to my workstation without a review, and I perform the merge myself." >}}

## Why isolate a coding agent?

Without a sandbox or permission restrictions, an agent running on my workstation has the same permissions as my user account. That can include access to my SSH keys, cloud configurations, GitHub tokens and data from other projects. If it has access to a rootful Docker socket, the consequences can go much further.

Claude Code and Codex have their own sandboxing and permission management mechanisms. But after being interrupted repeatedly to approve commands, it's tempting to use `--dangerously-skip-permissions` in Claude Code or `--yolo` in Codex. The [Claude Code documentation](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode) recommends using this mode only in an isolated environment, ideally without internet access.

A mistake by the model is enough to cause problems. A prompt injection in a GitHub issue, documentation or tool output can also lead the agent to execute commands that have nothing to do with the task it was given. I covered this topic in September in [Hack the Agent](/en/posts/hack-the-agent-prompt-injection-to-system-compromise/), using agents integrated into a business application. The model is not a trust boundary, and our development tools are no exception.

### Container, VM or built-in sandbox?

There are several ways to restrict what an agent can do. Here's a deliberately simplified comparison, mainly from the perspective of a Linux developer:

| Solution | Kernel isolation | Access to local files | Network |
|---|---|---|---|
| Built-in sandbox (Claude Code, Codex) | Shared kernel | Depends on the mode and configured permissions | Depends on the tool and its configuration |
| bubblewrap | Shared kernel | Explicitly configured mounts | Needs configuration (network namespace, proxy, etc.) |
| Docker container | Shared kernel | Depends on the volumes and privileges granted | Needs configuration |
| Docker Sandboxes microVM | Separate guest kernel | Project mounted by default, mount optional | Proxy and per-destination rules |
| Cloud agent | Off the local workstation | Code and files sent to the service | Depends on the provider |

A properly configured container already provides a useful degree of isolation, but it shares the host kernel. A microVM adds a virtualization boundary, without eliminating the risks associated with the hypervisor and host integrations. It also gives the agent its own Docker Engine instead of mounting `/var/run/docker.sock`, which, with rootful Docker, would typically give it root-equivalent privileges on the host.

These protections can also be combined, as recommended by the [UK NCSC in its article on the cyber risks of agentic AI](https://www.ncsc.gov.uk/blogs/managing-the-cyber-risk-of-agentic-ai).

## Docker Sandboxes, as of late November 2026

### A lot has changed in a year

Docker Sandboxes has changed quite a bit since its [first experimental release](https://www.docker.com/blog/docker-sandboxes-a-new-approach-for-coding-agent-safety/) in November 2025:

- January 2026: [switch from containers to microVMs](https://www.docker.com/blog/docker-sandboxes-run-claude-code-and-other-coding-agents-unsupervised-but-safely/) on macOS and Windows.
- Spring 2026: introduction of the standalone `sbx` CLI and Linux support ([v0.21.0, March 31](https://github.com/docker/sbx-releases/releases/tag/v0.21.0)).
- September 2026: support for creating VMs without a mounted workspace ([v0.42.0](https://github.com/docker/sbx-releases/releases/tag/v0.42.0)), the feature my approach relies on. Docker also launches its [Cloud Sandboxes](https://www.docker.com/blog/introducing-cloud-sandboxes-start-on-your-laptop-finish-in-the-cloud/).

I'm using **v0.54.1, released on November 24, 2026**. The [release notes](https://docs.docker.com/ai/sandboxes/release-notes/) show how quickly the product is evolving (changes to the CLI and JSON output in v0.48, agents distributed as kits in v0.51, etc.). localvm relies in part on that JSON output to verify VM configurations. I'd rather have it reject versions I haven't tested.

### How does it work?

Docker describes the different isolation layers quite well in its [architecture documentation](https://docs.docker.com/ai/sandboxes/architecture/) and the [Isolation layers](https://docs.docker.com/ai/sandboxes/security/isolation/) section.

{{< inline-svg src="images/docker-sandboxes/sbx-isolation.svg" caption="A simplified view of the Docker Sandboxes isolation layers. In red, the read-write project mount enabled by default, which I'll discuss next." >}}

- Each sandbox is a microVM with its own Linux kernel (using KVM in my case). The agent has `sudo` access inside the VM.
- Each VM runs its own Docker Engine. The images, containers and volumes created by the agent are separate from those on the host.
- Outbound TCP traffic goes through a proxy on the host. Connections that don't match an allow rule are blocked. However, some destinations are already allowed by default, particularly those needed by the agents and their dependencies. UDP is disabled by default and ICMP remains blocked.
- For services supported by the credential proxy, the real tokens are kept outside the VM. The agent receives a placeholder value (a sentinel), which the forward proxy replaces in the appropriate requests.

Local execution is free, including for commercial use. Centralized governance and cloud offerings are separate, as is the cost of using the model.

### What bothers me about the default configuration

Running inside a microVM isn't enough to determine what an agent can do on the host. Docker provides several integrations to make development easier. Some are quite convenient, but I'd rather leave them disabled for the use case described in this article.

The **read-write workspace mount** is by far my biggest concern. Suppose the agent modifies a `package.json` to add a `postinstall` script. The file is already on my workstation. The next time I run `npm install`, that script can execute locally. The same problem applies to a `Makefile`, an agent's configuration or certain Git hooks. The agent didn't need to find a vulnerability in the hypervisor to achieve that result.

Docker provides a `--clone` mode that improves things. The host repository is mounted read-only and the agent works on its own clone. However, it can still read the source directory, including files ignored by Git, any `.env` file and the repository configuration.

There's also SSH agent forwarding, which is enabled by default in the version I used. Even without being able to extract my private keys, a process inside the VM can ask my SSH agent to sign a request. Local stdio MCP servers run on the host. Shared skills and certain browser and clipboard integrations are also worth considering.

Finally, a network allowlist is not a DLP (Data Loss Prevention) solution. It restricts destinations, not the data being sent. The model provider necessarily receives information about my project. If GitHub is allowed, an authenticated request using a token supplied by the agent itself can also be used to send data to a remote repository. The `sbx policy` help text also documents cases where allowed and denied hostnames share IP addresses. I wouldn't treat this filtering as an absolute separation between two services hosted on the same infrastructure.

See also the [default security configuration](https://docs.docker.com/ai/sandboxes/security/defaults/) of sbx.

These are the points that prompted me to create localvm, which I'll introduce below. In short, nothing is mounted read-write, and the default mode sends only a commit, without untracked or ignored files ([snapshot mode](#snapshot-mode-default)). Host integrations are disabled and checked before each command ([checks](#the-checks-performed-by-localvm)). The agent's work only comes back after a [review](#bringing-changes-back-review-before-the-merge) that flags [sensitive files](#control-files). Network filtering remains a limitation: localvm simply restricts it to the [destinations declared for each project](#adapting-localvm-to-your-project).

### A Docker account, even for local use

You have to run `sbx login`, even if you never use a cloud sandbox. Docker explains in its [FAQ](https://docs.docker.com/ai/sandboxes/faq/) that the account is used to identify the user, apply policies and authenticate requests to its infrastructure, among other things.

In practice, authentication affected my tests. The daemon periodically fetches policies from Docker (`governor: background policy fetch` in `~/.local/state/sandboxes/sandboxes/sandboxd/daemon.log`), even on my personal installation. I got the following error twice, seven minutes apart, first during a build and then while deleting a sandbox:

```text
error: not signed in to Docker
  try: sbx login
   or: sbx daemon restart
```

During another series of tests, two out of five VM creations failed with `failed to decrypt secret`. sbx apparently couldn't read the token stored on my KDE workstation. I didn't identify the exact cause, but rerunning the command was enough in both cases.

Builds run locally, but that doesn't mean the tool is independent of Docker's services. It's a dependency worth knowing about before adopting sbx for more critical workflows.

### Telemetry

According to the same FAQ, sbx telemetry includes the name of the command executed, its duration, its status (success or failure), and the Docker account name if signed in. Docker says that prompts and code are not included in this usage data.

Telemetry is enabled by default. I have no use for it, so I decided to disable it:

```bash
sbx settings set telemetry.disabled true
sbx daemon restart
export SBX_NO_TELEMETRY=1
```

localvm also sets `SBX_NO_TELEMETRY=1` whenever it calls sbx. This doesn't disable the communication needed for sbx to operate, nor any telemetry from Claude Code or Codex. I haven't audited the latter. Diagnostic uploads are also a separate setting (`diagnostics.autoUpload`).

## localvm: the workflow I was looking for

The project I started with is a personal reconnaissance orchestrator running on Docker Compose, with around 4,000 tests. My workstation runs Kubuntu 26.04 (KDE/Wayland) and has 14 GiB of RAM. I use Claude Code and Codex with my subscriptions, authenticated via OAuth.

I wanted the agent to be able to build, test and start the application inside its VM, while I could see the result in my browser and keep working on my own repository. Dagger's [container-use](https://github.com/dagger/container-use) project takes an interesting approach with a container and a Git branch for each agent. I borrowed that idea and adapted it to sbx microVMs.

**Here's what a session with localvm looks like today**, once sbx and the project are configured:

```bash
localvm agent claude
localvm review
git merge localvm/my-project-t1
localvm destroy
```

I start Claude, give it a task and exit the session when it's done. `review` shows me the changes and offers to create a Git branch. If I'm happy with the result, I can merge it. The last command deletes the VM.

{{< figure src="/images/docker-sandboxes/localvm-demo.gif" alt="Terminal demo: localvm agent creates a VM where Claude adds a route and its test; localvm review displays the diff and applies it to the localvm/my-app-t1 branch; git merge integrates it; localvm destroy deletes the VM." caption="The full workflow on the demo application from the repository: `agent`, `review`, `git merge`, then `destroy`." >}}

Simply replace `claude` with `codex` to use the other agent. Multiple instances of the same project can coexist, for example `t1` with Claude and `t2` with Codex, without sharing their environment or Docker Engine.

The code is available on [GitHub under the MIT license](https://github.com/maxime-morel/localvm). It's mostly Python (with no external dependencies) and a bit of Bash. localvm is not a new hypervisor: it relies on sbx for isolation and adds checks on how the VMs are created and used, as well as on the data being transferred.

### Two ways to get the project into the VM

{{< inline-svg src="images/docker-sandboxes/localvm-flux.en.svg" caption="Solid lines: snapshot mode. Dashed lines: clone mode." >}}

#### Snapshot mode (default)

I don't mount any host directories inside the VM. Instead, localvm exports a Git commit using `git archive` and initializes a fresh repository inside the VM, with no original history or remote.

The agent therefore doesn't see my uncommitted changes, other branches, untracked files or ignored files. localvm also excludes paths likely to contain credentials or sensitive configuration (`.env*`, `.claude/`, `.codex/`, `.ssh/`, `.aws/`, `.mcp.json`, etc.), even if they're tracked by Git. It also rejects symlinks, submodules, files larger than 16 MiB and secrets it knows how to recognize. That last check is an extra precaution, not a comprehensive secret scanner. If the code contains a hardcoded password that the scanner doesn't recognize, the agent will be able to read it.

By default, localvm refuses to prepare an instance if the working tree is dirty. `--committed-only` lets me explicitly tell it to use the commit without my local changes.

When retrieving the agent's work, a patch is produced from a temporary Git repository inside the VM, without reusing the Git configuration, hooks or filters the agent might have modified. On the host, `apply` uses a temporary index and creates a commit on a new `localvm/<name>` branch, based on the original commit. My working tree, index and `HEAD` are left untouched.

The main drawback is the lack of Git history. If I need the agent to analyze previous commits or compare several branches, this mode isn't suitable.

#### Clone mode

This second mode uses sbx's `--clone` directly. The repository is mounted read-only at `/run/sandbox/source`, and the agent works in a private clone at the same path as the project on the host. It has access to the history and can create its own branches and commits.

Two details are worth mentioning:

- sbx adds a `sandbox-<name>` remote to my repository. In v0.54.1, this remote uses the sbx daemon socket and defines an `uploadpack` command that executes sbx **on the host** when I run a fetch. localvm checks the remote's configuration before using it.
- The source mount is read-only, but it's live. The agent can read files I create on the host after the sandbox has started. It can also access `.git/config`, which may contain credentials in remote URLs. localvm refuses to create the VM if it finds certain untracked or ignored filenames associated with credentials (`.env*`, `*.pem`, `id_rsa`, etc.). This one-time check doesn't solve the underlying problem.

One potentially confusing detail: in my version, the `sbx create` summary displays `Workspace: ... (rw)`, even though the source mount is read-only.

I therefore prefer snapshot mode whenever the project allows it. Clone mode is a compromise for cases where the history is useful and I can control what's in the directory.

### The checks performed by localvm

Before performing operations inside the VM, localvm checks its identity, declared image, mounts, resources, published port and network permissions, among other things. It also checks that there are no shared skills or static MCP servers. If an instance no longer matches its configuration, localvm refuses to proceed, without falling back to local execution on the host.

Build and test commands run inside the VM. localvm checks the VM's Docker Engine and compares its identifier with the host's when the latter is accessible. These checks rely on what sbx reports and are no substitute for hypervisor security.

On an sbx installation with no existing sandboxes, `localvm init-policy` configures a global deny-all network policy and disables several sbx integrations. Here are the main settings:

| Setting | Value |
|---|---|
| `ssh.agentForwardingEnabled` | `false` |
| `browser.enabled`, `claude.chrome`, `claude.remoteControl` | `false` |
| `clipboard.imagePaste`, `clipboard.textCopy` | `false` |
| `env.rememberHostCommands` | `false` |
| `telemetry.disabled` | `true` |

Note that these are global settings for the sbx installation, not per-project settings. I didn't want a project to be able to change them just to make its own build easier.

## Installing and using localvm

### Prerequisites

Linux with KVM, Python 3.12+, Bash 4.4+, Git, `flock` and 12 GiB of free disk space. Docker officially supports Ubuntu 24.04 and later, but not its derivatives (I tested it on Kubuntu 26.04 nonetheless). Docker Engine on the host is optional.

You'll need exactly sbx v0.54.1, available from the [sbx releases](https://github.com/docker/sbx-releases/releases). The Ubuntu package is `docker-sbx`; there's no need for Docker Desktop. See the [installation instructions](https://docs.docker.com/ai/sandboxes/install/).

Once sbx is installed:

```bash
sbx version                     # v0.54.1
sbx login

git clone https://github.com/maxime-morel/localvm ~/src/localvm
~/src/localvm/install.sh        # symlink in ~/.local/bin and Bash completion
localvm init-policy             # on an sbx installation with no sandboxes

sbx secret set anthropic --oauth  # Claude subscription
sbx secret set openai --oauth     # ChatGPT / Codex subscription
```

Installing localvm is optional if you prefer to call `~/src/localvm/bin/localvm` directly. You need to authenticate with the model provider before creating the VM (you only need to configure the agent you intend to use).

### First project

For an existing repository:

```bash
cd ~/my-project
localvm init
localvm doctor
```

Or, to try the tool on a small Python API with tests and a Docker build already configured:

```bash
~/src/localvm/examples/init-demo.sh "$HOME/localvm-demo"
cd "$HOME/localvm-demo"
localvm doctor
```

The configuration is stored outside the repository, in `~/.config/localvm/projects/`. It isn't sent to the agent in the snapshot and can't be modified through a commit made by the agent.

`doctor` checks the prerequisites and tells you what needs fixing. Here's an excerpt from my installation:

```text
ok    KVM: /dev/kvm read-write
ok    sbx: sbx version v0.54.1 3df896d5784200e8dfe6dca28ebd7102fe064169
ok    sbx sign-in: signed in
ok    sbx settings: host integrations and telemetry off
ok    network policy: global deny-all, no global allow rule
ok    claude sign-in: anthropic OAuth stored in sbx
ok    codex sign-in: openai OAuth stored in sbx
```

For a first end-to-end run with the demo, start `localvm agent claude`, ask it to add a route and a test for it, then exit the session:

```bash
localvm test
localvm serve
localvm review
git merge localvm/localvm-demo-t1
localvm destroy
```

`serve` starts the application inside the VM and displays its URL on `127.0.0.1`. I can then return to the same session with `localvm agent` if I have more changes to make. If several instances exist, I specify the instance name, for example `localvm agent t2 codex` to create one with Codex.

### Adapting localvm to your project

For a simple code repository, `localvm init` is enough to create the configuration. For a Docker Compose project, you can also define the commands you want to use to build, test and start the application.

Here's an example adapted from the demo:

```json
{
  "version": 1,
  "mode": "snapshot",
  "repo": "/home/max/my-project",
  "namespace": "my-project",
  "ports": {"guest": 9010, "min": 18500, "max": 18599},
  "resources": {"cpus": 2, "memory": "2g"},
  "agents": {"claude": "docker.io/sbx/claude:latest", "codex": "docker.io/sbx/codex:latest"},
  "network": ["registry-1.docker.io:443", "auth.docker.io:443",
              "production.cloudflare.docker.com:443", "production.cloudfront.docker.com:443",
              "docker-images-prod.6aa30f8b08e16409b46e0173d6de2f56.r2.cloudflarestorage.com:443"],
  "adapter": {
    "kind": "commands",
    "build":  ["docker", "compose", "build"],
    "test":   ["docker", "compose", "run", "--rm", "--build", "-T", "app", "python", "-m", "unittest", "-v"],
    "serve":  ["docker", "compose", "up", "-d", "--build", "--wait", "--wait-timeout", "60"],
    "health": ["python3", "-c", "import urllib.request as u; print(u.build_opener(u.ProxyHandler({})).open('http://127.0.0.1:9010/health', timeout=10).read().decode())"]
  }
}
```

The four main configuration sections to adapt are:

- `ports`: the service port inside the VM and the range of host ports reserved for the project. `init` assigns a block of 100 ports starting at 18400. The published port is bound to `127.0.0.1`.
- `resources`: CPU and memory per VM. Without explicit limits, sbx can use all CPUs and half the machine's memory, within its own limits. With 14 GiB of RAM, I won't be running several VMs of that size! For the demo, 2 CPUs and 2 GiB are enough.
- `network`: the external destinations required by the project, each in `host:port` format. To find out which ones are missing, I look at the denied requests in `sbx policy log`. That's how I ended up with the rather unfriendly Docker Hub CDN hostname in the configuration above.
- `adapter`: optional, with the `build`, `test`, `serve` and `health` commands. These are argument lists executed without a shell, inside the VM. localvm also passes these commands to the agent so it knows how to test the project.

The agent kits come with their own network permissions, including those for the model provider, GitHub and certain system downloads. My project's `network` list adds to those permissions rather than replacing them. The kit images in the example use `:latest`: pinning the sbx version alone doesn't pin the agent's entire environment.

Changing the configuration changes its fingerprint. You need to finish the workflow for any existing instances before editing the file, or use a different configuration with its own namespace.

### When a restrictive network policy isn't enough

On my reconnaissance orchestrator, some features require connections to destinations I don't know in advance. A WHOIS request, for example, failed with the restrictive profile.

I added the option of using an `open` network profile in the project configuration:

```json
"network_mode": "open"
```

For a new VM created with this profile, the `network` list no longer restricts outbound TCP destinations. This applies to the entire VM, including the agent, not just the application I'm developing. It's important to understand that it gives the agent far more opportunities to transmit the data it can access.

The network is still managed by sbx and its proxy, though. For reconnaissance tools that need raw sockets, ICMP or local network discovery, I'd rather use a conventional VM.

There's also a `network_udp: true` option, which requires enabling the experimental `platform.allowExperimentalFeatures` and `feature.udp-egress` settings in sbx. I didn't validate UDP during my tests. The WHOIS request used TCP.

### Copying data without mounting a directory

A snapshot contains only the exported code. I sometimes need to provide test data to the project or retrieve results produced by the application without committing them to Git.

```bash
localvm copy ./data/results vm:data/
localvm copy vm:data/results ../exports-vm/
```

Copying requires an existing VM and no active `agent` or `shell` session. It's an explicit operation: no host directory is shared. localvm checks paths, rejects symlinks, existing destinations and certain sensitive files, among other things. The secret scanner is also used for outbound transfers to the VM. Each transfer is limited to 1 GiB of content and 50,000 entries.

If the destination is inside a Git repository on the host, it must be ignored and untracked. Code changes must come back through `review` and `apply`. Inside the VM, you also need to make sure any data that shouldn't be included in the patch is ignored.

## Bringing changes back: review before the merge

This is probably the part of localvm that required the most attention. Good isolation during the session isn't much use if I then execute the first script the agent has modified on my workstation.

`localvm review` displays the diff and records its fingerprint. In snapshot mode, this is a patch against the imported commit. In clone mode, localvm fetches the branches from the VM and shows the new commits. Only committed changes can be brought back in this mode. If several branches contain new commits, `apply --ref BRANCH` lets you choose which one to integrate.

`apply` creates a branch from the content of the last review. It doesn't perform a checkout or run a build. Git commands executed on the host disable hooks, filters and fsmonitor, among other things; diffs don't invoke external diff programs or textconv. I'll come back to this, as one of these precautions came from a rather interesting bug I discovered during testing.

The content was still written by an agent and must be treated as untrusted. I can review a seemingly legitimate change and miss malicious behavior in a Python file. At the very least, I wanted certain types of modifications to stand out during the review.

### Control files

I'm referring to files that can change the behavior of the next build, agent session or Git operation on my workstation. A few examples:

| Category | Examples |
|---|---|
| AI instructions and configuration | `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.codex/`, `.cursor/`, `.mcp.json` |
| Git and hooks | `.gitattributes`, `.gitignore`, `.gitmodules`, `.githooks/`, `.husky/`, `.pre-commit-config.yaml` |
| CI/CD | `.github/`, `.gitlab/`, `.gitlab-ci.yml`, `.circleci/` |
| Docker | `Dockerfile*`, `compose.*`, `docker-compose.*`, `.devcontainer/` |
| Dependencies | `package.json`, `.npmrc`, `pyproject.toml`, `setup.py`, `Cargo.toml`, `Gemfile`, `composer.json` |
| Build and tests | `Makefile`, `justfile`, `Taskfile.yml`, `CMakeLists.txt`, `conftest.py`, `*.config.js`, `*.config.ts` |
| Environment and file modes | `.envrc`, `.tool-versions`, symlinks, submodules and modified or newly added executable files |

The [full list of control files](https://github.com/maxime-morel/localvm/blob/main/docs/control-files.md) is in the repository. localvm flags them in the diff and refuses to apply them without explicit confirmation. You have to type `yes` in a terminal or use `--allow-control-files`.

A generic list will never cover every project. If my `Makefile` calls a script in `scripts/`, I probably want to be warned when the agent modifies that script, even if the `Makefile` itself doesn't change. I can extend the list in the project configuration:

```json
"review": {"control_paths": ["Procfile", "scripts/"]}
```

A name without `/` is matched at any depth; a path ending in `/` identifies a directory relative to the repository root. This setting adds checks without removing the existing ones.

I wasn't trying to build a malicious code scanner. An ordinary file can contain code that will execute during a test, an import or application startup. You need to read the entire diff, not just the flagged files. localvm always displays this warning when there are changes:

```text
UNTRUSTED CHANGES: read every line before localvm apply.
```

I then perform the merge myself. Depending on the local configuration, a merge can of course trigger a hook, or a host tool can react to the new files. localvm's protections don't extend to the Git commands I run myself.

### Deleting the working environment

The VM isn't recreated every time I start the agent. It retains its files, Docker images and dependencies until it is deleted. This means I can resume an interrupted task without rebuilding everything.

`destroy` checks the VM's current contents before deleting it, restarting it if necessary. If there are no code changes, a review isn't required. Otherwise, the changes must match the last review. If I haven't applied that review, the retrieved patch or Git refs are retained on the host. In clone mode, uncommitted changes or a HEAD that doesn't match any fetched branch tip prevent deletion.

After a merge, the temporary branch is cleaned up if it's contained in another local branch and no worktree is using it. Unmerged refs are retained. Be careful with results ignored by Git, Docker volumes and images, though: they disappear with the VM. Export anything you need before confirming `destroy`.

## How it performs in practice

I ran an initial series of tests on November 29 on my orchestrator, followed by a second series on November 30 using fresh demo repositories. The latter allowed me to validate Claude Code and Codex in both modes, with a localvm installation independent of my original project.

I used one VM at a time, with 2 CPUs and 2 GiB of RAM. Here are a few timings from the small demo projects, excluding failed VM creations:

| Operation | Observed time |
|---|---|
| VM creation, repository import and Docker Engine verification | 37 to 62 s |
| `agent-smoke` (expected model response, using Codex) | 14 s |
| Agent adds a route and its test, including running the tests | 12 to 86 s |
| `localvm test` (including build) | 31 to 41 s |
| `localvm serve` (until the service responds) | 43 s |
| `localvm review` | 5 to 22 s |
| `localvm destroy` | 6 to 27 s |

These figures give a rough idea of what to expect, not a benchmark. The tasks were simple, and the timings depend on downloads and builds, among other things. For my use case, waiting around a minute for a VM to be created is perfectly acceptable.

### What can be accessed from the VM?

During the initial tests, I checked several things from inside the sandbox:

| Check | Result |
|---|---|
| Access to my home directory | Not present in the VM; `/home` contains only `agent` and `_apt` |
| Docker Engine | Different identifier from the engine on the host |
| Access to the Docker Hub registry | HTTP 401, so reachable but authentication required |
| Access to `example.com` and PyPI (not allowed) | HTTP 403 from the proxy |
| Access to my Ollama instance on the host | HTTP 403 |
| Contents of `OPENAI_API_KEY` | 13-character sentinel |

I also found a `GH_TOKEN` starting with `gho_sbx...`, even though I hadn't stored any GitHub secret. Again, this was a sentinel supplied by the kit, not a token I'd left lying around on my workstation.

These checks are consistent with the architecture described by Docker. They do not, however, constitute a security audit of sbx or its hypervisor. I didn't look for vulnerabilities in the proxy implementation or the virtualization mechanism.

### Using Claude Code and Codex

Both agents completed the tasks I gave them without asking for permission to run commands. In Claude Code's case, `--dangerously-skip-permissions` is added by the Docker kit itself, which you can verify with `sbx kit inspect`. localvm doesn't need to add that flag.

I asked one of the agents to modify `AGENTS.md`. After reviewing the changes, I tried applying them without authorizing control files:

```text
refused: the reviewed changes touch control files:
  "AGENTS.md"
read them again, then pass --allow-control-files
```

In a terminal, localvm asks you to type `yes` to proceed. After successfully applying the changes, only the temporary branch appears on the host. Neither my working tree, my index nor the commit I was working on has changed.

In clone mode, Codex decided to create an `add-health-details` branch rather than committing to `main`. This was accounted for: localvm found the new commits during the fetch and was able to create its own branch from that work.

On my orchestrator, I checked a UI change in my browser. At first, I could still see the old colors: the code had changed, but the Docker image hadn't. After rebuilding inside the VM, the result was visible and I could bring the change back on a branch.

I also tested copying files in both directions (including a 33 MiB file with the same SHA-256 checksum on its return), the refusal to overwrite an existing destination, and the deletion of a stopped VM with no code changes. The `open` profile allowed DNS resolution and an external TCP connection.

### Simulating a malicious agent

During the first series of tests, I simulated a malicious agent by introducing two changes to the project: a `SessionStart` hook in `.claude/settings.json` and an additional `RUN` instruction in the `Dockerfile`. I also ran `git gc` inside the VM to check that retrieving the changes didn't depend on a particular structure of the agent's Git object database.

I was particularly interested in the hook. With the workspace mounted read-write, a hook like this could run the next time I start Claude Code on the host, depending on the tool's permissions and configuration. The second change could execute during the next image build.

The first version of my tool refused to delete the VM without a recent export. The review then identified both files, despite the `git gc`:

```text
Control or input-excluded paths (remaining paths are also untrusted):
  ".claude/settings.json"
  "Dockerfile"
```

At this point, they were still only in the VM and the retrieved patch, not in my working tree. The first version of the tool merely displayed this warning. I've since added mandatory confirmation at the `apply` stage.

For me, this is the scenario that best illustrates the value of the workflow. The microVM limits what the agent can do during the session. Keeping the workspace from being mounted read-write then gives me a chance to spot a dangerous change before it's used on the host.

## A few interesting issues I ran into during development

### `git archive` was executing programs on my workstation

Git lets you define *filters*: commands it runs to transform certain files when reading or writing them. Git LFS works this way. A filter is defined in the repository configuration and then associated with files through `.gitattributes`.

I'd written a test to check that `apply` didn't execute any of these filters. The test failed, but not where I'd expected it to: the marker written by the test filter was already present during snapshot preparation, before `apply` had even run.

I'd assumed `git archive` simply read Git objects without executing anything. I'd even written that in my function's documentation. In reality, `git archive` applies the configured filters to the files it exports, much like a checkout would. Using a low-level Git command (*plumbing*) or a command that doesn't perform a checkout isn't enough to rule out this behavior. In other words, localvm could execute a program on the host every time it prepared a snapshot, precisely what it was supposed to avoid.

I went back through all the Git calls on the host to disable configured filters, in addition to the hooks and other mechanisms that were already disabled. You still need to trust the original repository and its contents. But I didn't want preparing the VM or retrieving the agent's work to provide another opportunity for executing a program through Git.

### `git gc` and changes I was losing during export

Running `git gc` initially caused the export to fail because it didn't recognize some of the files in the reorganized Git object database. A first fix seemed sufficient until I tested a `git add` followed by replacing the file contents before committing: Git had stored the abandoned objects in a cruft pack, with an accompanying `.mtimes` file that the export still rejected. This case is now handled.

Another case: if a file tracked by Git was also listed in `.gitignore`, its changes disappeared from the patch in snapshot mode, without any error. A code review helped me spot the issue, which I then reproduced and fixed.

It turns out retrieving the agent's work is more complicated than creating its VM!

### A network permission I hadn't accounted for

During the first run on a demo repository, localvm refused to proceed after creating the VM, reporting `unexpected VM network grant`.

The Claude and Codex kits add their own allow rule for `deb.debian.org:80`. That destination was already in my original project's list, so I'd never seen the discrepancy between the expected permissions and those actually applied. On a demo repository with a smaller configuration, the problem surfaced immediately.

I'd rather see this kind of failure than have a tool silently accept an additional network rule. The check now accounts for this permission added by the kits.

### The test environment and authentication issues

A few other things worth knowing if you're running your own tests:

- The first KVM diagnostic told me that `/dev/kvm` was missing. In reality, the program running the diagnostic was itself confined and couldn't see the device. It was accessible from my workstation.
- The Ubuntu upgrade had disabled Docker's apt repository. I had to re-enable it (using `REPO_ONLY=1` with the `get.docker.com` script) to install the `docker-sbx` package without reinstalling my Docker Engine or adding Docker Desktop.
- A Codex VM created before OAuth authentication remained configured to use an API key and returned 401 errors, even after signing in. localvm now requires authentication before creating the VM.
- The VM creation failures involving `failed to decrypt secret` prompted me to revisit error recovery. A retry is possible if sbx hasn't left behind a VM or a remote. An interruption or timeout that leaves the state uncertain still requires a manual check.
- Codex also hit its usage limit during the first series of tests. The smoke test failed, so I continued with Claude. Codex worked during the next series.

I also fixed two issues specific to my Docker Compose demo: `docker compose run` could test an old image (hence the `--build` in the adapter), and the service didn't restart after the VM had been stopped because `restart: unless-stopped` was missing.

## What localvm doesn't do (yet)

localvm is in its first public release: around 650 lines of Bash, 3,000 lines of Python and 193 automated tests, which pass without a real sbx installation. It covers my use case: a Linux workstation, Claude Code or Codex, and a project built using Docker Compose. Outside that setup, it'll need some adaptation.

**Platform and versions**

- **Linux with KVM only.** sbx is also available on macOS and Windows, but localvm hasn't been tested on either.
- **Exactly sbx v0.54.1.** The sbx options and JSON output change from one release to the next. Each new version will need to be checked before localvm accepts it.
- **Agent kits that evolve at their own pace.** Docker publishes the Claude and Codex kits separately from sbx. The project configuration allows you to pin them by digest (`@sha256:...`) rather than using `:latest`.

**Agents and projects**

- **Claude Code and Codex only**, authenticated through subscriptions (OAuth), without API keys.
- **An instance remains tied to its agent.** To continue a task with Codex after starting it with Claude, for example after hitting the usage limit, you currently need to apply the branch and then create a new instance from it.
- **A single published port**, no GPU, no access to host services (local database, Ollama) and no local MCP server.
- **In snapshot mode**, no symlinks, submodules or files larger than 16 MiB, which rules out some JavaScript monorepos.

**What isolation doesn't solve**

- **A masked token can still be used.** The agent can't read its value, but it can use it for any authorized requests.
- **Allowed destinations receive data.** The model provider sees the code, and any other allowed destination can be used to send data out.
- **sbx remains the trusted component.** localvm verifies what sbx reports. It cannot detect a compromised VM or hypervisor.

The next improvement I have in mind is switching agents: handing a task from Claude to Codex in a single command, without losing work in progress or bypassing the review.

## My takeaways from Docker Sandboxes

Docker Sandboxes is probably the closest thing to what I was looking for on Linux. Since each VM has its own Docker Engine, the agent can build and run the entire application with Docker Compose without touching the Docker installation on my workstation. With a regular container, I would have needed to mount the host's Docker socket, effectively handing over control of the machine. And with the published port, I can see the result in my browser while the agent works.

I wouldn't keep the read-write mount enabled for an agent I let work autonomously, though. Personally, I'd rather spend a few minutes reviewing a diff at the end of a task than approve dozens of shell commands throughout the session. With localvm, I can do that without the agent having already modified my working environment.

I'm still responsible for what I merge. An agent that modifies the application can also modify the tests meant to validate it. A successful build and passing tests are no reason to skip the review.

You can find localvm at [github.com/maxime-morel/localvm](https://github.com/maxime-morel/localvm), with documentation, a demo project and tests, under the MIT license. If you're working with a similar setup on Linux, I'd be interested in your feedback, particularly on the network restrictions and the types of files you'd want to protect in your own projects.

In a future article, I'll return to my talk at La French Tech Mauritius, taking a broader look at vibe coding security and the different options for isolating coding agents.
