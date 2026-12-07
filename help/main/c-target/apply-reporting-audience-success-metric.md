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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 6%
---
# 成功指標へのレポート用オーディエンスの適用 {#apply-reporting-audience}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;成功指標にレポートオーディエンスを適用する方法を説明します。これにより、アクティビティの選択したポイント以降のオーディエンスのデータがレポートに表示されます。

>[!ENDSHADEBOX]

すべてのアクティビティに対して、**[!UICONTROL 適用されたAt]** ドロップダウンリストは、成功指標にオーディエンスを適用します。これにより、指標に到達した後や、その後のアクションでレポート番号を表示できます。 例えば、アクティビティは、ホームページから入力してコンバージョンページに到達したすべての訪問者をターゲットにします。 コンバージョンに至るまでに50 ドル以上をカートに追加した訪問者を掘り下げるには、その時点でリーチした成功指標にオーディエンスを適用します。

![success_metric image](assets/success_metric.png)

## オーディエンスの適用先の選択 {#applied-at}

「**[!UICONTROL 適用日時]**」ドロップダウンリストには、3つのカテゴリが表示される場合があります。 各カテゴリは、訪問者が到達している必要があるmboxに対応します。

| カテゴリ | 訪問者は次の場所に到達しなければなりません： |
| --- | --- |
| アクティビティへの訪問者 | アクティビティのエントリページ上のmbox |
| アクティビティの特定のステップに到達した訪問者のみ | アクティビティの中央のポイントを定義するmbox |
| コンバージョンに到達した訪問者のみ | アクティビティの最後のコンバージョン mbox |

>[!NOTE]
>
>[成功指標](/help/main/c-activities/r-success-metrics/success-metrics.md#overview)は、アクティビティ用に設定されている場合にのみ使用できます。 成功指標が定義されていない場合、ドロップダウンリストには2つのオプションのみが表示されます：**[!UICONTROL キャンペーンエントリ]**&#x200B;と&#x200B;**[!UICONTROL コンバージョン]**。

## オーディエンスがデータをフィルタリングする方法 {#how-it-filters}

指標は、アクティビティ定義の順序で考慮され、**[!UICONTROL プライマリ目標]**&#x200B;が最後になります。 オーディエンスが適用された指標から始まる成功指標のみが、オーディエンスによってセグメント化されたレポートデータを表示します。 以前の成功指標は、オーディエンスによってセグメント化されておらず、すべての訪問者データが表示されます。

たとえば、成功指標1、成功指標2、成功指標3およびプライマリ目標を持つアクティビティを考えてみましょう。 レポート対象オーディエンス 1は「エントリ」に設定され、レポート対象オーディエンス 2は成功指標2に設定されます。 オーディエンスは、次のようにレポートデータをフィルタリングします。

|  | 訪問者数 | 成功指標1 | 成功指標2 | 成功指標3 | プライマリ目標 |
|---|---|---|---|---|---|
| Audience1 | 適用済み | 適用済み | 適用済み | 適用済み | 適用済み |
| Audience2 | 未適用 | 未適用 | 適用済み | 適用済み | 適用済み |

## レポートでのセグメント化の表示 {#view-segmentation}

レポートでセグメント化を表示するには、アクティビティのレポートの「**[!UICONTROL オーディエンス]**」ドロップダウンリストから目的のオーディエンスを選択します。

![reporting_audience_dropdown image](assets/reporting_audience_dropdown.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-apply-reporting-audience-success-metric.md}}
