---
title: "前提：Supabase の API はブラウザから直接呼べる"
---

Supabase のクライアントは、publishable key（anon key）を使って、ブラウザから Data API・Auth・Storage を直接呼び出します。publishable key は公開される前提の鍵なので、「鍵を知っている人だけがアクセスできる」という守り方はできません。

なので、守りは次の3層で考えます。

| 層 | 役割 | 主な手段 |
| --- | --- | --- |
| DB（Supabase） | 誰がどの行・ファイルに触れるかを最終的に制限 | RLS、Storage ポリシー、GRANT の最小化 |
| アプリ（Next.js） | 各サーバー操作ごとに認証・認可 | Server Action / Route Handler 内での毎回の検証、DAL（データアクセス層）、入力検証 |
| 鍵・運用 | 鍵と運用者アカウントの保護、検知と対応 | secret key の管理、管理者 MFA（多要素認証）、ログ監視、対応手順 |

目指したいのは、Next.js に不備があっても、他人のデータは DB 側で返らない状態です。

## publishable key（anon key）とは

ダッシュボードでは publishable key（`sb_publishable_...`）と出ます。環境変数や古い記事では `SUPABASE_ANON_KEY` や anon key と書かれていることが多いですが、同じ系統のクライアント向けの鍵です。

この鍵の役割は、どの Supabase プロジェクトへのリクエストかを識別することです。付与される Postgres ロールは基本 `anon` で、鍵単体では管理者権限になりません。

ログイン後は、ブラウザのクライアントが publishable key に加えてユーザーの JWT（アクセストークン）を載せます。API はその JWT を見て `authenticated` として扱い、RLS は `auth.uid()` などトークン由来の identity で行を絞ります。

未ログインのときは、JWT が無い（または anon のままの）リクエストになり、ロールは `anon` です。ここで GRANT・RLS・Storage ポリシーが許した範囲だけができます。

secret key（旧 service_role）は RLS を迂回します。ブラウザに載せる鍵とは反対側の鍵なので、扱い方は「secret key の扱い」の章で書きます。

## 参考リンク

- [Supabase: API keys](https://supabase.com/docs/guides/api/api-keys)
