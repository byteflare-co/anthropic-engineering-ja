---
date: '2026-12-09'
final_url: https://claude.com/resources/articles/microsoft-purview-sensitivity-labels
number: 221
selector_used: article
slug: microsoft-purview-sensitivity-labels
source_url: https://claude.com/blog/microsoft-purview-sensitivity-labels
title: Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)
title_ja: Claude Enterprise が Microsoft Purview の秘密度ラベル（MIP）に対応
---

[](https://assets.claude.com/da7f06bf760eb83562cdb7591ea3a69c80b617e0.mp4)

Claude Enterprise が Microsoft Purview の秘密度ラベル（MIP）に対応しました。これにより、社内でファイルやメールにすでに使用している分類を、従業員による Claude の利用にも適用できます。Microsoft 365 コネクタや Claude for Microsoft 365 でラベル付きコンテンツをブロックしたり、チャットやプロジェクトにアップロードされたファイルを inference hooks でリアルタイムにチェックしたり、アップロード済みファイルのラベルを Compliance API で事後的に確認したりできます。

また、Claude Enterprise でセキュリティセンターの一般提供を開始しました。管理者は Admin API と Compliance API を通じて、組織のコネクタをベータ版で確認できるようにもなりました。

### Microsoft 365 コネクタと Claude for Microsoft 365 でラベル付きのファイルやメールをブロックする

Owner は、ブロックする Microsoft Purview の秘密度ラベルを選択できるようになりました。組織設定で Microsoft Entra テナントを接続してラベルを選ぶと、Microsoft 365 コネクタや Claude for Excel、PowerPoint、Word、Outlook において、Claude はそれらのラベルが付いたファイルやメールを扱わなくなります。1 つのリストで、Microsoft 365 コネクタと各 Office アプリのアドインの両方をカバーします。

Claude が Microsoft 365 コネクタ経由でブロック対象のファイルやメールを開こうとすると、Claude にはコンテンツの代わりに通知が返されます。アドインでは、そのドキュメントやメールでは Claude を利用できない旨のメッセージがユーザーに表示されます。ラベルをブロックしても、Microsoft 365 における誰かのアクセス権が変わることはありません。

ラベルのブロックは Microsoft が報告するラベルに依存しており、すべてのファイルやサーフェスをカバーするわけではありません。制限事項の詳細については [ヘルプセンター](https://support.claude.com/en/articles/18549037-block-files-and-email-from-claude-by-sensitivity-label) をご確認ください。

### inference hooks でチャットやプロジェクトにアップロードされたファイルをチェックする

[Inference hooks](https://support.claude.com/en/articles/16059458-inference-hooks-overview) は、組織ですでに使用しているデータセキュリティツールと Claude を接続する仕組みです。現在ベータ版のファイルチェック機能を使うと、誰かがチャットやプロジェクト（統合された Claude エクスペリエンス内のチャットを含む）にファイルを添付した際に、そのファイルの Microsoft Purview 秘密度ラベルや内容に基づいて、お使いのツールでファイルを許可または拒否できます。拒否されたファイルは保存されず、Claude にも渡されません。

ルールはお使いのツール側で設定します。既存の inference hooks ユーザーではファイルチェックはデフォルトで無効になっています。また、ファイル内容の送信は別の設定になっているため、ファイル自体を送信せずにラベルだけをチェックすることも可能です。ファイルチェックはすべてのファイルやすべての Claude サーフェスをカバーするわけではありません。チェック対象とそうでないものについては [ドキュメント](https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks) をご覧ください。

### Compliance API でアップロードされたファイルのラベルを確認する

ユーザーがファイルをアップロードした後に、チームがそのラベルを確認することもできます。Word、Excel、PowerPoint、PDF ファイルについては、Compliance API の Activity Feed におけるアップロードイベントに、ファイルから読み取った秘密度ラベルの ID を含められるようになりました。すべてのラベルやアップロードが対象となるわけではありません。ID はアップロードイベントの新しいフィールドに表示されるため、新しいエンドポイントを追加することなく、SIEM で同じフィードから読み取れます。たとえば、「Highly Confidential」ラベルの ID に対してアラートを設定するといった使い方ができます。

### セキュリティセンターでセキュリティ態勢を確認する

秘密度ラベル以外にも、Claude Enterprise のお客様向けにセキュリティセンターの一般提供を開始しました。セキュリティセンターは、組織の Claude Enterprise の設定を Anthropic が推奨する構成のベストプラクティスと比較します。各コントロールのステータスを確認したり、Claude がチェックできないコントロールについて証明（attestation）を記録したり、PDF レポートをダウンロードしたりできます。ロールベースのアクセス制御により、セキュリティ監査担当者などのカスタムロールを作成し、Owner 権限を与えることなくセキュリティセンターを閲覧できるようにすることも可能になりました。セキュリティセンターの詳細は[こちら](https://support.claude.com/en/articles/18246629-review-your-organization-s-security-posture-with-the-security-center)をご覧ください。

### Admin API と Compliance API で組織のコネクタを確認する

管理者は Admin API と Compliance API を使って、組織内の各コネクタがどのように構成されているか、誰が作成したか、誰が最後に更新したかを確認できるようになりました。この機能は Claude Enterprise でベータ版として利用できます（HIPAA 対応組織を除く）。

### はじめに

ラベルのブロックは Claude Enterprise で一般提供されています。一方、[ファイルチェック](https://platform.claude.com/docs/en/manage-claude/inference-hooks-configuration)、[Compliance API](https://platform.claude.com/docs/en/manage-claude/compliance-content-data#sensitivity-labels) でのラベル ID、[コネクタの可視化](https://platform.claude.com/docs/en/api/beta/organization/connectors) はベータ版であり、利用可否は組織によって異なります。
