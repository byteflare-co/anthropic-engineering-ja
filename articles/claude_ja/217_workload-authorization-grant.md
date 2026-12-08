---
date: '2026-12-08'
final_url: https://claude.com/resources/articles/workload-authorization-grant
number: 217
selector_used: article
slug: workload-authorization-grant
source_url: https://claude.com/blog/workload-authorization-grant
title: 'Workload Authorization Grant: an open standard for secure agent access'
title_ja: "Workload Authorization Grant: エージェントの安全なアクセスのためのオープン標準"
---

本日、Workload Authorization Grant（WAG）のサポートを開始します。WAG は OAuth を基盤とするオープン標準で、エージェントが追跡可能なアイデンティティと範囲を限定したアクセス権を持ってツールやシステムにアクセスできるようにします。これにより、企業はエージェントに対するコントロールと可視性を高められ、エージェントを安全にスケールさせやすくなります。

WAG は Anthropic が共同執筆したもので、Claude Tag と Claude Managed Agents でベータ版としてサポートされています。

## **スケーラブルかつ安全にシステムへアクセスするには、エージェント自身の認証情報が必要**

現在の認可の仕組みは、多くの場合、すべてのリクエストの背後に人がいることを前提としています。エージェントが一人の人のために動作し、その人のサインインを使える場合はこれで機能します。しかし、エージェントがチームや組織のために働く場合には破綻します。そうしたエージェントは、共有の API キーやサービスアカウントに頼ることが多いためです。認証情報が個々のエージェントに紐づいていないと、次のような問題が生じます。

- システムは、どのエージェントが呼び出しているのかを判別できない
- エージェントが必要以上のアクセス権を持ちがちになる
- 1 つのエージェントのアクセスを遮断するには、すべてのエージェントのキーを差し替える必要がある

WAG では、各エージェントが Claude Tag や Claude Managed Agents といった自身のプラットフォームから、有効期間の短い専用の認証情報を受け取ります。エージェントはそれをシステムの認可サーバーに提示し、認可サーバーはそれが信頼できるプラットフォームから発行されたものであることを確認したうえでアクセストークンを返します。共有キーは存在せず、アクセスはエージェントの権限の範囲に限定されます。

![](https://assets.claude.com/ad97449b42696d0167a462f2a3a7d2a9e41f7530.png)

このアプローチにより、企業はより高い可視性とコントロールを得られます。各エージェントはシステムをまたいで追跡でき、必要なアクセス権だけを付与できます。共有キーがないため、他のデプロイメントに影響を与えることなく、アクセスを簡単に取り消せます。

## **エージェントプラットフォーム、MCP サーバー、アイデンティティプロバイダーによるサポート**

WAG はオープン標準であるため、どのエージェントプラットフォーム、MCP サーバー、アイデンティティプロバイダーでも採用できます。

- **エージェントプラットフォーム**は WAG を発行し、エージェントがセキュリティチームから見える・管理できるアクセス権のもとで組織全体にわたって動作できるようにします。Claude Managed Agents は認証情報ボールトから WAG を発行するため、長時間実行されるエージェントが API キーを保存することなく MCP サーバーにアクセスできます。Claude Tag では、管理者が[フェデレーテッドエージェントアクセス](https://claude.com/docs/claude-tag/admins/federated-access/overview)を使って、どの Slack チャンネルがシステムにアクセスできるかを選択します。
- **MCP サーバー**は WAG を受け入れることで、エージェントがサーバー上でアクションを実行できるようにし、すべてのリクエストを特定のエージェントに紐づけます。Datadog と PostHog は自社の MCP サーバーで WAG をサポートしています。Claude Managed Agents 上に構築された Datadog のエージェントは、WAG を使って同社の MCP サーバーにサインインし、ユーザーのためにタスクを完了します。
- **アイデンティティプロバイダー**はエージェントと MCP サーバーの間に位置するため、サーバーはエージェントプラットフォームを個別に信頼する必要がなく、企業のアイデンティティプロバイダーだけを信頼すれば済みます。エージェント向け IdP である Defakto はすでに WAG をサポートしており、Okta もサポートを構築中です。

CVS Health は WAG を使って、Claude Managed Agents 上に構築したエージェントを社内の MCP サーバーに接続しています。この構成をサポート対象のリファレンスアーキテクチャに加えたことで、組織全体のチームが、管理者に一つひとつ手作業で設定してもらうことなくエージェントを構築できるようになりました。

## **オープン標準として構築**

WAG は [IETF ドラフト](https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant)として提案されており、Anthropic、Defakto、Okta、OpenAI、Ping Identity のエンジニアが共同で執筆しています。WAG は、ほとんどのアプリがすでにアクセス権の付与に使っている標準である OAuth を基盤としています。エージェントプラットフォームや MCP サーバーの開発者の皆さんには、ぜひ WAG のサポートについて詳しく知っていただきたいと考えています。

## **はじめに**

WAG は現在、Claude Tag ではパブリックベータとして、Claude Managed Agents では[ホスト型](https://platform.claude.com/docs/en/managed-agents/overview)と[セルフホスト型](https://platform.claude.com/docs/en/managed-agents/self-hosted)のデプロイメント向けにプライベートベータとして利用できます。利用を開始するには、Claude Tag については[ドキュメントを参照](https://claude.com/docs/claude-tag/admins/federated-access/authorization-server)し、Claude Managed Agents については[アクセスをリクエスト](https://claude.com/form/workload-authorization-grants)してください。

MCP サーバーを構築している場合は、Claude Managed Agents からの [WAG を受け入れる](https://platform.claude.com/docs/en/managed-agents/accept-workload-authorization-grants)方法を確認できます。また、[プロトコル拡張](https://github.com/modelcontextprotocol/ext-auth/blob/main/specification/experimental/workload-identity-federation.mdx)を使えば、任意のエージェントプラットフォームへのサポートを追加できます。

エージェントプラットフォームやその他のツールで WAG を採用するには、[仕様](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/)を読み、[GitHub](https://github.com/pcarleton/draft-carleton-workload-authz-grant) で開発の動向をフォローしてください。
