---
title: "Research"
date: 2026-12-05
draft: false
author: Shain Singh
summary: "What I am working on right now: AI security, agent visibility, kernel-altitude enforcement, and post-quantum readiness. Each topic has a paper and the open-source project behind it."
---

My current topics of interest and research: AI security, agent visibility, kernel-altitude enforcement, and post-quantum readiness. Each topic has two parts: a paper, and the open-source project behind it. The papers are living drafts. I revise them as the implementations change, every paper belongs to a project, and every paper-backed project links back to the paper.

## Papers

All four papers are work in progress. Each one lives beside the code it describes.

### trishula

**Paper:** [Trishula: An eBPF-Native, Developer-First Web Application and API Firewall for Kubernetes (PDF)](https://trishula.dev/assets/trishula-paper.pdf) · 19 pp

The WAF is the last major security control that never reached everyday developers. iptables, mTLS, OAuth, and secrets vaults all spread because someone shipped usable tooling for them. The WAF stayed appliance-shaped, so most Kubernetes estates bolt on nginx or run nothing. This paper states that thesis and the design. One policy source compiles into three deployables. A per-node eBPF shield (XDP at the NIC, TC at the interfaces) answers in roughly a microsecond. A userspace engine runs seven detection families and matches OWASP CRS verdicts through an embedded Coraza evaluator. The paper also surveys Coraza, ModSecurity, SafeLine, open-appsec, CrowdSec, and fail2ban with a feature-coverage matrix, and it sets out the adoption plan for a developer-first rollout.

- **Project:** [trishula.dev](https://trishula.dev/)

### kailash

**Paper:** [Kailash OS — An Operating System for Building and Securing AI (PDF)](https://kailash.site/kailash-paper.pdf) · 21 pp

People who build AI systems and people who break them work in different environments. Builders live in language-specific virtual environments with per-project state. Breakers run a rolling penetration-testing distribution. Kailash OS takes the distribution contract that made Kali Linux the default security environment and applies it to the stack Kali never mapped. It packages the full lifecycle of AI security work: offensive tooling (LLM red teaming, prompt injection, agent and MCP attacks, model supply chain, adversarial ML), defensive tooling (guardrail frameworks, evaluation harnesses, model provenance and signing), and the platform layer underneath. The paper records the taxonomy work from MITRE ATLAS and the OWASP standards, the manifest-driven architecture, and the release engineering of a reproducible, lockfile-versioned OS.

- **Project:** [kailash.site](https://kailash.site/)

### agentpcap

**Paper:** [Agentpcap: reading agent tool calls at the socket boundary (PDF)](https://agentpcap.kalatopi.sh/agentpcap-paper.pdf) · 11 pp

This survey covers what an operator can actually see of agent tool-call traffic today, across four classes of tooling: in-path gateways, secure web gateways with protocol detection, endpoint and eBPF capture, and inventory scanning. Each class solves part of the problem and leaves something behind. The residue collapses to a six-item gap set: routed-only coverage, mandatory TLS decryption, per-host agent scoping, missing MCP session semantics, and no append-only record of tool flows. The paper then sketches the deliberately narrow build that closes those gaps: a read-only tap at socket and pipe boundaries. It reassembles MCP and agent-to-agent (A2A) sessions and appends every flow to a lossless, per-host ledger for capability-drift review. It ships as one static binary in two placement modes, and it does not sit in the traffic path.

- **Project:** [agentpcap.kalatopi.sh](https://agentpcap.kalatopi.sh/)

### pqscan

**Paper:** [pqscan: A Fast, Chainable Cipher-Configuration Scanner for TLS, QUIC, and Post-Quantum Readiness (PDF)](https://pqscan.kalatopi.sh/pqscan-paper.pdf) · 22 pp

NIST's post-quantum standardisation moved PQ readiness out of research papers and into the live cipher settings of TLS and QUIC. Security teams audit that layer least, and tooling covers it worst. Exhaustive probes are interactive and handle one target at a time. Fast large-scale scanners carry thin TLS insight and no post-quantum classification. pqscan is a single static Go binary. It reads the complete cipher-configuration plane (protocol versions, cipher suites, key-exchange groups, signature algorithms, certificates) in four modes: fast, deep, pq, and selftest. It emits chainable, schema-versioned JSONL and scores every negotiated parameter as pq, pq_hybrid, classic, or obsolete. The classification tables come from the IANA registry, not from hand-editing.

- **Project:** [pqscan.kalatopi.sh](https://pqscan.kalatopi.sh/)

## Projects

Six open-source projects sit behind the papers, at different stages from attested releases to incubating efforts. Each entry links its repo and website. The four with papers link back to the paper.

### kailash

kailash is a NixOS-based Linux distribution for AI security: one declaratively built environment for offensive, defensive, and platform tooling. It keeps the distribution contract that made Kali Linux the default security environment: curated tooling, category navigation, live images, and self-consistent surfaces. Kali never mapped the AI systems stack. kailash does: its Nix flakes define everything that attacks, defends, or runs an AI system, exactly once.

- **Code:** [github.com/kailash-os/kailash-os](https://github.com/kailash-os/kailash-os)
- **Website:** [kailash.site](https://kailash.site/)
- **Docs:** [docs.kailash.tools](https://docs.kailash.tools/)
- **Recipes:** [book.kailash.tools](https://book.kailash.tools/)
- **Paper:** [Kailash OS — An Operating System for Building and Securing AI (PDF)](https://kailash.site/kailash-paper.pdf)

### trishula

trishula is a web application and API firewall for Kubernetes: eBPF-native and developer-first. Policy compiles into two planes. An XDP/kernel plane answers the cheap decisions in microseconds. A userspace plane runs the deep checks, and it leans on positive security (fingerprinting, behaviour analysis) rather than signature lists alone. Policy is CEL rules over a structured request view, or the OpenAPI spec the API already has. You don't learn a proprietary rule language, and there's no vendor console to log into. It installs as three workloads through Helm. Every verdict becomes a correlated OpenTelemetry record.

- **Code:** [github.com/trishula-dev/trishula](https://github.com/trishula-dev/trishula)
- **Website:** [trishula.dev](https://trishula.dev/)
- **Paper:** [Trishula: An eBPF-Native, Developer-First Web Application and API Firewall for Kubernetes (PDF)](https://trishula.dev/assets/trishula-paper.pdf)

### agentpcap

agentpcap is a read-only tap. It watches the socket and pipe boundaries where language-model agents reach their tools, and it reassembles MCP and A2A traffic into classified sessions. Its output is the record nobody else keeps: an append-only, hash-chained, per-host log of who called what, with which capabilities, when. It is one static Rust binary with eBPF. Your agents need no library, your routing stays as is, and no gateway joins the path.

- **Code:** [github.com/shsingh/agentpcap](https://github.com/shsingh/agentpcap)
- **Website:** [agentpcap.kalatopi.sh](https://agentpcap.kalatopi.sh/)
- **Paper:** [Agentpcap: reading agent tool calls at the socket boundary (PDF)](https://agentpcap.kalatopi.sh/agentpcap-paper.pdf)

### pqscan

pqscan is a post-quantum readiness scanner for TLS and QUIC endpoints. It reads one target or a target list and writes one record per target: the full TLS/QUIC configuration, a PQ readiness rating, ML-KEM and hybrid group detection (including obsolete-draft exposure, the harvest-now-decrypt-later risk), and legacy suites. It is one small static binary that streams JSONL, so it chains with your recon toolset: target lines in from subfinder, httpx, or naabu; records out.

- **Code:** [github.com/shsingh/pqscan](https://github.com/shsingh/pqscan)
- **Website:** [pqscan.kalatopi.sh](https://pqscan.kalatopi.sh/)
- **Paper:** [pqscan: A Fast, Chainable Cipher-Configuration Scanner for TLS, QUIC, and Post-Quantum Readiness (PDF)](https://pqscan.kalatopi.sh/pqscan-paper.pdf)

### opensase

opensase is an open, self-hosted SASE-style edge, and one Nix flake is its single source of truth. Clients connect over OpenVPN. An mitmproxy add-on decrypts and re-encrypts traffic against a URL-category policy. ClamAV scans every payload, and every verdict lands in a JSONL decision log. It is growing two halves: a SASE edge for teams and servers, and a home appliance that installs like Pi-hole with per-device policy. The same flake boots the appliance and emits the GHCR containers byte-for-byte.

- **Code:** [github.com/shsingh/opensase](https://github.com/shsingh/opensase)
- **Website:** [opensase.kalatopi.sh](http://opensase.kalatopi.sh/)

### ai-sec-lab

ai-sec-lab is a single-node AI prompt-security lab on one Apple-Silicon MacBook Pro. It has four pieces: a Kubernetes Gateway API edge, a policy gate (NOVA: keywords, semantics, and an LLM judge; Laya adds typed verdicts), a real LLM application, and an attack corpus. The corpus succeeds against the ungated path and returns 403 through the gated edge. Everything is FOSS and declarative: the machine is a NixOS flake, the cluster is OpenTofu, the policy lives in Git, and the notebooks are the acceptance tests.

- **Code:** [github.com/shsingh/ai-sec-lab](https://github.com/shsingh/ai-sec-lab)
- **Website:** [ai-sec-lab.kalatopi.sh](https://ai-sec-lab.kalatopi.sh/)
