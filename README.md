<p align="center">
  <img src="assets/banner.svg" alt="Awesome Zero Trust Cloud Architecture — SASE, ZTNA, SSE &amp; Self-Hosted Zero Trust Platforms" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Zero-Trust-Cloud-Architecture

## 🌐 Top Zero Trust Cloud Architecture, SASE & ZTNA Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on SASE Convergence, Multi-Plane Cloud Design & Self-Hosted Zero Trust Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust Cloud Architecture**. These platforms converge networking and security into a single cloud-delivered control plane—enforcing identity-aware access, inspecting traffic once, and eliminating implicit trust based on network location—so users, devices, and workloads reach applications without VPNs or flat networks.

**Examples** include Zscaler Zero Trust Exchange, Cloudflare One, Palo Alto Prisma SASE, Netskope One, Cato Networks, Cisco Secure Access, Akamai Zero Trust, Forcepoint ONE, Versa SASE, iboss, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the overlay and identity-aware proxy layers**, though **global private backbones and converged SASE/SD-WAN remain commercial**. **Octelium** is the most complete open-source artifact surfaced—a fully open-source, self-hosted unified zero-trust platform combining VPN-like client access over WireGuard/QUIC with clientless BeyondCorp access, per-request ABAC using CEL and OPA, and no proprietary cloud control plane [citation:11]. **OpenZiti** provides cryptographic identity for every participant and "dark services" that never listen publicly. The gap versus SaaS is **global PoP distribution and converged SSE/SD-WAN**—Zscaler operates **160+ data centers** with isolated control, data, and logging planes [citation:12], Netskope runs **75+ regions** on NewEdge [citation:15], and Cato delivers AI-native SASE with a single-pass engine [citation:5].

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📋 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Zero Trust security and SASE (Secure Access Service Edge) market is estimated at **$35B–$45B+ in 2026**, growing at over 20% CAGR as enterprises replace legacy VPNs and perimeter firewalls with cloud-delivered, identity-aware architectures. The market is **moderately fragmented**: a handful of hyperscale SASE leaders (Cisco, Palo Alto Networks, Zscaler, Cloudflare, Netskope) command the majority of enterprise spend due to global private backbones, while specialized SSE, edge, and self-hosted open-source overlays compete on data-centric security, SD-WAN fabric, and Kubernetes-native deployment.

## ☁️ SaaS/Hosted Platforms

