---
title: "secret key の扱い"
---

secret key（`sb_secret_...`、旧 `service_role` キー）は、**ユーザーの JWT（アクセストークン）が無いリクエスト**で RLS を迂回します。JWT が付いていると、secret key で初期化したクライアントでも、そのユーザーの RLS で動きます。迂回するのは RLS で、`service_role` への GRANT が無い操作は権限エラーになります。仕組みの詳細は「GRANT・ビュー・security definer」の章です。

ユーザー操作では、publishable key とユーザーの JWT のクライアントを使います。secret key に JWT を載せて RLS が効くことを期待する使い方はしません。

## 置いてはいけない場所

- ブラウザ、モバイルアプリ、ソース管理、`NEXT_PUBLIC_` 付きの環境変数には絶対に置かない（`NEXT_PUBLIC_` はブラウザ向けのバンドルに埋め込まれる）。

## サーバーでの使い方

- サーバー側でも安易に使わない。ユーザー操作はユーザーの JWT と publishable key のクライアントで実行して RLS を効かせ、secret key は管理処理・バッチ・後述のサーバー集約など、自前で認可チェックを行う箇所に限定する。
- バックエンドの単位（Next.js のサーバー、バッチ、Edge Function など）ごとに別の secret key を使い、漏えい時はそのキーだけローテーションできるようにする。
- secret key を使うモジュールは `import 'server-only'` で保護し、`process.env` の参照を1か所（DAL など）に閉じ込める。

```ts
// lib/supabase/admin.ts
// Next.js サーバー用。バッチや Edge Function には別の secret key を渡す
import 'server-only' // Client Component から import されるとビルドエラーになる
import { createClient } from '@supabase/supabase-js'

export function createAdminClient() {
  return createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SECRET_KEY!, // NEXT_PUBLIC_ を付けない
    {
      auth: {
        persistSession: false,
        autoRefreshToken: false,
      },
    },
  )
}
```

`server-only` は、Client Component からこのモジュールが import されたときにビルドを止めます。サーバーのログやレスポンスへの鍵の混入、Route Handler が鍵や全件データを返す実装、`.env` のコミットまでは対象外です。Next.js はこの import を解釈します。依存として解決できない場合や lint が指摘する場合は、`npm install server-only` で追加します。

## 漏えいしたとき

secret key をブラウザから使うと HTTP 401 になることがあります。curl などブラウザ以外のツールからは使えるので、漏えい対策は鍵を公開しないことと、漏えい後のローテーションです。漏えいに気づいたら、まず原因を直し、そのあと該当キーをローテーションします。手順は [Rotate a leaked API key](https://supabase.com/docs/guides/security/rotate-leaked-api-keys) を参照してください。

publishable key と secret key を新しく作っても、旧 `anon` / `service_role` キーはダッシュボードで無効化するまで使えます。移行後は旧キーを無効化します。

## 参考リンク

- [Supabase: API keys](https://supabase.com/docs/guides/api/api-keys)
- [Supabase: Rotate a leaked API key](https://supabase.com/docs/guides/security/rotate-leaked-api-keys)


