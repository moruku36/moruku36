# Kentaro Mori

[English](README.md) | [日本語](README.ja.md)

**Secure LLM infra / DevSecOps / Cloud / Security**  

## Things I built hands-on

- **[Home AI Engineering Lab](https://github.com/moruku36/home-ai-engineering-lab)**  
  I built and run a personal lab on an Intel NUC (Ubuntu, Docker Compose) for automation and observability — n8n, Prometheus, Grafana, and Uptime Kuma — plus an offline KVM analysis guest with no virtual NIC. A Mac mini hosts OpenClaw and coding-CLI experiments. Admin UIs stay on loopback and are reached through SSH tunnels.

- **[AI Governance Control](https://github.com/moruku36/ai-governance-control)**  
  I designed and wrote a Python 3.11+ governance layer for work from a person or a coding agent: task contracts, evidence checks, an approved offline Linux container path, and a human decision before anything reaches `main`. No automatic merge or deploy.

- **[Level 2 Multi-cloud Terraform Validation](https://github.com/moruku36/cloud-validation-level2-multicloud)**  
  I designed a Terraform lifecycle on disposable AWS, Azure, and GCP environments: an L7 load balancer and two private VMs (no public SSH), keyless OIDC, remote state, GitHub Actions, monitoring, chaos tests, and clean destroy. I set the design and safety boundaries; Codex did most of the concrete implementation within them.

## Selected OSS Contributions

- **[Apache Beam #41691](https://github.com/apache/beam/pull/41691)** · Merged — Clarified when `to_dataframe` batches schema-aware rows automatically and when an explicit pandas proxy requires pre-batched input.
- **[Exrex #82](https://github.com/asciimoo/exrex/pull/82)** · Merged — Fixed regex simplification so factoring out a common prefix preserves alternation grouping and capture numbering; added regression tests.

## Certifications

- AWS Certified Solutions Architect – Professional
- Google Cloud Associate Cloud Engineer
- 情報処理安全確保支援士 (Registered Information Security Specialist)
- 応用情報技術者 (Applied Information Technology Engineer)

## Writing & links

- Book: [AIエージェントを安全に動かす設計入門](https://zenn.dev/kentaro36/books/ai-agent-safety-design)
- [Zenn](https://zenn.dev/kentaro36) · [note](https://note.com/moruku1887) · [DEV Community](https://dev.to/moruku36) · [Independent Tech Research Notes](https://github.com/moruku36/independent-tech-research-notes)
- [X](https://x.com/moruku36) · [YouTube](https://www.youtube.com/@morikentaro3753)
