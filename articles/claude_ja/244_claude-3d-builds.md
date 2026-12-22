---
date: '2026-12-21'
final_url: https://claude.com/resources/articles/claude-3d-builds
number: 244
selector_used: article
slug: claude-3d-builds
source_url: https://claude.com/blog/claude-3d-builds
title: Turn ideas into physical objects with Claude 3D Builds
title_ja: Claude 3D Builds でアイデアを実物のモノに
---

本日、Claude で 3D オブジェクトを設計するための新しいタイプのアーティファクト、[Claude 3D Builds (opens in new tab)](https://claude.ai/redirect/claude_com.v1.b37a3c90-86b9-489d-a042-4787633e10af/new/3d-builds) をリリースします。カスタムの収納用品や自走するおもちゃなど、作りたいものを説明すると、Claude が 3D モデルを作成します。Claude とともにモデルを改良し、エクスポートして 3D プリントしたり、自分で組み立てたりできます。始めるにあたって、コンピューター支援設計（CAD）の経験は必要ありません。

これは、Claude が物理的なモノのエンジニアリングをどのように支援できるかを示す初期段階の取り組みであり、Claude Opus 5.6 と Sonnet 5.6 における視覚的推論と空間認識の向上を反映したものです。

Claude 3D Builds は本日より、Claude の Pro、Max、Ultra プランでベータ版としてご利用いただけます。

![Claude 3D Builds で作成した壁掛け型 LED ディスプレイケースの 3 つのビュー：時刻、天気、次の電車を表示する完成品のサイン、パーツごとに分解した設計、中央部分のストレステスト](https://assets.claude.com/5f8e43799282d455ccef48b076d757967e30734d.png)

Claude 3D Builds と Opus 5.6 で設計した、LED ディスプレイ用の壁掛けケース。設計を分解してパーツがどのように組み合わさるかを確認し、ストレステストを実行してどこがたわみやすいかを見積もることができます。

## 設計し、試し、作る

すべてのビルドは会話から始まり、3D プリンター、あるいはハサミと段ボールだけで実際の物理的なモノを作るのに使えるファイルで終わります。その流れは次のとおりです。

**設計する：** 自分の家にそっくりな巣箱のように、作りたいものを説明するか、写真、スケッチ、CAD ファイルを共有します。主要な寸法と、どのように作る予定かも含めてください。Claude が最初のバージョンを作成し、そこからチャットで変更を依頼したり、設計に直接コメントして修正箇所を指摘したり、サイズや仕様を調整したりできます。設計は気軽にいじることができ、いつでも以前のバージョンに戻せます。

**試す：** 作る前に、設計がどのように機能するかを確認できます。コートを引っ張ってウサギ型のハンガーをテストしたり、車輪付きのおもちゃを押してどう動くかを見たりと、すべてリアルな物理演算によるシミュレーションの中で行えます。ストレステストを実行して、パーツがどこでたわんだり壊れたりしそうかを早い段階で見積もることもできます。重さを支えるものや安全性に関わるものについては、実際にもパーツをテストしてください。

**作る：** Claude は、必要なパーツ、それぞれの作り方、そしてすべてがどのように組み合わさるかをまとめて提示します。ファイルをダウンロードして 3D プリント用ソフトウェアで開くことも、別の CAD プログラムで作業を続けることもできます。3D プリントをしない場合でも、印刷可能なテンプレートなど、ほかの方法で作るための手助けを Claude がします。

[](https://assets.claude.com/1c470a6abee452f8d39790ae297e46a03d5d1f11.mp4)

Claude 3D Builds と Fable 5.2 で設計した、翼のあるユニコーンのおもちゃ。押して進めると、ギアによって脚が駆け足をし、翼がはばたきます。

## はじめに

まずはチャットを開き、3D Builds を使うよう Claude に依頼して、作りたいものを説明してください。Claude が会話の中で新しいアーティファクトを開き、設計を始めます。アーティファクトメニューから[新しい 3D Build (opens in new tab)](https://claude.ai/redirect/claude_com.v1.b37a3c90-86b9-489d-a042-4787633e10af/new/3d-builds) を開始することもできます。

試してみたいプロンプトを 2 つ紹介します。

```
Use 3D Builds to design a low bookshelf with two shelves that fits under my window, 48 inches wide and 28 inches tall. I have a saw and a drill, and I want to use wood from the hardware store. Include a shopping list and assembly steps.
```

```
Use 3D Builds to make a winged unicorn that walks and flaps its wings when I push it. Show off the gears, skip the motors, and make sure I can print it on a home 3D printer.
```

（1 つ目は「窓の下に収まる、幅 48 インチ・高さ 28 インチの 2 段の低い本棚を設計して。のこぎりとドリルがあり、ホームセンターの木材を使いたい。買い物リストと組み立て手順も含めて」、2 つ目は「押すと歩いて翼をはばたかせる、翼のあるユニコーンを作って。ギアは見せて、モーターは使わず、家庭用 3D プリンターで印刷できるようにして」という内容です。）

3D Builds での設計はプランの利用上限にカウントされ、1 回の設計では通常のチャットよりも多くの利用量を消費します。利用ポリシーにより武器や著作権のあるキャラクターは認められておらず、Claude はそうしたリクエストを断るよう設計されています。プランの利用量、ファイル形式、現在サポートされている内容の詳細については、[ヘルプセンターの記事 (opens in new tab)](https://support.claude.com/en/articles/19151300) をご覧ください。
