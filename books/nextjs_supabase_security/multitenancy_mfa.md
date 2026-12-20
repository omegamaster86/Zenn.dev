---
title: "toB（membership）と MFA"
---

## toB：所属（membership）テーブルで企業単位に分離する

マルチテナントでは、「リクエストに含まれる企業 ID」ではなく、所属テーブル上の所属と役割を認可の根拠にします。所属と役割を JWT に載せると、トークンが更新されるまで古い役割が残ります。後述の `private.org_role` は毎回 `memberships` を読むので、所属を外したあとの次の問い合わせから拒否できます。セッション失効後も発行済み JWT が期限まで残る話は、「乗っ取り・セッション・ログと運用」の章です。

この章の例では、次のテーブルを使います。新規に作る場合の定義です。既存テーブルがある場合は、RLS、GRANT、ポリシーを同じ方針に合わせてください。`organizations` と `projects` も RLS を有効にします。前章の手順で既定権限を外している前提なので、必要な操作だけ GRANT します。`anon` には付けません。

```sql
create table public.organizations (
  id uuid primary key default gen_random_uuid(),
  name text not null
);

create table public.projects (
  id uuid primary key default gen_random_uuid(),
  org_id uuid not null references public.organizations (id) on delete cascade,
  name text not null
);

-- 所属テーブル：誰がどの企業にどの役割で所属しているか
create table public.memberships (
  org_id  uuid not null references public.organizations (id) on delete cascade,
  user_id uuid not null references auth.users (id) on delete cascade,
  role    text not null check (role in ('owner', 'admin', 'member')),
  primary key (org_id, user_id)
);

alter table public.organizations enable row level security;
alter table public.projects enable row level security;
alter table public.memberships enable row level security;

grant select on table public.organizations to authenticated;
grant select, update on table public.projects to authenticated;
grant select on table public.memberships to authenticated;

-- 自分の所属だけ見える。INSERT / UPDATE / DELETE のポリシーは作らず、
-- 招待や権限変更はサーバー側で認可した上で行う
create policy "memberships: select own"
on public.memberships for select
to authenticated
using ((select auth.uid()) = user_id);

-- RLS から呼ぶヘルパー関数は公開しないスキーマに置く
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
    and m.user_id = (select auth.uid());
$$;

revoke all on function private.org_role(uuid) from public;
grant usage on schema private to authenticated;
grant execute on function private.org_role(uuid) to authenticated;

-- 所属している企業だけ参照できる
create policy "organizations: members can select"
on public.organizations for select
to authenticated
using (private.org_role(id) is not null);

-- 企業のメンバーだけがプロジェクトを参照できる
create policy "projects: members can select"
on public.projects for select
to authenticated
using (private.org_role(org_id) is not null);

-- owner / admin だけが更新できる。
-- with check は、更新後の企業でも owner / admin であることを要求する
create policy "projects: admins can update"
on public.projects for update
to authenticated
using (private.org_role(org_id) in ('owner', 'admin'))
with check (private.org_role(org_id) in ('owner', 'admin'));
```

`private` スキーマは Data API の公開スキーマに追加しないでください。ヘルパー関数を `security definer` にしているのは、判定に使う所属行が呼び出し元の RLS で隠れても、関数の中では所有者権限で `memberships` を読むためです。今の `memberships` ポリシーは本人の行を見せますが、あとから「admin の行だけ見える」などに変えると、invoker のままでは member の所属判定が 0 件になります。関数は返す前に `auth.uid()` で呼び出し元だけに絞ります。仕組みと再帰の例は「GRANT・ビュー・security definer」の章です。

`projects` の UPDATE では、`using` が更新前の行、`with check` が更新後の行を見ます。移行先の企業で `owner` / `admin` でなければ、`org_id` の付け替えは `with check` 違反で失敗します。移行先でも同じ役割なら、付け替えは通ります。

この SQL を入れたあと、各操作は次のようになります。GRANT が無い操作は、RLS の前に権限エラーになります。

