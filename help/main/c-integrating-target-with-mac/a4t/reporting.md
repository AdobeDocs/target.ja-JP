---
keywords: analytics for target;a4t；レポートソースとしてのanalytics;analytics
description: '[!DNL Target] （A4T）のAnalyticsの使用方法を説明します。 A4Tは、Analytics指標とオーディエンスセグメントを使用する[!DNL Target] アクティビティのAnalytics レポートへのアクセスを提供します。'
title: A4T レポート
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: cab5dc5f-166a-468e-8382-ae734684afdd
TQID: 'https://experienceleague.adobe.com/oYF9-9IHLmdxfWV-k3FLYd26rkXgOE9CddNTldF9TSY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1378'
ht-degree: 14%
---
# A4T レポート {#a4t-reporting}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Analytics for Target] （A4T） レポートが[!DNL Analytics]および[!DNL Target]でどのように機能するか、およびA4T アクティビティの信頼性をオフラインで計算する方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Analytics]を[!DNL Adobe Target] （A4T）のレポートソースとして使用すると、[!DNL Target]件のアクティビティの[!DNL Analytics]件のレポートにアクセスできます。 アクティビティのレポートは、[!DNL Analytics]と[!DNL Target]の両方で表示できます。 [!DNL Target]の[!DNL Analytics]に関するベストプラクティスのレポートについては、[このAdobe Express ページ &#x200B;](https://express.adobe.com/page/Lo3Spm4oBOvwF/)を参照してください。

## 概要 {#section_035A62D65608423285D8A5A54731E2C5}

[!DNL Analytics]と[!DNL Target]の両方のレポートは、サイトへの訪問者ではなく、参加者（テストに参加した人）を測定します。

訪問者がページ上のアクティビティコンテンツを見るたびに、[!DNL Target]は、訪問者が見たアクティビティとエクスペリエンスを含め、[!DNL Analytics]に直接サーバー間呼び出しを行います。 [!DNL Target]は、変換が行われるたびに[!DNL Analytics]も呼び出します。 [!DNL Analytics]は、コンバージョンを「アクティビティのコンバージョン」という名前の特定の新しい[!DNL Analytics] イベントとして追加します。このイベントは、[!DNL Analytics]が収集する他のデータと共に追跡されます。

**[!UICONTROL 選択]**&#x200B;操作を使用し、*参加者*&#x200B;にレポートを並べ替えると、選択した期間に参加者を受け取ったエクスペリエンスのみがレポートに表示されます。

>[!NOTE]
>
>[!DNL Target]によるレポートの待ち時間は4分です。 A4Tによるアクティビティの場合、[!DNL Target]と[!DNL Analytics]の両方のレポートで、アクティビティが最初に保存されてからエクスペリエンスで分類されるまで、最大24時間かかることがあります。 最初の24時間で収集されたデータはまだ正確であり、適切なエクスペリエンスに割り当てられます。

## Analytics のレポート {#analytics}

A4T統合が有効になると、[!DNL Analytics]はA4T レポートに複数のディメンションと指標を提供します。

### ディメンション

| ディメンション | 説明 |
|---|---|
| **[!UICONTROL ターゲットの分析]** | 統合を通じて渡される親ID。 このディメンションの形式は`Activity ID:Experience ID:3rd ID`です。 他のディメンションはこのディメンションの分類です。 |
| **[!UICONTROL ターゲットアクティビティ]** | Target **ディメンションの** Analyticsの分類。 |
| **[!UICONTROL ターゲットエクスペリエンス]** | Target **ディメンションの** Analyticsの分類。 |
| **[!UICONTROL ターゲットアクティビティ]** > **[!UICONTROL エクスペリエンス]** | Target **ディメンションの** Analyticsの分類。 |
| **[!UICONTROL 3rd ID]** | 無視することができます。 |

### 指標

| 指標 | 説明 |
|---|---|
| **[!UICONTROL アクティビティのインプレッション]** | [!DNL Target] レポートの&#x200B;**[!UICONTROL 参加者]**&#x200B;の番号と一致します。 |
| **[!UICONTROL アクティビティ コンバージョン]** | [!DNL Target] レポートの&#x200B;**[!UICONTROL カスタムコンバージョン]**&#x200B;番号と一致します。 |

