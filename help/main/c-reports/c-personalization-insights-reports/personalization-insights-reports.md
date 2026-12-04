---
keywords: ターゲティング;AP レポート;Automated Personalization レポート;自動ターゲット;自動的なターゲット;自動ターゲットレポート;自動的なターゲットのレポート;パーソナライゼーション;インサイト;自動セグメント;FAQ;よくある質問;重要な属性
description: Automated Personalization（AP）および自動ターゲット（AT）アクティビティの専用レポートの使用方法（自動セグメントと重要な属性）を説明します。
title: Personalization インサイトレポートの使用方法を教えてください。
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ja#premium newtab=true" tooltip="Target Premium に含まれる機能を確認してください。"
feature: Reports
role: User
level: Intermediate
exl-id: 89295d95-f179-4277-ae63-453350e1bba8
TQID: 'https://experienceleague.adobe.com/qDaIhyfV-m3oHJArqg8TKMAe-k5QwjEUjGzhZrPSTEI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 20%
---

# [!UICONTROL Personalization インサイト &#x200B;] レポートの基本を学ぶ {#get-started-personalization-insights}

>[!BEGINSHADEBOX]

**このページ：** **[!UICONTROL Personalization インサイト]** レポートの内容、利用可能なタイミング、アクセス方法、表示される属性の解釈方法について説明します。

>[!ENDSHADEBOX]

**[!UICONTROL Automated Personalization]** （AP）および&#x200B;**[!UICONTROL 自動ターゲット]** （AT）アクティビティのユーザーは、次の2つの特殊なレポートを利用できます。[**[!UICONTROL 自動セグメント &#x200B;]**&#x200B;レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)および[**[!UICONTROL 重要属性]** レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)。 APおよびAT アクティビティの背後にある[!DNL Target]個のパーソナライゼーションモデルが、訪問者のトラフィックをどのようにパーソナライズするかについての詳細な情報を提供します。 これらのモデルのベースとなるのは、[&#x200B; ランダムフォレスト アルゴリズム &#x200B;](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)です。

2つの&#x200B;**[!UICONTROL Personalization インサイト]** レポートを利用できます。

| レポート | 詳細 |
|--- |--- |
| **[!UICONTROL 自動セグメント]** | APまたはAT アクティビティでのオファーやエクスペリエンスに対する訪問者の反応は、異なります。 このレポートでは、[!DNL Target]個のパーソナライゼーションモデルによって定義されたさまざまな自動セグメントが、アクティビティのオファーとエクスペリエンスにどのように反応したかを示します。 |
| **[!UICONTROL 重要な属性]** | 異なるアクティビティでは、モデルによるパーソナライゼーションの決定にとって重要な属性も多かれ少なかれ異なります。 このレポートは、モデルに影響を及ぼした上位の属性とそれら属性の相対的重要性を示します。 |

このレポートでは、[!DNL Target]のパーソナライゼーションモデルが、どの訪問者をどのコンテンツに送るかを決定する方法を説明します。 このため、APまたはAT アクティビティで提供されるすべてのトラフィックのサブセグメント（パーソナライゼーションモデルを使用したトラフィック）のみが反映されます。 レポートでは、勝者モデル全体によって提供される制御トラフィックまたはトラフィックは考慮されません。

## 注意点

**[!UICONTROL Personalization インサイト]** レポートを使用する場合は、次の点を考慮してください。

