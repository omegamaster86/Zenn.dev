---
title: "はじめに"
---

:::message
この本は 2026年11月時点の公式ドキュメントをもとにしています。プラン依存の機能や提供条件は変わることがあるため、利用前に公式ドキュメントと料金ページで最新情報を確認してください。
:::
昨今セキュリティインシデントが多々発生しており、いつ自分たちのサービスが狙われるかわからない状況です。そんな中で今回はNext.js と Supabaseを使用している場合、どんなことに気をつけたらよいのかを確認しながら来るべきX DAY（言いたいだけ）に備えましょう。

Next.js と Supabase の組み合わせは手軽に本番まで持っていけますが、その手軽さの裏で「どこでどう守るのが良いか」わからなくなると思います。（少なくとも私はなった）。この本では、情報漏えいを防ぐために最低限押さえておきたい設計と運用を整理します。

## 想定読者

- Next.js（App Router）＋ Supabase で本番運用している、またはこれから運用する開発者
- RLS は書いたことがあるが、それで十分なのか不安な人
- toC と toB（マルチテナント）のどちらかで、権限設計を見直したい人

## この本でわかること

- Supabase の API がブラウザから直接呼べることの意味と、そこから導かれる設計方針
- RLS・GRANT・ビュー・`security definer` 関数の落とし穴と、コードでの対策
- secret key の安全な扱い方と、Server Action での認証・認可
- WAF/CDN やレート制限で「できること」と「できないこと」
- マルチテナント（membership）での企業単位の分離と、管理者・重要操作向けの MFA
- toC と toB で変わるリスクと対策、最初にやるべきチェックリスト

## 結論

**Supabase は publishable key でブラウザから直接 API を叩ける前提で設計し、DB 側（RLS・権限）を最後の砦にする。** その上で、Next.js 側の認証・認可、鍵の管理、ログと対応手順を重ねて多層で守ります。

なお、ここに書いたことをやれば絶対に安全、というものではありません。「最低限ここまではやっておきたい」という線引きとして読んでください。

## 参考リンク

- [Supabase: Product security](https://supabase.com/docs/guides/security/product-security)
- [Supabase: Production security checklist](https://supabase.com/docs/guides/security/production-checklist)
- [Supabase: Production checklist](https://supabase.com/docs/guides/deployment/going-into-prod)
- [Supabase pricing](https://supabase.com/pricing)


