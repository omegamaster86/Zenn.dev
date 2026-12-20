---
title: "GRANT・ビュー・security definer"
---

## GRANT とは

**GRANT** は PostgreSQL が持つ「誰（ロール）が、どのオブジェクトに、どの操作をしてよいか」を付与する SQL です。権限を外すのが **REVOKE** です。クエリの実行時は、RLS で行を絞るより先に、オブジェクト単位で通れるかどうかが決まります。

対象になるのは主に次のとおりです。

| 種類 | よく使う権限 | 意味（ざっくり） |
| --- | --- | --- |
| テーブル・ビュー | `SELECT` `INSERT` `UPDATE` `DELETE` | 行の読み書き |
| シーケンス | `USAGE` `SELECT` `UPDATE` | シリアル列の採番 |
| 関数 | `EXECUTE` | RPC や RLS からの呼び出し |

Supabase からブラウザ経由で DB に届くリクエストは、だいたい次のロールになります（前提章の publishable key・JWT の説明と対応します）。

- **`anon`** — 未ログイン。ユーザーのアクセストークンが無い、または role が `anon` のままのリクエスト。publishable key（やレガシーの anon key）だけではこのロールになる。Auth の anonymous sign-in は `authenticated`
- **`authenticated`** — ログイン後、ユーザーの JWT（アクセストークン）が付いたリクエスト
- **`service_role`** — secret key 用。ユーザーの JWT が無いリクエストでは **RLS を迂回する**のでクライアントには載せない。secret key でもユーザーの JWT が付いていれば、そのユーザーの RLS で動く

GRANT と RLS は別レイヤーです。両方そろって初めて意図どおり動きます。

| レイヤー | 決めること |
| --- | --- |
| GRANT / REVOKE | そのロールがテーブル・ビュー・関数に**到達できるか**、**どの操作**ができるか |
| RLS（ポリシー） | 到達できたうえで、**どの行**に触れるか |

混同しやすいパターンは次のとおりです。

- GRANT はあるが RLS で行が絞られる → 権限はあるのに 0 行（正常）
- RLS は正しいが GRANT が無い → オブジェクト自体に到達できずエラー
- RLS を有効にしたがポリシーが無い → デフォルト拒否（前章参照）

明示的に付ける例です。

```sql
-- authenticated だけが profiles を読める（行の絞り込みは別途 RLS）
grant select on table public.profiles to authenticated;

-- RLS ポリシー内から呼ぶヘルパー関数
grant execute on function private.org_role(uuid) to authenticated;
```

方針は **必要なロールに、必要な操作だけ** です。特に `public` スキーマは Data API の公開対象になりやすいので、まず権限を絞り、RLS で行を守る順で考えます。

## GRANT を絞る（RLS とは別のレイヤー）

既存のプロジェクトでは、`public` に作った新しいテーブルや関数に `anon` / `authenticated` / `service_role` への権限が自動で付きます。プロジェクトの作成時期や Data API 設定で、この既定は変わります。ダッシュボードの Data API 設定で新しいテーブルの自動公開をオフにすると、Data API が使う権限は外れます。次の権限は残ります。

- テーブルの `TRUNCATE` `REFERENCES` `TRIGGER` `MAINTAIN`（Postgres 17 以降）。`TRUNCATE` は RLS の対象外
- シーケンスの `UPDATE`
- 関数の `PUBLIC` への `EXECUTE`（どのロールからも呼べる既定）

関数の中や SQL からも届かないようにするなら、既定の権限を剥奪します。

```sql
-- 新しく作るオブジェクトに自動で権限が付かないようにする（公式ドキュメントの手順）
alter default privileges for role postgres in schema public
  revoke all on tables from anon, authenticated, service_role;

alter default privileges for role postgres in schema public
  revoke all on sequences from anon, authenticated, service_role;

alter default privileges for role postgres in schema public
  revoke all on functions from anon, authenticated, service_role;

alter default privileges for role postgres
  revoke execute on functions from public;
```

