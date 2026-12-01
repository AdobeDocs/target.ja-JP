---
keywords: Target、レポート、レポート設定、プリセット、ターゲットプリセット、metric、オーディエンス、日付範囲、設定、ダウンロード、table view、グラフビュー、平均上昇率、上昇率、上昇率バインド、頼区間、confidence、場所の貢献度、running Average、カウント手法
description: 指標、オーディエンス、日付範囲など、Adobe Targetのレポート設定の設定方法について説明します。
title: レポート設定の設定方法を教えてください。
feature: Reports
role: User
level: Beginner, Intermediate
exl-id: 337579d1-c678-43b6-9e80-b5abe159c2d3
TQID: 'https://experienceleague.adobe.com/Nz7EFST7BeVE2FqfFkbWnp-hRJug7HPlOodak73H-Uo'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '1937'
ht-degree: 44%
---
# レポート設定を開始

[!DNL Adobe Target]でレポートに表示する要素を設定するのに役立つ情報です。 レポート設定は保存して後で使用できます。

レポートを表示するには、次の手順を実行します。

1. 「**[!UICONTROL アクティビティ]**」をクリックしてから、希望するアクティビティをリストからクリックします。
1. 「**[!UICONTROL レポート]**」タブをクリックします。

   ![レポート UI](/help/main/c-reports/c-report-settings/assets/report-ui-refresh.png)

## Target プリセット {#section_51F67341465045BEB4F1A2FB638A8EB1}

指標、日付範囲、オーディエンス、詳細設定などを必要に応じて設定した、個々のアクティビティのレポートのプリセットを最大 10 個保存できます。 すべての[!DNL Target] ユーザーは、作成者に関係なく、様々なプリセットを表示、編集、削除できます。

また、個々のアクティビティのレポートを必要に応じて設定したあと、その設定をデフォルトまたはお気に入りのプリセットとして保存することもできます。 これは、そのアクティビティの進行中のレポートを確認するたびに表示されるビューです。

### プリセットまたはデフォルトプリセットの作成

1. アクティビティのレポートを必要に応じて設定します。

   指標、日付範囲、オーディエンス、詳細設定などの使用可能な設定について説明します。

