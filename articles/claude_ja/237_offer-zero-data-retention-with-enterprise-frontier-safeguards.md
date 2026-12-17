---
date: '2026-12-17'
final_url: https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards
number: 237
selector_used: article
slug: offer-zero-data-retention-with-enterprise-frontier-safeguards
source_url: https://claude.com/blog/offer-zero-data-retention-with-enterprise-frontier-safeguards
title: Offer zero data retention with Enterprise Frontier Safeguards to your eligible
  customers
title_ja: Enterprise Frontier Safeguards で、対象となるお客様にゼロデータ保持を提供する
---

Claude 上でプロダクトを構築している企業は、[Enterprise Frontier Safeguards（EFS）](https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards)によるゼロデータ保持（ZDR）を、対象となる自社のお客様に提供できるようになりました。本日よりパブリックベータとして利用可能です。お客様は、あなたのプロダクトの中で Claude Fable 5.2 などの最も高性能なモデルを *ZDR で* 利用でき、高度な悪用の検出を支援する自動安全モニタリングも受けられます。

私たちは、Fortune 100 企業の 4 分の 1 を含む 100 社以上のお客様とともに EFS を開発してきました。これまで EFS の ZDR は、企業内部での Claude の利用のみを対象としていました。Blitzy、Grok Build、Harvey などのお客様は、プライベートベータで EFS を *自社の* お客様に届ける取り組みを進めてきました。今後は、Claude Platform 上で構築するプロダクトの中で、あなたのお客様に EFS を提供できます。それがコーディングエージェントであっても、分析ツール、法務チーム向けの契約レビューツール、金融チーム向けのリサーチツールであっても同様です。

