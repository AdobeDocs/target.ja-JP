---
keywords: Adobe Target；同僚；AI；スキル；実験；推奨事項
title: Adobe Adobe Targetの共同作業スキル
description: 実験分析、ライブページからのアクティビティの作成、オーディエンスの構成、レコメンデーションなど、Adobe Targetの共同作業スキルについて説明します。
feature: Overview
role: User
level: Beginner, Intermediate
hide: true
source-git-commit: 654832fddd8037b8d0cab5e275a40aceec5d8ef8
workflow-type: tm+mt
source-wordcount: '1020'
ht-degree: 3%
---

# Adobe Adobe Targetの共同作業スキル {#coworker-skills}

>[!BEGINSHADEBOX]

**このページでは、** Adobe Targetで利用できる共同作業スキルについて説明します。これには、実験の最適化、ライブページからのアクティビティの作成、オーディエンスの作成、レコメンデーションの管理などのスキルが含まれます。また、以前の各スキルの新しい名前を見つけます。

>[!ENDSHADEBOX]

**同僚ページ：**

* Adobe Targetの&#x200B;**同僚のスキル**
* [Coworker for Experience Optimization](/help/main/c-intro/coworker-experience-optimization-skills.md)
* [Adobe Targetの共同作業](/help/main/c-intro/coworker-target-plugin-skills.md)

Adobe Targetの実務担当者は、共同作業に必要なスキルを磨き、自然言語を使用してテストやパーソナライゼーションプログラムを検討したり、アクティビティを作成および設定したり、結果を分析したり、配信の問題を解決したりできます。 スキルは、**Experience Optimization**&#x200B;と&#x200B;**Adobe Target**&#x200B;の2つのプラグインにグループ化されています。 共同作業チャットで、タスクを説明し、返された推奨事項、設定、分析を確認してからアクションを実行します。

[!DNL Adobe Target]個のMCP ツールと共同作業者は別々に文書化され、異なる機能を提供します。

