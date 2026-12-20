---
title: "toC と toB（マルチテナント）"
---

| 観点 | toC | toB（複数テナント） |
| --- | --- | --- |
| 主なリスク | 公開登録の悪用、bot による大量登録、不正ログイン（パスワードリスト攻撃）、スクレイピング | 企業間のデータ混在、権限の過剰付与、退職・異動者のアクセス残存、管理者アカウントの乗っ取り。ログイン画面では toC と同じ認証攻撃も起きる |
| データ分離 | 本人データの分離（`auth.uid()` 基準の RLS）。公開・共有データはアクセスモデルに合わせて書く | 企業（テナント）単位の RLS＋企業内の役割による制御 |
| 認証 | CAPTCHA、回数制限、一般ユーザーへの MFA 任意提供。管理者がいる場合は管理者 MFA を必須化 | 管理者 MFA の必須化。CAPTCHA と回数制限も残す。IdP 連携が必要な場合は、アプリ利用者向け SAML SSO（プロジェクト Auth。Pro 以上） |
| 認可の根拠 | 本人 ID | 所属テーブル（membership）上の所属と役割 |
| 運用 | 不審登録・大量取得の監視 | 監査ログ、退職・異動時の権限解除、権限変更の通知。大量取得の監視も行う |

表は、それぞれの形態で目立ちやすいリスクと対策です。toB でも toC 側の認証対策は残し、toC でも運営管理者がいるなら管理者 MFA を必須化します。SAML SSO は IdP 連携の選択肢で、Supabase ダッシュボード向け SSO とは別機能です。

## toC で特に注意する点

リクエストに含まれるユーザー ID は信じません。本人データは `auth.uid()` で絞り、INSERT / UPDATE には `with check` も付けます。ログイン済みなら全行読める、というポリシーは置きません（「RLS と Storage ポリシー」の章）。

公開登録とログインは、bot・パスワードリスト攻撃の入口になります。CAPTCHA と回数制限を掛け、Next.js 前の WAF だけでは `*.supabase.co` への直接アクセスを止められない前提で、RLS と GRANT を最後の砦にします（「WAF/CDN・レート制限」の章）。

正規アカウントの乗っ取りと大量取得は、本人向け RLS だけでは止まりません。一般ユーザーには MFA を任意提供し、運営管理者がいるなら必須化します。件数制限に加えて、累積取得量を監視します（「乗っ取り・セッション・ログと運用」の章）。

## toB で特に注意する点

リクエストに含まれる企業 ID は信じません。サーバーと RLS の両方で、ユーザーが実際にその企業に所属し、必要な役割を持つかを所属テーブルで検証します（「toB（membership）と MFA」「Server Action とサーバー集約」の章）。

所属と役割は、所属テーブルで管理します。JWT に載せると、トークンが更新されるまで古い役割が残ります。退職や権限剥奪をすぐ効かせたいときは、所属テーブルなど DB 上の事実を参照します（「toB（membership）と MFA」の章）。

## toC / toB 共通

`user_metadata`（`raw_user_meta_data`）はユーザー自身が編集できるので、認可には使いません。変化が少ない単一ロールなどを JWT に載せる必要があるときは、ユーザーが編集できない `app_metadata` を使います。JWT のクレームは、トークンが更新されるまで古い可能性があります（「RLS と Storage ポリシー」の章）。

最終的には toC / toB というラベルではなく、扱うデータの機密性と、漏えいしたときの影響で対策の強さを選びます。

## 参考リンク

- [Supabase: SAML SSO](https://supabase.com/docs/guides/auth/enterprise-sso/auth-sso-saml)
- [Supabase: CAPTCHA protection](https://supabase.com/docs/guides/auth/auth-captcha)
- [Supabase: Auth rate limits](https://supabase.com/docs/guides/auth/rate-limits)
- [Supabase: Multi-factor authentication](https://supabase.com/docs/guides/auth/auth-mfa)