:::message alert
この手順は `postgres` が作るオブジェクトに効きます。別ロールでマイグレーションする場合は、そのロールの既定権限も同じように変えます。`supabase_admin` の既定権限は変更できません。最後の `revoke execute ... from public` は、他のスキーマで `postgres` が作る関数（RLS から呼ぶヘルパー関数など）にも効きます。それらの関数には、呼び出すロールへ `execute` を個別に付与しないとポリシーが失敗します。以後はテーブル、シーケンス、関数ごとに、必要な権限だけを明示的に GRANT してください。
:::

既存テーブルで、ブラウザから触らせたくないものは個別に剥奪します。

```sql
-- 監査ログはブラウザ（anon / authenticated）から一切触れないようにする
revoke all on table public.audit_logs from anon, authenticated;
```

## ビューは既定で所有者の権限で元テーブルを見る

ビューは既定では、所有者の権限で元テーブルを評価します。所有者が `bypassrls` を持たず、元テーブルの所有者でもないときは、その所有者に掛かる RLS で行が絞られます。テーブル所有者は、`FORCE ROW LEVEL SECURITY` が無いと RLS を迂回します。Supabase のマイグレーションでは所有者が `postgres`（`bypassrls`）になることが多く、呼び出し元の RLS も掛からず、所有者として行が見えます。Postgres 15 以上では `security_invoker = true` を付け、呼び出したユーザーの権限と RLS で実行します。そのロールには、ビューと元テーブルの両方の権限が要ります。元テーブルへの `SELECT` は呼び出しに必要で、行の絞り込みは元テーブルの RLS が行います。

```sql
-- ✅ 呼び出したユーザーの権限で実行され、orders の RLS が効く
create view public.my_orders
with (security_invoker = true)
as
  select id, user_id, total, created_at
  from public.orders;

-- ビューと元テーブルの両方に権限が要る
grant select on table public.my_orders to authenticated;
grant select on table public.orders to authenticated;

-- 既存のビューに後から設定する場合
alter view public.my_orders set (security_invoker = true);
```

Postgres 14 以前では、`anon` / `authenticated` からビューの権限を外すか、ビューを公開しないスキーマに移します。

`security_invoker` はビューのオプションです。ビュー内の `current_user` や、ビューから呼ぶ関数は、この設定に関係なく呼び出し元のまま動きます。

## security definer とは

PostgreSQL の関数には、**中の SQL を誰の権限で実行するか**を決めるモードがあります。関数の既定は `security invoker` です。

| モード | 中の SQL が動く権限 | テーブルへの RLS |
| --- | --- | --- |
| **`security invoker`**（関数の既定） | **呼び出したユーザー**（例：`authenticated`） | そのユーザー向けのポリシーがかかる |
| **`security definer`** | **関数の所有者**（マイグレーションなら多くは `postgres`） | 所有者が迂回できるとき、所有者の目で見える。Supabase の `postgres` は `bypassrls` を持つので行を広く読める |

イメージです。

- **invoker** — ユーザー本人が SQL を書いて実行しているのと同じ。GRANT と RLS の両方がそのユーザー基準。
- **definer** — 関数の中だけ一時的に所有者の権限で動く。呼び出し元に `memberships` の SELECT を GRANT していなくても、関数の中からは読めることがある。関数の所有者が `bypassrls` を持つと、テーブルに `FORCE ROW LEVEL SECURITY` を付けても中ではポリシーが掛からない。所有者が `bypassrls` を持たない場合は、テーブル所有者でないか、`FORCE ROW LEVEL SECURITY` が付いているときに、中でもポリシーが再評価される。

RLS のポリシー式から別テーブル（所属テーブルなど）を見るとき、`security definer` を使うことがあります。invoker のままだと、再帰や、エラーにならない 0 件が起きやすいです。

たとえば、次の2行があるとします。Alice の JWT で `documents` を読み、所属している組織の文書だけ返したい。

