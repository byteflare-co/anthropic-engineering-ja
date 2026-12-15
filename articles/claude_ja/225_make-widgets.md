---
date: '2026-12-14'
final_url: https://claude.com/resources/articles/make-widgets
number: 225
selector_used: article
slug: make-widgets
source_url: https://claude.com/blog/make-widgets
title: Make your own phone widgets with Claude
title_ja: Claude でスマートフォン用の自分だけのウィジェットを作る
---

スマートフォンでさっと確認したいもの、たとえば次の会議のメモやローンチまでに残っているタスクなどを表示する、自分専用のウィジェットを作れるようになりました。何を表示したいか、どのような見た目にしたいかを Claude に伝えてください。Claude は接続したアプリから詳細を取り込むことができ、何かを変えたいときは頼むだけです。ウィジェットが気に入ったら、すでに使っているアプリと並べてホーム画面に追加しましょう。

## Claude で作ったウィジェット

いくつかの例と、実際に使ったプロンプトを紹介します。同じプロンプトから始めることもできますが、できあがるウィジェットの見た目は異なる場合があります。

**会議の準備。** 次の会議の前に知っておくべきことを確認でき、参加ボタンも付いています。

> Make me a Home Screen widget with my next meeting, what I need to know for it, and a button to join.

![次の会議ウィジェット。「Budget review」まで 24:56、Join ボタン、2 つのメモ、場所「Cedar + video」が表示されている。](https://assets.claude.com/01cb498ba739498926bf2060b4549afff5255211.png)

**ローンチのカウントダウン。** チームの次のローンチまでをカウントダウンし、残っている作業を確認できます。

> Make me a Home Screen widget that counts down to our January 14 launch and lists what's left: QA, the pricing page, and the press kit.

![残り 31 日と 3 つの残タスクを表示するローンチカウントダウンウィジェット](https://assets.claude.com/d59303d32b068d976bb3d9bd6a467a9c04f0181f.png)

**ストアの注文。** Android では、ストアの注文をスクロールして確認し、それについて Claude に質問できます。

> Make me a Home Screen widget with the orders in my store's spreadsheet where I can ask questions about them.

![Android のストア注文ウィジェット。リストをスクロールした後、「What sold best today」と入力するとウィジェット内に回答が表示される。](https://assets.claude.com/37594418e054657401d2ac8c3ccb1000963f6d3d.gif)

**ピックルボールのスコアボード。** レトロなスコアボードで勝敗を記録できます。

> Make me a Home Screen widget with a retro scoreboard to track my pickleball wins and losses.

![4 勝 2 敗を表示するピックルボールのスコアボードウィジェット](https://assets.claude.com/e798cfda6d2a71ef111718b7ba58912e3f03323a.png)

## ウィジェットの仕組み

ウィジェットによってはアプリやその他の情報へのアクセスが必要になるため、Claude は通常、事前に許可を求めます。各ウィジェットは、Claude に接続したアプリ 1 つ、またはあなたが承認したウェブサイトを利用できます。ウィジェットは Claude を利用することもでき、たとえば会議に向けて知っておくべきことを抽出できます。

ウィジェットは Claude アプリを閉じていても更新され続け、通常は 15〜60 分ごとに更新されます。7 日間アプリを開かなかった場合、Claude と接続したアプリからの更新は、再びアプリを開くまで一時停止します。ウィジェットの作成はプランの使用量上限にカウントされ、ウィジェットから Claude へのリクエストも、アプリを閉じているときを含めてカウントされます。上限を超えた場合、使用量クレジットを有効にしていればそれが使われます。

Android では、リストのスクロール、ウィジェットへの直接入力、壁紙に合わせたデザインの調整も可能です。

ウィジェットはベータ版のため、Claude が最初の試行でうまく作れない場合があります。ウィジェットの共有にはまだ対応しておらず、ほとんどのヘルスケアおよび金融関連のコネクタはサポートされていません。

## はじめ方

Claude アプリをアップデートしてから、Claude にホーム画面ウィジェットを作るよう頼んでください。ウィジェットには iOS 26.4 以降、または Android 12 以降が必要です。詳しくは、[iOS (新しいタブで開きます)](https://support.claude.com/en/articles/18999074) および [Android (新しいタブで開きます)](https://support.claude.com/en/articles/18999073) 向けのヘルプセンター記事をご覧ください。

iPhone で追加するには、ホーム画面を長押しし、「編集」>「ウィジェットを追加」>「Claude」をタップします。スワイプして「Widgets」に移動し、「ウィジェットを追加」をタップします。次に「選択」をタップして、自分のウィジェットを選びます。
