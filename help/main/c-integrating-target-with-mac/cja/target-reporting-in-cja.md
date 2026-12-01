---
keywords: customer journey analytics;customer journey analytics for target;customer journey analytics レポートソース；customer journey analytics as the レポートソース for target;cjaのtarget レポート；Customer Journey Analyticsのtarget レポート
description: '[!DNL Adobe Customer Journey Analytics]の[!DNL Target] レポートを使用して、[!DNL Customer Journey Analytics]個のコンバージョン指標とオーディエンスセグメントに基づくアクティビティを作成し、[!DNL Customer Journey Analytics]個のレポートを使用して結果を調べます。'
title: Adobe Customer Journey Analyticsのターゲットレポート
feature: Integrations
role: User, Admin
level: Intermediate, Experienced
exl-id: 67b20bf6-ffbe-4220-9455-cb3886bb9227
TQID: https://experienceleague.adobe.com/bEwtqdwOsXyDbBUdxZKMl3I3LLTgxdxURvXjrfco-WI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3cce74b6ae449bda324bab63fe06889b44df3417
workflow-type: tm+mt
source-wordcount: '1868'
ht-degree: 12%
---
# [!DNL Adobe Customer Journey Analytics]の[!DNL Target]件のレポート {#target-reporting-in-cja}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、要件、サポートされているアクティビティの種類、接続とデータビューの設定、アクティビティレポートなど、[!DNL Customer Journey Analytics]を[!DNL Target] アクティビティのレポートソースとして使用する方法について説明します。

>[!ENDSHADEBOX]

