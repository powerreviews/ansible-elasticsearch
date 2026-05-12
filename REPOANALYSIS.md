# ansible-elasticsearch — RepoDocs
_Generated on 2026-05-11_

I have enough information now to produce the analysis.

## Summary

### Overview
This is an Ansible role for installing and configuring Elasticsearch 6.x and 7.x clusters on Linux hosts (Debian, Ubuntu, CentOS/RHEL). It is an open-source fork of `elastic/ansible-elasticsearch` (Elastic.co's official role, authored by Robin Clarke, Jakob Reiter, Dale McDiarmid), maintained in this org likely for infrastructure provisioning of Elasticsearch nodes — handling package installation, OS-level prerequisites (Java, system limits), JVM/cluster configuration, X-Pack security (file & native realms, role/user mapping), SSL/TLS for HTTP and transport layers, plugin management, and snapshot-release support.

### Tech Stack
| Category | Technology | Version |
|----------|-----------|---------|
| Language | Ansible (YAML/Jinja2) | min_ansible_version 2.4.2 |
| Language | Ruby (test tooling) | 2.5.7 |
| Language | Python (helper script) | Python 3 |
| Framework | Elasticsearch (target software) | default `es_version: 7.6.0` (6.x supported, 6.8.6 tested) |
| Framework | X-Pack (security/license) | bundled with target ES |
| Build Tool | Make + Bundler | n/a |
| Test Tool | Test Kitchen | test-kitchen (latest at lockfile time) |
| Test Tool | kitchen-docker | 2.9.0 |
| Test Tool | kitchen-ansible | 0.50.0 |
| CI/CD | Jenkins (`.ci/jobs/*.yml`, devops-ci.elastic.co) | n/a |
| CI/CD | GitHub Actions (secrets-scan only) | n/a |
| Cloud/Infra | Docker (Kitchen driver for test platforms) | n/a |

### Consumers
| Consumer | Type | How They Use It |
|----------|------|----------------|
| Ansible playbooks that include `role: elastic.elasticsearch` | Org/external playbooks | Install/configure Elasticsearch nodes on managed hosts |
| Ansible Galaxy (`elastic.elasticsearch`) | External registry | Distribution channel (`ansible-galaxy install elastic.elasticsearch`) |
| Elastic.co Jenkins (`devops-ci.elastic.co`) | External CI | Runs nightly master and PR test-kitchen matrix builds |
| GitHub Actions (this repo) | External CI | Weekday secrets scan (TruffleHog) with Slack alerts |
| HashiCorp Vault (`$VAULT_ADDR`) | External secrets service | CI retrieves X-Pack trial license for Kitchen tests |
| Slack (`github-token-scan` channel) | External notifications | Receives alerts if secrets are detected |

### Dependencies on Org Repos
_Not determinable from code._ No imports, submodules, includes, or references to other repos in the provided org list. This is an upstream-forked standalone Ansible role; its `meta/main.yml` declares `dependencies: []`.

### External Integrations
| Service | Purpose | Integration Type |
|---------|---------|-----------------|
| `artifacts.elastic.co` (Elastic APT/YUM repos) | Source of Elasticsearch packages & GPG key | REST (HTTPS download) |
| Elasticsearch HTTP API (`http://localhost:9200`) | Apply index templates, manage native realm users/roles, activate license/trial | REST |
| Ansible Galaxy | Role distribution | REST (publish/install) |
| TruffleHog GitHub Action (`edplato/trufflehog-actions-scan`) | Repo secret scanning | GitHub Action |
| Slack (`rtCamp/action-slack-notify`) | CI failure notifications | Webhook (outbound) |
| HashiCorp Vault | Pull X-Pack license for CI test runs | REST |

### Async & Scheduled Work
| Channel / Job | Type | Direction | Purpose |
|--------------|------|-----------|---------|
| Jenkins `elastic+ansible-elasticsearch+master` | Scheduled CI job | N/A (for jobs) | Nightly master branch matrix testing (`triggers: timed: H H(02-04) * * *`) |
| GitHub Actions `secret-scan` | Scheduled CI job | N/A (for jobs) | Weekday 14:00 UTC secrets scan (`cron: "0 14 * * 1-5"`) |
| Stale-issue bot (`.github/stale.yml`) | Scheduled GH automation | N/A (for jobs) | Marks issues/PRs stale after 90 days, closes after 30 more |

### Upgrade Alerts
| Dependency | Current Version | Issue | Severity |
|-----------|----------------|-------|----------|
| Elasticsearch (target) | 7.6.0 / 6.8.6 | Both 6.x and 7.6 are EOL (Elastic ended 6.x support 2022-02, 7.6 itself never had LTS); current ES is 8.x/9.x | Severe |
| Ruby (test toolchain) | 2.5.7 | EOL since 2021-03-31 | Severe |
| Ansible (required floor) | min 2.4.2 | EOL; current Ansible Core is 2.16+ | Severe |
| Target OS — Ubuntu 14.04 | trusty | EOL since 2019-04 (ESM ended 2024) | Severe |
| Target OS — Ubuntu 16.04 | xenial | EOL since 2021-04 | Severe |
| Target OS — Debian 8 (jessie) | jessie | EOL since 2020-06 (uses `archive.debian.org` already) | Severe |
| Target OS — Debian 9 (stretch) | stretch | EOL since 2022-06 | Severe |
| Target OS — CentOS 7 | 7 | EOL since 2024-06-30 | Severe |
| `actions/checkout@master` | floating ref | Pinned to `master` (mutable); also v1-era — should pin to `@v4` | Severe |
| `edplato/trufflehog-actions-scan@master` | floating ref | Unpinned mutable ref to third-party action (supply-chain risk) | Severe |
| `rubyzip` | 2.0.0 (last bumped from 1.2.2 in #667) | Older versions had CVE-2018-1000544 (path traversal); 2.0 is the fix line but well behind current (2.4+) | Severe |
| `net-ssh` | 5.2.0 (Gemfile.lock) | Has historical CVEs in pre-7.x lines | Severe |

## API Reference

This repo is an **Ansible role**, not a service — its public surface is the variables it accepts and the tasks/handlers it provides.

### Role entrypoint
- `roles: [elastic.elasticsearch]` — main playbook role invoked from `tasks/main.yml`.

### Key public variables (from `defaults/main.yml`)
| Variable | Default | Purpose |
|----------|---------|---------|
| `es_version` | `"7.6.0"` | Target Elasticsearch version |
| `es_use_snapshot_release` | `false` | Pull snapshot build instead of release |
| `es_enable_xpack` | `true` | Install/configure X-Pack |
| `es_package_name` | `"elasticsearch"` | Package name (use `elasticsearch-oss` for OSS) |
| `es_version_lock` | `false` | yum version-lock on RedHat |
| `es_use_repository` | `true` | Install via apt/yum repo |
| `es_add_repository` | `true` | Add Elastic APT/YUM repo |
| `es_repo_base` | `https://artifacts.elastic.co` | Artifact base URL |
| `es_apt_key`, `es_apt_url` | derived | Repo key & URL |
| `es_start_service` | `true` | Start/enable systemd service |
| `es_java_install` | derived (only when ES <7) | Install Java for ES 6.x |
| `update_java` | `false` | Update installed Java |
| `es_restart_on_change` | `true` | Restart on config change |
| `es_plugins_reinstall` | `false` | Force reinstall of plugins |
| `es_templates` | `false` | Apply index templates from `es_templates_fileglob` |
| `es_user`, `es_group` | `elasticsearch` | OS user/group |
| `es_config` | `{}` | Free-form `elasticsearch.yml` overrides |
| `es_config_default` | `"elasticsearch.j2"` | Override `/etc/default/elasticsearch` template |
| `es_config_log4j2` | `""` | Override `log4j2.properties` template |
| `es_config_jvm` | `"jvm.options.j2"` | Override `jvm.options` template |
| `es_conf_dir`, `es_pid_dir`, `es_data_dirs`, `es_log_dir` | `/etc/elasticsearch`, `/var/run/elasticsearch`, `[/var/lib/elasticsearch]`, `/var/log/elasticsearch` | Filesystem layout |
| `es_action_auto_create_index` | `true` | ES auto-create-index setting |
| `es_max_open_files` | `65536` | systemd limit |
| `es_max_map_count` | `262144` | vm.max_map_count sysctl |
| `es_allow_downgrades` | `false` | Permit package downgrades |
| `es_xpack_features` | `[]` | X-Pack feature list |
| `es_xpack_trial` | `false` | Activate X-Pack trial license |
| `es_api_scheme`, `es_api_host`, `es_api_port`, `es_api_uri` | `http`, `localhost`, `9200`, derived | ES API used by role itself |
| `es_security_api`, `es_license_api` | derived per version | `_security`/`_license` (7.x) vs `_xpack/security`/`_xpack/license` (6.x) |
| `es_api_sleep` | `15` | Wait time for Native Realm |
| `es_debian_startup_timeout` | `10` | systemd timeout |
| `es_jvm_custom_parameters` | `''` | Extra JVM args appended to `jvm.options` |
| `es_enable_http_ssl`, `es_enable_transport_ssl`, `es_enable_auto_ssl_configuration` | `false`,`false`,`true` | TLS toggles |
| `es_ssl_keystore`, `_password`, `_truststore`, `_truststore_password`, `_key`, `_key_password`, `_certificate`, `_certificate_authority`, `_certificate_path`, `_verification_mode` | varies | SSL/TLS material |
| `es_validate_certs` | `"yes"` | Validate certs in `uri` calls |
| `es_delete_unmanaged_file`, `es_delete_unmanaged_native` | `true`,`true` | Remove file/native realm users not in role |

### Task files (Ansible "operations")
Top-level (`tasks/`):
- `main.yml` — orchestrator
- `compatibility-variables.yml` — back-compat var mapping
- `elasticsearch-parameters.yml` — validates input vars
- `snapshot-release.yml` — snapshot build path
- `java.yml` — install Java (6.x flow)
- `elasticsearch.yml` → dispatches to `elasticsearch-Debian.yml` / `elasticsearch-RedHat.yml`
- `elasticsearch-RedHat-version-lock.yml` — yum version locking
- `elasticsearch-config.yml` — write `elasticsearch.yml`, `jvm.options`, default file, systemd unit
- `elasticsearch-plugins.yml` — install/remove plugins
- `elasticsearch-ssl.yml` — keystore/truststore/cert distribution
- `elasticsearch-template.yml` — `PUT _template/<name>` via `uri` module
- `elasticsearch-optional-user.yml` — non-default OS user

X-Pack (`tasks/xpack/`):
- `elasticsearch-xpack.yml` — entrypoint + keystore perms
- `security/elasticsearch-security.yml` — bootstrap password, keystore
- `security/elasticsearch-security-file.yml` — file-realm users/roles
- `security/elasticsearch-security-native.yml` — native-realm users/roles via ES API
- `security/elasticsearch-xpack-activation.yml` — apply commercial license
- `security/elasticsearch-xpack-trial-activation.yml` — activate trial

### Templates (`templates/`)
`elasticsearch.j2`, `elasticsearch.repo`, `elasticsearch.yml.j2`, `jvm.options.j2`, `security/role_mapping.yml.j2`, `security/roles.yml.j2`, `security/users_roles.j2`.

### Handlers (`handlers/main.yml`)
- `restart elasticsearch` (notified on config/template changes)

### Helper script
- `helpers/bumper.py` — rewrites version strings in `README.md`, `defaults/main.yml`, `.kitchen.yml` during release prep.

## Architecture

### System context

```
                  ┌─────────────────────────────────────┐
                  │  Operator workstation / CI runner   │
                  │   ansible-playbook + this role      │
                  └─────────────────┬───────────────────┘
                                    │ SSH (Ansible)
                                    ▼
                  ┌─────────────────────────────────────┐
                  │   Managed Linux host                │
                  │   (Ubuntu 14/16/18, Debian 8/9,     │
                  │    CentOS 7)                        │
                  │                                     │
                  │  ┌──────────────────────────────┐   │
                  │  │  systemd elasticsearch.svc   │   │
                  │  │  /etc/elasticsearch/*        │   │
                  │  │  /var/lib/elasticsearch/*    │   │
                  │  │  /var/log/elasticsearch/*    │   │
                  │  └──────────────┬───────────────┘   │
                  └─────────────────┼───────────────────┘
                                    │ apt/yum HTTPS
                                    ▼
                  ┌─────────────────────────────────────┐
                  │ artifacts.elastic.co (ES packages,  │
                  │   GPG key, snapshot builds)         │
                  └─────────────────────────────────────┘

  Role-internal API calls (loopback)
   role ──▶ http://localhost:9200/_template/<n>          (PUT templates)
   role ──▶ http://localhost:9200/_security/...          (native realm)
   role ──▶ http://localhost:9200/_license               (apply license)
   role ──▶ http://localhost:9200/_license/start_trial   (trial)

  CI:
   Jenkins (devops-ci.elastic.co) ──▶ Vault (pull license)
                                  ──▶ Docker (Kitchen platforms)
   GitHub Actions ──▶ TruffleHog ──▶ Slack
```

### Key components
- **Task orchestrator** (`tasks/main.yml`): drives flow OS-vars → param check → snapshot/release → Java → ES install → config → plugins → X-Pack → SSL → start → native realm → templates.
- **OS dispatch** (`elasticsearch.yml` → Debian/RedHat partials, `vars/{Debian,RedHat}.yml`): platform-specific repo and package handling.
- **Config render**: Jinja2 templates produce `/etc/elasticsearch/elasticsearch.yml`, `jvm.options`, `/etc/default|sysconfig/elasticsearch`, systemd overrides under `files/systemd/`.
- **X-Pack subsystem** (`tasks/xpack/`): keystore bootstrap, file realm (templates → `users`,`users_roles`,`roles.yml`,`role_mapping.yml`), native realm (HTTP API), license/trial activation.
- **SSL**: distributes keystores/truststores, optional auto-CA generation.
- **Templates** (`elasticsearch-template.yml`): pushes user-supplied JSON index templates to ES via `uri` module.
- **Handlers**: a single `restart elasticsearch` handler triggered by any config/template change.

### Data flow
Variables (defaults overridden by playbook) → tasks check & set facts → packages installed from `artifacts.elastic.co` → config files rendered & written → service started → role then calls the local ES REST API to apply licenses, manage native-realm users/roles, and load index templates. Idempotency is provided by Ansible modules and Kitchen integration tests assert it.

### CI/CD tooling
Two CI systems are configured in this repo:

1. **Jenkins** (Elastic.co `devops-ci.elastic.co`) — primary build/test pipeline declared in `.ci/jobs/`:
   - `defaults.yml` — global matrix job template
   - `elastic+ansible-elasticsearch+master.yml` — nightly master build, triggered `H H(02-04) * * *`. Pulls X-Pack license from HashiCorp Vault, runs `make setup` then `make verify VERSION=$VERSION PATTERN=$TEST_TYPE-$OS` across the matrix in `test/matrix.yml` (versions 7.x/6.x × OSes ubuntu-14.04/16.04/18.04, debian-8/9, centos-7 × test types oss, oss-upgrade, oss-to-xpack-upgrade, xpack, xpack-upgrade).
   - `elastic+ansible-elasticsearch+pull-request.yml` — same flow on PRs.
2. **GitHub Actions** (`.github/workflows/secrets-scan.yml`) — scheduled weekday-only TruffleHog scan posting to Slack on findings; not a build pipeline.

The Jenkins pipeline shape is: stage matrix (linux × VERSION × OS × TEST_TYPE) → `make setup` (bundle + docker ps) → Vault token + license fetch → `make verify` (Kitchen `verify`, which runs Ansible against ephemeral Docker containers and asserts post-conditions via the included integration playbooks under `test/integration/`). Email recipients: `infra-root+build@elastic.co`.

### Test architecture
- **Framework**: Test Kitchen + kitchen-docker + kitchen-ansible (Ruby Gemfile-managed).
- **Platforms** (`.kitchen.yml`): docker images for ubuntu-14.04/16.04/18.04, debian-8/9, centos-7 with platform-specific `provision_command` (install Ansible, jmespath, locale).
- **Suites**: `oss`, `oss-upgrade`, `oss-to-xpack-upgrade`, `xpack`, `xpack-upgrade`, `issue-test`, `xpack-upgrade-trial`. Suite playbooks live under `test/integration/` and exercise the role with different var combinations.
- **Idempotency**: `idempotency_test: true` on `oss` and `xpack` suites.
- **License**: Tests mount `$ES_XPACK_LICENSE_FILE` (fetched from Vault in CI) into the container at `/tmp/license.json`.

### Data model / database schema
Not applicable — this is an infra role. Indirectly, the role manages Elasticsearch state files: `/etc/elasticsearch/elasticsearch.keystore`, X-Pack file-realm `users`/`users_roles`/`roles.yml`/`role_mapping.yml`, SSL keystores/truststores under `{{ es_ssl_certificate_path }}`, and any user-supplied index templates via the `_template/<n>` API.

### Auth & trust boundaries
- **Inbound to the role**: SSH from the Ansible controller to the managed host (using whatever the controlling playbook configures; not specified here). No service is exposed by the role itself.
- **Role → Elasticsearch HTTP API**: HTTP Basic auth using `es_api_basic_auth_username` / `es_api_basic_auth_password` (passed via `uri` module's `user`/`password`/`force_basic_auth: yes`); cert validation is gated by `es_validate_certs`. The `elastic` bootstrap password is seeded into `elasticsearch-keystore` (`bootstrap.password`) via shell.
- **Operator → Elasticsearch (after role runs)**: X-Pack security enabled by default (`es_enable_xpack: true`). Two realms supported — file realm (rendered via templates under `templates/security/`) and native realm (created via `_security` API). Authorization model is X-Pack RBAC: roles defined in `roles.yml.j2` and mapped to users via `users_roles` or `role_mapping`.
- **TLS**: `es_enable_http_ssl` / `es_enable_transport_ssl` enable TLS on the HTTP and transport channels respectively, using either user-supplied keystores or auto-generated material (`es_enable_auto_ssl_configuration`).

### Data ownership
Not applicable — this role does not own a datastore. It provisions and configures the Elasticsearch process, whose data directory (`es_data_dirs`, default `/var/lib/elasticsearch`) is owned by the Elasticsearch instance on the managed host, not by this repo. No sibling-repo datastore sharing detected.

### Deployment topology
_Deployment topology not in this repo._ The role is consumed by external playbooks that determine inventory, replica count, and environment; only Docker-based **test** topology is in-repo (`.kitchen.yml`).

## Repo Activity
Derived from git history; current HEAD is c1ee337.
- **Created**: 2015-04-30 (`ac20e3b first commit`)
- **Last meaningful change**: 2020-02-11 — `2a7a6d5 Merge pull request #673 from jmlrt/760-release` (release of 7.6.0 as default version, the final substantive code change). The newer commits (`c1ee337`, `8946995`, July 2020) only add a GitHub Actions secrets-scan workflow — tooling, not a behavior change to the role itself.
- **Activity level (last 90 days, ending 2026-05-11)**: 0 commits. The repo has had no commits in over 5 years; it appears archived/dormant in this org.
- **Hot spots (since 2019-11-01, the last 6-month active window before dormancy)**:
  1. `README.md` — 12 commits
  2. `defaults/main.yml` — 12 commits
  3. `helpers/bumper.py` — 6 commits
- **Recent major changes**: _No major changes in the last 6 months._ (No changes at all in the last 6 months — or the last 5 years, aside from one CI workflow file.)