| 操作 | 条件 | 結果 |
| --- | --- | --- |
| `organizations` を SELECT | その企業のメンバー | 所属している企業の行が返る |
| `organizations` を SELECT | 他社のユーザー | 0 件。エラーにはならない |
| `projects` を SELECT | その企業の member / admin / owner | その企業の行が返る |
| `projects` を SELECT | 他社のユーザー。`org_id` を書き換えても同じ | 0 件。エラーにはならない |
| `projects` の `name` を UPDATE | member | 0 件。エラーにはならない |
| `projects` の `name` を UPDATE | その企業の owner / admin | 更新できる |
| `projects` の `org_id` を別企業へ UPDATE | 移行先で owner / admin ではない | `with check` 違反でエラー |
| `projects` を INSERT | ポリシーが無い | エラー |
| `projects` を DELETE | ポリシーが無い | 0 件。行は残る |
| `memberships` を SELECT | 本人 | 自分の所属行だけ返る |
| `memberships` を INSERT | クライアントから。ポリシーが無い | エラー |
| `memberships` を UPDATE / DELETE | クライアントから。ポリシーが無い | 0 件。行は変わらない |
| 未ログインで `projects` を SELECT | `anon` に GRANT が無い | 権限エラー |

`memberships` に INSERT / UPDATE / DELETE のポリシーが無いので、ユーザーの JWT でサーバーから書いても、INSERT はエラー、UPDATE / DELETE は 0 件になります。招待や権限変更をサーバーに寄せるなら、ブラウザのロールからその書き込みに届かないようにし、サーバー側で所属と役割を確認してから書きます。具体的な集約は、「secret key の扱い」と「Server Action とサーバー集約」の章です。

## 重要なテーブルは MFA（aal2）を要求する

パスワードだけでログインしたセッションの JWT では、`aal` クレームは `aal1` です。MFA を済ませたセッションでは `aal2` が入ります。`as restrictive` のポリシーにすると、他の許可ポリシーがあっても MFA 未完了のアクセスを拒否できます。

アプリ画面で MFA を促すだけでは足りません。前提章のとおり、ブラウザは Data API を直接呼べます。強制は DB の restrictive ポリシーで行います。登録とチャレンジの手順は [Supabase の MFA](https://supabase.com/docs/guides/auth/auth-mfa) を参照してください。

次の例では、`admin_settings` をその企業の owner / admin だけが読めるようにし、さらに `aal2` を要求します。

```sql
create table public.admin_settings (
  org_id uuid primary key references public.organizations (id) on delete cascade,
  billing_email text not null
);

alter table public.admin_settings enable row level security;

grant select on table public.admin_settings to authenticated;

-- 誰が触れるか。例として、その企業の owner / admin
create policy "admin_settings: admins can select"
on public.admin_settings for select
to authenticated
using (private.org_role(org_id) in ('owner', 'admin'));

-- MFA（aal2）を済ませたセッションだけ管理用テーブルに触れる
create policy "admin_settings: require mfa"
on public.admin_settings
as restrictive
to authenticated
using ((select auth.jwt() ->> 'aal') = 'aal2');
```

restrictive ポリシーは「絞る」だけで、単体ではアクセスを許可しません。上の permissive な SELECT ポリシーと組み合わせて初めて、誰が触れるかが決まります。`FOR` を省略した restrictive ポリシーは、そのテーブルの全操作に掛かります。`with check` を省略すると、`using` が INSERT と UPDATE の検査にも使われます。

この例での結果は次のとおりです。

| 操作 | 条件 | 結果 |
| --- | --- | --- |
| `admin_settings` を SELECT | owner / admin で、セッションが `aal1` | 0 件 |
| `admin_settings` を SELECT | owner / admin で、MFA 後の JWT（`aal2`） | その企業の行が返る |
| `admin_settings` を SELECT | member。`aal2` でも同じ | 許可ポリシーに合わないので 0 件 |
| `admin_settings` を UPDATE | この例では UPDATE の許可ポリシーが無い | 0 件。行は変わらない |

同じ restrictive ポリシーは、パスワードだけのセッションから触らせたくない他のテーブルにも付けられます。

## 参考リンク

- [Supabase: Multi-factor authentication](https://supabase.com/docs/guides/auth/auth-mfa)


