---
title: "Projects"
date: 2026-12-05
draft: false
author: Shain Singh
---

Things I am building — distribution, tooling and platform work with an AI-security edge.

## Kailash OS

A NixOS-based Linux distribution for AI security — one declaratively built environment for offensive, defensive, and platform tooling. Kailash OS keeps the distribution contract that made Kali Linux the default security environment: curated tooling, category navigation, live images, and self-consistent surfaces. The AI systems stack is the surface Kali Linux never mapped — the Nix flakes define everything that attacks, defends, or runs an AI system exactly once.

**Code:** [github.com/kailash-os/kailash-os](https://github.com/kailash-os/kailash-os) · **Website:** [kailash.site](https://kailash.site/) · **Docs:** [docs.kailash.tools](https://docs.kailash.tools/) · **Recipes:** [book.kailash.tools](https://book.kailash.tools/)

## Trishula

eBPF-native, developer-first WAF & API firewall for Kubernetes — kernel shield, userspace engine, control plane.

**Code:** [github.com/trishula-dev/trishula](https://github.com/trishula-dev/trishula) · **Website:** [trishula.dev](https://trishula.dev/)

## agentpcap

A read-only, protocol-aware tap for agent tool calls: MCP/A2A sessions on hosts and clusters, streaming to an append-only, hash-chained per-host ledger. Rust + eBPF.

**Code:** [github.com/shsingh/agentpcap](https://github.com/shsingh/agentpcap) · **Website:** [agentpcap.kalatopi.sh](https://agentpcap.kalatopi.sh/)

## pqscan

A TLS/QUIC/PQC cipher-configuration scanner: one small static binary, streaming JSONL, chains with subfinder/httpx/naabu/nuclei. Detects ML-KEM/hybrid groups, obsolete-draft (HNDL) exposure, legacy suites.

**Code:** [github.com/shsingh/pqscan](https://github.com/shsingh/pqscan) · **Website:** [pqscan.kalatopi.sh](https://pqscan.kalatopi.sh/)

## opensase

Using FOSS tools to create components for SASE (Secure Access Service Edge) in containers.

**Code:** [github.com/shsingh/opensase](https://github.com/shsingh/opensase) · **Website:** [opensase.kalatopi.sh](http://opensase.kalatopi.sh/)

## ai-sec-lab

AI security using FOSS tools with MacBook Pro — Laya + NOVA prompt protection with Gateway API implementation on Kubernetes.

**Code:** [github.com/shsingh/ai-sec-lab](https://github.com/shsingh/ai-sec-lab) · **Website:** [ai-sec-lab.kalatopi.sh](https://ai-sec-lab.kalatopi.sh/)
