# Ansible Role: Tailscale

|Source|Version|CI|License|
|------|-------|--|-------|
|[![Source Code](https://img.shields.io/badge/source-github-blue.svg)](https://github.com/grzegorzfranus/ansible-role-tailscale)|[![Version](https://img.shields.io/github/v/release/grzegorzfranus/ansible-role-tailscale)](https://github.com/grzegorzfranus/ansible-role-tailscale/releases)|[![CI](https://github.com/grzegorzfranus/ansible-role-tailscale/actions/workflows/ci.yml/badge.svg)](https://github.com/grzegorzfranus/ansible-role-tailscale/actions/workflows/ci.yml)|[![Repository License](https://img.shields.io/badge/license-apache2.0-brightgreen.svg)](LICENSE)|

This Ansible role installs [Tailscale](https://tailscale.com/) from the official package repository, manages the `tailscaled` service, and logs the node in to a tailnet with an auth key. It optionally writes Tailscale messages to a dedicated log file, and it can remove Tailscale from a host.

## ✨ Features

- 📦 **Official Packages**: APT (deb822) and DNF repositories of Tailscale with signature checks, `stable` or `unstable` track
- 🔐 **Protected Login**: The auth key is passed on standard input, so it never appears in the process list or in the Ansible output
- 🛰️ **Node Settings**: Host name, DNS, subnet routes, exit node, Tailscale SSH, and shields up, applied also to a node that is already logged in
- 📌 **Version Control**: Install once, follow the newest version, or keep an exact version
- 🔀 **IP Forwarding**: Optional kernel settings for subnet routers and exit nodes
- ⚙️ **Service Control**: Start at boot, start during the role run, port, and flags of the daemon
- 📁 **Dedicated Logging**: Optional log file written by rsyslog and rotated by logrotate
- 🔍 **Validation**: Checks of the operating system, variables, architecture, and connection before the installation
- 🧪 **Error Reports**: A report with the failed task, service state, and logs on the control node after a failed installation
- 🧹 **Uninstall**: `tailscale_state: absent` removes the service, packages, repository, and configuration, optionally with a logout and the node state

## 🎯 Architecture

```
Tailscale control server (login, keys, policy)
        ↕                      ↕
┌──────────────────┐   ┌──────────────────┐
│ Managed host     │   │ Other node       │
│  tailscaled      │ ↔ │  tailscaled      │
└──────────────────┘   └──────────────────┘
   encrypted WireGuard connection, direct or through a relay
```

### Files on the Host

| Path                                                    | Content                                                | When                                                    |
| ------------------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------- |
| `/etc/apt/sources.list.d/tailscale.sources`             | APT repository                                         | Ubuntu, Debian                                          |
| `/usr/share/keyrings/tailscale-archive-keyring.gpg`     | Repository signing key                                 | Ubuntu, Debian                                          |
| `/etc/yum.repos.d/tailscale-stable.repo`                | DNF repository (signing key in the RPM database)       | EL                                                      |
| `/etc/default/tailscaled`                               | Port and flags of the daemon, installed by the package | Changed with `tailscale_port`, `tailscale_daemon_flags` |
| `/var/lib/tailscale/`                                   | Node state, created by Tailscale                       | Always                                                  |
| `/etc/rsyslog.d/49-tailscale.conf`                      | Selection of Tailscale messages                        | `tailscale_enable_logging: true`                        |
| `/etc/logrotate.d/tailscale`                            | Log rotation                                           | `tailscale_enable_logging: true`                        |
| `/etc/systemd/system/tailscaled.service.d/logging.conf` | Program name for the system log                        | `tailscale_enable_logging: true`                        |
| `/var/log/tailscale/tailscale.log`                      | Dedicated log file                                     | `tailscale_enable_logging: true`                        |
| `/etc/sysctl.d/99-tailscale-forwarding.conf`            | IP forwarding                                          | `tailscale_enable_forwarding: true`                     |

## 📋 Requirements

- **Ansible**: 2.16 or higher
- **Python**: 3.9 or higher on target hosts
- **Privileges**: sudo/root access on target hosts
- **Network**: HTTPS access to `pkgs.tailscale.com` and `controlplane.tailscale.com`
- **Account**: Tailscale account with an [auth key](https://login.tailscale.com/admin/settings/keys), needed only for the login

### Supported operating systems

| OS Family                      | Version          | Status                                               |
| ------------------------------ | ---------------- | ---------------------------------------------------- |
| Ubuntu                         | 26.04 (Resolute) | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| Ubuntu                         | 24.04 (Noble)    | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| Debian                         | 13 (Trixie)      | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| Debian                         | 12 (Bookworm)    | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| EL (RHEL, Rocky, Alma, Oracle) | 10               | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| EL (RHEL, Rocky, Alma, Oracle) | 9                | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |

### Ansible version

Ansible >= 2.16

### Python version

Python >= 3.9

### Setup module

The role uses facts gathered by Ansible on the remote host. If you disable the Setup module in your playbook, the role will not work properly.

### Root access

This role requires root access for package installation, repository configuration, and service management. Tasks use `become: true` only where required (Least Privilege Execution).

## 🚀 Quick Start

### 1. Basic Installation

```yaml
---
- name: Install Tailscale
  hosts: all
  vars:
    tailscale_auth_key: "{{ vault_tailscale_auth_key }}"

  roles:
    - role: grzegorzfranus.tailscale
```

### 2. Run the playbook

```bash
ansible-playbook -i inventory tailscale.yml
```

This will:

- Configure the official Tailscale repository (`stable` track)
- Install Tailscale and start the `tailscaled` service
- Log the node in to your tailnet

## ⚙️ Configuration

### Default Configuration

The role comes with defaults that need no change on most hosts:

```yaml
# Without a key Tailscale is installed, but the node is not logged in
tailscale_auth_key: ""

# Production-ready releases
tailscale_track: "stable"

# Service started now and at boot
tailscale_service_enabled: true

# Messages stay in the system log
tailscale_enable_logging: false
```

### Node Settings

Settings of the node have their own variables. They are used at the login. On every later run the role compares them with the current settings and changes only the differences:

```yaml
tailscale_hostname: "router-1"
tailscale_accept_dns: false
tailscale_advertise_routes:
  - "192.0.2.0/24"
  - "198.51.100.0/24"
```

A setting that is `null` (the default) is not managed: the role leaves the value on the host as it is. Managed settings need Tailscale 1.100 or newer and a node that is logged in.

Tags, the control server, and `tailscale_extra_args` are used only when the node logs in. A setting must not appear both in its variable and in `tailscale_extra_args`; the role stops with a message in that case.

### Version

| `tailscale_version` | Installation                | Later runs                                                 |
| ------------------- | --------------------------- | ---------------------------------------------------------- |
| `""` (default)      | Newest version              | The installed version stays                                |
| `latest`            | Newest version              | Upgrade to the newest version                              |
| `"1.106.6"`         | Exactly this version        | Upgrade or downgrade to this version                       |

A version change restarts `tailscaled`, which interrupts connections through Tailscale for a moment. The role does not hold the package: another tool that upgrades all packages can still upgrade it until the next run of the role.

### Dedicated Logging

```yaml
tailscale_enable_logging: true

# Options left out keep their default values
tailscale_logrotate_options:
  frequency: "daily"
  rotate_count: 7
  olddir: "/var/log/tailscale/archive"
```

Tailscale messages then go to `/var/log/tailscale/tailscale.log` and no longer appear in the system log. Setting `tailscale_enable_logging` back to `false` removes this configuration and keeps the existing logs.

## 📊 Variables

### Authentication

| Variable                   | Description                                                                                                | Default |
| -------------------------- | ---------------------------------------------------------------------------------------------------------- | ------- |
| `tailscale_auth_key`       | Authentication key used to join the tailnet. Empty = no login. Store it in Ansible Vault.                  | `""`    |
| `tailscale_advertise_tags` | Tags requested for the node, e.g. `tag:server`. Used only when the node logs in.                           | `[]`    |
| `tailscale_login_server`   | URL of a self-hosted control server such as Headscale. Empty = Tailscale. Used only when the node logs in. | `""`    |
| `tailscale_login_timeout`  | Time limit for the login in seconds (`0` = wait without a limit)                                           | `60`    |
| `tailscale_extra_args`     | Additional arguments for `tailscale up`, used only when the node logs in                                   | `""`    |

### Installation

| Variable                  | Description                                                                                                  | Default     |
| ------------------------- | ------------------------------------------------------------------------------------------------------------ | ----------- |
| `tailscale_state`         | Whether Tailscale is installed or removed: `present`, `absent`                                               | `"present"` |
| `tailscale_version`       | Version of the package: empty (install once), `latest`, or an exact version                                  | `""`        |
| `tailscale_track`         | Release track of the package repository: `stable`, `unstable` (pre-release versions)                         | `"stable"`  |
| `tailscale_prerequisites` | Additional packages to install before Tailscale. Packages the role itself needs are installed automatically. | `[]`        |
| `tailscale_remove_state`  | Log the node out and delete its state when `tailscale_state` is `absent`. Cannot be undone.                  | `false`     |

### Node Settings

`null` = not managed by the role.

| Variable                        | Description                                                                            | Default |
| ------------------------------- | -------------------------------------------------------------------------------------- | ------- |
| `tailscale_hostname`            | Name of the node in the tailnet (`""` = host name of the system)                       | `null`  |
| `tailscale_accept_dns`          | Use the DNS settings of the tailnet                                                    | `null`  |
| `tailscale_accept_routes`       | Use subnet routes advertised by other nodes                                            | `null`  |
| `tailscale_advertise_routes`    | Subnets this node makes reachable for the tailnet (`[]` = none). IPv6 in lower case.   | `null`  |
| `tailscale_advertise_exit_node` | Offer this node as an exit node for internet traffic                                   | `null`  |
| `tailscale_ssh`                 | Run the Tailscale SSH server                                                           | `null`  |
| `tailscale_shields_up`          | Block incoming connections from the tailnet                                            | `null`  |
| `tailscale_enable_forwarding`   | Enable IPv4 and IPv6 forwarding in the kernel, needed by subnet routers and exit nodes | `false` |

### Service

| Variable                    | Description                                                                                                                                        | Default  |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `tailscale_service_enabled` | Enable automatic service start on system boot                                                                                                      | `true`   |
| `tailscale_systemctl_start` | Start of the service during the role run: `auto` (when `tailscale_service_enabled` is `true`), `true`, `false`. The login needs a running service. With `false` the service is never started or restarted by the role. | `"auto"` |
| `tailscale_port`            | UDP port of `tailscaled` for direct connections (`null` = not managed, `0` = random)                                                               | `null`   |
| `tailscale_daemon_flags`    | Additional flags of the `tailscaled` daemon (`null` = not managed)                                                                                 | `null`   |

### System Validation

| Variable                           | Description                                                                                                  | Default |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------- |
| `tailscale_validate_system`        | Enable the checks in this section. The operating system and variables are always checked.                    | `true`  |
| `tailscale_validate_prerequisites` | Check the architecture and the package manager                                                               | `true`  |
| `tailscale_validate_connectivity`  | Check the connection to the package repository and the control server. A failed check only prints a warning. | `true`  |
| `tailscale_connectivity_timeout`   | Timeout for connections to Tailscale servers in seconds                                                      | `10`    |

### Error Reporting

| Variable                             | Description                                                                         | Default |
| ------------------------------------ | ----------------------------------------------------------------------------------- | ------- |
| `tailscale_enhanced_error_reporting` | Write a report to the control node when an installation task fails                  | `true`  |
| `tailscale_include_hardware_info`    | Include memory, processor and virtualization details                                | `true`  |
| `tailscale_include_network_info`     | Include addresses, name servers, proxy settings and connectivity results            | `true`  |
| `tailscale_include_package_info`     | Include the package manager and the Tailscale repository files                      | `true`  |
| `tailscale_error_log_lines`          | Number of lines to include from the service journal and the system log (`0` = none) | `50`    |

### Logging

| Variable                         | Description                                                                                               | Default                                   |
| -------------------------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| `tailscale_enable_logging`       | Write Tailscale messages to a dedicated log file instead of the system log                                | `false`                                   |
| `tailscale_log_dir`              | Directory for Tailscale log files                                                                         | `"/var/log/tailscale"`                    |
| `tailscale_log_file`             | Full path to the log file                                                                                 | `"{{ tailscale_log_dir }}/tailscale.log"` |
| `tailscale_log_file_permissions` | Permissions of the log file                                                                               | `"0644"`                                  |
| `tailscale_log_dir_permissions`  | Permissions of the log directory                                                                          | `"0755"`                                  |
| `tailscale_log_user`             | Owner of the log files. Empty = default of the distribution: `syslog` on Ubuntu, `root` on Debian and EL. | `""`                                      |
| `tailscale_log_group`            | Group of the log files. Empty = default of the distribution: `adm` on Ubuntu and Debian, `root` on EL.    | `""`                                      |
| `tailscale_syslog_identifier`    | Program name of the service in the system log                                                             | `"tailscaled"`                            |
| `tailscale_rsyslog_config_file`  | Filename of the rsyslog drop-in file in `/etc/rsyslog.d/`                                                 | `"49-tailscale.conf"`                     |

#### Logrotate Options

Options left out of `tailscale_logrotate_options` keep their default values.

| Variable                                   | Description                                                               | Default       |
| ------------------------------------------ | ------------------------------------------------------------------------- | ------------- |
| `tailscale_logrotate_options.enabled`      | Configure log rotation                                                    | `true`        |
| `tailscale_logrotate_options.frequency`    | Rotation frequency: `hourly`, `daily`, `weekly`, `monthly`                | `"weekly"`    |
| `tailscale_logrotate_options.rotate_count` | Number of rotated files to keep                                           | `4`           |
| `tailscale_logrotate_options.compress`     | Compress rotated files                                                    | `true`        |
| `tailscale_logrotate_options.notifempty`   | Do not rotate an empty log file                                           | `true`        |
| `tailscale_logrotate_options.copytruncate` | Truncate the log file in place instead of moving it                       | `false`       |
| `tailscale_logrotate_options.dateext`      | Add a date to the name of rotated files                                   | `true`        |
| `tailscale_logrotate_options.dateformat`   | Date format for rotated files (requires `dateext`)                        | `".%Y-%m-%d"` |
| `tailscale_logrotate_options.olddir`       | Directory for rotated files, created by the role (empty = same directory) | `""`          |

## 🏷️ Tags

| Tag            | Tasks                                                                    |
| -------------- | ------------------------------------------------------------------------ |
| `validate`     | Checks of variables and the host. They run with every tag.               |
| `requirements` | Prerequisite packages and the package repository                         |
| `install`      | Prerequisite packages, the package repository, and the Tailscale package |
| `configure`    | Service, logging, forwarding, login, and node settings                                              |
| `setup`        | All installation and configuration tasks                                 |

## 📌 Role Properties

| Property         | Value       | Description                                                                                                                                                               |
| ---------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Idempotent**   | ✅ Yes       | Running the role multiple times produces the same result. The login is skipped when the node is already logged in.                                                        |
| **Atomic**       | ❌ No        | A failure mid-execution may leave the system in an intermediate state (e.g., repository configured but package not installed). Run the role again after fixing the cause. |
| **Check Mode**   | ✅ Supported | On a host without Tailscale only the validation and the prerequisites are simulated, because the later steps depend on the installed package. The login is skipped.       |
| **Diff Mode**    | ✅ Supported | Template tasks support diff mode for change preview.                                                                                                                      |
| **Upgrade-Safe** | ✅ Yes       | The installed version changes only when `tailscale_version` is `latest` or an exact version. The node stays logged in.                                                    |

## 📤 Role Output

This role does not set any public output facts. All internal facts use the `__tailscale_` double-underscore prefix and are not part of the public interface.

When an installation task fails, the role writes a report to `/tmp/tailscale-role-error-<host>-<time>.yaml` on the control node, readable by its owner only.

## 🔍 Verification

After deployment, verify Tailscale is working correctly:

### Check Service Status

```bash
sudo systemctl status tailscaled

# Expected output: active (running)
```

### Check the Node

```bash
# Login state and other nodes of the tailnet
tailscale status

# Addresses of this node
tailscale ip

# Current settings
tailscale get
```

### Check the Connection

```bash
# Network conditions and the nearest relay
tailscale netcheck

# Path to another node (direct or through a relay)
tailscale ping other-node
```

### Check Dedicated Logging

```bash
# When tailscale_enable_logging is true
sudo tail /var/log/tailscale/tailscale.log
```

## 🛡️ Security Features

- ✅ **Hidden Auth Key**: Passed to `tailscale up` on standard input, not on the command line
- ✅ **no_log**: The login task uses `no_log: true`; a failed login shows only the message from Tailscale, with the key masked
- ✅ **Ansible Vault**: `tailscale_auth_key` is designed for Vault override
- ✅ **Signed Packages**: Repository metadata and packages are verified with the Tailscale signing key
- ✅ **Private Error Reports**: Written with mode `0600`; keys in arguments and proxy passwords are masked
- ✅ **Least Privilege Execution**: `become: true` only on tasks that require root

> **Note**: An auth key that is limited in time, single use, and assigned to a tag limits the damage if it leaks.

### Uninstall

```yaml
---
- name: Remove Tailscale
  hosts: all
  vars:
    tailscale_state: absent

  roles:
    - role: grzegorzfranus.tailscale
```

Running the role with `absent` on a host without Tailscale changes nothing. By default the node state in `/var/lib/tailscale` stays on the host, so a later installation continues as the same node.

When `tailscale_enable_logging` is `true`, the log directory `tailscale_log_dir` is deleted together with the logs in it.

To remove the node completely, set `tailscale_remove_state: true` as well. The role then logs the node out, which invalidates its key, and deletes the state. This cannot be undone: a new login needs a new auth key. The entry of the node stays in the [admin console](https://login.tailscale.com/admin/machines) until it is removed there.

### Roll-back Capabilities

This role **does not** support automatic rollback. To revert to a previous version, set `tailscale_version` to that version and run the role again. The node stays logged in.

## 🔧 Troubleshooting

### Login Fails

The role shows the reason given by Tailscale, for example `invalid key`. Generate a new key and run the role again, or log in by hand:

```bash
sudo tailscale up
```

### Other Nodes Cannot Reach an Advertised Subnet

- Approve the route in the admin console or with `autoApprovers` in the policy
- Set `tailscale_enable_forwarding: true` on the subnet router, or enable forwarding in another way
- Set `tailscale_accept_routes: true` on Linux nodes that should use the route

### IPv6 Default Route Is Missing After Enabling Forwarding

With IPv6 forwarding the kernel ignores router advertisements unless `accept_ra` is `2`. On a host that gets its IPv6 route this way, set it for the interface:

```bash
sudo sysctl -w net.ipv6.conf.eth0.accept_ra=2
```

### Service Does Not Start

```bash
sudo journalctl -u tailscaled -n 50
```

### Recursive Loop in Template

Ansible reports a recursive loop when a variable is passed to the role under its own name:

```yaml
- ansible.builtin.include_role:
    name: grzegorzfranus.tailscale
  vars:
    tailscale_auth_key: "{{ tailscale_auth_key }}" # Remove this line, the role already sees the variable
```

## CI/CD Pipeline

This repository uses centralized, reusable GitHub Actions workflows from [grzegorzfranus/github-workflows](https://github.com/grzegorzfranus/github-workflows) for quality assurance, security scanning, and release automation. They are referenced at `@main` on purpose, so the role always runs their latest version; `.github/zizmor.yml` allows `@main` for github-workflows only, and every other action stays pinned to a full commit SHA.

### CI Pipeline (`ci.yml`)

Runs on every pull request to `main` that is not a draft. A new push to the same pull request cancels the run in progress.

1. **Branch Name Lint** — enforces naming conventions (`feature/`, `bugfix/`, `fix/`, `hotfix/`, `release/`, `chore/`, `docs/`, `refactor/`, `test/`, `build/`, `ci/`, `perf/`, `revert/`)
2. **PR Title Lint** — enforces [Conventional Commits](https://www.conventionalcommits.org/) format (`feat:`, `fix:`, `ci:`, etc.)
3. **Workflow Lint** — yamllint, actionlint and zizmor on `.github/workflows` (`util-workflow-lint.yml`)
4. **Ansible CI** (`ansible-ci.yml`):
   - **Lint** — `yamllint` and `ansible-lint` (`ansible-lint.yml`)
   - **Galaxy Metadata Validation** — verifies `meta/main.yml` schema and requirements (`ansible-meta-validate.yml`)
   - **Security Scanning** — TruffleHog secret detection and Trivy IaC scanning (`ansible-security.yml`)
   - **Molecule Integration Tests** — run after lint, metadata and security pass: a playbook syntax check, then the `default`, `logging`, `login`, `tags` and `uninstall` scenarios on Ubuntu 26.04, Ubuntu 24.04, Debian 13, Debian 12, Rocky Linux 10 and Rocky Linux 9 (30 jobs, `ansible-molecule.yml`)
   - **SBOM** — a CycloneDX SBOM generated by Trivy and uploaded as a workflow artifact (`ansible-sbom.yml`)
5. **Merge Check Gate** — single status check required by the repository ruleset; fails when any of the jobs above fails or is cancelled

### Release & Publish Pipeline (`release.yml`)

Automated via [Release Please](https://github.com/googleapis/release-please). Release runs on `main` never overlap; a new run waits for the previous one.

1. **Push to `main`** → Release Please creates or updates a Release PR with automated changelog generation
2. **Release PR Validation** → runs yamllint, actionlint and the Galaxy metadata check on the release branch, then sets the `Merge Check Gate` status on the Release PR: `success`, or `failure` with a link to the run. It also deletes the `CI` runs that GitHub holds for approval on the Release PR because Release Please opens it with `GITHUB_TOKEN`; unapproved, they would fail once the Release PR is merged
3. **Merge Release PR** → creates Git version tag and GitHub Release automatically
4. **Ansible Galaxy Publish** → publishes tagged release to Ansible Galaxy via `ansible-publish.yml` with exponential backoff retry logic

## Example Playbooks

### Basic Installation

```yaml
---
- name: Install Tailscale
  hosts: all
  vars:
    tailscale_auth_key: "{{ vault_tailscale_auth_key }}"

  roles:
    - role: grzegorzfranus.tailscale
```

### Installation Without a Login

```yaml
---
- name: Install Tailscale without joining a tailnet
  hosts: all
  roles:
    - role: grzegorzfranus.tailscale
```

### Subnet Router

```yaml
---
- name: Configure Tailscale subnet routers
  hosts: subnet_routers
  vars:
    tailscale_auth_key: "{{ vault_tailscale_auth_key }}"
    tailscale_hostname: "{{ inventory_hostname_short }}"
    tailscale_accept_dns: false
    tailscale_advertise_routes:
      - "192.0.2.0/24"
      - "198.51.100.0/24"
    tailscale_enable_forwarding: true

  roles:
    - role: grzegorzfranus.tailscale
```

### Exit Node

```yaml
---
- name: Configure Tailscale exit nodes
  hosts: exit_nodes
  vars:
    tailscale_auth_key: "{{ vault_tailscale_auth_key }}"
    tailscale_advertise_exit_node: true
    tailscale_enable_forwarding: true

  roles:
    - role: grzegorzfranus.tailscale
```

### Tagged Server With Tailscale SSH

```yaml
---
- name: Configure tagged Tailscale servers
  hosts: servers
  vars:
    tailscale_auth_key: "{{ vault_tailscale_auth_key }}"
    tailscale_advertise_tags:
      - "tag:server"
    tailscale_ssh: true
    tailscale_accept_routes: false

  roles:
    - role: grzegorzfranus.tailscale
```

### Pinned Version and Fixed Port

```yaml
---
- name: Install an exact Tailscale version
  hosts: servers
  vars:
    tailscale_auth_key: "{{ vault_tailscale_auth_key }}"
    tailscale_version: "1.106.6"
    tailscale_port: 41641

  roles:
    - role: grzegorzfranus.tailscale
```

### Dedicated Logging

```yaml
---
- name: Configure Tailscale with dedicated logging
  hosts: servers
  vars:
    tailscale_auth_key: "{{ vault_tailscale_auth_key }}"

    # Dedicated log file, rotated daily
    tailscale_enable_logging: true
    tailscale_logrotate_options:
      frequency: "daily"
      rotate_count: 30

  roles:
    - role: grzegorzfranus.tailscale
```

### Self-Hosted Control Server

```yaml
---
- name: Join a Headscale network
  hosts: all
  vars:
    tailscale_auth_key: "{{ vault_headscale_auth_key }}"
    tailscale_login_server: "https://headscale.example.com"

  roles:
    - role: grzegorzfranus.tailscale
```

### Complete Removal

```yaml
---
- name: Remove Tailscale with the node state
  hosts: retired_servers
  vars:
    tailscale_state: absent
    tailscale_remove_state: true

  roles:
    - role: grzegorzfranus.tailscale
```

## 📁 File Structure

```
ansible-role-tailscale/
├── .github/
│   ├── ISSUE_TEMPLATE/                # Issue templates for bug, feature, task
│   │   ├── bug_report.yml
│   │   ├── config.yml
│   │   ├── feature_request.yml
│   │   └── task.yml
│   ├── PULL_REQUEST_TEMPLATE/         # Pull request description template
│   │   └── pull_request_template.md
│   ├── workflows/
│   │   ├── ci.yml                     # CI pipeline
│   │   └── release.yml                # Release Please + Galaxy publish
│   ├── dependabot.yml                 # Dependabot configuration for GitHub Actions
│   └── zizmor.yml                     # zizmor policy: @main allowed for github-workflows only
├── .ansible-lint                      # Ansible lint configuration
├── .gitignore                         # Git ignore rules
├── .release-please-manifest.json      # Release Please version manifest
├── .yamllint                          # YAML lint configuration
├── CHANGELOG.md                       # Version history
├── LICENSE                            # Apache-2.0 license
├── README.md                          # This documentation
├── release-please-config.json         # Release Please configuration
├── defaults/
│   └── main.yml                      # Default variables (7 sections)
├── handlers/
│   └── main.yml                      # Daemon-reload and service restarts
├── meta/
│   ├── argument_specs.yml            # Argument specification (types and choices)
│   └── main.yml                      # Galaxy metadata
├── molecule/
│   ├── default/                      # Exact version, forwarding and port
│   │   ├── molecule.yml
│   │   ├── converge.yml
│   │   ├── prepare.yml
│   │   └── verify.yml
│   ├── login/                        # Login to a local control server and node settings
│   │   ├── molecule.yml
│   │   ├── converge.yml
│   │   ├── prepare.yml
│   │   └── verify.yml
│   ├── logging/                      # Dedicated logging and log rotation
│   │   ├── molecule.yml
│   │   ├── converge.yml
│   │   ├── prepare.yml
│   │   └── verify.yml
│   ├── tags/                         # Run with --tags install
│   │   ├── molecule.yml
│   │   ├── converge.yml
│   │   ├── prepare.yml
│   │   └── verify.yml
│   └── uninstall/                    # Check mode, uninstall and repeated uninstall
│       ├── molecule.yml
│       ├── converge.yml
│       ├── prepare.yml
│       └── verify.yml
├── tasks/
│   ├── main.yml                      # Task orchestration (include_vars → assert → ... → settings)
│   ├── assert.yml                    # OS and variable validation
│   ├── validate.yml                  # Architecture and connection checks
│   ├── prerequisites.yml             # Prerequisite packages
│   ├── repository.yml                # Repository dispatcher for the OS family
│   ├── repository_debian.yml         # APT repository (Ubuntu, Debian)
│   ├── repository_redhat.yml         # DNF repository (EL9, EL10)
│   ├── install.yml                   # Tailscale package
│   ├── service.yml                   # Service startup
│   ├── logging.yml                   # Dedicated logging
│   ├── logging_remove.yml            # Removal of the dedicated logging
│   ├── forwarding.yml                # IP forwarding
│   ├── auth.yml                      # Login to the tailnet
│   ├── settings.yml                  # Node settings
│   ├── remove.yml                    # Uninstall
│   └── error_reporting.yml           # Error report after a failed task
├── templates/
│   ├── logrotate/
│   │   └── tailscale.j2              # Log rotation configuration
│   ├── rsyslog/
│   │   └── tailscale.conf.j2         # Selection of Tailscale messages
│   ├── sysctl/
│   │   └── forwarding.conf.j2        # Kernel forwarding
│   └── systemd/
│       └── logging.conf.j2           # Service override for logging
└── vars/
    ├── main.yml                      # Internal variables (__tailscale_ prefix)
    ├── debian.yml                    # Debian variables
    ├── redhat.yml                    # EL variables
    └── ubuntu.yml                    # Ubuntu variables
```

## 🤝 Contributing

Contributions, bug reports, and feature requests are welcome!

- Fork the repository and create your branch from `main`
- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages:
  - `feat:` — new features (minor version bump)
  - `fix:` — bug fixes (patch version bump)
  - `docs:` — documentation changes
  - `refactor:` — code refactoring
  - `test:` — test additions
  - `ci:` — CI/CD changes
  - `chore:` — maintenance tasks
- Use branch naming convention: `feature/`, `bugfix/`, `hotfix/`, `docs/`, `refactor/`, `test/`, `chore/`, `ci/`
- Ensure your code passes all CI checks (workflow lint, YAML lint, Ansible lint, security scans, Molecule tests)
- Centralized workflows from [github-workflows](https://github.com/grzegorzfranus/github-workflows) (branch `@main`) are used to run CI/CD pipelines
- Submit a pull request describing your changes (a template is available under `.github/PULL_REQUEST_TEMPLATE/pull_request_template.md` to help structure your PR description)
- For major changes, please open an issue first to discuss what you would like to change (issue templates for bug reports, feature requests, and tasks are available under `.github/ISSUE_TEMPLATE/`)

## 📝 License

This project is licensed under the Apache-2.0 License - see the LICENSE file for details.

## 👥 Author Information

This role was created by [Grzegorz Franus](https://github.com/grzegorzfranus).
