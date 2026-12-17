---
date: '2026-11-09'
final_url: https://claude.com/resources/articles/jpmorganchase-expands-claude-code
number: 235
selector_used: article
slug: jpmorganchase-expands-claude-code
source_url: https://claude.com/blog/jpmorganchase-expands-claude-code
title: JPMorganChase expands Claude Code to more employees across the firm
title_ja: JPMorganChase、Claude Code の利用を全社のより多くの従業員へ拡大
---

JPMorganChase は、エンジニアにとどまらず、より多くの従業員に向けて Claude を全社的に展開しています。Commercial and Investment Bank では、作業がより速く本番環境へ移行するようになり、同社はそこで生まれた余力をビジネス上の優先事項に振り向けています。

チームは[その他のレガシーシステムのモダナイゼーション](https://claude.com/resources/articles/how-to-prepare-for-ai-driven-code-modernization-projects)を進めており、エンジニアはプルリクエストのレビューエージェントや自己修復エージェントなど独自のエージェントを構築し、うまくいった手法を共有しています。

インフラおよび運用チームは、[Claude Code](https://claude.com/product/claude-code) をモニタリング、アラート、根本原因分析に活用しています。同社のセキュリティチームは、Anthropic のフロンティアモデルを使って脆弱性をより迅速に発見・修正しています。この取り組みについては、以前 [Project Glasswing](https://www.anthropic.com/glasswing) で初めて紹介しました。

## **プロダクトチームやアドバイザーへの展開**

ビジネスの最前線に近い人々も、Claude を使って開発を進めています。プロダクトチームは要件を直接エンジニアリングのバックログに落とし込み、その他のチームはリスク・統制評価やプログラム計画に Claude Code を活用しています。

ナレッジワークでの活用もすでに始まっています。プロダクト開発ライフサイクルの多くは、リサーチ、要件定義、設計、計画といった、コードの外側で行われるからです。

Asset & Wealth Management 部門では、JPMorganChase は最も深いビジネス知見と大胆なアイデアを持つ人材を、テクノロジーやプロダクトの専門家とともに、権限を委ねられた少人数のチームに配置しています。これにより、顧客向けにカスタマイズされた投資ソリューションを、大規模に、より容易に構築・提供できるようになっています。Claude Code は今やエンジニアリングワークフローの一部となり、チームはより速く動きながら、すべての変更を顧客に届く前により厳格なテストにかけています。

先月、J.P. Morgan Asset Management は、55ip の ActiveTax Technology® を [Claude for Financial Advisors](https://claude.com/resources/articles/claude-for-financial-advisors) に統合するコネクタを発表し、税務を考慮したポートフォリオ移行分析をアドバイザーの日常業務に取り入れました。

## **規制下にある企業のための設計**

Claude Code は、同社独自のインフラ上で稼働するコンテナ化された開発プラットフォーム Devspace をはじめとする、管理された環境で実行されます。その目的は、エージェントが従業員の認証情報や社内システムに直接アクセスできないようにすることです。アクセス範囲は段階的に拡大され、新しい Claude モデルは、社内の誰かが利用できるようになる前に、同社独自の承認プロセスを経ます。

コードの出荷にも同じ規律が適用されます。数千件の自動テストと承認ゲートがすべての変更をチェックし、自動ゲートが合格か停止かの明確な判定を返して、それをパイプラインが強制します。そのため、Claude が自らの作業を自分で承認することはできません。すべての本番環境への変更については、人間が責任を持ち続けます。

この1年で、JPMorganChase における Claude の利用は、ソフトウェアエンジニアリングからサイバー防御、そして金融アドバイザー向けツールへと広がってきました。JPMorganChase からの要望は、私たちが他の規制下にある金融機関向けに構築するものを形づくっています。世界最大級の金融機関の統制の内側で Claude が機能すること、それこそが私たちが目指しているものです。
