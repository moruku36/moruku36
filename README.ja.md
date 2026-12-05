# 森 健太郎

[English](README.md) | [日本語](README.ja.md)

**Secure LLM infra / DevSecOps / Cloud / Security**  
手を動かして作る、AIエージェントとクラウド基盤。

## 手を動かして作ったもの

- **[Home AI Engineering Lab](https://github.com/moruku36/home-ai-engineering-lab)**  
  Intel NUC（n8n・Prometheus・Grafana・Uptime Kuma、オフライン KVM）と Mac mini（OpenClaw・コーディング CLI）で運用する個人ラボ。管理 UI は SSH トンネル経由のみ。

- **[AI Governance Control](https://github.com/moruku36/ai-governance-control)**  
  人やコーディングエージェントの成果物を検証する Python 3.11+ のガバナンス層。タスク契約・証跡検証・オフライン Linux コンテナ経路を備え、`main` 反映は人の承認必須（自動マージなし）。

- **[Level 2 Multi-cloud Terraform Validation](https://github.com/moruku36/cloud-validation-level2-multicloud)**  
  使い捨て AWS / Azure / GCP 環境の Terraform ライフサイクル（L7 LB・プライベート VM・OIDC・障害試験・完全削除）。設計と安全境界を定義し、実装の大部分は Codex が担当。

## OSSへの主な貢献とKaggle実績

- **[Apache Beam #41691](https://github.com/apache/beam/pull/41691)**（マージ済み）：`to_dataframe` の自動バッチ化と、pandas プロキシ明示時の事前バッチ化要件をドキュメントで明確化。
- **[Exrex #82](https://github.com/asciimoo/exrex/pull/82)**（マージ済み）：共通接頭辞のくくり出し時に選択肢のグループ化とキャプチャ番号を保つよう修正し、回帰テストを追加。
- **[Google – The Gemma 4 Developer Agent Competition](https://www.kaggle.com/certification/competitions/morikentaro36/gemma-4-developer-agent)**（Kaggle）：チーム moruku36 で **最終176位・銀メダル**。

## 資格

- AWS Certified Solutions Architect – Professional
- Google Cloud Associate Cloud Engineer
- 情報処理安全確保支援士 (Registered Information Security Specialist)
- 応用情報技術者 (Applied Information Technology Engineer)

## 発信・リンク

- 本: [AIエージェントを安全に動かす設計入門](https://zenn.dev/kentaro36/books/ai-agent-safety-design)
- [Zenn](https://zenn.dev/kentaro36) · [note](https://note.com/moruku1887) · [DEV Community](https://dev.to/moruku36) · [X](https://x.com/moruku36) · [YouTube](https://www.youtube.com/@morikentaro3753) · [Independent Tech Research Notes](https://github.com/moruku36/independent-tech-research-notes)