| Platform | Architecture & Best For | Starting Price | Free Tier / Trial Limit | Company Size (Rev / Val) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cisco Secure Access](https://www.cisco.com/)** | Converged SSE (SIA + SPA) with Catalyst/Meraki SD-WAN & MCP AI security. **Best for:** Cisco-centric orgs wanting unified ZTNA, SWG, and CASB. | Custom quote (50-user min) | Partner-led evaluation / PoC (converts to paid) | ~$53B+ rev (~$220B+ cap) |
| **[Palo Alto Prisma SASE](https://www.paloaltonetworks.com/prisma/sase)** | Converged SD-WAN & security with Strata Cloud Manager, Secure SD-Branch & NHI support. **Best for:** Enterprises wanting Precision AI defense-in-depth. | ~$35/user/yr (~$3/user/mo) | Guided PoC / Test Drive via sales | ~$8.5B+ rev (~$120B+ cap) |
| **[Cloudflare One](https://www.cloudflare.com/zero-trust/)** | Single-vendor SASE with anycast routing & MCP server security. **Best for:** Teams wanting unified SASE with local edge inspection. | $7/user/mo | Free forever up to 50 users (24h log retention) | ~$1.7B+ rev (~$35B+ cap) |
| **[Zscaler Zero Trust Exchange](https://www.zscaler.com/)** | Largest in-line cloud security platform (160+ DCs) with 3 isolated planes. **Best for:** Global enterprises needing strict data residency. | ~$6/user/mo ($72/user/yr) | Managed enterprise PoC (no self-serve trial) | ~$2.2B+ ARR (~$30B+ cap) |
| **[Akamai Zero Trust](https://www.akamai.com/)** | Edge-delivered ABAC & mission/application-aware segmentation. **Best for:** Coalition operations & mission partner environments. | ~$10/user/mo est. | Sales-led PoC / free trial | ~$4B+ rev (~$14B+ cap) |
| **[Netskope One](https://www.netskope.com/)** | Data-centric SSE + SD-WAN on NewEdge (75+ regions) & AppQoE (83k+ apps). **Best for:** Orgs where data protection is #1. | ~$50/user/yr (~$4.20/user/mo) | Sales-led Proof of Value (PoV) | $960M ARR (~$11.5B cap) |
| **[Cato Networks](https://www.catonetworks.com/)** | AI-native SASE with Single Pass Cloud Engine (SPACE) & private backbone. **Best for:** Orgs wanting a purpose-built global backbone. | ~$20/user/mo | Guided enterprise PoC | $415M+ ARR ($4.8B val) |
| **[Forcepoint ONE](https://www.forcepoint.com/)** | All-in-one SSE (SWG, CASB, ZTNA) without SD-WAN. **Best for:** Orgs wanting data-centric SSE security only. | $55/user/yr (~$4.60/user/mo) | 14–30 day guided free trial | ~$1B+ est. rev (PE-backed) |
| **[Versa SASE](https://versa-networks.com/)** | Policy-aware distributed SASE fabric with MP-BGP overlay routing. **Best for:** Orgs extending networks with dynamic SD-WAN fabric. | ~$7.50/user/mo | 90-day SASE / 100-user PoC trial | $145M–$310M est. rev ($411M+ val) |
| **[iboss](https://www.iboss.com/)** | Unified SASE with consolidated SD-WAN, Routed Policies & Adaptive Trust Scoring. **Best for:** Orgs wanting cloud-consolidated SD-WAN. | ~$15/user/yr (~$1.25/user/mo) | Enterprise PoC (no self-serve trial) | ~$90M–$95M est. ARR ($230M raised) |

## 🔓 Open-Source GitHub Projects

- **[Headscale](https://github.com/juanfont/headscale)** [![GitHub_Stars](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers)  
  Self-hosted, open-source implementation of the Tailscale control server—enables WireGuard mesh networking with ACLs without Tailscale's hosted coordination plane. **Best for:** teams wanting Tailscale-compatible mesh networking on their own infrastructure.

- **[NetBird](https://github.com/netbirdio/netbird)** [![GitHub_Stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  Open-source zero-trust networking platform built on WireGuard—combines peer-to-peer encrypted tunnels, SSO/MFA integration, and granular network ACLs with a self-hostable management plane. **Best for:** teams wanting an all-in-one WireGuard-based ZTNA overlay.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Open-source authentication and authorization server with FIDO2 WebAuthn, 2FA, and OpenID Connect—companion for reverse proxies like Traefik, NGINX, and Caddy. **Best for:** teams building a self-hosted zero-trust stack around existing proxies.

- **[Teleport](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source identity-aware, certificate-based access plane for SSH, Kubernetes, databases, and internal web apps—eliminating static credentials and VPNs. **Best for:** platform and DevOps teams securing multi-cloud infrastructure access.

- **[Nebula](https://github.com/slackhq/nebula)** [![GitHub_Stars](https://img.shields.io/github/stars/slackhq/nebula?style=social&color=white)](https://github.com/slackhq/nebula/stargazers)  
  Scalable, open-source overlay networking tool created at Slack—uses mutual-TLS-style cryptographic certificates and decentralized lighthouse discovery for host-to-host zero-trust connectivity. **Best for:** engineering teams needing a lightweight, high-performance encrypted mesh across clouds.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Identity-aware reverse proxy providing clientless BeyondCorp-style access to internal web apps—enforces per-request authorization against OIDC/SAML identity providers. **Best for:** teams wanting Zero Trust access to HTTP applications without a full SASE platform.

- **[OpenZiti](https://github.com/openziti/ziti)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  Open-source zero-trust networking fabric (Apache 2.0)—provides cryptographic identity for every participant, "dark services" that never listen publicly, three deployment models (network, host, embedded SDK), and real-time policy revocation. **Best for:** teams wanting a fully self-hosted zero-trust fabric for brownfield and greenfield applications.

- **[Octelium](https://github.com/octelium/octelium)** [![GitHub_Stars](https://img.shields.io/github/stars/octelium/octelium?style=social&color=white)](https://github.com/octelium/octelium/stargazers)  
  **Fully open-source, self-hosted unified zero-trust secure access platform**—combines **VPN-like client access over WireGuard/QUIC** with **clientless BeyondCorp access** [citation:11]. **Per-request ABAC** using **CEL and OPA**—policy-as-code, no "admin" user, zero standing privileges by default [citation:11]. **No proprietary cloud control plane**—designed for single-tenant self-hosting on Kubernetes [citation:11]. **Best for:** teams wanting a unified ZTNA/BeyondCorp platform that self-hosts on Kubernetes.

**Frameworks for building custom systems**: For **a fully self-hosted unified zero-trust platform with client and clientless access**, **Octelium** provides per-request ABAC using CEL and OPA with no proprietary control plane—self-hosting on Kubernetes [citation:11]. For **a fully self-hosted zero-trust fabric with cryptographic identity for every participant**, **OpenZiti** provides dark-by-default connectivity, three deployment models, and real-time policy revocation—all under Apache 2.0. For **clientless access to HTTP applications**, **Pomerium** provides per-request OIDC/SAML authorization. **No open-source project matches Zscaler's three-plane architecture with isolated control/data/logging planes** [citation:1], **Cloudflare's anycast-based local inspection** [citation:2], or **Cato's purpose-built global backbone with no hyperscaler dependency** [citation:5]—those are commercial private backbone capabilities.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **SASE vs. SSE vs. Zero Trust overlay are distinct layers**: **Zscaler**, **Cloudflare One**, **Prisma SASE**, **Netskope One**, **Cato**, **Cisco Secure Access**, and **iboss** are **SASE platforms**—they converge networking and security with global private backbones [citation:1][citation:2][citation:3]. **Forcepoint ONE** is explicitly **SSE only**—security without SD-WAN [citation:8]. **Akamai Zero Trust** is **edge-delivered zero trust** for mission partner environments—not a full SASE suite [citation:7]. **Versa SASE** is a **fabric**—it extends the enterprise network with dynamic overlay routing . **Octelium** is a **zero-trust overlay**—it provides identity-based connectivity but does not include SWG, CASB, or DLP [citation:11]. These solve different problems and are often combined.
- **Zscaler's three-plane architecture is network-independent**: Control, enforcement, and logging planes operate independently of network paths—all communications are outbound, and users get access to **applications, not networks**, on a per-authorized-session basis [citation:1]. **Localization** extends enforcement to on-premises, IaaS, and mobile edge environments [citation:1].
- **Cloudflare One's anycast routing delivers local inspection**: Announces service IPs from every data center worldwide—traffic always routes to the closest Cloudflare data center, so inspection, authentication, and policy enforcement happen close to the end user [citation:2]. **First SASE platform with MCP server connection security** [citation:13].
- **Cato's single-pass engine eliminates policy inconsistency**: All capabilities—NGFW, CASB, DLP, ZTNA, threat prevention, and AI controls—run on a **single policy engine** [citation:5]. **Purpose-built global backbone** with multiple tier-1 carriers and **no hyperscaler dependency** [citation:5].
- **Netskope One's Zero Trust Engine shares risk insights across SD-WAN and SSE**: Converged Gateway unifies networking and security in a single context-aware Edge AI platform—replacing legacy point appliances with on-demand SASE services [citation:4][citation:15]. **AppQoE** prioritizes **83k+ apps** using Cloud Confidence Index-based QoS defaults [citation:15].
- **Versa SASE Fabric uses MP-BGP for dynamic overlay routing**: Customer tenant SD-WAN site CPEs and the Versa SASE Fabric exchange overlay routes using MP-BGP—enterprise site prefixes and SASE service prefixes dynamically distributed across the fabric . **Two-layer network**: underlay based on native routes; overlay driven by performance metrics like loss, latency, or jitter .
- **iboss Platform 10.3 consolidates SD-WAN into the cloud platform**: Connects offices, data centers, and cloud environments over commodity broadband using low-latency encrypted connections; provides connectivity for OT and IoT [citation:10]. **Routed Policies** establish encrypted micro-connections between assets and servers, networks, or workloads—supporting all IP protocols and ultra-low latency applications [citation:10].
- **Octelium's cluster-side components are AGPLv3**: Commercial license available for businesses that do not want to comply with AGPLv3. **No proprietary cloud control plane**—designed for single-tenant self-hosting on Kubernetes [citation:11].

---

**Made for security architects, network engineers, and platform teams evaluating Zero Trust Cloud Architecture and SASE infrastructure.**  
Let's make Zero Trust choices more open, architecture-aware, and honestly scoped.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Zero-Trust-Cloud-Architecture&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Zero-Trust-Cloud-Architecture&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Zero-Trust-Cloud-Architecture**! If this curated guide helped you evaluate SASE, ZTNA, or self-hosted Zero Trust platforms, please consider **starring, forking, and sharing** the repository with your security and platform engineering peers.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007) — [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
