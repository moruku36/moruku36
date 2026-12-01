# 森 健太郎

[English](README.md) | [日本語](README.ja.md)

**Secure LLM infra / DevSecOps / Cloud / Security**  
手を動かして作る、AIエージェントとクラウド基盤。

## 手を動かして作ったもの

- **[Home AI Engineering Lab](https://github.com/moruku36/home-ai-engineering-lab)**  
  自宅の Intel NUC（Ubuntu、Docker Compose）上に、自動化と可観測性のための個人ラボ（n8n、Prometheus、Grafana、Uptime Kuma）と、仮想NICのないオフラインの KVM 分析ゲストを構築し、運用しています。Mac mini では OpenClaw とコーディング用 CLI の実験をしています。管理 UI はループバックのみで、SSH トンネル経由でアクセスします。

- **[AI Governance Control](https://github.com/moruku36/ai-governance-control)**  
  人またはコーディングエージェントの成果物を受け入れるかどうかを判断するための、Python 3.11+ のガバナンス層を設計し、実装しました。タスク契約、証跡の検証、承認済みのオフライン Linux コンテナ経路、そして `main` に乗せる前の人の判断が中心です。自動マージや自動デプロイはありません。

- **[Level 2 Multi-cloud Terraform Validation](https://github.com/moruku36/cloud-validation-level2-multicloud)**  
  使い捨ての AWS / Azure / GCP 環境向けに、Terraform のライフサイクルを設計しました。対象は L7 ロードバランサーとプライベート VM 2 台（公開 SSH なし）、キーレス OIDC、リモートステート、GitHub Actions、監視、障害試験、そして完全削除です。全体設計と安全境界は私が定義し、具体的な実装の大部分は、その境界の中で Codex が担いました。

## OSSへの主な貢献

- **[Apache Beam #41691](https://github.com/apache/beam/pull/41691)**（マージ済み）：`to_dataframe` がスキーマ付きの行を自動でバッチ化する場合と、pandas のプロキシを明示する際にバッチ化済みの入力が必要な場合の違いを、ドキュメントで明確にしました。
- **[Exrex #82](https://github.com/asciimoo/exrex/pull/82)**（マージ済み）：正規表現の共通接頭辞をくくり出しても、選択肢のグループ化とキャプチャ番号が保たれるよう修正し、回帰テストを追加しました。

## 資格

- AWS Certified Solutions Architect – Professional
- Google Cloud Associate Cloud Engineer
- 情報処理安全確保支援士 (Registered Information Security Specialist)
- 応用情報技術者 (Applied Information Technology Engineer)

## 発信・リンク

- 本: [AIエージェントを安全に動かす設計入門](https://zenn.dev/kentaro36/books/ai-agent-safety-design)
- [Zenn](https://zenn.dev/kentaro36) · [note](https://note.com/moruku1887) · [DEV Community](https://dev.to/moruku36) · [Independent Tech Research Notes](https://github.com/moruku36/independent-tech-research-notes)
- [X](https://x.com/moruku36) · [YouTube](https://www.youtube.com/@morikentaro3753)
