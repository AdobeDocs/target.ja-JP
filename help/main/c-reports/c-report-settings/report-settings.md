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
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1932'
ht-degree: 15%
---
# レポート設定を開始 {#report-settings}

>[!BEGINSHADEBOX]

**このページ：** レポートのプリセットを保存する方法、レポートの指標、オーディエンス、日付範囲を選択し、設定、テーブルビュー、グラフビューオプションを使用する方法を説明します。

>[!ENDSHADEBOX]

レポート設定は、指標、オーディエンス、日付範囲、カウント方法、ビューなど、[!DNL Adobe Target]のレポートに表示される要素を決定します。 レポート設定は、後で使用するためにプリセットとして保存できます。

レポートを表示するには、次の手順を実行します。

1. 「**[!UICONTROL アクティビティ]**」をクリックしてから、希望するアクティビティをリストからクリックします。

1. 「**[!UICONTROL レポート]**」タブをクリックします。

   ![レポート UI](/help/main/c-reports/c-report-settings/assets/report-ui-refresh.png)

## Target プリセット {#section_51F67341465045BEB4F1A2FB638A8EB1}

個々のアクティビティのレポートを必要に応じて設定（指標、日付範囲、オーディエンス、詳細設定など）すると、最大10個の異なるプリセットを保存できます。 [!DNL Target]人のユーザーは、作成者に関係なく、プリセットを表示、編集、削除できます。

設定をデフォルトの（お気に入りの）プリセットとして保存することもできます。 これは、そのアクティビティのレポートを表示するたびに表示されるビューです。

### プリセットの作成と管理

1. 必要に応じて、アクティビティのレポートを設定します。

   使用可能な設定については、次の節で説明します。

1. **[!UICONTROL ターゲットプリセット]**&#x200B;の横にある「**[!UICONTROL その他のオプション]**」（![その他のオプションアイコン &#x200B;](/help/main/assets/icons/MoreSmallListVert.svg)）アイコン >**[!UICONTROL 新規として保存]**）をクリックします。

   「**[!UICONTROL プリセットを作成]**」ダイアログボックスが表示されます。

   ![新しいプリセットダイアログボックス](/help/main/c-reports/c-report-settings/assets/report_preset_dialog-new.png)

1. **[!UICONTROL プリセット名]**&#x200B;を追加し、**[!UICONTROL フィルター]** セクションの情報を確認して、レポートが必要に応じて設定されていることを確認します。

1. （条件付き）このプリセットをデフォルトのレポートビューにするには、「**[!UICONTROL デフォルトのプリセットとして設定]**」トグルを「オン」の位置にスライドさせます。

1. 「**[!UICONTROL 作成]**」をクリックします。

