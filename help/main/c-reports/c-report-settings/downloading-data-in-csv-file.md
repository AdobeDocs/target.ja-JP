---
keywords: レポート、ダウンロードレポート、csv、success metrics、注文の詳細
description: Adobe [!DNL Target] アクティビティからCVS形式でデータをダウンロードして、Excel、Access、またはその他のデータ分析プログラムにすばやく読み込む方法について説明します。
title: CSV ファイルにレポートデータをダウンロードするにはどうすればよいですか？
feature: Reports
role: User
level: Intermediate
exl-id: b4387184-8730-4367-8bc3-52d8fbe2583e
TQID: 'https://experienceleague.adobe.com/-1FEosKnw-h8hRoK-VTO9VZsi5vIghnMnZp-fUUXo2U'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 16%
---
# CSV ファイルのデータのダウンロード {#download-csv}

>[!BEGINSHADEBOX]

**このページで：** CSV形式でレポートデータをダウンロードする方法、書き出された各レポートに含まれる内容、および適用される制限について説明します。

>[!ENDSHADEBOX]

.csv形式のレポートデータをダウンロードすると、[!DNL Excel]、[!DNL Access]またはその他のデータ分析プログラムにすばやくインポートできます。

## ベストプラクティス

* `orderTotal` パラメーターを渡して注文を記録します。
* `ProductPurchasedId` mbox パラメーターを通じて渡された値は、**[!UICONTROL 注文の詳細]** レポートに一覧表示されます。
* 重複する注文が自動的に無視されるように、`orderID`と`orderTotal`を含めます。

## 注意事項 {#section_49B9590904A645B18E694B4EFFFC1DEF}

次の注意事項は、**[!UICONTROL ダウンロード]** オプションに適用されます。

| 注意事項 | 詳細 |
|--- |--- |
| ダウンロード可能なレポート | **[!UICONTROL A/B テスト]**、**[!UICONTROL Automated Personalization]**、**[!UICONTROL エクスペリエンスのターゲット設定]**&#x200B;および&#x200B;**[!UICONTROL 多変量]** アクティビティの両方のレポートをダウンロードできます。 **[!UICONTROL Recommendations]** アクティビティの&#x200B;**[!UICONTROL 成功指標]** レポートをダウンロードできません。 |
| データのないエクスペリエンス | 関連データのないエクスペリエンスは、ダウンロードしたレポートに記録されません。 |
| オーディエンス | [!DNL Target] レポート UIで適用されたオーディエンスは、ダウンロードしたレポートに引き継ぎません。 |
| 複数指標 | アクティビティユーザーが.複数の指標を使用している場合、csv ファイル形式でダウンロード用に生成されたレポートに一貫性がありません。 ダウンロード可能なレポートは、レポート設定のみに基づいて生成され、使用される他の指標と同じ値を考慮します。 信頼できる唯一の情報源は、常に[!DNL Target] UIに表示されるレポートです。 |

## レポートを読む

2つのレポートをダウンロードできます。 Selectは、実行する分析と一致するものです。

1. 「**[!UICONTROL アクティビティ]**」をクリックしてから、希望するアクティビティをリストからクリックします。 アクティビティの長いリストをフィルターするには、[&#x200B; レポートの表示](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)を参照してください。
1. 「**[!UICONTROL レポート]**」タブをクリックします。
1. **[!UICONTROL ダウンロード]** （![&#x200B; ダウンロードアイコン &#x200B;](/help/main/assets/icons/Download.svg)）アイコンをクリックし、[!DNL Excel]およびその他のツールで分析するためにダウンロードするレポートタイプを選択します。

   * [**[!UICONTROL レポートを CSV に書き出す]**](#section_38BD9743EB254453B5F4A0A6F2720CD3)
   * [**[!UICONTROL 注文の詳細を CSV に書き出す]**](#section_96B3F578F91F4CA3AFE38BACA2A0F11E)

   ![&#x200B; ダウンロードメニュー](assets/download.png)

## [!UICONTROL レポートを CSV に書き出す] {#section_38BD9743EB254453B5F4A0A6F2720CD3}

**[!UICONTROL 成功指標]** レポートには、成功指標に関する情報と、[!DNL Target] UIでは使用できない次の指標が表示されます。

* コンバージョンまでの平均時間（時間単位）：平均的な訪問者がコンバージョンポイントに到達するまでの所要時間を示します。
* オフラインの統計的な信頼度の計算の収益の合計（正方形）。

データはアクティビティの最後まで保存されます。

>[!NOTE]
>
>CSV レポートには生データのみが含まれます。 訪問者あたりの売上高、上昇率、A/B テストに使用された信頼性などの計算指標は含まれていません。 これらの指標を計算するには、[!DNL Target] [信頼性の計算ツール &#x200B;](/help/main/assets/complete_confidence_calculator.xlsx) Excel ファイルをダウンロードしてアクティビティの値を入力するか、A/Bn テスト [&#128279;](/help/main/c-reports/statistical-methodology/statistical-calculations.md)で統計計算を確認します。

## [!UICONTROL 注文の詳細を CSV に書き出す] {#section_96B3F578F91F4CA3AFE38BACA2A0F11E}

**[!UICONTROL 注文詳細]** レポートには、注文に関する情報が表示されます。 注文がある場合にのみ機能します。 次の表は、その中に含まれる情報を示しています。

| 情報 | 詳細 |
|--- |--- |
| 注文日時 | 注文が行われた日時。 |
| 注文金額 | 「発注」 mboxを挿入した場合に使用できます。 |
| 注文フラグ | 重複した注文または極端な注文を示します。 注文が極値としてフラグ付けされるタイミングを決定するルールについては、[極値の除外](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values)を参照してください。 |
| 製品 ID | 製品IDの長さの合計（コンマで連結）は、255文字を超えてはなりません。 それ以外の場合、IDがレポートに正しく表示されません。 例えば、注文にIDが「aa, bb」の商品がある場合、全長は「aa, bb」 = 5です。 |
| エクスペリエンス | **[!UICONTROL A/B テスト]**、**[!UICONTROL エクスペリエンスのターゲット設定]** （XT）、**[!UICONTROL 多変量テスト]** （MVT）アクティビティの&#x200B;**[!UICONTROL 注文詳細]** レポートでは、**[!UICONTROL エクスペリエンス]**&#x200B;列にエクスペリエンス `localId`が含まれています。 これは、オファートークン `$campaign.recipe.id` からの出力値です。<br>**[!UICONTROL Automated Personalization &#x200B;]**（AP） アクティビティには&#x200B;**[!UICONTROL &#x200B; Experience &#x200B;]**&#x200B;列がありません。**[!UICONTROL &#x200B; アルゴリズム名&#x200B;]**&#x200B;列は、[!DNL Target]の他の場所で示されているように、「コントロール」と「ターゲット設定」の用語に置き換えられました。<br>**[!UICONTROL Recommendations]** アクティビティは影響を受けませんでした。 |

>[!NOTE]
>
>* 注文レポートのデータには、デフォルト環境（ホストグループ）の 4 週間分のデータと、デフォルト以外のすべての環境の 2 週間分のデータが含まれます。
>* **[!UICONTROL 増分カウントに設定され、ユーザーをアクティビティ]**&#x200B;に保持する収益指標は、同じ訪問者が行った最初の注文の詳細のみを記録します。 その後のすべての注文は、コンバージョン数を増やしますが、RPV、AOV、またはSalesに収益を追加することはなく、**[!UICONTROL 注文詳細]** レポートには含まれません。


{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-downloading-data-in-csv-file.md}}
