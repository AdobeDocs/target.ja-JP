---
keywords: FAQ;よくある質問;analytics for target;A4T;指標;指標の定義
description: '[!DNL Target] （A4T）の指標の定義とAnalyticsの使用に関する質問に対する回答を検索します。 A4Tは、[!DNL Target]件のアクティビティに対するAnalytics レポートを有効にします。'
title: 指標の定義 - A4T FAQ
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 97442622-ba6d-46f8-bfac-72638875d889
TQID: 'https://experienceleague.adobe.com/CLUm25T-5PCOzdXVL94kCgvqM-OL3dZzWXkG1qmN8IE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '361'
ht-degree: 11%
---
# 指標の定義 - A4T FAQ {#a4t-faq-metric-definition}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Analytics]が[!DNL Target] （A4T）のレポートソースとして使用される場合の、指標の定義に関するよくある質問に対する回答を説明します。

>[!ENDSHADEBOX]

このページでは、[!DNL Adobe Analytics]が[!DNL Adobe Target] （A4T）のレポートソースとして使用される場合の、指標の定義に関するよくある質問に回答します。

+++ アクティビティメンバーシップの有効期限

アクティビティのデフォルトの有効期限は、訪問者とアクティビティとの最後のインタラクションから90日後です。 訪問者がアクティビティを再度表示しない場合でも、訪問者のアクションは、それまでのアクティビティでカウントされます。 この設定は、必要に応じてクライアントケアで調整できます。 この設定は、すべてのアクティビティでグローバルなので、1 つの事例のために調整することはしないでください。

+++

+++ 目標の指標に対して詳細設定にアクセスできない

**[!UICONTROL 詳細設定]** オプションは、[!DNL Analytics]をレポートソース （A4T）として使用するアクティビティでは使用できません。

A4Tを使用するアクティビティの場合、目標指標は常に&#x200B;**[!UICONTROL アクティビティ内の増分数とユーザーの保持]**&#x200B;および&#x200B;**[!UICONTROL すべてのインプレッション]**&#x200B;設定を使用します。 これらの設定は、*変更できません*。

A4T以外のアクティビティの場合、[詳細設定オプション &#x200B;](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B)で成功の測定方法を管理します。 オプションには、依存関係の追加、ユーザーをアクティビティに留めるかユーザーを削除するかの選択、およびエントラントごとに指標を1回だけカウントするか、すべてのインプレッションでカウントするかの選択が含まれます。 以下に示すように、A4T以外のアクティビティでは、**[!UICONTROL 詳細設定]** オプションにアクセスするには、垂直省略記号> **[!UICONTROL 詳細設定]**&#x200B;をクリックします。

![詳細設定](/help/main/c-activities/r-success-metrics/assets/advanced-settings.png)

+++

+++ 計算指標とSiteCatalyst:Event mbox

計算指標セグメントや数学的計算から導き出されたカスタム指標を作成できます。 以前は、`evar27=shoes`とイベントが`purchase`の場所で`SiteCatalyst:Event` mboxが使用されていました。 これで、セグメントが`evar27=shoes`の場所に作成され、イベントが`purchase`の場所に計算指標が作成され、セグメントが適用されます。 これらの指標は、アクティビティの開始後でも、いつでも作成できます。 次に、[!DNL Analytics]の任意のレポートで使用できます。

+++

+++ 複数のキャンペーンへのコンバージョンのアトリビューション

はい、「完全配分」設定を使用すると、A4Tは複数のキャンペーンにコンバージョンを割り当てます。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-metric-definition.md}}
