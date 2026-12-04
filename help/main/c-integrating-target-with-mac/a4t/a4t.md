---
keywords: A4T;Analytics;Analytics for Target;Analytics レポートソース;Adobe Analytics For Target;atjs;at.js;Adobe Experience Platform Web SDK;Platform Web SDK;Platform SDK
description: '[!DNL Analytics] for [!DNL Target] （A4T）を使用して、[!DNL Analytics]のコンバージョン指標とオーディエンスセグメントに基づいてアクティビティを作成し、[!DNL Analytics]件のレポートを使用して結果を検証します。'
title: A4Tの基本を学ぶ
feature: Analytics for Target (A4T)
role: User, Admin
level: Beginner, Intermediate
exl-id: 5bb80b03-8209-4932-a838-0e11c5865133
TQID: 'https://experienceleague.adobe.com/KZaqBS6BDJwdXJ3x1ltBoRS6eeCr4POuSp9Bkhqt1-8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1113'
ht-degree: 17%
---
# A4Tの基本を学ぶ {#get-started-a4t}

>[!BEGINSHADEBOX]

**このページで：** [!DNL Analytics for Target] （A4T）とは何か、アクティビティレポートにもたらすもの、それをサポートするアクティビティタイプ、および[!DNL Target]でのA4T レポートの表示方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Analytics for Target] （A4T）は、[!DNL Target]のアクティビティが[!DNL Analytics]個のコンバージョン指標とオーディエンスセグメントに依存できるようにするソリューション間の統合であり、結果を[!DNL Analytics]個のレポートで確認できます。 [!DNL Analytics]がアクティビティのレポートソースである場合、そのアクティビティのレポートとセグメント化は、[!DNL Analytics] データの収集に完全に依存します。

## 概要 {#section_92B66069210C40DBA937790E8CC596CF}

[!DNL Analytics]と[!DNL Target]の間の[!DNL Analytics for Target]統合は、最適化プログラムの分析および時間節約ツールを提供します。

[!DNL Target]で[!DNL Analytics] データを使用すると、主に3つのメリットが得られます。

* マーケターは、[!DNL Analytics]件の成功指標またはレポートセグメントを[!DNL Target]件のアクティビティレポートにいつでも適用できるため、アクティビティを実行する前にすべてを指定する必要はありません。
* 単一のデータソースは、2つの異なるシステムでデータを収集する際に発生する差異を排除します。
* 既存の[!DNL Analytics]実装では、必要なすべてのデータが収集されるため、レポート用のデータを収集するためだけにmboxをページに実装する必要はありません。

カスタム指標と計算指標を含むすべての[!DNL Analytics]指標は、[!DNL Target]および[!DNL Analytics]の&#x200B;**[!UICONTROL ターゲットアクティビティ]** レポートで利用できます。 唯一の例外は、**[!UICONTROL 上昇率と信頼性]**&#x200B;の計算指標です。これはサポートされていません。 [!DNL Analytics]で使用可能なセグメントは、両方のソリューションでも適用できます。 指標またはオーディエンスは、アクティビティが開始された後、またはアクティビティが完了した後でも、[!DNL Target]にレポートに適用できます。

分類期間が過ぎると、web サイトから収集されてから約1時間後に、これらのレポートにデータが表示されます。 レポート内のすべての指標、セグメント、値は、アクティビティの設定時に選択したレポートスイートから取得されます。

at.jsと[!DNL Adobe Experience Platform Web SDK]を使用したA4Tの実装については、[Analytics for [!DNL Target] implementation](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)で説明しています。

## 注意点 {#a4t-considerations}

アクティビティのレポートソースとしてA4Tを使用する前に、次の点を確認してください。

