# Awesome-Agent-Infrastructure-Fleet-Management

# Awesome Agent & Infrastructure Fleet Management [![Awesome](https://awesome.re)](https://awesome.re)



Top Agent Infrastructure Fleet Management (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source agent & infrastructure fleet management software, configuration management & orchestration engines, endpoint visibility & osquery platforms, edge/IoT & container fleet managers, Zero Trust mesh networking & infrastructure access tools, telemetry collectors, and commercial SaaS fleet management platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Configuration Management, Provisioning & Fleet Orchestration](#configuration-management-provisioning--fleet-orchestration)

  - [Endpoint Visibility, Osquery & Device Fleet Management](#endpoint-visibility-osquery--device-fleet-management)

  - [Edge, IoT & Container Fleet Management](#edge-iot--container-fleet-management)

  - [Infrastructure Access, Bastions & Zero Trust Mesh Networking](#infrastructure-access-bastions--zero-trust-mesh-networking)

  - [Agent Telemetry Collectors & Fleet Observability](#agent-telemetry-collectors--fleet-observability)

  - [Remote Monitoring & Management (RMM) & Server Consoles](#remote-monitoring--management-rmm--server-consoles)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Configuration Management, Provisioning & Fleet Orchestration



* [Ansible](https://ansible.com) - Agentless IT automation and configuration management engine for provisioning, application deployment, and multi-node fleet orchestration over SSH/WinRM. ([Source Code](https://github.com))

* [AWX / Semaphore](https://semaphoreui.com) - Modern open-source web UIs and REST API control planes for scheduling, auditing, and running Ansible playbooks across server fleets. ([Source Code](https://github.com))

* [Salt (SaltStack)](https://saltproject.io) - Event-driven infrastructure automation and remote execution engine capable of managing tens of thousands of minions at high speed. ([Source Code](https://github.com))

* [OpenVox / Puppet](https://puppet.com) - Declarative infrastructure-as-code configuration management tool enforcing desired system state across hybrid server fleets. ([Source Code](https://github.com))

* [Chef Infra / Cinc](https://cinc.sh) - Policy-based configuration management framework transforming infrastructure into testable, version-controlled code. ([Source Code](https://github.com))

* [Rudder](https://rudder.io) - Continuous configuration and audit platform providing real-time compliance visibility and remediation across Linux and Windows fleets. ([Source Code](https://github.com))

* [CFEngine](https://cfengine.com) - Lightweight, autonomous agent-based configuration management system designed for large-scale, self-healing server infrastructure. ([Source Code](https://github.com))

* [Foreman](https://theforeman.org) - Complete lifecycle management tool for physical and virtual servers covering bare-metal provisioning, configuration, and monitoring. ([Source Code](https://github.com))



### Endpoint Visibility, Osquery & Device Fleet Management



* [Fleet (FleetDM)](https://fleetdm.com) - Open-source device management (MDM) and osquery fleet visibility platform for macOS, Windows, Linux, and Chromebooks. ([Source Code](https://github.com))

* [osquery](https://osquery.io) - SQL-powered operating system instrumentation, monitoring, and analytics agent exposing OS state as relational tables. ([Source Code](https://github.com))

* [Velociraptor](https://velociraptor.app) - Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) agent and fleet query server. ([Source Code](https://github.com))

* [Wazuh](https://wazuh.com) - Unified open-source XDR and SIEM agent platform providing endpoint security monitoring, vulnerability detection, and configuration assessment across fleets. ([Source Code](https://github.com))

* [NanoMDM](https://github.com) - Minimalist, high-performance open-source Apple MDM server and API for managing macOS and iOS device fleets.



### Edge, IoT & Container Fleet Management



* [openBalena](https://balena.io) - Open-source platform to deploy, manage, and update Docker containers across fleets of embedded Linux and IoT edge devices. ([Source Code](https://github.com))

* [Rancher Fleet](https://rancher.io) - GitOps-driven Kubernetes cluster and container fleet management engine capable of managing up to a million clusters. ([Source Code](https://github.com))

* [Portainer (Community Edition)](https://portainer.io) - Lightweight administrative UI and edge agent platform for managing Docker, Swarm, and Kubernetes environments. ([Source Code](https://github.com))

* [KubeEdge](https://kubeedge.io) - CNCF open-source system extending native containerized application orchestration to hosts at the edge. ([Source Code](https://github.com))

* [Mender](https://mender.io) - Robust open-source over-the-air (OTA) software and firmware update manager for connected Linux and microcontroller fleets. ([Source Code](https://github.com))

* [Eclipse hawkBit](https://eclipse.dev) - Domain-independent back-end framework for rolling out software updates to constrained edge devices and gateways. ([Source Code](https://github.com))

* [Netmaker](https://netmaker.io) - Automated WireGuard virtual networking platform for connecting cloud, edge, and IoT server fleets. ([Source Code](https://github.com))



### Infrastructure Access, Bastions & Zero Trust Mesh Networking



* [Teleport](https://goteleport.com) - Open-source identity-native infrastructure access platform providing certificate-based SSH, Kubernetes, database, and web access across server fleets. ([Source Code](https://github.com))

* [Headscale](https://headscale.net) - Open-source, self-hosted implementation of the Tailscale control server for managing peer-to-peer mesh VPN fleets and ACLs. ([Source Code](https://github.com))

* [NetBird](https://netbird.io) - Open-source Zero Trust networking platform combining WireGuard mesh networking with centralized fleet access control and SSO. ([Source Code](https://github.com))

* [HashiCorp Boundary](https://boundaryproject.io) - Identity-based access management tool enabling secure session routing to dynamic infrastructure fleets without managing SSH keys. ([Source Code](https://github.com))

* [JumpServer](https://jumpserver.org) - Open-source Privileged Access Management (PAM) bastion host for auditing SSH, RDP, and database sessions across large server fleets. ([Source Code](https://github.com))



### Agent Telemetry Collectors & Fleet Observability



* [OpenTelemetry Collector & OpAMP](https://opentelemetry.io) - Vendor-neutral telemetry agent and Open Agent Management Protocol (OpAMP) for remotely configuring and monitoring fleets of observability agents. ([Source Code](https://github.com))

* [Grafana Alloy](https://grafana.com) - Open-source OpenTelemetry Collector distribution with built-in Prometheus pipelines and fleet management support. ([Source Code](https://github.com))

* [Vector (Datadog)](https://vector.dev) - High-performance, end-to-end observability data pipeline and agent built in Rust for collecting and routing logs and metrics across fleets. ([Source Code](https://github.com))

* [Fluent Bit](https://fluentbit.io) - Fast and lightweight telemetry agent and processor for logs, metrics, and traces across cloud and edge fleets. ([Source Code](https://github.com))

* [Telegraf](https://influxdata.com) - Plugin-driven server agent for collecting and reporting metrics and events from databases, systems, and IoT sensors. ([Source Code](https://github.com))

* [Netdata](https://netdata.cloud) - Real-time, high-resolution distributed infrastructure monitoring agent and fleet dashboard with zero-configuration alerts. ([Source Code](https://github.com))



### Remote Monitoring & Management (RMM) & Server Consoles



* [Tactical RMM](https://github.com) - Open-source Remote Monitoring & Management (RMM) platform built with Django and Vue for managing Windows/Linux agents, patching, and remote scripts.

* [MeshCentral](https://meshcentral.com) - Full-featured open-source remote computer management web console supporting agentless Intel AMT, remote desktop, terminal, and batch scripting. ([Source Code](https://github.com))

* [Cockpit](https://cockpit-project.org) - Interactive web-based server administration interface for managing single or multi-server Linux fleets. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

The global IT Infrastructure Monitoring (ITIM) and agent fleet management market is estimated at **$13.7B–$14.2B in 2026** (up from ~$12.8B–$13.1B in 2025, growing at ~6.8%–7.2% CAGR). The sector is **moderately fragmented**: hyperscalers (AWS, Azure, GCP) and major observability incumbents (Datadog) command large enterprise footprints, while specialized open-source and SaaS platforms compete across configuration management, endpoint visibility, Zero Trust mesh networking, and edge/IoT orchestration.

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| [AWS Systems Manager (SSM)](https://amazon.com) | Unified cloud operations hub for automating patching, running remote commands (Run Command), Session Manager access, and fleet inventory across EC2 and hybrid servers. | Core features $0; Advanced Parameters $0.05/parameter/month | Always free for core features (Run Command, Session Manager, Patch Manager, Fleet Manager) + up to 10,000 Standard Parameters (4 KB max) per region; Just-in-Time Node Access free for current + 1 billing cycle | ~$128.7B (AWS FY2025 revenue) |
| [Datadog Fleet Automation & Agent Management](https://datadoghq.com) | Cloud observability platform offering centralized visibility, remote configuration, and version upgrades across thousands of deployed Datadog Agents and OpenTelemetry collectors. | Infrastructure Pro: $15/host/month (billed annually) or $18/host/month on-demand | Always-free tier: up to 5 hosts with 1-day metric retention | ~$3.43B FY2025 revenue (~$55B–$65B market cap) |
