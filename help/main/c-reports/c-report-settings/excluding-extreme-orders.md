---
keywords: Target、レポート、レポート設定、極端な注文、極端な値
description: Adobe [!DNL Target]のレポートに影響を与える際に極端な値を除外する方法を説明します。これにより、いくつかの異常な注文がアクティビティの結果に影響を与えることはありません。
title: レポートで極端な値を除外するにはどうすればよいですか？
feature: Reports
role: User
level: Intermediate
exl-id: fd2d0c18-62c0-41e0-800c-b2ae123f0e74
TQID: 'https://experienceleague.adobe.com/yQtG4u-sLVJ66PezWW9ZgmY8ZuK177m-hLdQq-zlmfI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '376'
ht-degree: 3%
---
# 極端な値の除外 {#exclude-extreme-values}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Target]件のレポートで極端な注文値がどのようにフラグ付けされているか、およびレポートデータからそれらを除外する方法について説明します。

>[!ENDSHADEBOX]

極端な値を除外すると、一部の通常と異なる注文が[!DNL Adobe Target] レポートのアクティビティの結果に影響を与えなくなります。 ユニークな注文の例は、個々の買い物客が個別に制服を購入するのとは対照的に、チーム全体で制服を購入するコーチです。

>[!NOTE]
>
>**[!UICONTROL Extreme Values]** フラグは、**[!UICONTROL 収益]**&#x200B;および&#x200B;**[!UICONTROL エンゲージメント]**&#x200B;指標タイプを持つアクティビティでのみ使用できます。

## 極端な値のフラグ付け方法

[!DNL Target]は、次のルールに従って、極端な値を自動的にフラグ付けします。 レポート内のフラグ付き値の表示と除外を切り替えることができます。

* アクティビティの極値は、アクティビティが1時間実行されるか、15件の注文を受け取った場合、どちらか最初に来た場合に除外されます。
* 値は、平均注文額を上回ったり下回ったりする標準偏差が3つ以上ある場合に極端になります。 計算は、データの最後の月を使用します。
* フラグ付き注文の注文額は、極端な値を除く、先月のエクスペリエンスの平均注文額に置き換えられます。 注文は、毎日の結果に関する&#x200B;**[!UICONTROL 注文詳細]** レポートおよびCSV ダウンロードでも極端とマークされています。

## フィルターを使用するタイミング

このフィルターは特にRPVで有用です。 RPVは、コンバージョン率と平均注文額を組み合わせたもので、両方の指標のボラティリティが明らかになることがよくあります。 RPVを使用し、注文が正常に分配されないように見える場合、極端な注文フィルターを適用すると、より正常な結果が得られます。

## レポートから極端な値を除外

アクティビティのレポート設定で「**[!UICONTROL Extreme Valuesを除外]**」トグルをオンにします。

1. **[!UICONTROL 収益]**&#x200B;または&#x200B;**[!UICONTROL エンゲージメント]**&#x200B;指標タイプのアクティビティを開き、**[!UICONTROL レポート]** タブをクリックします。
1. **[!UICONTROL レポート設定]** （![&#x200B; レポート設定アイコン &#x200B;](/help/main/assets/icons/Setting.svg)）アイコンをクリックして、**[!UICONTROL 設定]** ダイアログボックスを開きます。

   ![極値を除外トグルを含む設定ダイアログボックス &#x200B;](/help/main/c-reports/c-report-settings/assets/exclude_extreme_values.png)

1. 必要に応じて、「**[!UICONTROL Extreme Valuesを除外]**」トグルをオンまたはオフに設定します。
1. 「**[!UICONTROL 保存]**」をクリックします。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}
