---
keywords: ターゲティング;AP レポート;Automated Personalizationレポート;自動ターゲット;自動的なターゲット;自動ターゲットレポート;自動的なターゲットのレポート;パーソナライゼーション;インサイト;FAQ;よくある質問;重要な属性
description: パーソナライゼーションモデルに影響を与えた上位の属性とその相対的な重要度を示す[!UICONTROL 重要な属性] レポートの使用方法について説明します。
title: 重要な属性レポートとは何ですか？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ja#premium newtab=true" tooltip="Target Premium に含まれる機能を確認してください。"
feature: Reports
role: User
level: Intermediate
exl-id: c1069ca7-e221-4865-a82e-6cff5b4c0055
TQID: 'https://experienceleague.adobe.com/4G8mYap2O5RW5wr9YvXEaHm2k-oNQVVCHyKv4ltaNHo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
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
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '659'
ht-degree: 11%
---
# [!UICONTROL 重要な属性] レポート {#important-attributes-report}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、APまたはAT アクティビティのパーソナライゼーションモデルに最も影響を与えた属性を示す&#x200B;**[!UICONTROL 重要な属性]** レポートにアクセスして解釈する方法を説明します。

>[!ENDSHADEBOX]

**[!UICONTROL 重要属性]** レポートは、**[!UICONTROL Personalization]** （AP）および&#x200B;**[!UICONTROL 自動ターゲット]** （AT）アクティビティのユーザーが利用できる2つの&#x200B;**[!UICONTROL Automated Personalization インサイト]** レポートの1つです。 様々なアクティビティにおいて、モデルがパーソナライズする方法において、多かれ少なかれ重要なのは属性です。このレポートでは、モデルに影響を与えた上位の属性と、その相対的な重要性を示しています。

レポートを表示するためにアクティビティが満たす必要がある要件については、[考慮事項](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations)を参照してください。

## レポートを読む {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

レポートにアクセスするには、[&#x200B; レポートにアクセス &#x200B;](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports)の手順に従い、**[!UICONTROL 重要な属性]** （![重要な属性アイコン &#x200B;](/help/main/assets/icons/ViewList.svg)）アイコンをクリックします。 このレポートは、アクティビティをアクティブ化してから少なくとも15日後まで利用できません。

![重要な属性アイコン &#x200B;](../assets/attributes_report.png)

使用可能な日付範囲は、15日、30日、60日です。 レポートをCSV形式でダウンロードすると、ダウンロードには上位100個の属性の完全なリストが含まれますが、UIのレポートには上位10個のみが含まれます。 探している属性がレポートに含まれていない場合、その属性がアクティビティに影響を与えなかったわけではありません。 属性が上位100個の属性のリストを作成しなかったことのみを意味します。

## レポートの解釈

レポートの要素と解釈方法について、次の表で説明します。

| 要素 | 詳細 |
|--- |--- |
| 棒グラフ | 画面の上部にある多色の棒グラフを使用すると、相対的な重要度スコアを視覚化できます。 各カラーは、テーブル内のそれぞれの属性の横にあるドットにマップされます。 棒グラフの特定の色にカーソルを合わせると、その色が表す属性を確認できます。 上位100属性の重要度スコアは、合計で100%になります。 [!DNL Target] パーソナライゼーションモデルで使用できる属性の追加方法について詳しくは、[Target Personalization アルゴリズムのデータのアップロード &#x200B;](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)を参照してください。 |
| モデル属性ランキンググラフ | **モデル属性ランキング**&#x200B;のグラフには、[!DNL Target] パーソナライゼーションモデルが各訪問者に表示するコンテンツを決定した方法で最も重要だった上位10個の属性が含まれています。 重要度スコアは、特定の属性が、上位100個の属性に対して、このアクティビティのパーソナライゼーションモデルにどの程度重要であったかを示します。 |

## よくある質問 {#section_740910A52FA646B4AC9452F98C2F5719}

次の質問は、**[!UICONTROL 重要な属性]** レポートに適用されます。 **[!UICONTROL Personalization インサイト]**&#x200B;の両方のレポートに適用される質問については、[よくある質問](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions)を参照してください。

+++ 「重要属性」レポートの属性重要性スコアは何ですか。

レポートの&#x200B;**属性重要度ランキング**&#x200B;部分の重要性スコアは、アルゴリズムが特定したセグメントにすべての訪問者を分割する方法を決定した際に、最も重要と見なした変数を示します。 モデルで使用される上位100個の属性のそれぞれにパーセンテーションスコアが割り当てられます。

+++

+++ モデルでトレーニングに使用しない属性を削除できますか？

はい。 **[!UICONTROL モデル API]**&#x200B;は、**[!UICONTROL Automated Personalization]** （AP）および&#x200B;**[!UICONTROL 自動ターゲット]** （AT）アクティビティのマシンラーニングモデルで使用される属性（機能とも呼ばれる）のリストを表示および管理できます。 1つ以上の属性をモデルで使用されないようにするには、Models APIを使用して、これらの属性をモデルブロックリストに追加します。

詳細については、[&#x200B; モデル APIの概要](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api.html?lang=ja){target=_blank}を参照してください。 APIを使用して属性をブロックするには、[&#x200B; モデル API](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api-overview.html?lang=ja){target=_blank}を参照してください。

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-important-attributes-report.md}}
