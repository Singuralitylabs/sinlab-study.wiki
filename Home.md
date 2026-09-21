## 🎯 プロジェクト概要

「AIと学ぶ実践Web技術講座」の学習フェーズを支援するWebアプリケーション「**Sinlab Study**」の開発プロジェクトです。受講生向けに学習コンテンツ配信・進捗管理・課題提出・AIレビュー機能を、運営向けにコンテンツ管理・受講生管理機能を提供します。

> 関連サービスとして[Sinlabポータル](https://github.com/Singuralitylabs/portal-site)が存在しますが、本サービスは独自のSupabaseプロジェクトを使用し、認証基盤は独立しています。

### 主な機能

- **学習コンテンツ配信** — Theme > Phase > Week > コンテンツの4階層構造で、動画・テキスト・演習・スライドを配信
- **進捗管理** — コンテンツ単位の完了トグルと、ダッシュボードでの進捗率表示
- **課題提出** — コード貼り付け（単一/複数ファイル）またはURL共有による演習課題の提出
- **AIレビュー** — 提出コードに対してGemini APIによる自動レビューを実施
- **管理機能** — コンテンツCRUD（テーマ管理含む）、受講生進捗一覧、提出管理、ユーザー承認・ロール管理

### 技術スタック

- **フロントエンド**: Next.js 16 (App Router) / React 19 / TypeScript 5
- **UI**: Tailwind CSS 4 / Shadcn/UI / CodeMirror 6
- **認証**: Supabase Auth (Google OAuth + 承認フロー)
- **データベース**: Supabase (PostgreSQL + RLS + Storage)
- **AI**: Google Gemini API
- **ランタイム / コード品質**: Bun / Biome
- **ホスティング**: Vercel
- **開発環境**: Git/GitHub, GitHub Actions

## 📚 ドキュメント

### 開発ガイド

- [チーム開発ガイドライン](https://github.com/Singuralitylabs/team-development) - チーム開発の方針
- [環境構築手順 (README)](https://github.com/Singuralitylabs/sinlab-study/blob/main/README.md) - 開発環境のセットアップ方法・主要スクリプト
- [テスト方針](https://github.com/Singuralitylabs/sinlab-study/blob/main/docs/testing.md) - テスト戦略とユニットテスト実行方法
- [本番環境リリース手順](https://github.com/Singuralitylabs/sinlab-study/wiki/%E6%9C%AC%E7%95%AA%E7%92%B0%E5%A2%83%E3%83%AA%E3%83%AA%E3%83%BC%E3%82%B9%E6%89%8B%E9%A0%86) - `main` から `release` への反映手順（Step 1〜10）、ロールバック方針、トラブルシューティング
- [Supabase Keepalive](https://github.com/Singuralitylabs/sinlab-study/wiki/Supabase-Keepalive) - Supabase無料プランの自動Pause防止ワークフローの運用メモ（Secrets・手動実行・失敗時対応）

### 設計資料

- [要件定義書](https://github.com/Singuralitylabs/sinlab-study/blob/main/docs/requirements.md) - プロジェクト概要、機能要件、非機能要件、画面一覧
- [機能設計書](https://github.com/Singuralitylabs/sinlab-study/blob/main/docs/specification.md) - アーキテクチャ、認証・認可、API仕様、画面設計、コンポーネント設計
- [データベース設計書](https://github.com/Singuralitylabs/sinlab-study/blob/main/docs/database.md) - テーブル定義、RLSポリシー、インデックス、トリガー

## 🤝 貢献方法

### バグ報告・機能要望

GitHub の [Issues](https://github.com/Singuralitylabs/sinlab-study/issues) で報告してください。

### 開発の進め方

本リポジトリの開発は、[ポータルサイト開発フロー](https://github.com/Singuralitylabs/portal-site/wiki/%E3%83%9D%E3%83%BC%E3%82%BF%E3%83%AB%E3%82%B5%E3%82%A4%E3%83%88%E9%96%8B%E7%99%BA%E3%83%95%E3%83%AD%E3%83%BC)に準拠します。

```
Issue作成 → 担当者・レビュワー決定 → （設計レビュー）→ 実装 → 実装レビュー → Approve → マージ
```

1. **Issue作成** — 誰でもいつでも作成可能。テンプレートに沿ってタイトル・概要・詳細・タスクチェックボックスを記載します。
2. **担当者・レビュワー決定** — 週1回のチーム開発会議で Issue 内容を確認・明確化し（必要に応じて分割）、スキルセット・作業量・本人希望を考慮して担当者とレビュワーを決定します。
3. **設計レビュー** — 新機能・機能改善は実装前に設計レビューを実施します。バグ修正・ドキュメント更新は原則不要です。
4. **実装** — 作業用ブランチを切って実装します。論理的なコミット粒度を保ち、Biome（`bun run check`）でのフォーマット・リントとテスト（`bun run test`）をローカルで通してから push してください。
5. **プルリクエスト作成** — Base を `main`、Assignee を自身、Reviewers に指定レビュワー＋**GitHub Copilot（必須）**を設定し、[プルリクエストテンプレート](https://github.com/Singuralitylabs/sinlab-study/blob/main/.github/pull_request_template.md)に従って記載します。
6. **実装レビュー・マージ** — レビュワーは機能要件・コード品質・設計妥当性・パフォーマンスを確認します。マージ前には「全レビュワーから Approve」「GitHub Actions のテスト合格」「コンフリクト解消」「フォーマットチェック合格」を満たすこと。マージはプロジェクトリーダーが実行します。

#### ブランチ命名規則

`<prefix>/<更新内容に沿った名称>` の形式で命名します。

| prefix | 用途 |
|:--|:--|
| `feature/` | 新機能 |
| `bug/` | バグ修正 |
| `docs/` | ドキュメント更新 |
| `refactor/` | リファクタリング |
| `env/` | 環境設定変更 |

> `main` ブランチへの直接コミット・直接 push、および force push は禁止です。`main` への反映は必ずプルリクエスト経由で行ってください。