![Blitzy](https://assets.claude.com/715620b4156dace31bb24630fbdb2a759066684b.svg)

> 「銀行業界のお客様にとって、ゼロデータ保持は欠かせない要件です。Enterprise Frontier Safeguards により、お客様の要件を満たしながら、対象となるお客様に Claude の最も高性能なモデルを安全に提供する道筋が見えました。」

Sid Pardeshi 氏、CTO

![Harvey](https://assets.claude.com/9447073367b83132335cb2c191c36bef275f48e6.svg)

> 「クライアントの機密保持とセキュリティは法務業務の根幹であり、私たちはその責任を、支援するチームと同じくらい真剣に受け止めています。Enterprise Frontier Safeguards により、強力な安全管理とゼロデータ保持を備えたフロンティアモデルへのアクセスをお客様に提供できます。」

John LaBarre 氏、Chief Legal Officer

![Rogo](https://assets.claude.com/c0fcb1875e1dc462ab8875733bd22e98359457d6.svg)

> 「金融機関には、最も高性能な AI モデルへのアクセスと、その能力を安全に展開できるという確信の両方が必要です。Anthropic と Enterprise Frontier Safeguards に取り組み、より多くのフロンティア AI の能力をクライアントに届けられることを楽しみにしています。」

Strib Walker 氏、Head of Product

## お客様に ZDR を提供する

従来型の ZDR を安全に提供するために、私たちはこれまで、個々のリクエストを悪用の観点からスクリーニングする[分類器](https://www.anthropic.com/research/next-generation-constitutional-classifiers)に頼ってきました。しかし高度な攻撃は一般に複数のクエリにまたがるため、単一のリクエストだけを見ると無害に見えることがあります。こうした攻撃を捉えるために、私たちは自動安全モニタリングと呼ばれる追加の防御レイヤーを使用しています。このレイヤーは、多数のリクエストにまたがる悪用のパターンを探します。EFS を通じて、Anthropic は顧客データを一切保存することなく自動安全モニタリングを提供できます。自動安全モニタリングは、あなたのお客様またはあなたの企業が管理するインフラストラクチャ上にのみ保存されたデータを分析します。

![従来型 ZDR と EFS ZDR の比較。どちらも Claude のアラインメントとリアルタイム分類器を使用しますが、EFS ZDR のみが自動安全モニタリングを追加し、複数のリクエストに分割された攻撃を検出してレビュー用のケースを作成します。](https://assets.claude.com/c818e81a98fa6aa6e9405557321b81b18106fe7a.png)

自動安全モニタリングは、深刻な危害につながりうる意図的な悪用（攻撃的なサイバー作戦など）の検出に役立ちます。また、ユーザーの意図を超えた行動をとるエージェントの検出にも役立ちます。

EFS では、入力と出力を保存するストレージをあなたのお客様またはあなたの企業が用意し、そこに届けられた後は Anthropic もクラウドプロバイダーもコピーを保持しません。これにより、次のことが保証されます。

- **ゼロデータ保持。** Anthropic もクラウドプロバイダーも、あなたのお客様のデータを保持しません。ストレージの所有者（あなたのお客様またはあなたの企業）がアクセスポリシーと監査ログを設定し、独自の鍵で安全データを暗号化します。
- **Anthropic やクラウドプロバイダーによる人間のレビューはありません。** 保存された入力と出力にアクセスするのは、自動安全モニタリングとストレージの所有者だけです。
- **お客様のデータをトレーニングに使用することはありません。** 入力と出力は自動安全モニタリングにのみ使用され、モデルや分類器のトレーニングには一切使用されません。

EFS ZDR を提供するには、あなたの企業とお客様の両方が対象である必要があります。対象条件の詳細は[ドキュメント](https://platform.claude.com/docs/en/manage-claude/user-profiles/check-eligibility)を参照してください。

あなたやお客様がまだ対象でない場合は、[関心を登録](https://claude.com/form/enterprise-frontier-safeguards)するか、担当のアカウントチームにご相談ください。それまでの間も、そうしたお客様はデフォルトの[データ保持ポリシー](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models)のもとで、あなたのプロダクト内で Claude の最も高性能なモデルを利用できます。

## 仕組み

EFS ZDR では、誰がストレージを管理するかをあなたが決め、各お客様に User Profile を割り当てます。その後、自動安全モニタリングが悪用を探し、潜在的なリスクを Safety Case としてフラグ付けし、ストレージの所有者がレビューします。

### ストレージとレビューを誰が管理するかを選ぶ

ストレージを管理し Safety Case に対応する主体には、2 つの選択肢があります。

- **お客様が管理する。** お客様が自身のクラウドアカウントに安全データを保存し、お客様のチームがケースをレビューします。セットアップの手間は増えますが、お客様はより大きなコントロールを得られます。あなたのチームが見られるのは Safety Case のみで、そこにはお客様の入力と出力は含まれません。この選択肢では、お客様が EFS ZDR を利用することになります。
- **あなたが管理する。** あなたのチームがお客様に代わって安全データを保存し、ケースをレビューします。そのため、お客様ごとのセットアップは少なくなります。あなたのチームはフラグ付けされた入力と出力にアクセスできます。この選択肢では、あなたの企業が EFS ZDR を利用することになります。

どちらの選択肢でも、ストレージの所有者は自身のアカウントで Amazon S3 または Google Cloud Storage を使用でき、ストレージ、読み取り、書き込み、鍵操作、ネットワーク転送については、通常どおりクラウドプロバイダーから請求されます。

![Claude 上で構築されたプロダクト向けの EFS ZDR アーキテクチャ。自動安全システムは、お客様またはあなた自身のクラウドアカウント内のストレージに安全データを書き込み、モニタリングのためにそれを読み取ります。ストレージの所有者が Safety Case をレビューします。Anthropic が受け取るのは安全に関する連絡とモニタリングのメタデータのみで、入力、出力、その抜粋を受け取ることはありません。](https://assets.claude.com/f73b52d015e6602e04eaf6bf2eb4093c0f68db2a.png)

### 各お客様に User Profile を割り当てる

[User Profile](https://platform.claude.com/docs/en/manage-claude/user-profiles) は各お客様に対応する ID で、お客様に代わって行うすべてのリクエストとともに送信します。これにより、私たちはあなたのお客様ごとのトラフィックを区別できます。お客様の名前を含める必要はなく、名前を私たちに送る必要もありません。あなたはどのお客様が対象かをマークし、そのリクエストを EFS ワークスペースにルーティングします。万が一、利用ポリシーに基づいて悪用に対処する必要が生じた場合でも、User Profile があれば、組織全体ではなく特定のお客様だけを制限できます。自社内部での Claude の利用には User Profile は必要ありません。

### Safety Case をレビューする

自動安全モニタリングがリスクを見つけると、実装に応じて、あなたのお客様またはあなたのチームがレビューするための Safety Case を作成します。ストレージを管理するお客様は、自身のクラウドストレージからケースにアクセスできます。あなたは API（サポートされている場合）を通じて、またはストレージを管理している場合は自身のクラウドストレージから、ケースを読み取れます。Safety Case は SIEM（セキュリティ情報およびイベント管理）システムと統合することもできます。フラグ付けされた入力と出力にアクセスできるのは、ストレージを管理するチームだけです。Anthropic やクラウドプロバイダーの誰も、入力と出力を見ることはありません。

## はじめに

対象となるお客様への EFS ZDR の提供は、ネイティブの Claude Platform、Claude Platform on AWS、Amazon Bedrock、Claude on Google Cloud でパブリックベータとして利用できます。Microsoft Foundry への対応も近日中に予定しています。

EFS ZDR の提供対象となる企業には、利用開始の手順が通知されます。EFS のセットアップ方法については[開発者ドキュメント](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms)を、アーキテクチャの仕組みについては[セキュリティホワイトペーパー](https://trust.anthropic.com/resources?s=a7lwkeieqk3ggz29k954j&name=enterprise-frontier-safeguards:-technical-overview)をご覧ください。また、Accenture、KPMG、PwC などの[コンサルティングパートナー](https://partnerhub.claude.com/directory/)を通じて EFS を導入することもできます。
