---
title: "RLS と Storage ポリシー"
---

公開スキーマ（特に `public`）の全テーブルで RLS を有効化します。ダッシュボードから作ったテーブルは既定で RLS が有効ですが、SQL Editor やマイグレーションで作ったテーブルは、自分で有効化しないとオフのままです。

RLS を有効にしただけでは、`anon` と `authenticated` は、その操作向けのポリシーが1本も無いと拒否されます（デフォルト拒否）。GRANT が残っていても 0 行です。逆に、RLS を有効化し忘れると書いたポリシーは無視され、GRANT があるロールからは全行が見えたままになります。有効化とポリシー作成はセットでやってください。`service_role`（secret key）とテーブル所有者は RLS を迂回します。鍵の話は「secret key の扱い」の章です。

よくある悪い例です。

```sql
-- ❌ 悪い例1：ログインしていれば全員の行が読める
create policy "authenticated can read all"
on public.profiles for select
to authenticated
using (true);

-- ❌ 悪い例2：user_metadata はユーザー自身が書き換えられるので認可に使えない
create policy "admin can read all"
on public.profiles for select
to authenticated
using ((auth.jwt() -> 'user_metadata' ->> 'role') = 'admin');
```

ロールや管理者判定を JWT に載せる必要があるときは、ユーザーが編集できない `app_metadata`（Auth Admin API でのみ更新）を使うか、所属テーブルなど DB 上の事実をポリシーで参照します。toB 向けの具体例は「toB（membership）と MFA」の章です。

良い例です。`(select auth.uid())` は、関数の結果を文ごとに1回だけ評価する書き方です。本人の行だけを扱い、INSERT / UPDATE には `with check` も付けて、他人の `user_id` へのなりすましや書き換えを防ぎます。DELETE のポリシーは置いていないので、削除は拒否されます。

```sql
-- ✅ 良い例：本人の行だけ参照・作成・更新できる
alter table public.profiles enable row level security;

create policy "profiles: select own"
on public.profiles for select
to authenticated
using ((select auth.uid()) = user_id);

create policy "profiles: insert own"
on public.profiles for insert
to authenticated
with check ((select auth.uid()) = user_id);

create policy "profiles: update own"
on public.profiles for update
to authenticated
using ((select auth.uid()) = user_id)
with check ((select auth.uid()) = user_id);
```

未ログイン（`anon`）に、公開してよい行だけ読ませたい場合は、`using` で公開条件を厳しく絞ったポリシーを書きます（例：フラグ列が true の行だけ）。`to anon` はログイン後の `authenticated` には効かないので、ログイン中にも見せるなら `to anon, authenticated` にするか、同じ条件のポリシーを両方に付けます。公開条件に合わない行は、`authenticated` 向けの本人用ポリシーに任せます。

## 実装でつまずきやすいところ

全テーブルを同じ `auth.uid()` パターンで済ませず、実際のアクセスモデル（本人だけ、同じ企業のメンバー、公開など）に合わせて書いてください。

INSERT・UPDATE の戻り値（`.select()` や `RETURNING`）をクライアントに返すには、参照用の SELECT ポリシーが必要です。UPDATE で SELECT ポリシーが無いと、エラーにならず 0 件のままなので、テストで気づきにくいです。INSERT は行が入ったうえで、SELECT ポリシーが無いと返り値だけが空になります。他人の `user_id` への書き込みなど、`with check` 違反はエラー（`42501`）になります。

Storage は `storage.objects` へのポリシーで制御します。条件には `bucket_id` を入れ、対象のバケットだけに限定します。upsert には INSERT＋SELECT＋UPDATE が必要です。public バケットの公開 URL と、作成済みの signed URL 経由のダウンロードは、RLS の対象外です。

## 参考リンク

- [Supabase: Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Supabase: Storage access control](https://supabase.com/docs/guides/storage/security/access-control)
