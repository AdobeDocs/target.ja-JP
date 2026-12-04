---
keywords: レポート；自動ターゲット；自動ターゲット；AT；レポート
description: Adobe Targetの自動ターゲティング概要レポートの解釈方法について説明します。 このレポートから自動セグメントと重要属性レポートに切り替えることができます。
title: 自動ターゲットサマリーレポートの使用方法
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ja#premium newtab=true" tooltip="Target Premium に含まれる機能を確認してください。"
feature: Reports
role: User
level: Intermediate
exl-id: 098fcc0e-8e17-4898-ab2f-ec74472562ff
TQID: 'https://experienceleague.adobe.com/de9ST0undYRSL-BMmwEhvbU7PsfHgYieNAWY-qsQ-Z8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '699'
ht-degree: 9%
---
# [!UICONTROL 自動ターゲット概要レポート] {#auto-target-summary-report}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、パーソナライズされたエクスペリエンスとランダムに提供されたエクスペリエンスのパフォーマンスを比較する&#x200B;**[!UICONTROL 自動ターゲット概要]** レポートの表示および解釈の方法について説明します。

>[!ENDSHADEBOX]

**[!UICONTROL 自動ターゲット概要]** レポートは、**[!UICONTROL 自動ターゲット]** アクティビティのパーソナライゼーションアルゴリズムが、ランダムに提供されたエクスペリエンスと比較してどのように機能するかを示します。 [!DNL Adobe Target]のアクティビティの結果を評価するのに役立ちます。

>[!NOTE]
>
>**[!UICONTROL 自動ターゲット]**&#x200B;は、この [!DNL Target Premium] ソリューションの一部として使用できます。 [Target Premium ライセンス &#x200B;](/help/main/c-intro/intro.md#premium)を持たない[!DNL Target Standard]には含まれていません。

## レポートを表示

レポートは、アクティビティの「**[!UICONTROL レポート]**」タブから利用できます。

1. **[!UICONTROL アクティビティ]** ページで、目的の&#x200B;**[!UICONTROL 自動ターゲット]** アクティビティをクリックします。 アクティビティの長いリストをフィルターするには、[&#x200B; レポートの表示](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)を参照してください。
1. 「**[!UICONTROL レポート]**」タブをクリックし、表示するビューのアイコンをクリックします。

   | アイコン | レポート |
   |--- |--- |
   | **[!UICONTROL テーブルビュー]** （![&#x200B; テーブルビューアイコン &#x200B;](/help/main/assets/icons/Table.svg)） | レポートを表として表示します。 [&#x200B; テーブルビュー](#table-view)を参照してください。 |
   | **[!UICONTROL グラフ表示]** （![&#x200B; グラフ表示アイコン &#x200B;](/help/main/assets/icons/GraphTrend.svg)） | レポートをグラフとして表示。 [&#x200B; グラフ表示](#graph-view)を参照してください。 |
   | **[!UICONTROL セグメントの自動化]** （![&#x200B; セグメントの自動化レポート &#x200B;](/help/main/assets/icons/AutomatedSegment.svg)） | [**[!UICONTROL 自動セグメント &#x200B;]**&#x200B;レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)。 |
   | **[!UICONTROL 重要な属性]** （![重要な属性アイコン &#x200B;](/help/main/assets/icons/ViewList.svg)） | [**[!UICONTROL 重要属性&#x200B;]**&#x200B;レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)。 |

## テーブル表示 {#table-view}

次の節では、**[!UICONTROL 自動ターゲット]** レポートの&#x200B;**[!UICONTROL テーブルビュー]**&#x200B;を解釈するためのヒントと考慮事項について説明します。

### テーブルの行と列

テーブルの行は、アクティビティのパフォーマンスを把握するのに役立ちます。

* 上の2つの行は、コントロールに割り当てられた訪問者（ランダムに提供されたエクスペリエンス）とパーソナライゼーションアルゴリズムに割り当てられた訪問者の間のA/B テストの結果を示しています。 この情報は、パーソナライゼーションアルゴリズムが、ランダムに提供されたコントロールと比較してどのように実行されたかを測定します。
* その他の行には、エクスペリエンス単位の結果が表示されます。 各体験について、ランダムに提供されたコントロールとしての体験が示された訪問者の平均応答と、パーソナライゼーションアルゴリズムによって体験が示された訪問者の平均応答を比較します。

表の列には、訪問数、コンバージョン率、平均上昇率と信頼性レベル、および信頼性が表示されます。 詳しくは、[A/B テストでの統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)を参照してください。

### モデルアイコン

エクスペリエンスの横にある緑色のチェックアイコンは、そのエクスペリエンスに対してパーソナライズされたマシンラーニングモデルが生成されていることを示しています。 時計のアイコンは、モデルの構築に十分なトラフィックが提供されていないことを示します。

モデルはエクスペリエンスごとに構築されるため、一部のエクスペリエンスでは緑色のチェックを表示し、その他のエクスペリエンスでは時計のアイコンを表示できます。 この場合、すべてのエクスペリエンスのモデルの構築を高速化するために、未構築のモデルを含むエクスペリエンスに追加トラフィックが送信されます。 パーソナライゼーションを開始するには、少なくとも2つのエクスペリエンスにモデル（グリーンチェック）が構築されている必要があります。

### リフトを解釈する

* エクスペリエンス Aとエクスペリエンス Bのコンバージョン率を比較することは、**[!UICONTROL 自動ターゲット]**&#x200B;では正しい比較ではありません。 問題は、エクスペリエンス Aがインテリジェントな方法で提供された場合に、ランダムな方法で提供された場合（つまり、コントロールに対して）よりも優れたパフォーマンスを発揮するかどうかです。 パーソナライゼーションアルゴリズムは、個々のエクスペリエンスではなくアクティビティ全体にわたって成功指標を最適化しようとするため、個々のエクスペリエンスの上昇率を解釈する際には注意が必要です。
* 最も高い上昇率を示すエクスペリエンスは、母集団内で最も高い差別化要因を持つと考えることができます。 つまり、アルゴリズムにより、特定の体験を最も好むセグメントが見つかったのです。

## グラフ表示 {#graph-view}

グラフの2つのドロップダウンリストを使用して、目的の指標、カウント方法などを選択します。 詳細については、[&#x200B; レポート設定の基本を学ぶ](/help/main/c-reports/c-report-settings/report-settings.md)を参照してください。

## パーソナライゼーションインサイトレポート

**[!UICONTROL 自動セグメント]**&#x200B;と&#x200B;**[!UICONTROL 重要な属性]** アイコンは、2つの&#x200B;**[!UICONTROL Personalization インサイト]** レポートを開きます。 **[!UICONTROL 自動セグメント]** レポートは、[!DNL Target]のパーソナライゼーションモデルで定義された自動セグメントが、アクティビティ内のオファーとエクスペリエンスにどのように反応したかを示します。 **[!UICONTROL 重要な属性]** レポートには、モデルに影響を与えた上位の属性とその相対的な重要度が表示されます。 詳しくは、[Personalization インサイトレポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md)を参照してください。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-auto-target-summary-report.md}}
