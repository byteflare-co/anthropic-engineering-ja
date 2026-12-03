---
date: '2026-12-02'
final_url: https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock
number: 212
selector_used: article
slug: claude-managed-agents-for-amazon-bedrock
source_url: https://claude.com/blog/claude-managed-agents-for-amazon-bedrock
title: Claude Managed Agents for Amazon Bedrock is now available in public preview
title_ja: Claude Managed Agents for Amazon Bedrock がパブリックプレビューで利用可能に
---

# Claude Managed Agents for Amazon Bedrock がパブリックプレビューで利用可能に

Claude Managed Agents for Amazon Bedrock がパブリックプレビューで利用可能になりました。Bedrock のお客様は、インフラストラクチャとデータ処理を AWS が管理する形で自律型エージェントを構築できます。

今回のリリースにより、AWS のお客様は [Claude Platform on AWS](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws) に加えて、Claude Managed Agents で構築するもう一つの選択肢を得られるようになります。

## Amazon Bedrock 上の Claude でエージェントを構築する

[Claude Managed Agents](https://claude.com/resources/articles/claude-managed-agents) は、エージェントを大規模に構築・デプロイするための組み合わせ可能な API 群であり、長時間稼働するエージェントを本番環境に投入するためのハーネス、セキュリティ制御、インフラストラクチャを備えています。ハーネスは Claude に合わせてチューニングされているため、ツール呼び出し、コンテキストの扱い、リトライがモデルの振る舞いに適合します。Amazon Bedrock を利用するチームは、すでに使用しているガバナンスとインフラストラクチャのもとで Claude Managed Agents を使った構築ができるようになりました。

### Bedrock のガバナンス

Claude Managed Agents for Amazon Bedrock は AWS が運用します。プロンプト、出力、エージェントのメモリ、セッション履歴は AWS 内にとどまり、エージェントがコードを実行するために使うツールや環境はお客様自身の AWS アカウント内にとどまります。セキュリティチームやコンプライアンスチームは、通常の Bedrock のレビューやポリシーを通じてエージェントを統制できます。保存時の暗号化、IAM ポリシー、CloudTrail も含まれています。

### AWS のインフラストラクチャ

Claude Managed Agents for Amazon Bedrock は、チームが現在構築に使っているのと同じ AWS のプリミティブを継承するため、既存のワークフローにエージェントを追加できます。

- エージェントのツールは、お客様自身の AWS アカウント内の AgentCore Runtime サンドボックスで、セッションごとに 1 つのコンテナとして実行されます。
- エージェントは Amazon S3 バケットからマウントされたファイルを使用でき、AgentCore Gateway を通じて MCP ツールや社内システムにアクセスできます。AgentCore Gateway は認証情報を保持し、お客様が定義した IAM ロールを適用します。

## Claude Managed Agents for Amazon Bedrock の活用方法

Claude Managed Agents は、多くのシステムにまたがる長時間の複雑な作業に最適です。

開発者は次のようなエージェントを構築できます。

- コードベースを新しい言語で書き直し、ロジックをリファクタリングし、古い API を置き換えて、レガシーシステムを刷新する。
- インシデントを管理し、脆弱性にパッチを適用し、検知ルールを作成して脅威から保護する。
- 実験を実行して結果を分析し、目標に到達するまで反復して研究を加速する。
- 監査の実施にあたり、証拠を収集し、統制をテストし、修正が必要な点を報告する。

Claude Managed Agents for Amazon Bedrock はあらゆる業界で活用できますが、特に公共部門のチームにとっては、職員によるレビューに向けた給付案件の準備、文書処理、IT モダナイゼーションといったタスクに、すでに運用している AWS のセキュリティ制御のもとでエージェントを活用できる点で効果的です。

アーリーアクセスのお客様には Above Security、Ripple、野村総合研究所（NRI）、KnowBe4 などが含まれ、承認ステップを伴うタスクを含め、複雑で長時間にわたる作業のためのエージェントを構築・テストしてきました。

![NRI](https://assets.claude.com/87eccb62a8552a148a3618d137e3bb04c424966c.svg)

> 「Claude Managed Agents for Amazon Bedrock により、IAM ロール、VPC エンドポイント、エンドポイントポリシーなど、私たちがすでに依存している AWS の制御の中で高度なエージェントプラットフォームを運用できます。評価では、エージェントはインターネットにアクセスできない閉じた VPC 内で動作し、人間による承認を伴う非同期の業務ワークフローは、一晩待機した後でも正しく再開されました。データの所在地と推論の実行場所の両方が重要となる業界にとって、このサービスは大きなインパクトをもたらすと期待しています。」

Yuki Kitamura, General Manager, AI Solution Promotion Department

![Ripple](https://assets.claude.com/e0009ab286325bc35ae6ddd45b44fa19d5ec17d1.svg)

> 「Ripple では、セキュリティと承認に対する統制を維持しながらソフトウェア開発を加速するために、AI エージェントをエンジニアリングワークフローに統合しています。Claude Managed Agents for Amazon Bedrock を使うことで、初期テストから、定期リリースやデプロイ後レビューを行うエージェントの運用まで、わずか数日で移行できました。」

Zach Taylor, Senior Staff Engineer

![KnowBe4](https://assets.claude.com/d98d8a4084320b27fa5effc6ba76939dac01c9bb.svg)

> 「KnowBe4 が提供しているのはセキュリティそのものです。だからこそ、私たちのエージェントも同じ水準を満たさなければなりません。Claude Managed Agents for Amazon Bedrock では、Amazon Bedrock がエージェントループを運用し、エージェントのツールは私たち自身の AWS アカウント内にとどまります。そのすべてが、私たちがすでに使っている IAM、VPC、監査の制御のもとで行われます。初期テストでは、オーケストレーションを自前で構築することなく、私たちのソフトウェアファクトリーに測定可能な改善が見られました。」

Brandon Vicinus, Senior Director of Enablement Engineering

![Above ](https://assets.claude.com/559a15aa24a4c97b4f1fc1348eae6b4f9c86362e.svg)

> 「最も負荷の高いエージェントの一つである Discovery を、数日で Claude Managed Agents for Amazon Bedrock に移行しました。AWS 上ですでに構築していたツールをすべてそのまま使い続けることができ、モデルコストを 41% 削減しながら同等の精度を達成しました。しかも、すべてのセッションが AWS CloudTrail に記録されます。」

Amir Boldo, CPTO, Above Security

## ビジネスに適したデプロイオプションの選び方

AWS のお客様は、Claude Managed Agents を 2 つの方法で実行できます。違いは、誰がサービスを運用し、データを処理するかです。

**Claude Managed Agents for Amazon Bedrock** は、AWS をデータ処理者とする必要がある企業や、推論をサポート対象の地域内にとどめたい企業に適しています。サービスは AWS が運用します。

**Claude Managed Agents on Claude Platform on AWS** は、Claude Platform のすべての機能を使いたいチームに適しており、新機能は通常リリース当日から利用できます。サービスの運用とデータの処理は Anthropic が行います。アクセスと請求は AWS アカウントを通じて行われ、利用額は AWS のコミットメントに計上されます。

**Claude Managed Agents はネイティブの Claude Platform でも利用可能**で、インフラストラクチャは Anthropic が運用します。また、プライベートベータ中のセルフホスト型 Claude Managed Agents を使えば、お客様自身の環境でエージェントを実行することもできます。

## はじめに

Claude Managed Agents に追加料金はかかりません。エージェントによる利用を含む Claude モデルの利用には既存の Amazon Bedrock の料金が、エージェントが使用する AWS リソースには既存の料金が適用され、すべて AWS アカウントを通じて請求されます。

詳細を確認し、最初のエージェントをデプロイするには、[Claude Managed Agents のドキュメント](https://platform.claude.com/docs/en/managed-agents/amazon-bedrock)または [Amazon Bedrock のドキュメント](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html)をご覧ください。
