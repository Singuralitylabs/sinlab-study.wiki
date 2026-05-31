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

### 設計資料

- [要件定義書](https://github.com/Singuralitylabs/sinlab-study/blob/main/docs/requirements.md) - プロジェクト概要、機能要件、非機能要件、画面一覧
- [機能設計書](https://github.com/Singuralitylabs/sinlab-study/blob/main/docs/specification.md) - アーキテクチャ、認証・認可、API仕様、画面設計、コンポーネント設計
- [データベース設計書](https://github.com/Singuralitylabs/sinlab-study/blob/main/docs/database.md) - テーブル定義、RLSポリシー、インデックス、トリガー

## 🤝 貢献方法

### バグ報告・機能要望

GitHub の [Issues](https://github.com/Singuralitylabs/sinlab-study/issues) で報告してください。

### 開発の進め方

- `main` ブランチへの直接コミット・直接 push は禁止です。変更は必ず作業用ブランチ（`feature/...`、`fix/...`、`docs/...`、`refactor/...` など）を切ってから行ってください。
- `main` への反映は必ずプルリクエスト経由で行い、[プルリクエストテンプレート](https://github.com/Singuralitylabs/sinlab-study/blob/main/.github/pull_request_template.md)に従ってください。