[!DNL Analysis Workspace]では、**[!UICONTROL Analytics for Target]** パネルを使用して、[!DNL Target]のアクティビティとエクスペリエンスを上昇率と信頼性で分析します。 詳しくは、[Analytics for Target （A4T） Panel](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html?lang=ja)を参照してください。

>[!IMPORTANT]
>
>[!DNL Analytics]の&#x200B;**[!UICONTROL ターゲットアクティビティ]** レポートに、アクティビティのリストではなく「未指定」がリストされている場合は、プロビジョニングされたアカウントへの更新が必要です。 この問題を解決するには、カスタマーケアにお問い合わせください。

詳細な情報と例については、Adobe Experience Leagueが提供する[AnalyticsとTarget：分析のベストプラクティス &#x200B;](https://express.adobe.com/page/Lo3Spm4oBOvwF/)のチュートリアルを開いてください。

## [!DNL Target]のレポート {#section_C0D1F17F88374B6690BF904D7B83B42E}

[!DNL Analytics]がレポートソースとして使用されている場合、[!DNL Target]のレポートには[!DNL Analytics]から収集されたデータが表示されます。 このレポートは、他の[!DNL Target]件のレポートとは多少異なります。

* **[!UICONTROL オーディエンス]**&#x200B;のリストには、[!DNL Analytics] レポートスイートで使用できるオーディエンスが表示されます。
* **[!UICONTROL 指標]** リストには、[!DNL Analytics]で構築されたカスタム指標または計算指標を含む、[!DNL Analytics]を通じて使用可能なすべての指標が表示されます。
* 増加した数は、増加が望ましくない場合でも、レポートにプラスとして表示されます。 例えば、直帰率が低いことが目的ですが、直帰率が高い方が上昇率が最も高い勝者として表示されます。 報告に基づいて意思決定を行う際には、これらの指標および類似の指標、ならびに増減が望ましいかどうかを認識する。

アクティビティが開始された後、またはテストが完了した後でも、[!DNL Target]に指標またはオーディエンスをレポートに適用できます。 何を測定するかを事前に正確に知る必要はありません。 [!DNL Analytics] レポート全体は、アクティビティレポートページから直接表示できます。

## アクティビティの作成 {#section_311586E3FF5541E7A91D1A3CE5F9ACE3}

アクティビティの作成中に、**[!UICONTROL 設定]** ページのアクティビティに目標を指定する必要があります。 この目標は、レポートのデフォルトの指標となり、指標セレクターで常に先頭に表示されます。 [!DNL Analytics]のテストでは[!DNL Target]人のオーディエンスではなく[!DNL Adobe Analytics]人のセグメントが使用されるため、レポート用のセグメントを通常の[!DNL Target] アクティビティのように選択することはできません。 完全な手順については、[Analyticsをレポートソースとして使用するアクティビティの作成](/help/main/c-integrating-target-with-mac/a4t/campaign-creation.md)を参照してください。

## オフライン信頼度の計算 {#section_B34BD016C8274C97AC9564F426B9607E}

A4Tの信頼区間と信頼区間は、[!DNL Target] [信頼計算機を完了](/help/main/assets/complete_confidence_calculator.xlsx) Excel ファイルを使用してオフラインで計算できます。 計算には、[!DNL Analytics]からのデータ書き出しが必要です。

### 信頼性の計算方法 {#offline-concept}

A4Tの場合、[Welchのt-test](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank}計算は、（バイナリ指標ではなく）連続変数に使用されます。 [!DNL Analytics]では、訪問者は常に追跡され、実行されたすべてのアクションがカウントされます。 そのため、訪問者が複数回購入したり、成功指標に複数回リーチしたりすると、追加ヒット数がカウントされます。 この場合、指標は連続型変数になります。

ウェルチのt検定の計算を行うには、分散を計算するために「二乗和」が必要であり、これはt統計量の分母で使用されます。 [A/Bn テストの統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)では、使用される数式の詳細が説明されます。 正方形の合計は[!DNL Analytics]から取得できます。 正方形データの合計を取得するには、最適化中の指標に対して、サンプル期間の訪問者レベルの書き出しが必要です。

例えば、訪問者一人あたりのページビュー数を最適化する場合、指定された時間枠に対して、訪問者一人あたりのページビュー数のサンプルを書き出します（数千のデータポイントが必要なすべてのデータポイントです）。 次に、各値を正方形にして合計を合計します（操作の順序はここでは重要です）。 この「平方和」の値は、Complete Confidence Calculator で使用されます。 これらの値には、このスプレッドシートの「売上高」セクションを使用します。

### 訪問者レベルのデータの書き出し {#export-visitor-data}

次の手順では、[!DNL Analytics] データ書き出し機能を使用して、訪問者レベルのデータをリクエストします。

1. [!DNL Adobe Analytics]にログインします。

1. **[!UICONTROL ツール]**／**[!UICONTROL Data Warehouse]** をクリックします。

1. 「**[!UICONTROL Data Warehouse リクエスト]**」タブで、各フィールドに記入します。 各フィールドについて詳しくは、[Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse.html?lang=ja) の「Data Warehouse の説明」を参照してください。

   +++ Data Warehouse リクエストフィールド

   | フィールド | 手順 |
   |---|---|
   | **[!UICONTROL リクエスト名]** | リクエストの名前を指定します。 |
   | **[!UICONTROL レポート日]** | 期間と精度を指定します。 |
   | **[!UICONTROL 選択可能なセグメント]** | 必要に応じてセグメントを適用します。 |
   | **[!UICONTROL 分類]** | 必要な寸法を選択します。 標準は標準（OOTB）ですが、カスタムにはeVarとpropが含まれます。 |
   | **[!UICONTROL 指標]** | 必要な指標を選択します。 「標準」は OOTB で、「カスタム」にはカスタムイベントが含まれます。 |
   | **[!UICONTROL レポートのプレビュー]** | レポートのスケジュールを設定する前に、設定を確認します。 |
   | **[!UICONTROL 配信の予定]** | ファイルを送信する相手のメールアドレスを入力し、ファイルに名前を付けてから、「**[!UICONTROL すぐに送信]**」を選択します。 |

   **[!UICONTROL レポート日]**：ベストプラクティスとして、最初のリクエストのデータを1時間または1日以下で選択してください。 Data Warehouse ファイルは、要求された時間の処理に時間がかかるため、最初に短い期間のデータを要求して、ファイルが期待される結果を返すようにすることをお勧めします。 次に、リクエストマネージャーに移動し、リクエストを複製し、2回目に追加のデータを求めます。 また、粒度を「なし」以外に切り替えると、ファイルサイズが大幅に増加します。

   ![Data Warehouse](/help/main/c-reports/assets/datawarehouse.png)

   **[!UICONTROL 分類]**:「Experience Cloud訪問者ID」ではなく、訪問者ID レベルの情報が必要な場合は、「訪問者ID」を使用することをお勧めします。

   * 訪問者IDは、[!DNL Analytics]が使用する最終的なIDです。 これは、AID （お客様がレガシーの場合）またはMID （お客様が新規の場合、またはMC訪問者ID サービスの開始後にCookieをクリアした場合）のいずれかです。
   * Experience Cloud訪問者IDは、MC訪問者ID サービスの開始後にCookieをクリアした新規顧客にのみ設定されます。

   **[!UICONTROL レポートプレビュー]**:

   ![Data Warehouse 2](/help/main/c-reports/assets/datawarehouse2.png)

   **[!UICONTROL スケジュール配信]**: ファイルは、**[!UICONTROL 詳細配信オプション]**&#x200B;の下でFTP経由で配信できます。

   ![配信の予定](/help/main/c-reports/assets/datawarehouse3.png)

   +++

1. 「**[!UICONTROL このレポートのリクエスト]**」をクリックします。

   ファイルの配信には、リクエストしたデータの量に応じて最大で 72 時間かかります。 リクエストの進行状況は、**[!UICONTROL ツール]**/**[!UICONTROL Data Warehouse]**/**[!UICONTROL リクエストマネージャー]**&#x200B;をクリックすることでいつでも確認できます。 過去にリクエストされたデータを再要求するには、**[!UICONTROL リクエストマネージャー]**&#x200B;から古いリクエストを複製します。

[!DNL Data Warehouse] について詳しくは、[!DNL Analytics] のヘルプドキュメントの以下のリンクを参照してください。

* [Data Warehouse リクエストの作成](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/t-dw-create-request.html?lang=ja)
* [Data Warehouseのベストプラクティス](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse-bp.html?lang=ja)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-reporting.md}}
