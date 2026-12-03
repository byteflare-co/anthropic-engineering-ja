---
date: '2026-11-30'
final_url: https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud
number: 211
selector_used: article
slug: claude-mythos-5-2-in-aws-govcloud
source_url: https://claude.com/blog/claude-mythos-5-2-in-aws-govcloud
title: Verified U.S. public sector cyber defenders can now find and fix hidden vulnerabilities
  with Claude Mythos in AWS GovCloud
title_ja: 検証済みの米国公共部門のサイバー防御担当者が、AWS GovCloud の Claude Mythos で隠れた脆弱性を発見・修正できるように
---

# 検証済みの米国公共部門のサイバー防御担当者が、AWS GovCloud の Claude Mythos で隠れた脆弱性を発見・修正できるように

検証済みの米国公共部門のセキュリティチームは、AWS GovCloud (US) の Amazon Bedrock を通じて、Claude Mythos 5.2、Opus 5.5、Sonnet 5.5 をサイバー防御に利用できるようになりました。

Anthropic の最も高度なサイバーセキュリティモデルである Claude Mythos が AWS GovCloud (US) で利用可能になるのは、今回が初めてです。また、承認された顧客が ITAR の対象となるワークロードで Mythos を利用できる初めてのリージョンでもあります。

アカウントオーナーと管理者は、Anthropic の [Cyber Verification Program](https://www.anthropic.com/news/cyber-verification-program) を通じて、自組織のセキュリティチームへのアクセス付与を申請できます。

## 表面下に潜む脆弱性を見つける

政府機関は、自らが提供するサービスをサイバー攻撃による中断から守らなければなりません。これには、給付金の支払い、緊急対応、公衆衛生を支える重要なサービスも含まれます。

コードをサービスごとに個別にチェックしていると、深刻な脆弱性が見過ごされたままになることがあります。システム同士がどのように接続し連携しているかに起因する脆弱性もその一つです。単体では軽微に見える複数の弱点が連鎖して [エクスプロイトチェーン](https://www.anthropic.com/research/mythos-preview) となり、攻撃者が機密情報にアクセスしたり、システムを掌握したり、重要なサービスを妨害したりできてしまう場合があります。

Claude は、チームがどこに脆弱性があり、何から修正すべきかを把握する手助けをします。Mythos 5.2 は従来のモデルよりも多くの脆弱性を検出し、その再現と修正にも優れています。

「政府のセキュリティチームからは、ミッションに必要な統制を手放すことなく、サイバー防御にフロンティア AI を活用したいという声が寄せられてきました。AWS GovCloud (US) で Claude Mythos 5.2 が利用可能になったことで、検証済みの防御担当者は、ITAR ワークロード向けに構築され米国市民によって運用されるインフラ上で、脆弱性をより迅速に発見・修正できます」と、AWS の Global Government Solutions Architecture ディレクターである Alex Martinez 氏は述べています。

## サイバー防御担当者が Mythos モデルで発見したこと

以前の限定アクセスプログラムに参加した組織の一部は、2026 年 4 月から 7 月の間に [少なくとも 129,000 件の検証済みソフトウェア脆弱性](https://www.anthropic.com/news/cyber-verification-program) を発見したと報告しています。

Booz Allen もこのプログラムに参加しました。Claude Mythos Preview を使い、1 人のアナリストが [12 日間で 138 リポジトリにまたがる 8 つの本番システムをレビュー](https://claude.com/resources/articles/how-comcast-booz-allen-use-claude-mythos-to-secure-their-codebases) しました。Booz Allen によれば、この規模のレビューは本来であれば、より大きなチームで数か月を要していたとのことです。

「敵対者に対する米国の優位性を確保するには、急速に進化する脅威に対して、政府がサイバーモデルを使って先回りして防御を強化できることが不可欠です」と、Booz Allen の national cybersecurity 部門プレジデントである Brad Medairy 氏は述べています。「[当社の調査](https://www.boozallen.com/insights/cyber/cyber-weapon-index.html) では、脆弱性発見の能力は他国のモデルに対して依然として米国が明確な優位を保っている領域であり、維持すべき重要な差別化要因であることが示されています。」

## 検証と修正のキャパシティを増やす

Mythos は脆弱性を発見し、修正案を作成できます。しかし、その発見内容を検証し、何が最も重要かを判断し、各修正を承認するには、自分たちのシステムを熟知した人間が必要です。

発見件数が増えるにつれて、そうした作業も増えていきます。検証こそが [新たなボトルネック](https://claude.com/resources/articles/how-comcast-booz-allen-use-claude-mythos-to-secure-their-codebases) です。IT リーダーは、発見のスピードを上げるのに合わせて、検証と修正のキャパシティを増やす計画を立てるべきです。

## Cyber Verification Program が AWS GovCloud (US) で利用可能に

高度な能力を防御側の手に確実に留めるため、AWS GovCloud (US) における Mythos 5.2 へのアクセスは、[Cyber Verification Program](https://www.anthropic.com/news/cyber-verification-program)（「CVP」）と追加の適格要件を通じて検証された組織に限定されています。すべての申請者が要件を満たすわけではありません。

CVP は Claude Opus 5.5 と Sonnet 5.5 も対象としています。これらのモデルはすでに AWS GovCloud (US) で一般提供されており、CVP の検証を受けると、防御担当者がより多くのセキュリティ業務を行えるようにサイバー関連のセーフガードが調整されます。

Claude Mythos 5.2 は、AWS GovCloud (US) の Amazon Bedrock を通じて、検証済みの組織に提供されています。

Anthropic の [政府向けソリューション](https://claude.com/solutions/government) の詳細や、[AWS の発表](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-claude-mythos-5-2-govcloud/) もぜひご覧ください。
