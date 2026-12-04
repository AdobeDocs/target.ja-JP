---
keywords: Analytics トラッキングサーバー;A4T;Analytics セグメント;レポートスイート;誤ったデータ;親なし;sdid;VisitorAPI.js;mboxMCSDID;ファントム;未指定
description: '[!DNL Target] （A4T）にAnalyticsを使用する際に顧客が発生した一般的な問題について説明します。'
title: Analytics と [!DNL Target] の統合（A4T）のトラブルシューティング
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 7d155cbe-e799-43b5-afc2-1aea43f432ba
TQID: 'https://experienceleague.adobe.com/R-gDENE45OcDN1OmptsqpH3iMF9f2pllHJbJl2Vmk2o'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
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
source-git-commit: c04999d0bbdbac0ce3d84af43bf39c591aa757e4
workflow-type: tm+mt
source-wordcount: '1011'
ht-degree: 23%
---
# Analytics と [!DNL Target] の統合（A4T）のトラブルシューティング {#troubleshoot-a4t}

>[!BEGINSHADEBOX]

**このページ：** [!DNL Adobe Analytics]が[!DNL Adobe Target] （A4T）のレポートソースとして使用されている場合に発生する一般的な問題の解決方法を説明します。

>[!ENDSHADEBOX]

このページでは、A4Tで発生する一般的な問題と、各問題の原因またはチェックについて説明します。 以下の各問題は、簡単な答えから始まります。 問題を展開して詳細を確認します。


+++ アクティビティは、Analyticsで「未指定」として表示されます

**分類が完了していないか、レポートスイートにまだヒットがないか、分類呼び出しが失敗しました。**

データが「未指定」として表示される原因はいくつかあります。

* [!DNL Target]の分類は完全に処理されていません。 通常、最初の保存から24～72時間後に分類されます。
* レポートスイートにデータが含まれていませんが、[!DNL Target]がヒットを分類しようとしました。 [!DNL Target] は最初のヒットが発生するまで、データの分類をおこなうことができません。 レポートスイートで、少なくとも 1 つはヒットがあったことを確認してください。
* [!DNL Target] から [!DNL Analytics] への分類呼び出しが失敗した。 [カスタマーケア](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)までお問い合わせください。

「未指定」行が&#x200B;**[!UICONTROL Analytics for Target]** ディメンションによって分割され、アクティビティ IDがリストされていない場合、すべてが適切に分類されます。 アクティビティ IDがリストされている場合は、分類の問題が示されます。

>[!NOTE]
>
>レポートにデータが正しく表示されることがありますが、分類を完了していない新しいアクティビティが追加されたため、「未指定」に戻ります。 通常、最初の保存から24～72時間後に分類されます。
>
>「未指定」としてリストされた場合、データは失われません。 分類が実行された後、データはアクティビティまたはエクスペリエンスに適切に割り当てられます。

+++

+++ A4T アクティビティレポートの多くのイベントを含む「未指定」行

**これは、[!DNL Target]固有でない指標で期待されています。**

データの表示に使用される指標に応じて、**[!UICONTROL 未指定]** イベント行をレポートに表示できます。

通常、この行は、[!DNL Target]固有ではない共通の指標がレポートで選択された場合に表示されます（例：**[!UICONTROL ページビュー]**、**[!UICONTROL 訪問]**、**[!UICONTROL ユニーク訪問者]**）。 この場合、**[!UICONTROL 未指定]**&#x200B;行には、[!DNL Target] アクティビティに関連付けられていないすべてのページビュー、訪問、ユニーク訪問者が含まれます。

