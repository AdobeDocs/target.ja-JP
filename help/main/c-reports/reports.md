---
keywords: レポート；ブロック ip アドレス；ブロック訪問者のip アドレス；レポートのダウンロード；csv；レポート
description: '[!DNL Adobe Target]のレポート機能を使いこなしてアクティビティを最適化し、意思決定を強化してROIを向上させます。'
title: レポートを表示するにはどうすればよいですか？
feature: Reports
role: User, Admin
level: Beginner
exl-id: c5710eb3-0c72-47f8-870d-df50453ecf08
TQID: 'https://experienceleague.adobe.com/aRp-t-Z-Hfu5O01RqfxnKyHHL2suM2ahkteDQJShGQI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '724'
ht-degree: 23%
---
# レポートの基本を学ぶ {#get-started-reports}

>[!BEGINSHADEBOX]

**このページ：** レポートの表示方法、表示の切り替え方法、および各アクティビティタイプに固有の情報の検索方法について説明します。

>[!ENDSHADEBOX]

レポートでは、[!DNL Adobe Target]活動の進捗状況と結果に関する情報が提供されます。これは、データに基づいて意思決定を行うのに役立ちます。 レポートデータは、アクティビティを終了するタイミング、勝者となるエクスペリエンスやオファーを示し、次のアクションを決定するために必要なインサイトを提供するのに役立ちます。

## レポートの表示 {#section_C4591A32F6D04C95A1AD5A377C27C28B}

アクティビティのレポートを表示すると、その進行状況を追跡し、そのエクスペリエンスやオファーの結果を比較できます。 その後、レポートを設定したり、データをダウンロードしたり、ビューを切り替えたりできます。

1. **[!UICONTROL アクティビティ]** メニューにアクセスし、リストから目的のアクティビティをクリックして、**[!UICONTROL 概要]** ページを表示します。

