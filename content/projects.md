---
title: "Projects"
date: 2026-12-05
draft: false
author: Shain Singh
---

Things I am building — distribution, tooling and platform work with an AI-security edge.

## kailash

A NixOS-based Linux distribution for AI security — one declaratively built environment for offensive, defensive, and platform tooling. kailash keeps the distribution contract that made Kali Linux the default security environment: curated tooling, category navigation, live images, and self-consistent surfaces. The AI systems stack is the surface Kali Linux never mapped — the Nix flakes define everything that attacks, defends, or runs an AI system exactly once.

- **Code:** [github.com/kailash-os/kailash-os](https://github.com/kailash-os/kailash-os)
- **Website:** [kailash.site](https://kailash.site/)
- **Docs:** [docs.kailash.tools](https://docs.kailash.tools/)
- **Recipes:** [book.kailash.tools](https://book.kailash.tools/)

## trishula

A web application and API firewall for Kubernetes — eBPF-native and developer-first. Policy compiles into two planes: an XDP/kernel plane answers the cheap decisions in microseconds; a userspace plane runs the deep checks, using positive security (fingerprinting, behaviour analysis) rather than signature lists alone. Policy source: CEL rules over a structured request view, or the OpenAPI spec the API already has — no proprietary rule language, no vendor console. Installs as three workloads via Helm; every verdict is a correlated OpenTelemetry record.

- **Code:** [github.com/trishula-dev/trishula](https://github.com/trishula-dev/trishula)
- **Website:** [trishula.dev](https://trishula.dev/)

## agentpcap

A read-only tap that observes the socket and pipe boundaries where language-model agents reach their tools, reassembling MCP and A2A traffic into classified sessions. It produces the artefact none of the market produces: an append-only, hash-chained per-host record of who called what, with which capabilities, when. One static Rust binary with eBPF — no agent-side library, no routing change, no gateway in the path.

- **Code:** [github.com/shsingh/agentpcap](https://github.com/shsingh/agentpcap)
- **Website:** [agentpcap.kalatopi.sh](https://agentpcap.kalatopi.sh/)

## pqscan

A post-quantum readiness scanner for TLS and QUIC endpoints. It reads one target or a target list and writes one scan record per target: the full TLS/QUIC configuration, a PQ readiness rating, ML-KEM/hybrid group detection (including obsolete-draft exposure — harvest-now-decrypt-later hygiene), and legacy suites. One small static binary; streams JSONL so it chains with the recon toolset — target lines in from subfinder/httpx/naabu, records out.

- **Code:** [github.com/shsingh/pqscan](https://github.com/shsingh/pqscan)
- **Website:** [pqscan.kalatopi.sh](https://pqscan.kalatopi.sh/)

## opensase

An open, self-hosted SASE-style edge, deployed from a single source of truth — a Nix flake. Clients connect over OpenVPN; an mitmproxy add-on decrypts and re-encrypts traffic per a URL-category policy; every payload is scanned by ClamAV; every verdict is written to a JSONL decision log. It is growing two halves: the SASE edge for teams and servers, and a home appliance installed like Pi-hole with per-device policy — the same flake that boots the appliance emits the GHCR containers byte-for-byte.

- **Code:** [github.com/shsingh/opensase](https://github.com/shsingh/opensase)
- **Website:** [opensase.kalatopi.sh](http://opensase.kalatopi.sh/)

## ai-sec-lab

A single-node AI prompt-security lab that runs on one Apple-Silicon MacBook Pro: a Kubernetes Gateway API edge, a policy gate (NOVA — keywords, semantics, LLM judge — plus Laya typed verdicts), a real LLM application, and an attack corpus. The corpus succeeds against the ungated path and returns 403 through the gated edge. Everything is FOSS and declarative: the machine is a NixOS flake, the cluster is OpenTofu, the policy lives in Git, and the notebooks are the acceptance tests.

- **Code:** [github.com/shsingh/ai-sec-lab](https://github.com/shsingh/ai-sec-lab)
- **Website:** [ai-sec-lab.kalatopi.sh](https://ai-sec-lab.kalatopi.sh/)
