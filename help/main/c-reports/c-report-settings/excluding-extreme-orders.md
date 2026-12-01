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
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '336'
ht-degree: 53%
---
# 極端な値の除外

[!DNL Adobe Target]のレポートに影響を与える異常値を除外できるので、いくつかの通常と異なる注文がアクティビティの結果に影響を与えることはありません。 稀な注文の例には、個人の買い物客が個人のユニフォームを購入するのではなく、コーチがチーム全員分のユニフォームを購入する場合などがあります。

>[!NOTE]
>
>[!UICONTROL Extreme Values] フラグは、[!UICONTROL 収益]および[!UICONTROL &#x200B; エンゲージメント &#x200B;]指標タイプのアクティビティにのみ適用されます。

極端な値は、後述のルールに基づいて自動的にフラグ付けされます。 レポートから極端な値を除外するかどうかを選択できます。 アクティビティが 1 時間実施された後、または 15 件の注文を受けた後のいずれか早い方のタイミングで、アクティビティの極端な値が除外されます。

前月のデータ（計算がなされる時点まで）を使用して、標準偏差値が、平均注文額から +/- 3 よりもそれている場合、値は極端なものと見なされます。

例えば、極端な値のフィルターは、多くの場合、RPV を使用する場合に役立ちます。 RPV は、コンバージョン率と平均注文額を組み合わせたもので、多くの場合これらの指標の変動率を表します。 RPVを使用し、注文が正常に分配されていないと判断した場合、極端な注文フィルターを適用すると、より正常な結果が表示される場合があります。

ある値が極端としてマークされると、その注文値は前月のエクスペリエンスの平均注文額から極端な値を除いたものの平均値で置き換えられます。 注文は、毎日の結果に関する[!UICONTROL 注文詳細] レポートおよびCSV ダウンロードでも極端とマークされています。

**レポートから極端な値を除外するには：**

1. [!UICONTROL 収益]または[!UICONTROL &#x200B; エンゲージメント &#x200B;]指標タイプを含むアクティビティを開き、「**[!UICONTROL レポート]**」タブをクリックします。
1. レポート設定（![&#x200B; レポート設定アイコン &#x200B;](/help/main/assets/icons/Setting.svg)）アイコンをクリックして、**[!UICONTROL 設定]** ダイアログボックスを表示します。

1. 必要に応じて、**[!UICONTROL Extreme Valuesを除外]** トグルを「オン」または「オフ」の位置にスライドさせます。
1. 「**[!UICONTROL 保存]**」をクリックします。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}