| テーブル | 行 |
| --- | --- |
| `memberships` | `(org_id=acme, user_id=alice, role=member)` |
| `documents` | `(id=1, org_id=acme, title=予算)` |

文書は「所属行があるか」、所属行は「その組織の文書を読めるか」で互いを見ると、評価が戻ります。

```sql
-- documents: 自分の所属があるか
create policy documents_select on public.documents
for select to authenticated
using (
  exists (
    select 1 from public.memberships m
    where m.org_id = documents.org_id
      and m.user_id = (select auth.uid())
  )
);

-- memberships: 同じ組織の文書を見られるか
create policy memberships_select on public.memberships
for select to authenticated
using (
  exists (
    select 1 from public.documents d
    where d.org_id = memberships.org_id
  )
);
```

Alice が「予算」を読むと、`documents` のポリシーが `memberships` を読み、そのポリシーが再び `documents` を読みます。PostgreSQL は `infinite recursion detected in policy for relation` で止めます。メッセージに出る relation 名は、問い合わせた `documents` とは限らず、輪の途中の `memberships` になることもあります。判定を `security invoker` の関数に移しても、中の `select` は Alice の RLS のままなので、同じ輪が残ります。

再帰しないポリシーでも、判定に使う行が隠れると 0 件になります。`memberships` が「自分かつ `admin` の行だけ見える」だと、Alice は `member` なので所属行が落ち、`exists` は false です。行はあるのに、クライアントにはエラーではなく 0 件が返ります。

`security definer` にすると、関数の中だけ所有者（多くは `postgres`）の権限で `memberships` を読みます。`postgres` は `bypassrls` を持つので、そのテーブルのポリシーは評価されません。`auth.uid()` は Alice のままなので、次の `private.org_role` で呼び出し元の所属だけに絞れます。文書側のポリシーが `private.org_role(org_id) is not null` なら、「予算」が返ります。`org_role` が返すのは role の文字列で、文書の行そのものではありません。ブラウザから `memberships` を直接 `select` したときの RLS はそのままです。

安全に使うときの最低ラインは次のとおりです。

```sql
-- ✅ RLS ポリシーからだけ使うヘルパー（RPC には出さない）
create schema if not exists private;

create or replace function private.org_role(_org_id uuid)
returns text
language sql
stable
security definer
set search_path = ''
as $$
  select m.role
  from public.memberships m
  where m.org_id = _org_id
    and m.user_id = (select auth.uid());  -- 呼び出し元を必ず絞る
$$;

revoke all on function private.org_role(uuid) from public;
grant usage on schema private to authenticated;
grant execute on function private.org_role(uuid) to authenticated;
```

一方で definer は**権限昇格の入口**になります。

- 関数には行がないので、RLS は**関数本体**にはかからない。
- `public` に置き `grant execute ... to authenticated` すると、ブラウザから **Data API の RPC** でログインユーザーなら誰でも呼べる。
- 関数の中で `auth.uid()` を確認せずに秘密の行を返すと、RLS で守っていたデータが一気に漏れる。

```sql
-- ❌ public に definer を置き、中身で呼び出し元を検証しない
create function public.leak_all_profiles()
returns setof public.profiles
language sql
security definer
as $$ select * from public.profiles; $$;

grant execute on function public.leak_all_profiles() to authenticated;
-- → ログインユーザーなら誰でも全行取得できます
```

## 運用時に確認すること

次の4点を確認します（toB の所属チェックの流れは次章）。

- 関数は `private` に置く。ダッシュボードの API 設定で `private` を公開スキーマに**追加しない**。
- ポリシーは呼び出し元の権限で関数を実行する。`execute` とスキーマの `usage` を、そのロールに付ける。
- 所有者権限は裏で参照するためにある。返す前に `auth.uid()` や引数で対象を絞る。
- `set search_path = ''` を付け、テーブルは `public.memberships` のようにスキーマ名付きで書く（search_path 乗っ取り対策）。

## 参考リンク

- [Supabase: Securing your API](https://supabase.com/docs/guides/api/securing-your-api)