* [Target MCP](/help/main/c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md)は、サポートされているアクティビティの種類、パラメーター、権限、読み取りまたは書き込みスコープなど、直接MCP サーバーによって公開される個々のツールを文書化します。
* [Coworker](https://experienceleague.adobe.com/ja/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/use-cases/overview#target-activities-and-audiences)は、機能を組み合わせて追加のワークフローを適用できる、個別の自然言語オーケストレーションレイヤーを提供します。

次の表は、関連する機能の大まかな比較です。

| 機能 | ターゲット MCP | Coworker |
|---|---|---|
| 実行中の実験、オーディエンス、オファー、最近変更された項目のリスト | ○ | ○ |
| Automated Personalization アクティビティの作成 | × | × |
| ターゲットオーディエンスの作成 | ○ | ○ |
| ターゲット VEC アクティビティ、エクスペリエンスのターゲット設定アクティビティ、またはA/B テストの作成 | ○ | ○ |
| Target Recommendations アクティビティの作成 | ○ | ○ |
| TargetでのHTMLまたはJSON オファーの作成 | ○ | ○ |
| Target アクティビティでのAEM コンテンツフラグメントの使用 | × | ○ |
| 何が機能して、次にテストすべきかをレコメンドします | いいえ、または一般的なアドバイス | はい |
| 評決、ポートフォリオ、サイズなど、Adobe Journey Optimizer（Experimentation Accelerator）の実験を分析します | × | ○ |

## Targetでの共同作業 {#coworker-howto}

組織がCoworkerを使用する権限を付与している場合は、[!DNL Target] UIのヘッダーにあるCoworker アイコンを選択して開きます。 作業中のページの横にある右側に同僚パネルが開きます。

ターゲットヘッダーの![同僚アイコン &#x200B;](assets/coworker_entry.png)

[!DNL Target] UIで作業するページからCoworkerを開始することもできます。

* **アクティビティのリスト**: Select **[!UICONTROL ライブテスト]**&#x200B;を確認して、Coworkerにライブアクティビティをレビューしてもらうか、アクティビティの横にある「**[!UICONTROL Coworker]**」メニューを使用して、ライブテストについて質問します。 [詳細情報](/help/main/c-activities/activities.md#coworker)
* **実用的な優先事項**: Selectをカードの「同僚」ボタンとして使用して、テストの診断、テストの確認、ロールアウトの計画、テストの設計、パーソナライゼーションオプションの検討、未使用のオーディエンスのレビューを行います。 [詳細情報](/help/main/c-activities/actionable-priorities.md)
* **オーディエンスリスト**: [!DNL Target]で作成されたオーディエンスの横にある&#x200B;**[!UICONTROL 同僚に質問]** メニューを使用して、ルールの説明、改善されたコピーの作成、重複オーディエンスの検索、使用場所の確認を行います。 [詳細情報](/help/main/c-target/c-audiences/audiences.md#coworker)
* **コードオファーライブラリ**: オファーの横にある&#x200B;**[!UICONTROL 同僚に質問]** メニューを使用して、エラーのチェック、A/B テストのバリエーションの作成、オーディエンス向けのパーソナライズ、別のワークスペースへのコピー、使用場所の確認を行います。 [詳細情報](/help/main/c-experiences/c-manage-content/assets-working.md#coworker)
* **おすすめのフィード**: フィードのアップロードが失敗した場合、**[!UICONTROL 同僚にヘルプを依頼]**&#x200B;を選択して、エラーを修正するためのヘルプを受け取ります。 [詳細情報](/help/main/c-recommendations/c-products/feed-statuses.md)

## プラグイン別のスキル {#coworker-plugins}

Coworkerは、次の2つのプラグインで専用のスキルを提供しています。

::::landing-cards-container
:::
![アイコン](https://cdn.experienceleague.adobe.com/icons/chart-line.svg?lang=ja)

顧客体験の最適化

Adobe TargetおよびExperimentation Accelerator（Adobe Journey Optimizerのテスト）全体でテストを計画、評価、改善します。

[顧客体験の最適化に必要なスキルを見る](coworker-experience-optimization-skills.md)
:::

:::
![アイコン](https://cdn.experienceleague.adobe.com/icons/bullseye.svg?lang=ja)

Adobe Target

ターゲットリソースを閲覧し、アクティビティレポートを取得して、アクティビティ、オーディエンス、オファー、レコメンデーションを管理できます。

[Adobe Adobe Targetのスキルを見る](coworker-target-plugin-skills.md)
:::

::::

## 以前のスキルとその代替 {#previous-skills}

いくつかのスキルの名前が変更され、結合または分割されました。 前のスキルに代わるスキルを見つけるには、次の表を使用します。

| 前のスキル | 2011 年 4 月に | 新しいスキルを使用して以下を行います |
|---|---|---|
| ターゲットエンティティを参照 | [Target Browse](/help/main/c-intro/coworker-target-plugin-skills.md#target-browse)または<br>[最適化エクスプローラー](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-explorer) | Optimization Explorerを利用すれば、Adobe Targetが提供するアクティビティ、オーディエンス、オファー、レポートを参照したり、Adobe TargetとAdobe Journey Optimizerの概要を確認できます。 |
| ターゲットエンティティの管理 | [Target Configure](/help/main/c-intro/coworker-target-plugin-skills.md#target-configure) | アクティビティ、オファー、オーディエンスを作成および更新し、QA プレビューURLを生成します。 |
| Target Visual Experience Composer | [Target Configure](/help/main/c-intro/coworker-target-plugin-skills.md#target-configure) | ライブページ上の変更の説明を含む、Visual Experience Composer アクティビティを作成および編集します。 |
| ターゲットアクティビティの設定 | [最適化ガイド &#x200B;](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-guide) | テストの構築と立ち上げをステップバイステップでガイド付きで行います。 本ガイドは、最適化の設計図から始まります。 |
| ターゲット戦略 | [Optimization Blueprint](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-blueprint)<br>または[Optimization Portfolio](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-portfolio) | Optimization Blueprintで次にテストすべきものを決めたり、Optimization Portfolioで過去のテストの結果を確認したりできます。 |
| Target Intelligence | [Optimization Hygiene](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-hygiene)または<br>[Optimization Explorer](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-explorer) | Optimization Hygieneを使用してプログラムの競合、混乱、クリーンアップの機会を監査するか、Optimization ExplorerでAI生成のインサイトと機会を参照します。 |
| Target Activity Verdict | [最適化の評決](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-verdict) | 有意計算に裏付けられた、テストでの船の取得、待機、停止、修正、または終了の呼び出しを終了します。 新しいスキルは「結論」結果を追加します。 |
| ターゲットテストサイズの計算 | [最適化サイズ &#x200B;](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-sizing) | テストに何人の訪問者が必要で、どのくらいの時間が必要かを確認します。 |
| Target Portfolio レポート | [最適化Portfolio](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-portfolio) | 最適化プログラムの健全性（ライブ実験、過去の結果、テストの成熟度）を確認します。 |
| ターゲットレコメンデーションを参照 | [&#x200B; ターゲットレコメンデーションを参照](/help/main/c-intro/coworker-target-plugin-skills.md#browse-target-recommendations) | Recommendationsの基準、コレクション、デザイン、カタログを参照して調べます。 |
| Experiment Explorer | [最適化エクスプローラー](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-explorer) | Adobe Journey Optimizerの実験を含む、実験、アクティビティ、テストを検索します。 |
| 実験分析 | [最適化評決](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-verdict)または<br>[最適化Portfolio](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-portfolio)または<br>[最適化の根本原因](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-root-cause) | Optimization Verdictを使用してテストの結果を取得したり、Optimization Portfolioを使用してプログラムの結果を確認したり、Optimization Root Causeを使用して指標の変化を調査したりします。 |
| 実験ストラテジスト | [最適化の設計図](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-blueprint) | 次にテストすべきものを、構築準備が整ったブループリントをもとに決定します。 Creative コピーの生成は、新しいスキルでは使用できません。 |
| 実験サンプルのサイズ | [最適化サイズ &#x200B;](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-sizing) | テストに何人の訪問者が必要で、どのくらいの時間が必要かを確認します。 |
| 実験ナレッジベース | [最適化ナレッジベース &#x200B;](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-knowledge-base) | チームが既に学んだことを検索したり、新しい結果を追加したりできます。 |

Adobe Target プラグインの3つのスキルの名前が変更されませんでした：[&#x200B; ターゲットオーディエンスの作成](/help/main/c-intro/coworker-target-plugin-skills.md#compose-target-audience)、[&#x200B; ターゲットレコメンデーションの管理](/help/main/c-intro/coworker-target-plugin-skills.md#manage-target-recommendations)、[&#x200B; ターゲットレコメンデーションの診断](/help/main/c-intro/coworker-target-plugin-skills.md#diagnose-target-recommendations)。

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-coworker-skills.md}}