[Adobe Customer Journey Analytics](https://experienceleague.adobe.com/ja/docs/customer-journey-analytics){target=_blank}と[!DNL Target]の統合は、最適化プログラムに強力な分析ツールと時間節約ツールを提供します。

[!DNL Customer Journey Analytics] を [!DNL Target] のレポートソースとして使用する主なメリットは次のとおりです。

* マーケターは、[!DNL Customer Journey Analytics] の成功指標を [!DNL Target] のアクティビティレポートにいつでも動的に適用できます。 アクティビティを実行する前にすべての項目を指定する必要はありません。
* マーケターは、[実験パネル](https://experienceleague.adobe.com/ja/docs/analytics-platform/using/cja-workspace/panels/experimentation){target=_blank}などの [!DNL Customer Journey Analytics] 機能を活用して、web サイトのパーソナライゼーションをさらに分析できます。
* マーケターは、[!DNL Adobe Journey Optimizer]と[!DNL Target]に対するレポートの唯一のソースを持つことができます。 両方のパーソナライゼーション製品を[!DNL Customer Journey Analytics]に接続すると、web パーソナライゼーションをより包括的に見ることができます。

>[!IMPORTANT]
>
>この統合は、Target[&#128279;](/help/main/c-integrating-target-with-mac/a4t/a4t.md) （A4T）のAdobe Analyticsと同じではありません。 実装とサポートされるアクティビティタイプは異なり、統合にはA4Tのような事前定義済みのレポートは含まれません。 アクティビティレポートは[!DNL Customer Journey Analytics]に組み込む必要があります。 この統合を[!DNL Target] アクティビティに使用する前に、このページをよく読んでください。

## 始める前に {#before-you-begin}

[!DNL Customer Journey Analytics]を[!DNL Target] アクティビティのレポートソースとして使用する前に、次の要件を満たす必要があります。

| 要件 | 詳細 |
|---|---|
| Access | ユーザーと会社の両方が[!DNL Customer Journey Analytics]および[!DNL Target]へのアクセス権を持っている必要があります。 いずれかのソリューションへのアクセス権を取得するには、組織の管理者またはアカウント担当者にお問い合わせください。 |
| [!DNL Target] の役割 | [!DNL Customer Journey Analytics]件のレポートで[!DNL Target]件のアクティビティを作成するには、[!DNL Target]の&#x200B;**[!UICONTROL 承認者]**&#x200B;または&#x200B;**[!UICONTROL 編集者]**&#x200B;の役割が必要です。 [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905) アカウントについては、[役割と権限の指定](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions)を参照してください。 [Target Premium](/help/main/c-intro/intro.md#premium) アカウントの場合は、[役割と権限](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#roles-permissions)を参照してください。 |
| [!DNL Adobe Experience Platform] の役割 | [!DNL Customer Journey Analytics]をレポートソースとして使用して[!DNL Target] アクティビティを設定するには、ユーザーが[!DNL Adobe Experience Platform]の役割の一部である必要があります。 詳細については、[で役割を追加 [!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/en/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/configure-permissions#add-a-role-in-adobe-experience-platform-requires-a-system-administrator-or-product-admin){target=_blank}を参照してください |
| 実装 | 推奨される実装方法は、[[!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/en/docs/experience-platform){target=_blank}および[!DNL Target]を[[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}を通じて実装することです。 |

[!DNL Adobe Experience Platform Web SDK]が現在実装されていない場合は、[[!DNL Adobe Analytics]  ソース接続](https://experienceleague.adobe.com/en/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics)を作成して、データを[!DNL Adobe Experience Platform]に取り込むことができます。 この方法では、[!DNL Customer Journey Analytics]で使用される[!DNL Adobe Experience Platform] サンドボックスと一緒に[!DNL Analytics] レポートスイートを選択する必要があります。

レポート設定ダイアログボックスの![&#x200B; サンドボックスオプション &#x200B;](/help/main/c-integrating-target-with-mac/cja/assets/aep-sandbox.png)

>[!NOTE]
>
>[!DNL Adobe Analytics] ソース接続を使用すると、[!DNL Adobe Analytics]と[!DNL Customer Journey Analytics]の両方でレポートを利用できます。 しかし、アルゴリズムが2つの解の間で異なるため、結果が一致する可能性は低くなります。

## サポートされているアクティビティのタイプ {#supported-activities}

[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}または[at.js](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/overview){target=_blank} JavaScript ライブラリを使用する場合、次のアクティビティタイプがサポートされます。

| アクティビティのタイプ | 対応? | データビューはサポートされていますか？ |
|--- |--- |--- |
| [手動トラフィック分割を使用した A/B アクティビティ](/help/main/c-activities/t-test-ab/test-ab.md) | ○ | ○ |
| [自動配分を使用した A/B アクティビティ](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | ○ | ○ |
| [自動ターゲットを使用した A/B アクティビティ](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | × | × |
| [エクスペリエンスのターゲット設定（XT）](/help/main/c-activities/t-experience-target/experience-target.md) | ○ | × |
| [多変量分析テスト（MVT）](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | ○ | × |
| [Automated Personalization（AP）アクティビティ](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | × | × |
| [レコメンデーションアクティビティ](/help/main/c-recommendations/recommendations.md) | ○ | × |

**[!UICONTROL 自動ターゲット]**&#x200B;および&#x200B;**[!UICONTROL Automated Personalization]** アクティビティは、レポートソースとして[!DNL Customer Journey Analytics]をまだサポートしていません。

## 注意点 {#considerations}

[!DNL Customer Journey Analytics]と[!DNL Target]の統合を使用する前に、次の情報を検討してください。

* 設定に応じて、レポートはアクティビティごとに、または組織レベルで変更できます。 [Reporting Cloud Solution](/help/main/administrating-target/reporting.md#solution)を参照してください。
* どちらか 1 つのレポートソースを選びます。 1つのアクティビティのデータを複数のレポートソースに収集することはできません。
* [!DNL Customer Journey Analytics]がレポートソースとして設定されている場合、レポート用のサンドボックスを求めるプロンプトが表示されます。 手動トラフィック分割または&#x200B;**[!UICONTROL 自動配分]**&#x200B;を使用するA/B アクティビティの場合、データビューと[!DNL Customer Journey Analytics]指標も[!DNL Target]で選択できます。 これらの選択オプションは、**[!UICONTROL エクスペリエンスのターゲット設定]**、**[!UICONTROL 多変量テスト]**&#x200B;または&#x200B;**[!UICONTROL 推奨事項]**&#x200B;のアクティビティでは使用できません。 設定中は、ユーザーがアクセスできるサンドボックスとデータビューのみが表示されます。
* 既存の[!DNL Target] アクティビティは引き続き[!DNL Target] データ収集を使用し、この統合を有効にしても影響を受けません。
* タイミングに関するご質問は、[待ち時間に関する考慮事項](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-overview/cja-faq#latency){target=_blank}を参照してください。

## [!DNL Customer Journey Analytics] をレポートソースとして使用するアクティビティの作成 {#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source}

[!DNL Customer Journey Analytics] をレポートソースとして使用する [!DNL Target] アクティビティの作成は、通常の [!DNL Target] アクティビティの設定と似ています。 このワークフローは、**[!UICONTROL 自動割り当て]** A/B テストを含め、前の表でサポートされているすべてのアクティビティタイプに適用されます。

[!DNL Target]は、アカウントで作成されたすべてのアクティビティ（**[!UICONTROL 管理]** > **[!UICONTROL レポート]** > **[!UICONTROL レポート Experience Cloud ソリューション]**）に[!DNL Customer Journey Analytics]でレポートを使用するように設定することもできます。 詳しくは、[&#x200B; レポートの設定 [!DNL Target]](/help/main/administrating-target/reporting.md#solution)を参照してください。

1. **[!UICONTROL アクティビティ]** リストから、**[!UICONTROL アクティビティを作成]**&#x200B;をクリックし、アクティビティタイプ（[&#x200B; サポートされているアクティビティタイプ &#x200B;](#supported-activities)に従う）を選択して、アクティビティの設定を開始します。

1. 3部構成のアクティビティ作成ワークフローの&#x200B;**[!UICONTROL 目標と設定]** ページで、レポートソースとして&#x200B;**[!DNL Customer Journey Analytics]**&#x200B;を選択します。

   ![レポートソースとしての Customer Journey Analytics オプション](/help/main/c-integrating-target-with-mac/cja/assets/cja-as-reporting-source.png)

   >[!NOTE]
   >
   >[!DNL Target] アクティビティがライブになった後は、レポートソースを変更できません。

1. [!DNL Customer Journey Analytics] レポートに使用するデータに一致する[!DNL Adobe Experience Platform] サンドボックスを選択します。 ドロップダウンリストには、ユーザーがアクセスできるサンドボックスのみが表示されます。 アクセス可能なサンドボックスが1つ以上リストにない場合は、サンドボックスへのアクセスを確認します。 問題が解決しない場合は、[&#x200B; カスタマーケア &#x200B;](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)にお問い合わせください。

   ![サンドボックスオプションを選択](/help/main/c-integrating-target-with-mac/cja/assets/sandbox.png)

1. 手動トラフィック分割または&#x200B;**[!UICONTROL 自動配分]**&#x200B;を使用するA/B アクティビティの場合は、**[!UICONTROL データビュー]**&#x200B;を選択します。 データビューは、[!DNL Customer Journey Analytics] レポート用の[!DNL Analytics] レポートスイートのように機能します。 ユーザーがアクセスできる選択したサンドボックス内のデータビューのみが表示されます。

   データ ビューは、**[!UICONTROL 自動配分]**&#x200B;活動に必要です。 手動でトラフィックを分割するA/B アクティビティの場合はオプションです。

   詳しくは、[&#x200B; データビュー](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/data-views)を参照してください。

1. 目標指標を指定します。 次のいずれかのオプションを選択します。

   * **[!UICONTROL コンバージョン]**：目標が達成されたことを示すためにオーディエンスが実行する必要があるアクションを選択します。 [成功指標の詳細](/help/main/c-activities/r-success-metrics/success-metrics.md)。

   * **[!UICONTROL Customer Journey Analytics指標を使用]**：手動でトラフィックを分割するA/B アクティビティまたは&#x200B;**[!UICONTROL 自動割り当て]**&#x200B;でのみ使用できます。 選択したデータビューから[!DNL Customer Journey Analytics]指標または計算指標を選択します。 この指標は最適化基準として機能します。 モデルは[!DNL Customer Journey Analytics] データで実行され、[!DNL Customer Journey Analytics] レポートに使用されるのと同じ頻度でパフォーマンスデータを更新します。

     **[!UICONTROL 自動割り当て]**&#x200B;活動には指標が必要です。 手動でトラフィックを分割するA/B アクティビティの場合はオプションです。 指標を選択する場合は、データビューも選択する必要があります。

     ![目標指標で Customer Journey Analytics 指標オプションを使用](/help/main/c-integrating-target-with-mac/cja/assets/goal-metric.png)

1. 「**[!UICONTROL 保存して閉じる]**」をクリックします。

## [!DNL Customer Journey Analytics] 接続の設定 {#set-up-connection}

[!DNL Target] アクティビティを作成したら、[!DNL Customer Journey Analytics]を設定して、レポート用のデータを取得する必要があります。 設定は、標準の[!DNL Customer Journey Analytics]接続ワークフローに従います。 既存の接続を使用できます。この場合、[&#x200B; データビューの設定](#set-up-data-views)にスキップします。

1. [!DNL Customer Journey Analytics]で、**[!UICONTROL データ管理]** > **[!UICONTROL 接続]**&#x200B;に移動し、**[!UICONTROL 新しい接続の作成]**&#x200B;をクリックします。

   ![新しい接続リンクを[!DNL Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/assets/create-connection.png)に作成

1. アクティビティ用に選択した同じ[!DNL Adobe Experience Platform] サンドボックスを含む、正しい情報を使用して[接続とデータ設定](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-connections/overview){target=_blank}を構成します。

1. データストリームの設定時に使用されたイベントデータセットを追加します。

1. **[!UICONTROL Adobe Target Classification Events]**&#x200B;参照データセットを追加し、**[!UICONTROL Next]**&#x200B;をクリックします。

   ![Customer Journey Analytics のデータセットを追加ダイアログボックス](/help/main/c-integrating-target-with-mac/cja/assets/add-datasets.png)

1. イベントデータセットを設定します。

   詳しくは、[&#x200B; データセットの追加と設定](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-connections/create-connection#add-dataset){target=_blank}を参照してください。

1. **[!UICONTROL Key]** フィールドを「key」とし、**[!UICONTROL Matching]** キーフィールドを次のパスに設定して、ルックアップデータセットを設定します。

   ```
   _experience.decisioning.propositions.scopeDetails.correlationID
   ```

   ![Customer Journey Analytics の Adobe Target 分類イベントダイアログボックス](/help/main/c-integrating-target-with-mac/cja/assets/classifications-events.png)

1. 「**[!UICONTROL データセットを追加]**」をクリックし、次の画面の「**[!UICONTROL 保存]**」をクリックして接続を終了します。

## データビューを設定 {#set-up-data-views}

接続を指す[!DNL Customer Journey Analytics]のデータビューは、接続からのデータを分析および&#x200B;**[!UICONTROL 実験]** パネルに適切に使用できることを保証します。

1. データビューを設定し、作成された接続を指していることを確認します。

   詳しくは、[&#x200B; データビューの作成または編集](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/create-dataview){target=_blank}を参照してください。

1. [!DNL Customer Journey Analytics]の[!DNL Target] データを正しく表示するには、ルックアップデータセットから次のフィールドをディメンションとして追加します（**[!UICONTROL Experience ID]**&#x200B;と&#x200B;**[!UICONTROL Activity ID]**&#x200B;を含む）。

   * **[!UICONTROL エクスペリエンス名]**
   * **[!UICONTROL エクスペリエンス ID]**
   * **[!UICONTROL アクティビティ名]**
   * **[!UICONTROL アクティビティ ID]**

     ![Customer Journey Analytics の「名前」および「ID」オプション](/help/main/c-integrating-target-with-mac/cja/assets/names-and-ids.png){width="600" zoomable="yes"}

1. 訪問者ジャーニー全体で[!DNL Customer Journey Analytics]属性の指標を正しい[!DNL Target] エクスペリエンスに確実に設定するには、**[!UICONTROL アクティビティ名]**&#x200B;および&#x200B;**[!UICONTROL アクティビティ ID]** ディメンションの永続性を設定します。

   永続性が設定されていない場合、[!DNL Customer Journey Analytics]は[!DNL Target] エクスペリエンスと同じイベントで発生する指標のみをリンクします。 例えば、訪問者がホームページで[!DNL Target] エクスペリエンスを見た場合、後のページで購入した訪問者の収益指標は[!DNL Target] アクティビティに関連付けられません。

   永続性について詳しくは、[永続性](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}を参照してください。

1. **[!UICONTROL 実験]** パネルで[!DNL Target] ディメンションを使用するには、次のコンテキストラベルを設定します。

   * **[!UICONTROL アクティビティ名]**&#x200B;には、「実験の実験」を使用します。
   * **[!UICONTROL Experience Name]**&#x200B;の場合は、「実験バリアント」を使用します。

     ![実験パネルのコンテキストラベル](/help/main/c-integrating-target-with-mac/cja/assets/context-labels.png){width="600" zoomable="yes"}

1. 他のフィールドの設定を完了してから、**[!UICONTROL 保存して続行]**&#x200B;をクリックします。

## [!DNL Customer Journey Analytics]でのアクティビティレポートの作成と表示 {#view-reports}

アクティビティがライブになり、接続とデータビューの設定が完了すると、レポート用のデータが[!DNL Customer Journey Analytics]で利用できるようになります。 [!DNL Target]のアクティビティの「**[!UICONTROL レポート]**」タブから、**[!UICONTROL Customer Journey Analyticsで表示]**&#x200B;を使用して、分析用に[!DNL Customer Journey Analytics]を開きます。 現在、このリンクは[!DNL Customer Journey Analytics] ホームページにリダイレクトされています。

![CJA レポート リンク &#x200B;](/help/main/c-integrating-target-with-mac/cja/assets/report-link.png)

アクティビティの目標指標として&#x200B;**[!UICONTROL Customer Journey Analytics指標を使用]**&#x200B;を選択した場合、成功指標を事前に定義する必要はありません。 成功指標は、**[!UICONTROL 実験]** パネルが設定され、選択した[!DNL Customer Journey Analytics]指標から上昇率と信頼性が計算されたときに選択されます。

1. [!DNL Customer Journey Analytics]で、実験パネルを作成し、**[!UICONTROL 実験]** ドロップダウンメニューからアクティビティを選択します。

   詳しくは、[実験パネル &#x200B;](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-workspace/panels/experimentation?lang=en#use){target=_blank}を参照してください。

   Customer Journey Analyticsの![実験パネル &#x200B;](/help/main/c-integrating-target-with-mac/cja/assets/experimentation-panel.png)

   >[!IMPORTANT]
   >
   >アクティビティが&#x200B;**[!UICONTROL 実験]** ドロップダウンリストに表示されない場合は、正しいデータビューが選択されており、[!DNL Target] ディメンションに必要なコンテキストラベルが含まれていることを確認します（[&#x200B; データビューの設定](#set-up-data-views)の手順4を参照）。

1. 「**[!UICONTROL 作成]**」をクリックします。

   **[!UICONTROL 実験]** パネルは、実験のパフォーマンスを理解するのに役立つ豊富なデータとビジュアライゼーションのセットを返します。 詳しくは、[[!UICONTROL &#x200B; パネル出力]](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-workspace/panels/experimentation#panel-output){target=_blank}を参照してください。

   ![実験](/help/main/c-integrating-target-with-mac/cja/assets/experimentation.png)

**[!UICONTROL 実験]** パネルに、成功指標&#x200B;**[!UICONTROL コンバージョン]**、**[!UICONTROL 上昇率]**、**[!UICONTROL 信頼性]**&#x200B;の列に0が表示されている場合、成功指標は[!DNL Target] アクティビティと同じイベントで発生しない可能性があります。 [永続性](#set-up-data-views)が[!DNL Target] ディメンションに対して有効になっているかどうか、およびユースケースに適しているかどうかを確認します。 詳しくは、[永続性](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}を参照してください。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-cja-target-reporting-in-cja.md}}
