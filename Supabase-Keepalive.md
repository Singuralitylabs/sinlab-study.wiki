## Supabase Keepalive（自動Pause防止）

Supabase 無料プランは7日間APIアクセスが無いプロジェクトを自動Pauseするため、GitHub Actions（`.github/workflows/supabase-keepalive.yml`）が毎日 REST API にアクセスする。

### 仕組み

- トリガーは `schedule`（毎日 JST 06:00、`cron: "0 21 * * *"`）＋ `workflow_dispatch` のみ。`push` / `pull_request` では起動しない（Secrets を fork PR に晒さないため）
- `strategy.matrix` で dev / prod の2ジョブ。各ジョブが `GET {URL}/rest/v1/learning_themes?select=id&limit=1` に publishable key（`apikey` / `Authorization: Bearer`、service_role は使わない）でアクセスし、HTTP 200 以外で失敗する
- 前提：anon ロールにテーブル SELECT 権限（Supabase 既定 GRANT）が残っていること。`learning_themes` の SELECT ポリシーは `TO authenticated` のみだが、ポリシー不適用の anon には 0 行で HTTP 200 が返るため、これでカウントされる。anon から REVOKE すると毎日 401/403 で失敗するため、テーブル権限を見直す場合はこの到達先も更新すること

### Secrets（4件。値はいずれも publishable key）

- `SUPABASE_KEEPALIVE_DEV_URL` / `SUPABASE_KEEPALIVE_DEV_KEY`
- `SUPABASE_KEEPALIVE_PROD_URL` / `SUPABASE_KEEPALIVE_PROD_KEY`

### 運用

- 手動実行：Actions 画面から「Supabase Keepalive」→「Run workflow」
- 60日間コミットが無いと GitHub が schedule を自動無効化するため、長期停止後は Actions 画面で再有効化すること
- 失敗時の標準通知メールは同ワークフローファイルの最終コミッターにのみ届くため、担当交代時は空コミットで通知先を更新すること
- Pause 済みプロジェクトの復旧は Supabase ダッシュボードから手動で行う