その行には[!DNL Target]に関連する情報がありません（例えば、訪問者、訪問、インプレッションはありません）。 詳しくは、レポート [&#128279;](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=ja)の「&quot;未指定&quot;、「なし」、「その他」、「不明」を参照してください。

レポートで[!DNL Target]固有の指標を選択すると、**[!UICONTROL 未指定]**&#x200B;行が表示されません。 レポート内の行を完全に回避する唯一の方法は、そのページから送信されるすべてのリクエストに[!DNL Target]呼び出しを設定することです。これは一般的でない、または必要ではありません。

+++

+++ 売上指標の推定上昇率に正しいデータが表示されない

**上昇率と信頼性は、[!DNL Target] レポートでのみ使用できます。**

上昇率と信頼性の詳細は、[!DNL Analytics]では利用できません。 ただし、[!DNL Target] レポートで使用できます。

+++

+++ Analytics レポートにアクティビティが表示されない

**トラッキングサーバー[!DNL Analytics]を指定する必要があります。**

A4T アクティビティでは、[!DNL Analytics] トラッキングサーバーを指定する必要があります。 「[Analytics トラッキングサーバーを使用](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server)」を参照して、トラッキングサーバーが正しく設定されていることを確認します。

>[!NOTE]
>
>at.js バージョン 0.9.1 （またはそれ以降）を使用したアクティビティの作成中に、トラッキングサーバーを指定する必要はありません。 at.js ライブラリはトラッキングサーバーの値を自動的に[!DNL Target]に送信するため、**[!UICONTROL 目標と設定]** ページの&#x200B;**[!UICONTROL トラッキングサーバー]** フィールドは、アクティビティの作成中に空のままにすることができます。

+++

+++ Analytics セグメントがTargetに表示されない

**権限と[!DNL Analytics]および[!DNL Target]へのアクセスを確認してください。**

A4T アクティビティを作成する前に、次の権限が設定されていることを確認してください。

* [!DNL Adobe Analytics]のWeb サービス アクセス グループのメンバーシップです。[!DNL Analytics]を[!DNL Target]のレポート ソースとして使用できます。
* [!DNL Analytics]および[!DNL Target]へのアクセス権を持つ1つ以上の[!DNL Experience Cloud] グループのメンバーシップ。
* [!DNL Analytics]と[!DNL Target]は、左側のナビゲーションの「マーケティングアプリ」セクションに表示されます。

詳しくは、「[A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md)の権限」を参照してください。

+++

+++ バウンス率、バウンス率、離脱の指標は、レポートでプラスに表示されます

**これは既知の問題です。 上昇率は、指標が正の値であるかのように表示されます。**

これらの指標がレポートで肯定的なものとして表示されるのは、既知の問題です。

これらの指標は負の値ですが、上昇率は[!DNL Target] レポートで正の値であるかのように表示されます。 例えば、直帰率が低いことが目的ですが、直帰率が高い方が上昇率が最も高い勝者として表示されます。 報告に基づいて意思決定を行う際には、これらの指標および類似の指標、ならびに増減が望ましいかどうかを認識する。

+++

+++ 必要なレポートスイートが表示されない

**A4T用に設定されたレポートスイートのみが一覧表示されます。**

[!DNL Target Standard/Premium] に表示されるレポートスイートのリストは、[!DNL Target] のレポートソースとして [!DNL Analytics]に設定されている（A4T）レポートスイートのリストです。 利用可能なすべてのレポートスイートが必ずしも一覧表示されるわけではありません。

複数のレポートソースを使用する場合、レポートスイートは、[!DNL Target]に設定されたデフォルトのレポートソースにも存在する必要があります。 レポートスイートがデフォルトのレポートソースにない場合、レポートスイートは表示されません。

レポートスイートがまだ表示されていない場合は、[&#x200B; クライアントケア &#x200B;](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)に連絡して、レポートスイートを有効にしてもらってください。

+++

+++ 予想よりも少ないデータでレポートを作成

**追加データ IDは、[!DNL Target]および[!DNL Analytics]呼び出しで一致する必要があります。**

特に、訪問者がエクスペリエンスに適格であるページの実装を確認し、[!DNL Target]および[!DNL Analytics]呼び出しで補足データ IDが一致することを確認します。

* **at.js 1.x**：[!DNL Target] 呼び出しでは、追加の ID は `mboxMCSDID` パラメーターに含まれます。 [!DNL Analytics] 呼び出しでは、追加の ID は `sdid` パラメーターに含まれます。
* **at.js 2.x**：[!DNL Target] 呼び出しで、HTTP ヘッダーの `experienceCloud.analytics.supplementalDataId` の値として追加の ID が返されます。 [!DNL Analytics] 呼び出しでは、追加の ID は `sdid` パラメーターに含まれます。

補足IDは[!DNL Adobe Experience Platform Debugger]で最も簡単に調べられます。 デバッガーがインストールされていない場合は、[Adobe Experience Platform Debuggerの概要](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html?lang=ja)を参照してください。

![デバッガー](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

[!DNL Target] 呼び出しに追加のデータ ID がない場合は、[!DNL VisitorAPI.js] ファイルが [!DNL at.js] より先に読み込まれていることを確認してください。 [!DNL Analytics] 呼び出しに追加のデータ ID がない場合は、[!DNL Target] 呼び出しが [!DNL Analytics] 呼び出しより先に実行されていることを確認してください。

詳細については、「[Analytics for Target の実装](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#a4t-implementation)」を参照してください。または、[カスタマーケア](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)までお問い合わせください。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}