* AP アクティビティとAT アクティビティは、[[!DNL Target Premium] solution](/help/main/c-intro/intro.md#premium)の一部として利用できます。 これらは、[!DNL Target Premium] ライセンスのない [!DNL Target Standard] には付属していません。

* **[!UICONTROL Personalization インサイト]** レポートは、次のように設定されたAPおよびAT アクティビティでのみ使用できます。

  * [!DNL Target]件のレポート > **[!UICONTROL コンバージョン]**

    次に例を示します。

    ![&#x200B; ターゲットレポート > コンバージョン &#x200B;](/help/main/c-reports/assets/conversion.png)

  * [!DNL Analytics] レポート > [!DNL Conversion]

    次に例を示します。

    ![分析レポート > コンバージョン &#x200B;](/help/main/c-reports/assets/analytics-reporting-conversion.png)

  * [!DNL Analytics] レポート > **[!UICONTROL Analytics指標を使用]** > **[!UICONTROL 訪問コンバージョン率を最大化]**

    次に例を示します。

    ![Analytics指標を使用する/訪問コンバージョン率を最大化](/help/main/c-reports/assets/maximize-visit-conversion-rate.png)

* アクティビティがライブになった後で最適化目標が売上高からコンバージョンに変更されたアクティビティもサポートされません。

* **[!UICONTROL Personalization インサイト]** レポートは、**[!UICONTROL レポート指標]** ドロップダウンリストから&#x200B;**[!UICONTROL プライマリ目標]**&#x200B;が選択されている場合にのみ使用できます。

* **[!UICONTROL Personalization インサイト]** レポートは、[&#x200B; デフォルト環境](/help/main/administrating-target/hosts.md)でのみサポートされています。

* **[!UICONTROL Personalization インサイト]** レポートは、**[!UICONTROL ライブ]**&#x200B;状態で、少なくとも15日間アクティブ化されトラフィックを受信したアクティビティに対してのみ生成されます。

## レポートにアクセス {#access-the-reports}

両方のレポートは、アクティビティがアクティブ化されてから15日後に、アクティビティの「**[!UICONTROL レポート]**」タブで利用できます。

1. **[!UICONTROL アクティビティ]**&#x200B;をクリックし、リストから目的の[Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview)または[自動ターゲット &#x200B;](/help/main/c-activities/auto-target/auto-target-to-optimize.md) アクティビティをクリックします。

   アクティビティの長いリストをフィルターするには、[&#x200B; レポートの表示](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)を参照してください。

1. 「**[!UICONTROL レポート]**」をクリックします。

   ![&#x200B; ターゲットレポート > コンバージョン &#x200B;](/help/main/c-reports/assets/personalize_report.png)

1. [Automated Personalizationの概要](/help/main/c-reports/personalization-reports/reports-ap.md)または[自動ターゲットの概要](/help/main/c-reports/personalization-reports/auto-target-summary-report.md) レポートが表示され、アクティビティのパフォーマンスに関する情報が最初の画面アイコンで表示されます。 追加の2つのアイコンは、2つの&#x200B;**[!UICONTROL Personalization インサイト]** レポートを表します。**[!UICONTROL 自動セグメント]** （![自動セグメントレポート &#x200B;](/help/main/assets/icons/AutomatedSegment.svg)）と&#x200B;**[!UICONTROL 重要な属性]** （![重要な属性アイコン &#x200B;](/help/main/assets/icons/ViewList.svg)）。 **[!UICONTROL 自動ターゲット]**&#x200B;には、**[!UICONTROL 概要]** レポートのグラフィック表示に追加のグラフアイコンがあります。

   >[!IMPORTANT]
   >
   >**[!UICONTROL Personalization インサイト]**&#x200B;のレポートは、アクティビティをアクティブ化してから少なくとも15日後まで利用できません。 この初期の期間では、レポートにアクセスしたり、そのアイコンをクリックしたりすることはできません。 15日が経過すると、アクティビティに十分なパーソナライズされたトラフィックがあると仮定して、レポートを使用できます。

   ![&#x200B; ターゲットレポート > コンバージョン &#x200B;](/help/main/c-reports/assets/personalize_report_2.png)

1. アクティビティをアクティブ化してから15日後、表示するレポートのアイコンをクリックします。

1. 目的の日付範囲を選択します。

   **[!UICONTROL 概要]** レポート （パフォーマンスレポート）とは異なり、**[!UICONTROL Personalization インサイト]**&#x200B;は固定日付範囲でのみ使用できます。この日付範囲は、**[!UICONTROL プリセット日付範囲]** ドロップダウンリストからアクセスできます。 これらの固定日付範囲を使用すると、**[!UICONTROL パーソナライゼーションインサイト]**&#x200B;で十分に広い範囲のデータを使用して、アクティビティにおける短期的なパターンからインサイトを得る危険性を減らすことができます。

   日付範囲には、**終了日**&#x200B;と&#x200B;**期間**&#x200B;の2つの設定を選択できます。 **開始日**&#x200B;は、終了日と期間の選択に基づいて自動的に変更されるので、グレー表示されます。

1. レポートデータを確認します。

1. （オプション）「**[!UICONTROL ダウンロード]**」（![&#x200B; ダウンロードアイコン &#x200B;](/help/main/assets/icons/Download.svg)）アイコンをクリックして、[Excelやその他のツールでの分析用に、CSV形式](/help/main/c-reports/c-report-settings/report-settings.md#report-toolbar)でレポートをダウンロードします。

   UIのレポートには選択情報が含まれ、CSVのダウンロードには追加情報が含まれます。 各報告書の詳細は別紙に掲載しています。

## [!UICONTROL Personalization インサイト &#x200B;]の属性を解釈 {#section_B5C45E723EC941BDA2A7A642EEB30E4D}

APまたはAT モデルで使用される&#x200B;**[!UICONTROL Personalization インサイト]** レポートで表される属性には、次の2種類があります。

* **Target:** [!DNL Target]によって自動的に収集された属性は、基本データセットを使用して、**[!UICONTROL Personalization インサイト]**&#x200B;に反映されるAPおよびAT アクティビティでパーソナライゼーションアルゴリズムを構築します。 データ型、属性の例、および&#x200B;**[!UICONTROL Personalization Insights]**&#x200B;の命名規則については、[Target Personalization Algorithms](/help/main/c-activities/t-automated-personalization/ap-data.md)のデータ収集を参照してください。 これらの属性は考慮されますが、個々のアクティビティのモデルでは、最終的なモデルでそれらのすべてを使用するわけではありません。
* **Targetに渡された属性：** 「[Target Personalization アルゴリズムのデータのアップロード &#x200B;](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)」を参照してください。

[!DNL Target]には、APおよびAT アクティビティでパーソナライゼーション アルゴリズムを構築するために使用される基本データセットを強化するために、追加のデータを渡すための多くの方法が用意されています。

| データタイプ | 説明 | データタイプの命名規則 |
|--- |--- |--- |
| プロファイル属性（プロファイルスクリプト、プロファイル更新 API、ページ内プロファイル属性など） | [!DNL Target] ユーザープロファイルに含めることにした情報。<br>この情報は、プロファイルスクリプトや、プロファイル更新 API を使用してアップロードされた情報、「profile」という接頭辞が付いた in-mbox プロファイルパラメーターから取得できます。 | `Custom - Profile - [parameter name]` |
| ページパラメーター（「mbox パラメーター」とも呼ばれます） | ページコードを介して直接渡される名前と値のペアで、今後の使用のために訪問者のプロファイルに保管されることはありません。 | `Custom - Mbox Parameter - [parameter name]` |
| 顧客属性 | 顧客属性を利用すると、FTP を介して訪問者のプロファイルデータを Experience Cloud にアップロードできます。 アップロードしたら、[!DNL Adobe Analytics]と[!DNL Adobe Target]のデータを使用できます。 | `Custom - Customer Attributes - [parameter name]` |
| 共有オーディエンス （[!DNL Adobe Audience Manager]または[!DNL Adobe Analytics]） | [!DNL Adobe Audience Manager]または[!DNL Adobe Analytics]を通じて作成され、[!DNL Target]さんと共有されたオーディエンス。 | `Custom - Experience Cloud Segment - [segment name]` |
| 共有オーディエンス （[!DNL Adobe Experience Platform]/[!DNL Real-time CDP]） | [!DNL Adobe Experience Platform]/[!DNL Real-time CDP]を通じて作成され、宛先経由で[!DNL Target]と共有されたオーディエンス。 | `Custom - Adobe Experience Platform Segment - [segment name]` |
| 共有属性（[!DNL Adobe Experience Platform]/[!DNL Real-time CDP]） | [!DNL Adobe Experience Platform]/[!DNL Real-time CDP]を通じて作成され、宛先経由で[!DNL Target]と共有された属性。 この機能は現在Betaにあります。 | `Custom - Adobe Experience Platform Attribute - [attribute name]` |
| アクティビティ内レポートのオーディエンス/セグメント | 「目標と指標」の設定時に、APまたはAT アクティビティで定義されたオーディエンス。 | `Custom - Reporting Segment - [segment name]` |

## よくある質問

次の質問は、**[!UICONTROL Personalization インサイト]**&#x200B;の両方のレポートに当てはまります。

+++ Personalization インサイトレポートがまだアクティビティで使用できないのはなぜですか？

**[!UICONTROL Personalization インサイト]** レポートがまだアクティビティで利用できない理由がいくつかあります。

* アクティビティをアクティブ化してから15日未満が経過しています。
* 指定した期間中、アクティビティに十分なトラフィックがありませんでした。 15日が経過すると、パーソナライゼーションモデルを構築するのに十分なパーソナライズされたトラフィック [&#128279;](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB)がアクティビティ内に存在する場合は、レポートを使用できます。
* お客様のアクティビティに売上高最適化目標があります。 現時点では、**[!UICONTROL パーソナライゼーションインサイト]**&#x200B;は、コンバージョン最適化目標のアクティビティにのみ使用できます。 Adobeは、今後のリリースで収益最適化の目標アクティビティのサポートを追加する予定です。

+++

+++ 属性とは？

属性とは、パーソナライゼーションアルゴリズムがトラフィックのパーソナライズ方法を学習するために使用する、訪問者または訪問者の特定の訪問に関する情報です。 例えば、属性には、ブラウザーの種類、場所、または訪問の時刻を指定できます。

[!DNL Target] でパーソナライゼーションモデルで使用される属性について詳しくは、[Target のパーソナライゼーションアルゴリズムのデータ収集](/help/main/c-activities/t-automated-personalization/ap-data.md)を参照してください。 パーソナライゼーションモデルで使用するために新しい属性を[!DNL Target]にアップロードする方法について詳しくは、[Targetにデータを取り込む方法](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=ja){target=_blank}を参照してください。

+++

+++ レポートの情報は、CSVのダウンロードと同じですか？

いいえ、UI レポートには、限定された情報のみ含まれています。 CSV ダウンロードには、追加の詳細情報が含まれています。 **[!UICONTROL 自動セグメント]** レポートのダウンロードには、UIに含まれる上位セグメントを超える追加の自動セグメントと、それらのセグメントがオファーまたはエクスペリエンスに対してどのように実行されたかなどが含まれます。 **[!UICONTROL 重要な属性]** レポートのダウンロードには、訪問者属性の上位100個とその相対的な重要度が含まれていますが、UIには訪問者属性の上位10個のみが含まれています。

+++

+++ カスタム日付範囲のPersonalization インサイトを表示できますか？

いいえ。 **[!UICONTROL Personalization インサイト]** レポート（**[!UICONTROL 自動セグメント]**&#x200B;と&#x200B;**[!UICONTROL 重要な属性]**）は、固定日付範囲でのみ使用できます。 これらの固定日付範囲を使用すると、**[!UICONTROL パーソナライゼーションインサイト]**&#x200B;で十分に広い範囲のデータを使用して、アクティビティにおける短期的なパターンからインサイトを得る危険性を減らすことができます。 これらの期間は、任意の終了日（アクティビティ内に期間を満たす十分なデータがある場合）に選択できます。

+++

+++ Personalization Insightsはどのように作成されますか？

**[!UICONTROL パーソナライゼーションインサイト]**&#x200B;は、MAGIX（Model Agnostic Globally Interpretable Explanations）と呼ばれる、アドビの特許出願中の手法を使用して作成されます。 MAGIXについて詳しくは、[arXiv.org web サイト &#x200B;](https://arxiv.org/abs/1706.07160)に掲載されているAdobeのリサーチチームが公開した論文をご覧ください。

+++

+++ 特定の自動セグメントのコンバージョン率が低いオファーやエクスペリエンスが、より多くのトラフィックを受け取るのはなぜですか？

自動化されたセグメント内で、コンバージョン率の低いオファーやエクスペリエンスへのアクセスが多くなる可能性がある理由はいくつかあります。

* 特定の自動セグメントのオファーや体験の一部またはすべてを表示する少数のビュー。
* 特定のオファーやエクスペリエンスでモデルを作成しない、ボリュームの小さいアクティビティ。
* 一部のオファーやエクスペリエンスに対して、モデルを構築する時間を短縮した、小規模なアクティビティ。 例えば、22日目に追加のモデルが構築され、10日目から24日目のデータを調べるとします。
* 特定のオファーのターゲティングルールにより、訪問者がどのオファーやエクスペリエンスを確認できるかを制限。
* インサイトレポートに信頼区間がない。 ただし、コンバージョン率が十分に近い場合は、ポイント数が多くなるようにモデルがトラフィックにサービスを提供する場合がありますが、統計的に異なる数値ではありません。

各個人は、総プロファイルに基づいて提供されます。 ただし、**[!UICONTROL Personalization インサイト]** レポートでは、この動作を一般化して、人間が理解しやすくしています。 その結果、セグメントは相互に排他的ではなく、同じ人物が複数のセグメントに表示される可能性があるため、個々のセグメントがこのタイプの行動を表示する可能性があります。

+++

+++ Personalization Insightsの情報はどのように使用できますか？

* ターゲットとする新しいオーディエンスを見つける：特定の自動化されたセグメントのパフォーマンスが高い場合は、そのセグメントを他のレポートで再利用できるように、オーディエンスを作成することを検討してください。
* 自社のどのような体験に対して、どのような訪問者が反応するのかを検証しましょう。
* Insightから、どのような訪問者に効果的なコンテンツか、どのオファーがどの訪問者に影響を与えたのかを把握できます。
* パフォーマンスの悪いコンテンツを特定します。
* モデルの学習に最も重要であった属性を把握します。
* パーソナライゼーションモデルで使用される属性と、それらの重要度を確認します。
* [!DNL Target]に渡すことができる追加のデータポイントの機会を特定して、パーソナライゼーションをさらに強化します。

+++

+++ Automated Personalization（AP）および自動ターゲットモデルのデータはどのくらいの期間保持されますか？

**[!UICONTROL Automated Personalization]** （AP）および&#x200B;**[!UICONTROL 自動ターゲット]** モデルは、アクティビティのユーザー行動（ユーザープロファイル、インプレッションイベント、コンバージョンイベント）の過去45日間にトレーニングされます。

AP モデルとAT モデルは、ユーザーの行動、トレーニング レコード、モデル決定データを90日間保持し、**[!UICONTROL インサイト]** レポートを作成します。 90日が経過すると、トレーニング記録とモデル決定は破棄されます。 APおよびAT モデルでは、レポート用に集計されたエクスペリエンスとオファーレベルのインプレッションおよびコンバージョンデータも2年間保持します。 このデータは集計レベルのデータのみであり、個人レベルのプロファイルデータは含まれていません。

+++

## トレーニングビデオ：Personalization インサイトレポートの使用![&#x200B; チュートリアルバッジ &#x200B;](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/328271?captions=jpn)

詳しくは、[Adobe TargetでのPersonalization インサイトレポートの使用](https://helpx.adobe.com/target/kt/using/personalization-insights-report-feature-video-use.html)を参照してください。

## Adobeのブログ

* パート 1: [AI主導のPersonalizationの魔法を解き放つ](https://theblog.adobe.com/taking-mystery-magic-ai-driven-personalization-part-1/)
* パート 2: [Adobe TargetのPersonalization向けAIのカーテンの裏を覗く](https://theblog.adobe.com/a-peek-behind-the-curtain-of-ai-for-personalization-in-adobe-target/)
* パート 3: [MAGIX — AI ドリブン型Personalizationのブラックボックス問題の解決策](https://theblog.adobe.com/magix-the-solution-to-the-black-box-issue-of-ai-driven-personalization/)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-personalization-insights-reports.md}}
