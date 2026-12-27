# Avishek Kar

**Senior System Engineer · Linux & Cloud Infrastructure · VPN, Automation & Reliability · Platform Engineering / SRE**

Since 2022 I've worked on production Linux infrastructure at Kolpolok Limited (Symlex VPN), starting in support and
growing into a senior systems role on a multi-region, multi-protocol VPN fleet. I'm building on that operational experience
through reproducible infrastructure, safer deployment workflows, tested alerting and failure-recovery exercises as I move
deeper into platform engineering.

## Production experience

- **Fleet operations:** provisioning, OS upgrades, capacity, incident response and root-cause analysis across many
  cloud and hosting providers.
- **Installer automation:** co-developed and maintained automated installers for OpenConnect (ocserv), OpenVPN, WireGuard and
  FreeRADIUS, keeping them working across new Ubuntu, CentOS Stream and Rocky Linux releases. Also wrote a custom
  multi-protocol sing-box installer.
- **DNS filtering:** built the pipeline that compiles ad, tracker and malware blocklists and distributes them to VPN
  servers automatically.
- **Fleet telemetry:** built a server-monitoring platform with Go agents, a Flask API and PostgreSQL/TimescaleDB.
- **Internal LLM gateway:** built a LiteLLM-based gateway with per-project budgets, access control, and releases that
  include a verified backup and a rollback image.

That code is private. The projects below are public, and you can run them yourself.

## Selected projects

These are labs, not production systems. Each README gives the commands behind its results, the test environment and the
known limits.

| Project | What it demonstrates | Result |
|---|---|---|
| [k8s-linkflare-platform](https://github.com/avsk-net/k8s-linkflare-platform) | Kubernetes failure drills on kind with Cilium, Gateway API and CloudNativePG | At 40 requests/s, clients saw 0 of 2,421 requests fail during a rolling update and 4 of 2,970 during a database failover ([method](https://github.com/avsk-net/k8s-linkflare-platform/blob/main/docs/measurements.md)) |
| [ansible-vpn-fleet](https://github.com/avsk-net/ansible-vpn-fleet) | Canary-first WireGuard rollout with health gates | A firewall change that blocks SSH reverts itself after 20 seconds |
| [secure-ci-pipeline](https://github.com/avsk-net/secure-ci-pipeline) | Reusable GitHub Actions pipeline with scanning, SBOM and keyless signing | Ten injected flaws, each caught by the intended gate |
| [k8s-observability-stack](https://github.com/avsk-net/k8s-observability-stack) | Metrics, logs, traces and SLO burn-rate alerts | 13 alert-rule test cases; CI fails if any alert lacks a runbook |
| [linux-hardening-lab](https://github.com/avsk-net/linux-hardening-lab) | The same security baseline in Bash and in Ansible | Both raise the Lynis score from 64 to 84 on Ubuntu 24.04 containers |
| [terraform-aws-platform](https://github.com/avsk-net/terraform-aws-platform) | Three-tier AWS design with OIDC and remote state | 57 module tests against a mocked provider; core modules applied to LocalStack, not to a real AWS account |

**Also:** [vpn-fleet-automation](https://github.com/avsk-net/vpn-fleet-automation), one command line for operating many VPN
servers, and [devops-task-service](https://github.com/avsk-net/devops-task-service), a Go service taken from source to a
signed release and a monitored deployment.

## Technical areas

| Production | |
|---|---|
| **Linux & infrastructure** | Ubuntu, CentOS Stream, Rocky Linux, provisioning, upgrades |
| **VPN & networking** | ocserv, OpenVPN, WireGuard, sing-box, V2Ray, routing, firewalling |
| **DNS & security** | Unbound, dnsmasq, dnsdist, FreeRADIUS, Suricata |
| **Automation & services** | Python, Go, Bash, PostgreSQL, Redis, Docker, Nginx |

| Public labs | |
|---|---|
| **Platform & IaC** | Kubernetes, Helm, Cilium, Terraform, Ansible |
| **Delivery & supply chain** | GitHub Actions, Trivy, Cosign |
| **Observability** | Prometheus, Alertmanager, Grafana, Loki, Tempo, OpenTelemetry |

## Contact

[LinkedIn](https://www.linkedin.com/in/avishek-kar-a7805259) · Dhaka, Bangladesh
