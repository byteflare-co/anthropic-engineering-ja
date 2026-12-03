---
date: '2026-12-02'
final_url: https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories
number: 213
selector_used: article
slug: run-claude-on-premises-via-AWS-AI-factories
source_url: https://claude.com/blog/run-claude-on-premises-via-AWS-AI-factories
title: Run Claude on premises via AWS AI Factories
title_ja: AWS AI Factories で Claude をオンプレミス実行
---

Claude via AWS AI Factories の提供を開始しました。これにより企業は、AWS が構築・運用する専用デプロイメント上で、自社のデータセンター内で Claude を実行できるようになります。\* AWS AI Factories では、お客様がデータセンターのスペース、電力、冷却を提供し、AWS はそのデプロイメントをあらゆる AWS リージョンと同じセキュリティおよび運用基準で管理します。Claude は AWS AI Factory 内の Amazon Bedrock を通じて提供され、推論はすべてお客様自身のデータセンター内の AI インフラストラクチャ上で実行されるため、入力と出力はオンプレミスにとどまります。

## 規制対象およびソブリンなワークロードのために

業界を問わず、多くのお客様が最も高性能な AI モデルを自社のデータセンターで実行したいと考えています。専用のコンピュートを必要とするお客様もいれば、高度に規制された業界で事業を行っていたり、データをオンプレミスに保持することを求める厳格なデータ主権法の下にあったりするお客様もいます。機密性の高い IP を守る半導体メーカー、独自の戦略を運用するトレーディング企業、サイバー防御のためにソブリンなインフラストラクチャを必要とする国家機関などは、いずれも重要なワークロードで Claude を実行することで恩恵を受けられるでしょう。しかし、必要な AI インフラストラクチャを立ち上げるには専門的な知見と何年もの労力が必要であり、継続的な運用の複雑さも加わります。

Claude via AWS AI Factories はこうした障壁を取り除き、次のことを可能にします。

- **Claude の最新モデルにアクセス:** Claude Opus、Claude Sonnet、Claude Haiku の各モデルでエージェントやアプリケーションを構築できます。Claude Fable モデルへのアクセスは地域によって異なります。新しいモデルは AWS リージョンでリリースされると同時にお客様の AI Factory でも利用可能になり、同じ Bedrock の機能と API を利用できます。
- **機密データをオンプレミスに保持:** 推論はすべてお客様のデータセンター内のインフラストラクチャ上で実行され、プロンプトと出力はお客様自身の環境にとどまります。Anthropic の [Enterprise Frontier Safeguards](https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards)（パブリックベータ）も利用可能になる予定です。
- **インフラストラクチャは AWS におまかせ:** AWS がお客様のデータセンターへのデプロイと運用を担い、オペレーターの国籍やセキュリティクリアランスについてはお客様と AWS が共同で合意します。稼働後は、お客様の AI Factory がすでに利用している AWS のサービス、ツール、データパイプラインに接続されます。

![Akbank](https://assets.claude.com/59fbee8236ec66953257838db809f0162f179da0.svg)

> 「Akbank では、当行のデータセンター内で AWS 上の Claude を実行することで、チームが顧客からの要望をより迅速に解決し、リスクをより適切に管理できるよう支援し、事業全体で価値を生み出す大きな可能性があると考えています。トルコの他の銀行と同様に、Akbank もシステムとデータの所在地に関する厳格な国内規制の下で業務を行っています。AWS AI Factories は、トルコで必要とされるソブリンなインフラストラクチャを構築し、この地域における AI を活用した銀行業務の未来を形作る重要な機会だと捉えています。」

Gökhan Gökçay 氏、Executive Vice President

![Forlex](https://assets.claude.com/355ec9d3bae4fa9e3ac11118ada827e6f5557ca6.svg)

> 「ブラジルの法律事務所は厳格な職業上の守秘義務とデータ保護規則に直面しており、その多くは機密性の高い顧客データを自社のデータセンター内にとどめておく必要があります。Forlex は法律分野向けの AI を構築しており、お客様の最も機密性の高い情報を厳格な管理下に置かなければなりません。AI Factories のデプロイと運用に関する AWS の専門性は、私たちのパートナーシップにおける自然な次のステップであり、データ主権を損なうことなく、自信を持ってスケールし、Claude のようなフロンティア AI を重要度の高い法務業務にもたらすことを可能にします。」

Daniel Bichuetti 氏、Co-CEO & CTO

## はじめに

Claude via AWS AI Factories は承認された地域で利用可能です。規制、セキュリティ、またはデータ主権のルールによりデータをデータセンター内にとどめる必要があるワークロードで Claude via [AWS AI Factories](https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/) をご利用になりたい場合は、Anthropic のアカウントチームにお問い合わせください。

*\*Amazon は Anthropic の出資者です。*
