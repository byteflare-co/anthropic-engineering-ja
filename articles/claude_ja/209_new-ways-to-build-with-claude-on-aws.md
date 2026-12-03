---
date: '2026-12-02'
final_url: https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws
number: 209
selector_used: article
slug: new-ways-to-build-with-claude-on-aws
source_url: https://claude.com/blog/new-ways-to-build-with-claude-on-aws
title: New ways to build with Claude on AWS
title_ja: AWS で Claude を活用して構築する新たな方法
---

今週の re:Invent にて、AWS で Claude を活用して構築する 2 つの新しい方法を発表します。Claude Managed Agents for Amazon Bedrock と、Claude via AWS AI Factories です。

[Claude Managed Agents for Amazon Bedrock（新しいタブで開きます）](https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock) を使うと、チームは一度に何時間も作業できるエージェントを構築・実行できます。サービスの運用とデータの処理は AWS が担います。

[Claude via AWS AI Factories（新しいタブで開きます）](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) は、AWS がデプロイ・運用するインフラ上で、Claude モデルをお客様自身のデータセンターに導入するものです。

## **新登場：Claude Managed Agents for Amazon Bedrock**

エージェントを何時間も実行するには、通常、エージェントを動かす環境と、その進捗を保存する仕組みを構築する必要があります。現在パブリックプレビュー中の Claude Managed Agents for Amazon Bedrock では、その両方を担うサービスを AWS が運用します。チームは、エージェントのアクセス管理に IAM、アクティビティの記録に CloudTrail を使うなど、すでに利用している AWS のガバナンス制御のもとで Claude Managed Agents を使って構築できます。

Claude Managed Agents は、多数のシステムにまたがる、長時間にわたる複雑な作業に最適です。たとえば製造業者であれば、数十年前のシステムをモダンな言語へ移行するエージェントを構築し、エンジニアがその変更をレビューする、といった使い方ができます。金融サービス企業であれば、監査に先立ってエージェントに統制をテストさせ、修正が必要な点を報告させることができます。ソフトウェア企業は、自社製品にエージェントを組み込んで顧客に提供できます。たとえばプロジェクト管理ツールで、エージェントがプロジェクトのタスクやファイルをもとにキャンペーン概要書の草案を作成し、レビューのために返す、といったものです。

## **新登場：Claude via AWS AI Factories**

規制やデータ主権のルールにより、一部の組織は最も機密性の高いデータを自社のデータセンター内に保持する必要があります。こうした環境では、これまで Claude を利用できませんでした。Claude via AWS AI Factories により、AWS と Anthropic は初めて Claude モデルをオンプレミスで提供します。

お客様は Claude Opus、Claude Sonnet、Claude Haiku の各モデルを利用できます。Claude Fable の提供状況は地域によって異なります。AWS AI Factories では推論がすべてお客様自身のデータセンター内で実行されるため、プロンプトと出力はデフォルトでオンプレミスにとどまります。

たとえば、口座記録を自社のデータセンター内に保持することが規制で義務付けられている国で事業を行う銀行は、数百万件の取引にわたって機密性の高い金融活動を突き合わせる必要がある不正防止やマネーロンダリング対策の調査といった重要な業務に、Claude を活用できるようになります。

## **AWS のお客様向けの Enterprise Frontier Safeguards**

AWS で Claude をどのように活用して構築するかを検討するなかで、金融サービスやヘルスケアなどの規制業界の多くのお客様は、データの保存場所やアクセス権限に対するコントロールを手放すことなく、AI の悪用を防ぐ必要があります。100 社を超えるお客様や AWS をはじめとするクラウドパートナーとともに開発された [Enterprise Frontier Safeguards](https://www.anthropic.com/news/enterprise-frontier-safeguards)（EFS）は、ゼロデータ保持（ZDR）との互換性を保ちながら、高度な悪用を最先端の精度で検出します。EFS では、自動化された安全性モニタリングが、お客様が管理するインフラ上に直接保存されたデータを分析します。

EFS は対象となるお客様向けにパブリックベータとして提供中で、AWS AI Factories でも利用可能になる予定です。Amazon Bedrock では、セーフガードを AWS が運用します。お客様が自身の Amazon S3 バケットを接続すると、プロンプトとレスポンスは AWS の境界内、つまりお客様が管理するストレージ内にとどまり、検出結果はお客様自身のチームに届きます。Anthropic も AWS もお客様のデータを保持しません。なお、EFS は現時点では Claude Managed Agents のセッションには対応していません。

## **Claude と AWS で構築するその他の方法**

多くの企業は、誰が Claude を使って仕事をするのか、つまりプロダクトを構築する開発者なのか、日常業務を行う従業員なのかによって選択肢を決めています。また、サービスの運用を AWS と Anthropic のどちらに任せたいかも考慮します。お客様はニーズの変化に応じて、複数の選択肢を組み合わせることができます。

- **Claude on Amazon Bedrock**：開発者は AWS 自身のサービスを通じて Claude モデルを活用して構築できます。AWS をデータ処理者としたいお客様や、推論をサポート対象の地域内にとどめたいお客様に適した選択肢で、AWS GovCloud (US) で一部のモデルも利用できます。
- **Claude Platform on AWS**：開発者は、Anthropic が運用するフル機能の Claude Platform にアクセスできます。新機能やベータ版は、通常ネイティブの Claude Platform と同じ日に提供されます。
- **Claude Enterprise in AWS Marketplace**：企業は、Chat、Claude Cowork、Claude Code を 1 つのシートで従業員に提供でき、エンタープライズ向けの管理機能も利用できます。
- **Claude Desktop on Amazon Bedrock**：従業員は Chat、Claude Cowork、Claude Code を含む Claude デスクトップアプリで作業し、リクエストは自社の AWS アカウント内の Amazon Bedrock を通じて処理されます。

導入を始めるには、AWS または Anthropic のアカウントチームにお問い合わせください。