1. 既存のプリセットを操作するには、次のいずれかの操作を行います。

   * **Select a プリセット：**&#x200B;は、**[!UICONTROL ターゲットプリセット]** ドロップダウンリストから目的のプリセットをSelectします。
   * **プリセットを編集：** プリセットをSelectしてから、必要に応じてレポートの設定を編集します。 設定を編集して「**[!UICONTROL 保存]**」をクリックすると、プリセット名の後にアスタリスク（&#42;）が表示され、プリセットが変更されたことを示します。 変更から新しいプリセットを作成するには、**[!UICONTROL 詳細オプション]** （![詳細オプションアイコン &#x200B;](/help/main/assets/icons/MoreSmallListVert.svg)）アイコン > **[!UICONTROL 更新]**&#x200B;をクリックします。

     ![新しいプリセットダイアログボックス](/help/main/c-reports/c-report-settings/assets/report_preset.png)

   * **プリセットを削除します：** プリセットをSelectし、**[!UICONTROL 詳細オプション]** （![詳細オプションアイコン &#x200B;](/help/main/assets/icons/MoreSmallListVert.svg)）アイコン > **[!UICONTROL 削除]**、次に&#x200B;**[!UICONTROL 削除]**&#x200B;をもう一度クリックして確定します。 削除したプリセットは復元できません。

### プリセットエラー処理

レポート内のアラートとメッセージは、プリセットが無効になったことを示します。 アラートまたはメッセージでは、別のオーディエンス、指標、ホストグループ、またはエクスペリエンスを選択して有効なプリセットを作成するようにユーザーに指示します。

次の状況では、プリセットが無効になる可能性があります。

* レポート用オーディエンスがアクティビティから削除されましたが、プリセット定義で参照されています。
* 1つ以上の指標が削除されましたが、プリセット定義で参照されています。 例えば、1 つ以上の指標をアクティビティから削除した後、新しい指標を追加するような場合です。
* 1つ以上のホストグループ（環境）が存在しないが、プリセット定義で参照されている。
* プリセットの作成後に1つ以上のエクスペリエンスが削除されましたが、プリセット定義で参照されています。
* 参照されているエンティティは引き続き存在しますが、プリセット定義の意味を変更する方法で更新されました。 例えば、「Revenue on Chrome」という名前のプリセットを作成し、後でアクティビティを更新して、**[!UICONTROL Revenue]**&#x200B;ではなく&#x200B;**[!UICONTROL Conversion]**&#x200B;指標を測定するとします。 このアップデートにより、プリセット定義が意味を持って無効になります。

## レポートツールバー {#report-toolbar}

レポートのツールバーでは、レポートの表示内容と、レポートの保存、更新、ダウンロード方法を選択できます。

![&#x200B; レポートツールバー](/help/main/c-reports/c-report-settings/assets/report-toolbar.png)

| 番号 | フィールド | 詳細 |
|--- |--- |--- |
| 1 | **[!UICONTROL プリセット]** | Select ドロップダウンリストから保存されたプリセット。 [&#x200B; プリセットの作成と管理](#create-and-manage-presets)を参照してください。 |
| 2 | **[!UICONTROL その他のオプション]** （![その他のオプション アイコン &#x200B;](/help/main/assets/icons/MoreSmallListVert.svg)） | **[!UICONTROL 新しい名前で保存]**&#x200B;および&#x200B;**[!UICONTROL 削除]** オプションにアクセスします。 |
| 3 | **[!UICONTROL レポート指標]** | グラフとグラフに表示する別の[成功指標](/help/main/c-activities/r-success-metrics/success-metrics.md#overview)または複数の指標をSelectします。 デフォルトでは、アクティビティの作成時に成功指標の設定で決定される指標が、主な指標になります。 設定を変更してアクティビティを再度保存すると、レポート用のプライマリ指標が更新されます。 複数の指標の選択について詳しくは、[&#x200B; レポートで複数の指標を表示](/help/main/c-reports/c-report-settings/view-multiple-metrics.md#view-multiple-metrics)を参照してください。 |
| 4 | **[!UICONTROL オーディエンス]** | レポートに表示されるオーディエンスを変更します。 詳しくは、[オーディエンス](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522)を参照してください。 |
| 5 | **[!UICONTROL プリセット日付範囲]** | プリセットの日付範囲を選択します。 [日付範囲](#date-range)を参照してください。 |
| 6 | **[!UICONTROL 開始日]** | レポートの現在の日付範囲の開始日を表示します。 |
| 7 | **[!UICONTROL 終了日]** | レポートの現在の日付範囲の終了日を表示します。 **[!UICONTROL カレンダー]** （![&#x200B; カレンダーアイコン &#x200B;](/help/main/assets/icons/Calendar.svg)）アイコンをクリックして、新しい&#x200B;**[!UICONTROL 開始]**&#x200B;および&#x200B;**[!UICONTROL 終了]**&#x200B;日を選択します。 |
| 8 | **[!UICONTROL レポート設定]** （![&#x200B; レポート設定アイコン &#x200B;](/help/main/assets/icons/Setting.svg)） | カウント方法、コントロール、環境などを設定します。 [&#x200B; レポート設定](#section_D99CE462107D45CABE0960F820E1E972)を参照してください。 |
| 9 | **[!UICONTROL ダウンロード]** （![&#x200B; ダウンロードアイコン &#x200B;](/help/main/assets/icons/Download.svg)） | [!DNL .csv]形式のレポートデータをダウンロードして、Excel、Access、またはその他のデータ分析プログラムにすばやくインポートできます。 詳しくは、「[CSV ファイルでのデータのダウンロード](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)」を参照してください。 |
| 10 | **[!UICONTROL 更新]** （![更新アイコン &#x200B;](/help/main/assets/icons/Refresh.svg)） | ページ全体、設定、日付範囲を更新せずに、レポートのテーブルとグラフビューを更新します。 |

### 期間 {#section_A410A768403C4E01891F95CB357E63ED}

**[!UICONTROL 過去7日間]**、**[!UICONTROL 過去15日間]**、または&#x200B;**[!UICONTROL 過去30日間]**&#x200B;の範囲、または&#x200B;**[!UICONTROL アクティビティの開始]**&#x200B;と&#x200B;**[!UICONTROL アクティビティの開始 – アクティビティの終了]**&#x200B;の範囲を選択できます。 これらの範囲はローリング範囲です。アクティビティの開始日が選択した日数より少ない場合、カレンダーには開始日からの範囲が表示されます。 次に、開始日がアクティビティ期間の増加に伴って選択した日数よりも古くなると、範囲が繰り越されます。

レポートの日付には以下の制限事項があります。

| レポート | 制限 |
|--- |--- |
| すべてのレポート | 開始日は過去2年以内である必要があります。 |
| オファーグループレポート | 今日から99日間に制限されています。 |
| 時間別レポート | 15日間に限定。 |

### レポート設定 {#section_D99CE462107D45CABE0960F820E1E972}

使用可能なオプションは、選択したアクティビティタイプによって異なります。 レポート設定を設定するには：

1. **[!UICONTROL レポート設定]** （![&#x200B; レポート設定アイコン &#x200B;](/help/main/assets/icons/Setting.svg)）アイコン（**8**）をクリックします。

1. 次のオプションの説明に従って、必要な変更を行います。

   +++ カウント手法

   目的の手法をSelectします：**[!UICONTROL 訪問者]**、**[!UICONTROL 訪問]**、または&#x200B;**[!UICONTROL アクティビティ インプレッション]**。

   グラフ モードでレポートを表示する場合、レポートのグラフにカウント方法を選択することもできます。 そのためには、**[!UICONTROL プライマリ目標]** ドロップダウンリストをクリックし、カウント方法を選択します。 この方法は、**[!UICONTROL レポート設定]** ダイアログボックスで選択した方法と同じです。 グラフのカウント手法は、**[!UICONTROL Automated Personalization]** （AP）アクティビティではサポートされていません。

   次の注意事項を検討してください。

   * [**[!UICONTROL 自動ターゲット &#x200B;]**&#x200B;アクティビティ &#x200B;](/help/main/c-activities/auto-target/auto-target-to-optimize.md)の場合、カウント方法として&#x200B;**[!UICONTROL &#x200B;訪問者&#x200B;]**&#x200B;を選択するオプションはありません。**[!UICONTROL &#x200B;自動ターゲット &#x200B;]**&#x200B;は、訪問者がプロットできない唯一のアクティビティ タイプです。
   * [Analyticsをレポートソース （A4T） &#x200B;](/help/main/c-integrating-target-with-mac/a4t/a4t.md)として使用するアクティビティの場合、訪問者、訪問、またはインプレッションを累積してプロットすることはできません。

   +++

   +++ コントロール

   Select リフトを計算および比較する際に使用するコントロール エクスペリエンス。

   +++

   +++ 環境

   レポートに使用する環境（ホストグループ）をSelectします。 詳しくは、[ホスト](/help/main/administrating-target/hosts.md#hosts)を参照してください。

   お客様の組織が[Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/landing/home.html?lang=ja){target=_blank} （AEP）を使用して指標データを[!DNL Target]に送信する場合、AEP データストリームの環境は、[!DNL Target] レポート設定の環境と一致する必要があります。

   +++

   +++ 極端な値の除外

   **[!UICONTROL Extreme Values]**&#x200B;を除外トグルは、**[!UICONTROL 収益]**&#x200B;および&#x200B;**[!UICONTROL エンゲージメント]**&#x200B;指標タイプを持つアクティビティにのみ適用されます。 詳しくは、「[極端な注文の除外](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values)」を参照してください。

   +++

   +++ レポートデータをリセット

   「**[!UICONTROL レポートデータをリセット]**」をクリックして、古いレポートデータを削除します。 現在の訪問者はアクティビティに残ります。 このオプションは、**[!UICONTROL 承認者]**&#x200B;権限を持つユーザーのみが使用できます。

   >[!IMPORTANT]
   >
   >これは恒久的なアクションであり、取り消すことができません。

   +++

   +++ ディメンション

   ディメンションのSelect：訪問者あたりの売上（RPV）、注文率、平均注文額（AOV）、総売上額。

   +++

1. 終了したら「**[!UICONTROL Save]**」をクリックします。

## 表示オプション

アクティビティタイプに応じて、レポートを様々な形式で表示できます。 Selectの目的のアイコン：

| 表示 | 詳細 |
|--- |--- |
| **[!UICONTROL テーブルビュー]** （![&#x200B; テーブルビューアイコン &#x200B;](/help/main/assets/icons/Table.svg)） | レポートを表として表示します。 |
| **[!UICONTROL グラフ表示]** （![&#x200B; グラフ表示アイコン &#x200B;](/help/main/assets/icons/GraphTrend.svg)） | レポートをグラフとして表示します。 |
| **[!UICONTROL セグメントの自動化]** （![&#x200B; セグメントの自動化アイコン &#x200B;](/help/main/assets/icons/AutomatedSegment.svg)） | [自動セグメント レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)を表示します。 **[!UICONTROL Automated Personalization]** （AP）および&#x200B;**[!UICONTROL 自動ターゲット]** （AT）アクティビティでのみ使用できます。 |
| **[!UICONTROL 重要な属性]** （![重要な属性アイコン &#x200B;](/help/main/assets/icons/ViewList.svg)） | [重要属性レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)を表示します。 **[!UICONTROL Automated Personalization]** （AP）および&#x200B;**[!UICONTROL 自動ターゲット]** （AT）アクティビティでのみ使用できます。 |

## テーブル表示オプション

### 平均上昇率、上昇率範囲および信頼区間 {#section_0D87615B1D3344B3858BA494EEBC16FB}

レポートには、いくつかのデータポイントとビジュアライゼーションが含まれており、アクティビティに関連する上昇率の境界と信頼性レベルを示しています。 これらの要素は、より正確に勝者を決定するのに役立ちます。 詳細については、[A/Bn テストでの統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)を参照してください。

次の点に留意してください。

* この機能は、**[!UICONTROL テーブル ビュー]**&#x200B;でレポートを表示する場合にのみ使用できます。
* この機能は、Analytics をレポートソースに使用する（A4T）[アクティビティでは利用できません。](/help/main/c-integrating-target-with-mac/a4t/a4t.md)。

### 場所の貢献度 {#section_5832F126AC114AE1ABFFF4D9B904393B}

[**[!UICONTROL 場所の貢献度]**](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) （![場所の貢献度アイコン &#x200B;](/help/main/assets/icons/LocationContribution.svg)）アイコンをクリックして、レポートを切り替えて、多変量テスト（MVT）アクティビティの場所ごとの貢献度を表示します。

## グラフ表示オプション

次のオプションは、**[!UICONTROL グラフ ビュー]**&#x200B;でレポートを表示する場合にのみ使用できます。

### エクスペリエンス {#section_3A450DE1FA7E43F0AAB73165EC3D1C34}

グラフの左側にあるエクスペリエンスをSelectまたは選択解除して、グラフ内の対応するエクスペリエンスを表示または非表示にします。

### 現在の平均 {#section_59066693158C4433B87D07402C2BC6CD}

ランニング平均は、レポートウィンドウの開始からグラフに表示される日付までの累積コンバージョンを、累積訪問者で割って反映します。

ドロップダウンリストから目的のグラフビューをSelectします。 このドロップダウンリストの名前は、選択したビューによって異なり、次のいずれかになります。

* **[!UICONTROL 現在の平均]**
* **[!UICONTROL 平均上昇率]**&#x200B;を実行中
* **[!UICONTROL 日別]**
* **[!UICONTROL 日別リフト]**

デフォルトでは、グラフは「**[!UICONTROL 日別]**」モードでプロットされます。 モードを変更するには、**[!UICONTROL 日別]** ドロップダウンリストをクリックし、累積オプションを選択します。 このドロップダウンリストの名前は、選択したモードによって異なります。

**[!UICONTROL 自動ターゲット]** アクティビティには、次の4つのモードがあります。**[!UICONTROL 日次コントロール]**、**[!UICONTROL 日次ターゲット設定]**、**[!UICONTROL 累積コントロール]**、および&#x200B;**[!UICONTROL 累積ターゲット設定]**。

### プロット順序

グラフがプロットされるデフォルトの順序は、アクティビティタイプによって異なります。

| アクティビティタイプ | 購入回数 |
|--- |--- |
| **[!UICONTROL A/B テスト]** （**[!UICONTROL 自動配分]**&#x200B;および&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;を含む） | エクスペリエンス作成の順序（降順）。 |
| **[!UICONTROL エクスペリエンスのターゲット設定]**（XT） | アクティビティでのエクスペリエンスの順序。 |
| **[!UICONTROL 多変量分析テスト]** （MVT） | エクスペリエンス名のアルファベット順。 |
| **[!UICONTROL レコメンデーション]** | エクスペリエンス作成の順序（降順）。 |

### 16以上のエクスペリエンスを含むグラフ

エクスペリエンスが 16 個以下のアクティビティの場合は、それぞれのエクスペリエンスが違う色でグラフにプロットされます。

アクティビティのエクスペリエンスが16を超える場合、最初の16のエクスペリエンスの色付き行がグラフに表示されます（一部の行が重なるため、16行よりも少ないことが表示されます）。 一度に表示できるエクスペリエンスの線は 16 個までです。 左側の&#x200B;**[!UICONTROL エクスペリエンス]** ペインの各エクスペリエンス名の横にある色付きのドットは、エクスペリエンスのプロット線が対応する色で表示されることを示します。

残りのエクスペリエンスは&#x200B;**[!UICONTROL エクスペリエンス]** ペインでグレー表示され、対応するプロット線はグラフに表示されません。 **[!UICONTROL エクスペリエンス]** ペインで下にスクロールすると、次の図に示すように、17番目から26番目のエクスペリエンスの名前がグレー表示されます。

グレー表示のエクスペリエンスにカーソルを合わせると、そのエクスペリエンスに対応する新しいグレーのプロット線が一時的にグラフに表示されます。

グレー表示されたエクスペリエンスのプロット線をカラーで表示するには、名前をクリックしてカラー表示のエクスペリエンスの選択を解除し、名前をクリックして目的のグレー表示エクスペリエンスを選択します。 例えば、エクスペリエンス Rのプロット線を表示し、エクスペリエンス Pの線を表示したくない場合は、次に示すように、エクスペリエンス Pの名前をクリックして選択を解除し、エクスペリエンス Rの名前をクリックして選択します。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-report-settings.md}}