1. 左側のパネルで「**[!UICONTROL レポート]**」メニューをクリックします。

   ![A/B レポート &#x200B;](/help/main/c-reports/assets/personalize_report.png)

   各レポートには、レポートを理解しやすくするための凡例が含まれます。 この凡例には、以下の情報が表示されます。

   * アクティビティが実行された日付範囲を含むアクティビティステータス
   * [予測される勝者エクスペリエンス &#x200B;](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) （使用可能な場合）。

   >[!NOTE]
   >
   >エクスペリエンスの結果は、少なくとも 1 人の参加者がエクスペリエンスを閲覧した後に表示されます。

1. [ レポート設定&#x200B;]&#x200B;**（![&#x200B; レポート設定アイコン &#x200B;](/help/main/assets/icons/Setting.svg)）アイコンをクリックして、レポート (/help/main/c-reports/c-report-settings/report-settings.md#section_D99CE462107D45CABE0960F820E1E972)を設定します。**

1. **[!UICONTROL レポートをダウンロード]** （![&#x200B; レポートをダウンロード アイコン &#x200B;](/help/main/assets/icons/Download.svg)）アイコンをクリックして、[Excelやその他のツールで分析するために、CSV形式](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)でレポートをダウンロードします。

   以下のオプションがあります。

   * **[!UICONTROL レポートを CSV に書き出す]**
   * **[!UICONTROL 注文の詳細を CSV に書き出す]**

1. **[!UICONTROL テーブル表示]** （![&#x200B; テーブル表示アイコン &#x200B;](/help/main/assets/icons/Table.svg)）と&#x200B;**[!UICONTROL グラフ表示]** （![&#x200B; グラフ表示アイコン &#x200B;](/help/main/assets/icons/GraphTrend.svg)）アイコンをクリックして、レポート形式を切り替えます。

   選択したレポートのタイプによっては、他のビューやレポートが使用できる場合があります。

   | レポートタイプ | 表示 |
   | --- | --- |
   | [**[!UICONTROL 自動ターゲット]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | **[!UICONTROL 自動セグメント]** （![自動セグメントレポート &#x200B;](/help/main/assets/icons/AutomatedSegment.svg)）または&#x200B;**[!UICONTROL 重要な属性]** （![重要な属性アイコン &#x200B;](/help/main/assets/icons/ViewList.svg)）アイコンをクリックして、[**[!UICONTROL 自動セグメント &#x200B;]**&#x200B;レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)または[**[!UICONTROL 重要な属性]** レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)を表示します。 |
   | [**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md)（AP） | [**[!UICONTROL Automated Personalizationの概要&#x200B;]**&#x200B;レポート &#x200B;](/help/main/c-reports/personalization-reports/reports-ap.md)に加えて、**[!UICONTROL &#x200B;自動セグメント &#x200B;]**（![自動セグメントレポート &#x200B;](/help/main/assets/icons/AutomatedSegment.svg)）または&#x200B;**[!UICONTROL &#x200B;重要な属性&#x200B;]**（![重要な属性アイコン &#x200B;](/help/main/assets/icons/ViewList.svg)）アイコンをクリックして、[**[!UICONTROL 自動セグメント]** レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)または[**[!UICONTROL 重要な属性&#x200B;]**&#x200B;レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)を表示します。 |
   | [**[!UICONTROL 多変量分析テスト]**](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) （MVT） | [**[!UICONTROL Experience Performance &#x200B;]**&#x200B;レポート &#x200B;](/help/main/c-reports/multivariate-test-reports/experience-performance-report.md)に加えて、[**[!UICONTROL 場所の貢献度]**](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) （![場所の貢献度アイコン &#x200B;](/help/main/assets/icons/LocationContribution.svg)）アイコンをクリックして、レポートを切り替えて、場所ごとの貢献度を表示します。 |

   2つの&#x200B;**[!UICONTROL Personalization Insights]** レポートについて詳しくは、[Personalization Insights Reports](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md)を参照してください。

## 特定のアクティビティタイプに関する追加レポート情報 {#section_DFE037B9E1C345D3B3BDFCB3AC0359CA}

このトピックおよびそのサブトピックに記載されている一般的なレポート情報に加え、個々のアクティビティタイプに固有の追加情報が本ガイドの他の節に記載されています。

| アクティビティのタイプ | 詳細 |
|--- |--- |
| [**[!UICONTROL A/B テスト]**](/help/main/c-activities/t-test-ab/test-ab.md) | [!DNL Target] で使用している上昇率、信頼性、統計的アプローチを理解するには、「[A/Bテストのプラン](/help/main/c-activities/t-test-ab/sample-size-determination.md)」を参照してください。 |
| [**[!UICONTROL 自動割り当て]** レポートを解釈](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) | [!DNL Target] UIで上昇率と信頼性を含む重要な指標を調べることで、**[!UICONTROL 自動配分]** A/B アクティビティの結果を解釈します。 |
| [**[!UICONTROL 自動ターゲット &#x200B;]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) （AT） | AT アクティビティの&#x200B;**[!UICONTROL 概要]** レポートに関する情報。 詳しくは、[**[!UICONTROL 自動ターゲットサマリー&#x200B;]**&#x200B;レポート &#x200B;](/help/main/c-reports/personalization-reports/auto-target-summary-report.md)を参照してください。 |
| [**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md)（AP） | AP アクティビティに関する2つの&#x200B;**[!UICONTROL Automated Personalization概要]** レポート（**[!UICONTROL アクティビティレベル]** レポートおよび&#x200B;**[!UICONTROL オファーレベル]** レポート）に関する情報。 詳しくは、「[Automated Personalization概要レポート](/help/main/c-reports/personalization-reports/reports-ap.md)」を参照してください。 |
| [Personalization インサイト レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md) （ATおよびAP） | ATおよびAP アクティビティに関する2つの&#x200B;**[!UICONTROL Personalization インサイト]** レポート（**[!UICONTROL 自動セグメント]** レポートおよび&#x200B;**[!UICONTROL 重要な属性]** レポート）に関する情報。 |
| [**[!UICONTROL 多変量分析テスト]**](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) （MVT） | MVT アクティビティの2つのレポートに関する情報：**[!UICONTROL Experience Performance]** レポートと&#x200B;**[!UICONTROL Location Contribution]** レポート。 詳しくは、[Experience Performance Report](/help/main/c-reports/multivariate-test-reports/experience-performance-report.md) （MVT）および[Location Contribution Report](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) （MVT）を参照してください。 |
| [[!DNL Adobe Analytics] Adobe Target用Reporting Sourceとして](/help/main/c-integrating-target-with-mac/a4t/a4t.md) （A4T） | [!DNL Target] （A4T）のレポートソースとして[!DNL Adobe Analytics]を使用する方法について説明します。 A4T では、[!DNL Target] アクティビティの [!DNL Analytics] レポートにアクセスできます。 詳しくは、「[Analytics for Target（A4T）レポート](/help/main/c-reports/analytics-for-target-a4t-reporting.md)」を参照してください。 |
|  [!DNL Adobe Customer Journey Analytics]&#x200B;[&#128279;](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md) での [!DNL Target]  レポート | [Adobe Customer Journey Analytics](https://experienceleague.adobe.com/ja/docs/customer-journey-analytics){target=_blank}と[!DNL Target]の間の統合に関する情報で、最適化プログラムに強力な分析ツールと時間節約ツールを提供します。 |

## 指定されたIP アドレスからのレポート データをブロック

指定したIPアドレスからの訪問者をレポートでカウントすることができます。 このオプションは、例えば、内部訪問者のレポートデータをブロックするのに役立ちます。

[&#x200B; クライアントケア &#x200B;](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)に連絡して、IP フィルターを設定してください。 このフィルタリングは、レポートソースとして[Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t) （A4T）を使用する場合は適用されません。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reports.md}}
