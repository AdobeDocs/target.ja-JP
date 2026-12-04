---
keywords: ターゲティング、オーディエンス、レポート、成功指標
description: レポートオーディエンスのユーザーを選定する成功指標を[!DNL Adobe Target]で選択する方法について説明します。
title: 成功指標にレポートオーディエンスを適用できますか？
feature: Success Metrics
role: User
level: Intermediate
exl-id: 6b2f6669-6178-4da4-850d-8b1ce796a50d
TQID: 'https://experienceleague.adobe.com/n3iyCzlY5oDOrCEqvo6nO51PvknlySPCMasQZ0JfIEM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '407'
ht-degree: 43%
---
# 成功指標へのレポート用オーディエンスの適用

[!DNL Adobe Target]のレポートオーディエンスのユーザーを選定する成功指標を選択します。

すべてのアクティビティについて、「**[!UICONTROL 適用先]**」ドロップダウンリストを使用して、オーディエンスを成功指標に適用できます。これにより、指標に達した後および後続のアクションについてのレポート値を表示できます。

![success_metric image](assets/success_metric.png)

例えば、ホームページから入ってコンバージョンページに到達するすべての訪問者に対するアクティビティを作成したとします。さらに、コンバージョンの前に $50 を超える商品をカートに追加した訪問者をドリルダウンするとします。

「**[!UICONTROL 適用日時]**」ドロップダウンリストには、次の3つのカテゴリが表示される場合があります。

* アクティビティへの訪問者
* アクティビティの特定のステップに到達した訪問者のみ
* コンバージョンに到達した訪問者のみ

別の言い方をすると、アクティビティのエントリページの mbox、アクティビティの途中にあるポイントを定義する mbox、アクティビティの最後のコンバージョン mbox のどれに訪問者が到達している必要があるかを指定できます。

>[!NOTE]
>
>[成功指標](/help/main/c-activities/r-success-metrics/success-metrics.md#overview)は、アクティビティに設定した場合にのみ使用できます。 成功指標を定義していない場合、ドロップダウンリストに&#x200B;**[!UICONTROL キャンペーンエントリ]**&#x200B;と&#x200B;**[!UICONTROL コンバージョン]**&#x200B;の2つのオプションのみが表示されます。


## 注意点

レポート用オーディエンスを成功指標に適用するときは、次の情報を考慮します。

* オーディエンスが適用された指標から始まる成功指標のみが、オーディエンスによってセグメント化されたレポートデータを表示します
* オーディエンスが適用される前の成功指標は、オーディエンスによってセグメント化されず、すべての訪問者データが表示されます
* 指標は、アクティビティ定義の順序に基づいて考慮され、**[!UICONTROL プライマリ目標]**&#x200B;が最後になります。

## レポートでのセグメント化の表示

レポートでセグメント化を表示するには、アクティビティのレポートの&#x200B;**[!UICONTROL オーディエンス]** ドロップダウンリストから目的のオーディエンスを選択します。

![reporting_audience_dropdown image](assets/reporting_audience_dropdown.png)

## 例

成功指標1、成功指標2、成功指標3およびプライマリ目標を持つアクティビティを検討します。

「エントリ」に設定されたレポートオーディエンス 1と、成功指標2に設定されたレポートオーディエンス 2があるとします。 オーディエンスは、次のようにレポートデータをフィルタリングします。

|  | 訪問者数 | 成功指標1 | 成功指標2 | 成功指標3 | プライマリ目標 |
| --- | --- | --- | --- | --- | --- |
| Audience1 | 適用済み | 適用済み | 適用済み | 適用済み | 適用済み |
| Audience2 | 未適用 | 未適用 | 適用済み | 適用済み | 適用済み |

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-apply-reporting-audience-success-metric.md}}
