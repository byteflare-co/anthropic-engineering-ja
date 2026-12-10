---
date: '2026-12-09'
final_url: https://claude.com/resources/articles/async-tools
number: 220
selector_used: article
slug: async-tools
source_url: https://claude.com/blog/async-tools
title: Keep agents working while they wait for tools
title_ja: ツールの完了を待つ間もエージェントを動かし続ける
---

本日、Messages API で async tools（非同期ツール）の一般提供を開始します。async tools はパブリックベータ中の Claude Managed Agents でも利用できます。async tools を使えば、あるツールを待っていてもタスクの残りが止まらなくなるため、ビルドやテストの実行が終わるまでの間も Claude は作業を続けられます。

## async tools の仕組み

async tools がない場合、Claude はすべてのツール呼び出しの結果を待ってから先に進みます。async tools を使うと、アプリケーションは「結果は後で届く」と Claude に伝えられるため、Claude は別の作業に移ることができます。たとえば、20 分かかるテストスイートの実行と、それとは無関係なリリースノートの作成を Claude に依頼したとします。Claude はテストの完了を待つ代わりに、テストの実行中にリリースノートを書くことができます。

[](https://assets.claude.com/280fc0d51e0cb21b8040eb32e9803ae7a3a76bda.mp4)

アプリケーションがテストはまだ実行中であることを Claude に伝えると、Claude はリリースノートの作業に移ります。テストが終わるとアプリケーションが結果を送信し、Claude は失敗があればその調査に取りかかれます。

テストの実行、大規模なデータセットの分析、多数のドキュメントにまたがる検索などは、ツール呼び出しの実行中に Claude が他にやるべき作業を抱えている限り、async tools に適したユースケースです。既存のツール定義はそのまま使え、どの結果を後から送るかは呼び出しごとに決められます。

Claude Managed Agents では、セッション作成時に async tools を有効にすると、Claude とそのサブエージェントはツールの実行中も作業を続けられます。その間、Claude はあなたからのメッセージに応答することもできます。

## はじめ方

async tools は Claude Opus 4.8 以降のモデルで利用できます。Claude Platform、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic 管理）では、Messages API と Claude Managed Agents の両方で async tools を利用できます。Amazon Bedrock、Claude Models on Google Cloud（Google 管理）、Microsoft Foundry では、async tools は Messages API でのみ利用できます。

エージェントに async tools を追加するには、[ドキュメントをお読みください](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools)。
