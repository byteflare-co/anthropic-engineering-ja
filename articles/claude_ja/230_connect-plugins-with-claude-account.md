---
date: '2026-12-16'
final_url: https://claude.com/resources/articles/connect-plugins-with-claude-account
number: 230
selector_used: article
slug: connect-plugins-with-claude-account
source_url: https://claude.com/blog/connect-plugins-with-claude-account
title: Let users sign up and connect to your plugin with their Claude account
---
title_ja: Claude アカウントでプラグインへのサインアップと接続が可能に
---

本日より、ユーザーは対応するプラグインに Claude アカウントでサインアップまたはサインインできるようになりました。プラグインは Claude をアプリやツールにつなぐものです。チャットの中で Claude が関連するプラグイン（たとえば出典を引用するためのリサーチデータベースなど）を提案したとき、新規ユーザーはまずアカウントを作成しなければならないことがよくあります。これからは Claude アカウントを使ってアカウントを作成できるため、管理すべきログインを減らしながら、より簡単にプラグインを追加できます。

![Sign in with Claude for plugins](https://assets.claude.com/351e749e390db86636d0175755defecfe2260e55.gif)

## プラグイン開発者向け：より多くの Claude ユーザーに届ける

Claude は、ユーザーが必要としているまさにその瞬間にプラグインを提案できます。しかし、そのプロダクトを初めて使うユーザーにとっては、サインアップの手順が離脱のポイントになりがちです。この手順をシンプルにするため、開発者はプラグインの MCP サーバーからサインインの選択肢として Claude を追加できるようになりました。

これにより、開発者は次のようなメリットを得られます。

- **新規ユーザーの獲得。** Claude ユーザーが初めてプロダクトを試しやすくすることで、サインアップ時の離脱を減らせます。
- **既存ユーザーの接続を促進。** すでにプラグインのアカウントを持っているユーザーは、Claude アカウントでそのアカウントとリンクできます。

プラグインに加えて、開発者は自社のアプリや Web サイトのログインページにも、サインインの選択肢として Claude を追加できます。顧客が Claude Platform を利用している場合は、対象となる組織に[請求のリンク](https://claude.com/resources/articles/linked-billing-on-claude-platform)を許可することもできます。

Claude でのサインインは、Team および Enterprise の管理者が組織内の全員に向けてプラグインを接続できる [auto-connect](https://claude.com/docs/connectors/building/enterprise-managed-auth) と併用できます。両方をサポートすることで、個人と組織のどちらも接続しやすくなり、プラグインのリーチが広がります。

## Claude ユーザー向け：管理するログインを減らす

新しいアプリにサインアップする場合でも、プラグインを接続する場合でも、Claude でサインインすれば管理すべきログインが 1 つ減ります。ユーザーは現在、Airtable、Apollo、Clerk、Consensus、Descript、Evernote、Harvest、HyperFrames、Lucid、monday.com、Netlify、Runway、Sentry、Supabase、Supermetrics、Vercel、vidIQ、Webflow、Wix、WordPress.com、Zapier、Zoho のプラグインに Claude でサインインできます。HubSpot と Plaud も近日対応予定です。

![Sign in with Claude is available on supported plugins](https://assets.claude.com/6ceee4355c1b4931cfa1f454cb6d7041ee9f2efc.png)

## はじめに

ベータ版は Free、Pro、Max、Ultra、Team プランで利用できます。Claude でのサインインはアカウント作成とログインのみを目的としたもので、Claude のクレジットや Claude プランの利用枠は含まれません。

開発者は、[Claude Console](https://platform.claude.com/customers/oauth-apps) でアプリを作成し、[ドキュメント](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude)の手順に従うことで、Claude でのサインインのサポートを追加できます。
