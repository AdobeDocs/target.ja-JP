---
keywords: ターゲット；レポート；レポート設定；複数の指標；指標；表示される指標；非表示の指標
description: Adobe Targetを使用して、レポートで表示する複数の指標を選択する方法について説明します。
title: レポートで複数の指標を表示するにはどうすればよいですか？
feature: Reports
role: User
level: Beginner
exl-id: 8d8aedd8-4583-4131-8ae0-df14e071940a
TQID: 'https://experienceleague.adobe.com/mXLlrS1wwfISfxWxq2c-sMDJP1vqxQjbqM-DsLJK9bY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '488'
ht-degree: 17%
---
# レポートでの複数の指標の表示 {#view-multiple-metrics}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;複数の指標を選択してレポートに表示する方法と、それらをテーブル ビューとグラフ ビューで表示する方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target] レポートで表示する複数の指標を選択できます。 選択した指標は、レポートの&#x200B;**[!UICONTROL テーブル ビュー]**&#x200B;と&#x200B;**[!UICONTROL グラフ ビュー]**&#x200B;の両方に表示されます。

## 注意点

複数の指標をレポートに表示する際は、次の点に注意してください。

* 複数の指標を表示する機能は、[A/B テスト &#x200B;](/help/main/c-activities/t-test-ab/test-ab.md)、[自動割り当て](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)、[自動ターゲット &#x200B;](/help/main/c-activities/auto-target/auto-target-to-optimize.md)、[&#x200B; エクスペリエンスのターゲット設定](/help/main/c-activities/t-experience-target/experience-target.md) （XT）アクティビティでのみ使用できます。
* Target[&#128279;](/help/main/c-integrating-target-with-mac/a4t/a4t.md) （A4T）にAnalyticsを使用するアクティビティのレポートに20個を超える指標を追加することはできません。 A4Tを使用していない&#x200B;*アクティビティの場合は、アクティビティに含まれる指標の数だけレポートに追加できます。*
* 複数の指標を選択している場合、[&#x200B; ダウンロードオプション &#x200B;](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)を使用してレポートをCSVにダウンロードすることはできません。 **[!UICONTROL ダウンロード]** オプションを有効にするには、1つの指標を選択する必要があります。
* 2015年7月[!DNL Target] リリース（2015年7月30日）より前に作成されたアクティビティの複数の指標を表示することはできません。

## Select指標 {#select-multiple-metrics}

表示する指標は、レポートの「**[!UICONTROL レポート指標]**」ドロップダウンリストから選択されます。

1. レポートを表示するには、「**[!UICONTROL アクティビティ]**」をクリックし、リストから目的のアクティビティをクリックして、「**[!UICONTROL レポート]**」タブをクリックします。
1. **[!UICONTROL レポート指標]**&#x200B;ドロップダウンリストをクリックし、「**[!UICONTROL 表示されている指標]**」と「**[!UICONTROL 非表示の指標]**」リストを表示します。

   「**[!UICONTROL 検索]**」ボックスを使用して、**[!UICONTROL 表示中の指標]** リストに追加する使用可能な指標をすばやく検索できます。 レポートの&#x200B;**[!UICONTROL テーブル ビュー]**&#x200B;と&#x200B;**[!UICONTROL グラフ ビュー]**&#x200B;の両方で、複数の指標を選択できます。

   ![表示された指標と非表示の指標リストを含む指標ドロップダウンリストを報告](/help/main/c-reports/c-report-settings/assets/multiple_metrics.png)

1. 目的の指標を&#x200B;**[!UICONTROL 非表示の指標]** リストから&#x200B;**[!UICONTROL 表示された指標]**&#x200B;に移動します。

1. （オプション）「**[!UICONTROL 指標を表示]**」リストの指標を目的の順序にドラッグ&amp;ドロップします。 選択した順序は、**[!UICONTROL テーブル ビュー]**&#x200B;および&#x200B;**[!UICONTROL グラフ ビュー]**&#x200B;に反映されます。 「**[!UICONTROL 表示されている指標]**」リストから指標を削除するには、該当の指標にカーソルを合わせて **X** アイコンをクリックします。

1. 終了したら「**[!UICONTROL 保存]**」をクリックします。

## 指標の表示 {#view-the-metrics}

選択範囲を保存すると、選択した指標がレポートに表示されます。 扱い方はビューによって異なります。

### テーブル表示

**[!UICONTROL テーブル ビュー]**&#x200B;でレポートを表示しているときに、任意の指標の列ヘッダーにマウスポインターを置くと、青い矢印が表示されます。 矢印をクリックしてテーブルを展開し、その指標の&#x200B;**[!UICONTROL 上昇率]**&#x200B;と&#x200B;**[!UICONTROL 信頼性]**&#x200B;を表示します。 一度に展開できる指標（列）は1つだけです。

### グラフ表示

**[!UICONTROL グラフ ビュー]**&#x200B;でレポートを表示する際に、ドロップダウンリストから表示する個々の指標を選択できます。

![指標ドロップダウンリストを含むグラフ表示](/help/main/c-reports/c-report-settings/assets/multiple_metrics_graph.png)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-view-multiple-metrics.md}}