* [!DNL Analytics]を[!DNL Target]のレポートソースとして使用するには、ユーザーと会社の両方が[!DNL Analytics]と[!DNL Target]へのアクセス権を持っている必要があります。 いずれかのソリューションを入手するには、[&#x200B; アカウント担当者にお問い合わせください](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB)。
* レポートソースはアクティビティごとに設定されます。 [!DNL Target]は引き続きレポート用のデータを収集するので、[!DNL Target]によって収集されたデータに基づいてアクティビティが実行される場合、[!DNL Target] データは引き続き利用できます。
* 各アクティビティでは、単一のレポートソースを使用します。 両方のソースから同じアクティビティのデータを収集することはできません。
* A4Tでは、アクティビティで使用できるすべての成功指標は[!DNL Analytics]指標です。 ただし、at.jsでは、目標の指標はmbox呼び出しに基づくことができます。 例えば、[!DNL Target]のすぐに使用できるクリックトラッキング機能はA4Tで使用できるため、[!DNL Analytics]のクリックトラッキングコードを実装する必要はありません。
* [!DNL Target] UIでは、A4T アクティビティのレポートに[!DNL Analytics] データが表示されます。 例えば、**[!UICONTROL 訪問者]**&#x200B;指標は[!DNL Analytics] **[!UICONTROL 訪問者]**&#x200B;指標であり、[!DNL Target] **[!UICONTROL 訪問者]**&#x200B;指標ではなく、**[!UICONTROL 参加者]**&#x200B;と呼ばれています。 この違いは、基本的なトラフィック指標（**[!UICONTROL 訪問者]**、**[!UICONTROL 訪問]**、**[!UICONTROL ページビュー]**）とコンバージョン指標で最も顕著です。
* 既存の[!DNL Target] アクティビティは引き続き[!DNL Target] データ収集を使用し、A4Tを有効にしてもそれらのアクティビティには影響しません。
* アクティビティは、A4Tで1つのmbox ベースの指標のみを使用できます。
* [!DNL Target]から[!DNL Analytics]までのサーバー間呼び出しでは、アクティビティとエクスペリエンスの情報が[!DNL Analytics]に送信されます。 統合では、[!DNL Target]または[!DNL Analytics]のサーバー呼び出しは追加されません。

  場合によっては、[!DNL Target]から[!DNL Analytics]への分類が失敗するため、アクティビティは[!DNL Analytics]にデータを表示しません。 トラブルシューティングについては、[AnalyticsとTarget統合（A4T）のトラブルシューティング &#x200B;](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)を参照してください。 詳しくは、[&#x200B; クライアントケアにお問い合わせください](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB)。

## サポートされているアクティビティのタイプ {#section_F487896214BF4803AF78C552EF1669AA}

次の表に、[!DNL Adobe Experience Platform Web SDK]またはat.jsでA4Tをサポートするアクティビティタイプを示します。

| アクティビティタイプ | A4T互換 | メモ |
|--- |--- |--- |
| [手動トラフィック分割を使用した A/B アクティビティ](/help/main/c-activities/t-test-ab/test-ab.md) | ○ |  |
| [自動配分を使用した A/B アクティビティ](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | ○ | [自動配分と自動ターゲットアクティビティに対する A4T のサポート](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md)を参照してください。 |
| [自動ターゲットを使用した A/B アクティビティ](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | ○ | 自動ターゲットアクティビティのA4T サポートは、[!DNL Platform Web SDK]とat.jsの両方で利用できます。 |
| [エクスペリエンスのターゲット設定（XT）](/help/main/c-activities/t-experience-target/experience-target.md) | ○ |  |
| [多変量分析テスト（MVT）](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | ○ | **[!UICONTROL 要素貢献度]** レポートには、mbox ベースの目標指標が必要です。 **[!UICONTROL 要素貢献度]** レポートは、現在[!DNL Analytics]指標をサポートしていません。 |
| [Automated Personalization（AP）アクティビティ](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | × |  |
| [レコメンデーションアクティビティ](/help/main/c-recommendations/recommendations.md) | ○ |  |
| [リダイレクトオファーを使用するすべてのアクティビティ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md) | ○ |  |

すべてのアクティビティ タイプがまだA4Tをサポートしていないため、`orderConfirmPage` mboxなどの重要なコンバージョン mboxを保持または実装してください。

## A4T レポートの例 {#section_F0A43A1CB2F04E8282B909E4D7034361}

A4T レポートは[!DNL Target]で利用でき、[!DNL Analytics]でも開くことができます。

[!DNL Target]でA4T レポートを表示するには、**[!UICONTROL アクティビティ]**&#x200B;をクリックし、[!DNL Analytics]をレポートソースとして使用するアクティビティをクリックしてから、**[!UICONTROL レポート]** タブをクリックします。

>[!NOTE]
>
>「**[!UICONTROL アクティビティ]**」ページの上部にある「**[!UICONTROL レポートSource]**」ドロップダウンリストには、A4Tを使用するアクティビティのみが表示されます。

レポートの&#x200B;**[!UICONTROL テーブル ビュー]**&#x200B;と&#x200B;**[!UICONTROL グラフ ビュー]**&#x200B;を切り替えるには、レポートの右上にある対応するアイコンをクリックします。

次の図は、A4T レポートの&#x200B;**[!UICONTROL グラフ表示]**&#x200B;を示しており、**[!UICONTROL レポート指標]** ドロップダウンリストには、使用可能な[!DNL Analytics]目標の指標が表示されています。

Analytics目標指標のリストで「レポート指標」ドロップダウンリストを開いたA4T レポートの![&#x200B; グラフ表示](assets/a4t_report_graph2.png)

以下の図に、A4T レポートの&#x200B;**[!UICONTROL テーブル表示]**&#x200B;を示します。

![各エクスペリエンスの「ユニーク訪問者」、「コンバージョン率」、「上昇率」および「信頼性」の列を含むA4T レポートのテーブルビュー](assets/a4t_report_graph1.png)

[!DNL Target]ではなく[!DNL Analytics]でレポートを表示するには、レポートの上部にある「**[!UICONTROL Analyticsで表示]**」をクリックします。

## 分析のベストプラクティスのチュートリアル {#section_3438E6E77A464424B717A4FD333B84B2}

[!DNL Adobe Experience League]が提供する[分析とターゲット：分析のベストプラクティス &#x200B;](https://express.adobe.com/page/Lo3Spm4oBOvwF/)のチュートリアルでは、A4T データの分析について説明しています。

## トレーニングビデオ

次のビデオには、このページの概念に関する詳細が記載されています。

### Analytics for Adobe Target （A4T） （4:32） ![概要バッジ &#x200B;](/help/main/assets/overview.png)

このビデオでは、[!DNL Analytics]を[!DNL Target]のレポートソースとして使用して、最適化プログラムの分析を促進する方法を説明します。 カバーしている内容：

* A4Tとは何か、なぜそれを使用するのか
* A4Tの仕組み
* A4Tの前提条件

>[!VIDEO](https://video.tv.adobe.com/v/3421727?captions=jpn)

### Analytics / Adobe Target統合（A4T） （40:33） ![&#x200B; チュートリアルバッジ &#x200B;](/help/main/assets/tutorial.png)

このビデオは、Adobe カスタマーケア チームが主導するイニシアチブ「[Office Hours](/help/main/cmp-resources-and-contact-information.md#concept_58EA30379D3B48C4848BA2A8C464A5B7)」の録画です。 カバーしている内容：

* 統合を設定し、機能することを検証する方法
* 統合の仕組み
* Adobe Analyticsで使用すべき理想的なレポート
* A4T に関するよくある質問への回答

[Adobe AnalyticsとAdobe Targetの連携（A4T）のオフィスアワー](https://helpx.adobe.com/jp/customer-care-office-hours/target/analytics-target-A4T-integration.html)

>[!MORELIKETHIS]
>
>* [Analytics for [!DNL Target]  の実装](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)：at.js および Platform Web SDK の実装情報が含まれます。
>* [リダイレクトオファー - A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
>* [Adobe Experience Platform Web SDK とは](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=ja)：Platform Web SDK に関する概要情報が含まれています。
>* [Target の概要](https://experienceleague.adobe.com/docs/experience-platform/edge/personalization/adobe-target/target-overview.html?lang=ja)：[!DNL Target] および [!DNL Platform Web SDK] に固有の情報が含まれます。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t.md}}
