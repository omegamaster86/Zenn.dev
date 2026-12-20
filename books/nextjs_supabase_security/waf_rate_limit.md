---
title: "WAF/CDN・レート制限"
---

## できること

- **WAF は Next.js の前に置く**。不審な通信や大量アクセスを、アプリに届く前に抑止できる。
- **CDN** は静的資産などの配信を速くするための層。セッションを扱うレスポンスをキャッシュしない設定が必要（後述）。
- **Data API の事前チェック関数**：`pgrst.db_pre_request` に登録した Postgres 関数で、リクエストごとにヘッダーや IP を見てチェックできる。追加の API キー確認は読み取りにも使える。公式の IP 単位レート制限の例は、書き込み（`POST` / `PUT` / `PATCH` / `DELETE`）だけを対象にする。`GET` / `HEAD` は読み取り専用トランザクションなので、この例では制限できない。
- **Auth のレート制限と CAPTCHA**：サインアップやログインなど認証エンドポイントへの総当たり・bot 登録を抑える。
- **ネットワーク制限**：Postgres とプーラーに接続できる IP 範囲を制限できる。

公式ドキュメントの例は関数を `public.check_request` として置きます。この本では、`security definer` 関数を RPC に出さない方針に合わせ、`private` に置きます。事前チェックはロール切り替えのあとに走るので、`anon` / `authenticated` / `service_role` が関数を実行できる必要があります。`private` は Data API の公開スキーマに追加しません。

```sql
-- 先に関数を作る。無い状態で登録すると Data API が失敗する
create schema if not exists private;

create or replace function private.check_request()
returns void
language plpgsql
security definer
set search_path = ''
as $$
begin
  -- 実装は公式ドキュメントの例を参照（レート制限テーブルも private に置く）
end;
$$;

revoke all on function private.check_request() from public, anon, authenticated, service_role;
grant usage on schema private to anon, authenticated, service_role;
grant execute on function private.check_request() to anon, authenticated, service_role;

alter role authenticator
  set pgrst.db_pre_request = 'private.check_request';

notify pgrst, 'reload config';
```

## できないこと・注意点

- **Next.js の前の WAF では、Supabase への直接アクセス（`*.supabase.co`）は守れない**。ブラウザから直接呼べる API は、DB 側の RLS・GRANT で守る。
- **ネットワーク制限は Postgres とプーラーだけ**に効く。Data API（PostgREST）、Auth、Storage などの HTTPS API や supabase-js 経由のアクセスには効かない。適用すると Edge Functions からの直接の DB 接続は使えなくなり、既存のプーラー接続も切れる。
- 事前チェック関数は **Data API（PostgREST）だけ**に効き、Realtime や Storage には効かない。読み取りの大量取得対策には、件数制限・累積取得量の監視など別の手段が必要（運用の章）。
- Auth のレート制限と CAPTCHA は**認証エンドポイント向け**の保護で、全 API を守る WAF ではない。
- CDN や ISR を使う場合、セッション更新時の `Set-Cookie` を含むレスポンスがキャッシュされると、別のユーザーに他人のセッションが渡ってしまうおそれがある。対策は次のとおり。
  - 認証やセッション更新が起きるルートでは ISR を使わない。Next.js では `export const dynamic = 'force-dynamic'` を付ける。
  - `@supabase/ssr` の `setAll` が第2引数で渡す `Cache-Control` / `Expires` / `Pragma` を、Proxy でレスポンスに付ける。
  - CloudFront などは `Cache-Control` だけでは足りないことがある。キャッシュポリシーの Minimum TTL を 0 にするなど、CDN 側の設定も確認する。

## 参考リンク

- [Supabase: Securing your API](https://supabase.com/docs/guides/api/securing-your-api)
- [Supabase: Network Restrictions](https://supabase.com/docs/guides/platform/network-restrictions)
- [Supabase: Auth rate limits](https://supabase.com/docs/guides/auth/rate-limits)
- [Supabase: CAPTCHA protection](https://supabase.com/docs/guides/auth/auth-captcha)