1. **[!UICONTROL ターゲットプリセット]**&#x200B;の横にある「**[!UICONTROL その他のオプション]**」（![その他のオプションアイコン &#x200B;](/help/main/assets/icons/MoreSmallListVert.svg)）アイコン >**[!UICONTROL 新規として保存]**）をクリックします。

   「[!UICONTROL &#x200B; プリセットを作成]」ダイアログボックスが表示されます。

   ![新しいプリセットダイアログボックス](/help/main/c-reports/c-report-settings/assets/report_preset_dialog-new.png)

1. **[!UICONTROL フィルター]** セクションの情報を確認して、レポートが必要に応じて設定されていることを確認し、**[!UICONTROL プリセット名]** （最大50文字）を指定します。
1. （条件付き）これをデフォルト/お気に入りのレポートビューにする場合は、「**[!UICONTROL デフォルトのプリセットとして設定]**」トグルを「オン」の位置にスライドさせます。
1. 「**[!UICONTROL 作成]**」をクリックします。

### 別のプリセットを選択

目的のプリセットを **[!UICONTROL Target プリセット]**&#x200B;ドロップダウンリストから選択します。

### プリセットの編集

1. 編集するプリセットを選択します。
1. レポートの設定を必要に応じて編集します（指標、日付範囲、オーディエンス、詳細設定など）。

   レポートの設定を編集した後、[!UICONTROL 保存]をクリックすると、プリセット名の後にアスタリスク （&#42;）が表示され、プリセットが変更されたことを示します。

1. **[!UICONTROL 詳細オプション]** （![詳細オプションアイコン &#x200B;](/help/main/assets/icons/MoreSmallListVert.svg)）アイコン > **[!UICONTROL 新規として保存]**&#x200B;をクリックして、新しいプリセットを作成します。

### プリセットの削除

1. 削除するプリセットを選択します。
1. **[!UICONTROL 詳細オプション]** （![詳細オプションアイコン &#x200B;](/help/main/assets/icons/MoreSmallListVert.svg)）アイコン > **[!UICONTROL 削除]**&#x200B;をクリックします。

1. 削除を確認するには、**[!UICONTROL 削除]**&#x200B;をもう一度クリックします（削除したプリセットは復元できません）。

### プリセットエラー処理

プリセットが無効になった場合は、レポート内のアラートやメッセージでそれが通知されます。 アラートまたはメッセージでは、別のオーディエンス、指標、ホストグループ、またはエクスペリエンスを選択して有効なプリセットを作成するようにユーザーに指示します。

プリセットが無効になる可能性がある状況をいくつか以下に示します。

* レポート用オーディエンスがアクティビティから削除されましたが、プリセット定義で参照されています。
* 1 つ（または複数）の指標が削除されましたが、プリセット定義で参照されています。 例えば、1 つ以上の指標をアクティビティから削除した後、新しい指標を追加するような場合です。
* 1 つ（または複数）のホストグループ（環境）が存在しませんが、プリセット定義で参照されています。
* 1 つ（または複数）のエクスペリエンスがプリセットの作成後に削除されましたが、プリセット定義で参照されています。
* 参照先のエンティティがまだ存在しているにもかかわらず更新され、プリセット定義が意味的に変わったので、プリセットが意味的に無効になります。 例えば、最初「Revenue on Chrome」という名前のプリセットを作成したとしましょう。 その後、売上高ではなくコンバージョン指標を測定するようにアクティビティを更新します。 このアクティビティ定義の更新により、プリセット定義が意味を持って無効になります。

## [!UICONTROL レポート指標] {#section_894ABD7148244806B7CE556EBBA2AD62}

「**[!UICONTROL レポート指標]**」ドロップダウンリストをクリックして、グラフやグラフに表示する別の[成功指標](/help/main/c-activities/r-success-metrics/success-metrics.md#overview)または複数の指標を選択します。

デフォルトでは、アクティビティの作成時に、成功指標の設定で主要指標が決定されています。 その設定を変更し、アクティビティを再保存すると、レポートの主要指標が更新されます。

レポートで表示する複数の指標の選択について詳しくは、[&#x200B; レポートで複数の指標を表示](/help/main/c-reports/c-report-settings/view-multiple-metrics.md#concept_9E3C3F6F3EC1412FAF252975AC0720B7)を参照してください。

## [!UICONTROL オーディエンス] {#section_70926EB4618945D9AFF2B0564FF3717B}

「**[!UICONTROL オーディエンス]**」ドロップダウンリストをクリックして、レポートに表示されるオーディエンスを変更します。

詳しくは、[オーディエンス](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522)を参照してください。

## [!UICONTROL &#x200B; プリセット日付範囲]

「**[!UICONTROL プリセット日付範囲]**」ドロップダウンリストをクリックして、プリセット日付範囲から選択します。

レポートの新しい&#x200B;**[!UICONTROL 開始]**&#x200B;と&#x200B;**[!UICONTROL 停止]**&#x200B;の日付を選択します。 **[!UICONTROL アクティビティの開始]**&#x200B;と&#x200B;**[!UICONTROL アクティビティの開始 – アクティビティの終了]**&#x200B;の範囲を使用することもできます。

定義済みの日付範囲には、過去7日間、過去15日間、または過去30日間が含まれます。 この事前定義された日付範囲は、繰り出し範囲です。 開始日が選択した日数より少ない場合、カレンダーには開始日からの範囲が表示されますが、開始日がアクティビティ期間の増加に伴って選択した日数より古くなると、カレンダーに表示されます。

レポートの日付には以下の制限事項があります。

* レポートの開始日は、直近の 2 年以内でなければなりません。
* オファーグループのレポートは、今日から99日間に制限されています。
* 毎時間のレポートは 15 日までに制限されています。

## 日付範囲 {#section_A410A768403C4E01891F95CB357E63ED}

[!UICONTROL 日付範囲] ボックスには、レポートの現在の日付範囲が表示されます。 **[!UICONTROL カレンダー]** （![&#x200B; カレンダーアイコン &#x200B;](/help/main/assets/icons/Calendar.svg)）アイコンをクリックすると、レポートの日付範囲を変更できるカレンダーが表示されます。

## 設定 {#section_D99CE462107D45CABE0960F820E1E972}

レポート設定を設定するには：

1. **[!UICONTROL レポート設定]** （![&#x200B; レポート設定アイコン &#x200B;](/help/main/assets/icons/Setting.svg)）アイコンをクリックし、必要な変更を加えます（以下で説明します）。
1. 終了したら「**[!UICONTROL Save]**」をクリックします。

選択したアクティビティのタイプによって、オプションは変わります。

### カウント手法

必要な手法を選択します。

* 訪問者数
* 訪問
* アクティビティのインプレッション

### コントロール

上昇率を計算および比較する際に使用するコントロールのエクスペリエンスを選択します。

### 環境 {#environment}

レポートに使用する環境（ホストグループ）を選択します。 詳しくは、[ホスト](/help/main/administrating-target/hosts.md#concept_516BB01EBFBD4449AB03940D31AEB66E)を参照してください。

>[!NOTE]
>
>[Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/landing/home.html?lang=ja){target=_blank} （AEP）を使用して指標データを[!DNL Target]に送信する場合、AEP データストリームの環境は、[!DNL Target] レポート設定の環境と一致する必要があります。

### レポートデータをリセット

「[!UICONTROL &#x200B; レポートデータのリセット &#x200B;]」をクリックします。 レポート データをリセットして古いデータを削除します。 現在の訪問者はアクティビティに残ります。  このオプションは、[!UICONTROL 承認者]権限を持つユーザーのみが使用できます。

>[!IMPORTANT]
>
>これは恒久的なアクションであり、取り消すことができません。

極端な値の除外

[!UICONTROL 極端な値を除外] トグルは、収益およびエンゲージメント指標タイプを持つアクティビティにのみ適用されます。 詳しくは、「[極端な注文の除外](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#task_2AE7743FFCDD466DAEEB720BE5F33DAA)」を参照してください。

## ダウンロード {#section_77E65C50BAAF4AB79242DB3A8778ADEF}

**[!UICONTROL ダウンロード]** （![&#x200B; ダウンロードアイコン &#x200B;](/help/main/assets/icons/Download.svg)）アイコンをクリックすると、レポートデータを[!DNL .csv]形式でダウンロードし、Excel、Access、またはその他のデータ分析プログラムにすばやく読み込むことができます。

詳しくは、「[CSV ファイルでのデータのダウンロード](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)」を参照してください。

## 更新 {#section_E203729F2F314DF3856D2EE67C60B370}

**[!UICONTROL 更新]** （![更新アイコン &#x200B;](/help/main/assets/icons/Refresh.svg)）アイコンをクリックすると、ページ全体、設定、日付範囲を更新せずにレポートのテーブルとグラフビューを更新できます。

## その他のオプション {#section_AB1B5C695D7045A0A0AC0E2698D2E7DE}

**[!UICONTROL 詳細オプション]** アイコン （![詳細オプションアイコン &#x200B;](/help/main/assets/icons/MoreSmallListVert.svg)）をクリックして、[!UICONTROL 新規保存]および[!UICONTROL 削除] オプションにアクセスします。

## 表示オプション

アクティビティタイプに応じて、様々な形式でレポートを表示できます。 目的のオプションを選択します。

* **テーブル表示**: **[!UICONTROL テーブル表示]** （![&#x200B; テーブル表示アイコン &#x200B;](/help/main/assets/icons/Table.svg)）アイコンをクリックすると、レポートがテーブルとして表示されます。
* **グラフ表示**: **[!UICONTROL グラフ表示]** （![&#x200B; グラフ表示アイコン &#x200B;](/help/main/assets/icons/GraphTrend.svg)）アイコンをクリックすると、レポートがグラフとして表示されます。
* **Automated Segments**:（[!UICONTROL Automated Personalization] （AP）および[!UICONTROL 自動ターゲット &#x200B;] （AT）アクティビティでのみ使用可能） **[!UICONTROL 自動セグメント &#x200B;] （![自動セグメントアイコン &#x200B;](/help/main/assets/icons/AutomatedSegment.svg)）アイコンをクリックして、[自動セグメントレポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)を表示します。
* **重要な属性**: （[!DNL Automated Personalization] （AP）および[!UICONTROL 自動ターゲット &#x200B;] （AT）アクティビティでのみ使用可能） **[!UICONTROL 重要な属性]** （![重要な属性アイコン &#x200B;](/help/main/assets/icons/ViewList.svg)）アイコンをクリックして、[重要な属性レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)を表示します。

## 平均上昇率、上昇率範囲および信頼区間 {#section_0D87615B1D3344B3858BA494EEBC16FB}

レポートには様々なデータポイントと視覚表現があり、アクティビティの上昇率範囲や信頼区間を把握する一助になります。 こうした情報を参考にすれば、より的確に勝者を見極めることができます。

詳細については、[A/Bn テストでの統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)を参照してください。

次の点に留意してください。

* [!UICONTROL &#x200B; テーブル ビュー]でレポートを表示する場合にのみ使用できます。
* この機能は、Analytics をレポートソースに使用する（A4T）[アクティビティでは利用できません。](/help/main/c-integrating-target-with-mac/a4t/a4t.md)。

## 場所の貢献度 {#section_5832F126AC114AE1ABFFF4D9B904393B}

[[!UICONTROL 場所の貢献度]](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) （![場所の貢献度アイコン &#x200B;](/help/main/assets/icons/LocationContribution.svg)）アイコンをクリックして、レポートを切り替えて、多変量テスト（MVT）アクティビティの場所ごとの貢献度を表示します。

## エクスペリエンス {#section_3A450DE1FA7E43F0AAB73165EC3D1C34}

[!UICONTROL &#x200B; グラフ ビュー]でレポートを表示する場合にのみ使用できます。

チャートの左側でエクスペリエンスを選択（または非選択に）することで、対応するエクスペリエンスをチャートに表示（または非表示に）します。

## 現在の平均 {#section_59066693158C4433B87D07402C2BC6CD}

[!UICONTROL &#x200B; グラフ ビュー]でレポートを表示する場合にのみ使用できます。

「ランニング平均」は、累積コンバージョン（レポートウィンドウの開始からグラフに表示される日付まで）を累積訪問者で割ったものです。

目的のグラフ表示を選択します。

* 現在の平均
* 現在の平均上昇率
* 毎日
* 日別上昇率（Daily Lift）

このドロップダウンリストの名前は、選択したビューによって異なりますが、上記のいずれかのビューになります。

## カウント手法 {#section_01B0ED5665C74AE1AE97259800190C3E}

[!UICONTROL &#x200B; グラフ ビュー]でレポートを表示する場合にのみ使用できます。

レポート内のグラフのカウント手法を選択できます。 これは、[!UICONTROL Automated Personalization] （AP）アクティビティではサポートされていません。

[!UICONTROL &#x200B; カウント方法] オプションにアクセスするには、グラフ モードでレポートを表示しながら、**[!UICONTROL マイプライマリ目標]** ドロップダウンをクリックし、カウント方法を選択します。

カウント手法は、前述の[!UICONTROL 設定]ダイアログで設定したものと同じになります。

デフォルトでは、グラフは「[!UICONTROL 日別]」モードでプロットされます。

モードを変更するには、[!UICONTROL 日別] ドロップダウンリストをクリックし、累積オプションを選択します。

>[!NOTE]
>
>このドロップダウンリストの名前は、選択したモードによって異なります。

[!UICONTROL 自動ターゲット &#x200B;] アクティビティには、次の4つのモードがあります。[!UICONTROL 日次コントロール &#x200B;]、[!UICONTROL 日次ターゲット設定]、[!UICONTROL 累積コントロール &#x200B;]、および[!UICONTROL 累積ターゲット設定]。

グラフがプロットされる順番は、デフォルトでは次のようになります。

* **[!UICONTROL A/B テスト &#x200B;] （[!UICONTROL 自動割り当て]と[!UICONTROL Automated Personalization]）**: エクスペリエンスの作成順序（降順）。
* **[!UICONTROL エクスペリエンスのターゲット設定] （XT）**: アクティビティ内のエクスペリエンスの順序。
* **[!UICONTROL 多変量テスト &#x200B;] （MVT）**：エクスペリエンス名のアルファベット順。
* **[!UICONTROL Recommendations]**：エクスペリエンスの作成順序（降順）。

[!UICONTROL &#x200B; カウント方法] オプションを使用する場合は、次の注意事項を考慮してください。

* [[!UICONTROL 自動ターゲット &#x200B;] アクティビティ &#x200B;](/help/main/c-activities/auto-target/auto-target-to-optimize.md)の場合、カウント方法として「訪問者」を選択するオプションはありません。 [!UICONTROL 自動ターゲット &#x200B;]は、訪問者がプロットできない唯一のアクティビティ タイプです。
* [Analyticsをレポートソース （A4T） &#x200B;](/help/main/c-integrating-target-with-mac/a4t/a4t.md)として使用するアクティビティの場合、訪問者、訪問、またはインプレッションを累積してプロットすることはできません。

## アクティビティで16以上のエクスペリエンスを持つグラフの操作

エクスペリエンスが 16 個以下のアクティビティの場合は、それぞれのエクスペリエンスが違う色でグラフにプロットされます。

エクスペリエンスが 17 個以上の場合は、最初の 16 個のエクスペリエンスが色分けされた線でグラフに表示されます。 残りのエクスペリエンスは、左側のエクスペリエンスパネルに灰色で表示され、対応するプロット線はグラフに表示されません。 一度に表示できるエクスペリエンスの線は 16 個までです。

灰色表示のエクスペリエンスにマウスポインターを置くと、そのエクスペリエンスに対応する新しい灰色のプロット線が一時的にグラフに表示されます。 灰色表示になっているエクスペリエンスのプロット線を色付きで表示するには、色付きで表示されているエクスペリエンスの名前をクリックして選択を解除してから、灰色表示のエクスペリエンスの名前を選択します。

グラフには、最初の 16 個のエクスペリエンスの線が表示されています（いくつかは重複しているので、16 個よりも少なく見えます）。 左側にあるエクスペリエンスパネルに表示されている各エクスペリエンス名の横にある色付きの点は、対応するエクスペリエンスのプロット線が、その色で表示されていることを示しています。

エクスペリエンス ペインで下にスクロールすると、次の図に示すように、17番目から26番目のエクスペリエンスの名前がグレー表示されます。

灰色表示のエクスペリエンスにマウスポインターを置くと、そのエクスペリエンスに対応する新しい灰色のプロット線が一時的にグラフに表示されます。

エクスペリエンス Rのプロット線を表示し、エクスペリエンス Pの線を表示しない場合を考えてみましょう。次に示すように、Experience Pの名前をクリックして選択を解除し、Experience Rの名前をクリックして選択できます。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-report-settings.md}}
