---
keywords: A4T;Adobe Analytics;Analytics ベースのアクティビティ；Analytics レポートスイート；レポートスイート；Analytics Target統合；レポートスイートの設定；at.js;atjs;adobe experience platform web sdk;aep web sdk;platform web sdk
description: Adobe [!DNL Target]およびAdobe Analyticsで[!DNL Target] （A4T）のAnalyticsを実装するために必要な手順を説明します。
title: '[!DNL Target]実装用Analytics'
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: b5269b9e-01ef-449a-bb03-3dcc2cd68af7
TQID: 'https://experienceleague.adobe.com/1e51ngQ1R8qogTPpEQ-mNo601s7zq2DGgKi62VhnfYA'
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '1048'
ht-degree: 6%
---
# [!DNL Target]実装用Analytics {#a4t-implementation}

>[!BEGINSHADEBOX]

**このページ：** [!DNL Adobe Experience Platform Web SDK]またはat.jsで[!DNL Analytics for Target] （A4T）を実装する手順を説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target] （A4T）のレポートソースとして[!DNL Adobe Analytics]を実装するには、いくつかの手順が必要です。 手順は、A4Tが[[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html?lang=ja)と共に実装されるか、at.jsと共に実装されるかによって異なります。

## ![Adobe Experience Platform Web SDK バッジ &#x200B;](/help/main/assets/platform.png) Adobe Experience Platform Web SDKの実装手順 {#platform}

次の手順では、Platform Web SDKを使用するサイトに統合をデプロイします。

1. [!DNL Analytics]と[!DNL Target]のプロビジョニングをリクエストします。 A4Tを実装する前に、アカウントをプロビジョニングする必要があります。 [このフォームを使用してプロビジョニングをリクエスト &#x200B;](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}。

1. ユーザー権限を設定します。 [!DNL Analytics]に基づくアクティビティを[!DNL Target]で作成する前に、ユーザーアカウントの要件を満たす必要があります。 [&#x200B; ユーザー権限の要件](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md)を参照してください。

1. エッジ設定ツールを使用して、[!DNL Adobe Experience Platform]にEdge設定を作成します。 設定については、[&#x200B; データストリームの作成と設定](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=ja)を参照してください。

1. [Platform Web SDKをサイトページに](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=ja) インストールし、[configure](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/configuring-the-sdk.html?lang=ja)します。 SDKは[!DNL Target]個のエクスペリエンスを配信し、トラッキングと分析のために[!DNL Analytics]を適用します。

1. レポートオプションを有効にします。 [!DNL Target] UIで、**[!UICONTROL 管理]** > **[!UICONTROL レポート]**&#x200B;をクリックし、**[!UICONTROL アクティビティごとに選択]**&#x200B;または&#x200B;**[!UICONTROL Adobe Analytics]**&#x200B;のいずれかを選択します。

   * **[!UICONTROL アクティビティごとに選択]**&#x200B;すると、各アクティビティの作成時に[!DNL Target]から[!DNL Analytics]の選択が可能になります。
   * **[!UICONTROL Adobe Analytics]**&#x200B;は、作成されたすべてのアクティビティのレポートソースとして[!DNL Analytics]を設定します。

## ![at.js バッジ &#x200B;](/help/main/assets/atjs.png) at.jsの実装手順 {#section_73961BAD5BB4430A95E073DE5C026277}

次の手順では、at.jsを使用するサイトに統合をデプロイします。 必要なライブラリバージョンは、[実装要件](/help/main/c-integrating-target-with-mac/a4t/before-implement.md#section_A0D2EF18033D4C3997B08A6EBB34C17A)に記載されています。

1. [!DNL Analytics]と[!DNL Target]のプロビジョニングをリクエストします。 [!DNL Analytics]を[!DNL Target]のレポートソースとして実装した後、アカウントをプロビジョニングする必要があります。 [このフォームを使用してプロビジョニングをリクエスト &#x200B;](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}。

1. ユーザー権限を設定します。 [!DNL Analytics] ベースのアクティビティを[!DNL Target]で作成する前に、ユーザーアカウントの要件を満たす必要があります。 [&#x200B; ユーザー権限の要件](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md)を参照してください。

1. [!DNL Adobe Experience Cloud] ソリューション全体でユーザーを識別するExperience Cloud Visitor ID サービスを実装します。 Experience Cloud訪問者IDの必要なバージョンを実装または移行します。

   セットアップ手順については、*Experience Cloud Visitor ID Service* ドキュメントの「[Target用Experience Cloud ID サービスの実装](https://experienceleague.adobe.com/docs/id-service/using/implementation/setup-target.html?lang=ja)」を参照してください。

1. AppMeasurement for JavaScript または s_code を更新します。 必要なバージョンのappMeasurement.jsを実装または移行します。

   新しい実装については、*Analytics実装ガイド*&#x200B;の[JavaScript実装の概要](https://experienceleague.adobe.com/docs/analytics/implementation/js/overview.html?lang=ja)を参照してください。 移行については、同じガイドの「[JavaScript版AppMeasurementへの移行](https://experienceleague.adobe.com/docs/analytics/implementation/js/migrate-from-hcode.html?lang=ja)」を参照してください。

1. at.jsのダウンロードと更新 実稼動アカウントを使用して、必要なバージョンのat.jsを実装または移行します。 コードに変更は必要ありません。

1. at.jsのホスト at.jsが以前にデプロイされていた場合は、既存のファイルを更新されたバージョンに置き換えます。 それ以外の場合は、Visitor ID サービスとAppMeasurement for JavaScript ファイルと一緒にファイルをホストします。 これらのファイルは、サイトのすべてのページにアクセスできるweb サーバー上でホストする必要があります。 これらのファイルへのパスは、次の手順で必要になります。

1. すべてのサイトページでat.jsを参照してください。 各ページのタグに次のコード行を追加して、VisitorAPI.jsの下にat.jsを含めます。

   ```javascript
   <script language="JavaScript" type="text/javascript"
   src="http://INSERT-DOMAIN-AND-PATH-TO-CODE-HERE/at.js"></script>
   ```

   VisitorAPI.jsはat.jsの前に読み込む必要があります。 既存のat.js ファイルが更新されたら、読み込み順序を確認します。

   デフォルトでは、ページから渡されたSDIDは、[!DNL Target]と[!DNL Analytics]のリクエストをバックエンドで自動的に結合します。 レポート用に[!DNL Target]に関連する分析データを[!DNL Analytics]に送信する方法とタイミングも制御できます。 デフォルトのステッチをオプトアウトするには、次のいずれかの方法を使用します。 at.jsの2.1より前のバージョンはサポートされていません。

   +++ リクエストごとにペイロードを送信（グローバル設定）

   **analyticsLogging = client_side**&#x200B;を&#x200B;**window.targetGlobalSettings**&#x200B;経由で設定します。

   次に例を示します。

   ```javascript
   window.targetGlobalSettings = {
     analyticsLogging: "client_side"
   };
   ```

   この設定はグローバルな効果があります。at.jsによって行われたすべての呼び出しは、[!DNL Target]のリクエスト内で&#x200B;**analyticsLogging: &quot;client_side&quot;**&#x200B;を送信し、すべてのリクエストに対してanalytics ペイロードが返されます。 返されるペイロードの形式は次のとおりです。

   ```javascript
   "analytics": {
     "payload": {
         "pe": "tnt",
         "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
     }
   }
   ```

   その後、ペイロードは [&#x200B; Data Insertion API](https://helpx.adobe.com/jp/analytics/kb/data-insertion-api-post-method-adobe-analytics.html) を介して [!DNL Analytics] に転送できます。 自動配分アクティビティと自動ターゲットアクティビティの場合は、sessionIdも転送する必要があります。 詳しくは、*Adobe Target SDK* ガイドの[Analytics for Target （A4T） レポート &#x200B;](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=ja){target=_blank}を参照してください。

   +++

   +++ 1回の呼び出しに対するペイロードの送信（オンデマンド）

   グローバル設定が望ましくなく、よりオンデマンドなアプローチが望ましい場合は、at.js関数[getOffers （） &#x200B;](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffers-atjs-2.html){target=_blank}を使用し、**analyticsLogging: &quot;client_side&quot;**&#x200B;を渡します。 この呼び出しにのみ分析ペイロードが返され、[!DNL Target] バックエンドはペイロードを[!DNL Analytics]に転送しません。 このアプローチでは、ペイロードは、at.js [!DNL Target] リクエストごとにデフォルトではなく、指定された場合にのみ返されます。

   次に例を示します。

   ```javascript
   adobe.target.getOffers({
     request: {
       experienceCloud: {
         analytics: {
           logging: "client_side"
         }
       },
       prefetch: {
         mboxes: [{
           index: 0,
           name: "a1-serverside-xt"
         }]
       }
     }
   })
   .then(console.log)
   ```

   この呼び出しは、分析ペイロードを抽出できる応答を呼び出します。 応答は以下のようになります。

   ```javascript
   {
     "prefetch": {
       "mboxes": [{
         "index": 0,
         "name": "a1-serverside-xt",
         "options": [{
           "content": "<img src=\"http://s7d2.scene7.com/is/image/TargetAdobeTargetMobile/L4242-xt-usa?tm=1490025518668&fit=constrain&hei=491&wid=980&fmt=png-alpha\"/>",
           "type": "html",
           "eventToken": "n/K05qdH0MxsiyH4gX05/2qipfsIHvVzTQxHolz2IpSCnQ9Y9OaLL2gsdrWQTvE54PwSz67rmXWmSnkXpSSS2Q==",
           "responseTokens": {
             "profile.memberlevel": "0",
             "geo.city": "bucharest",
             "activity.id": "167169",
             "experience.name": "USA Experience",
             "geo.country": "romania"
           }
         }],
         "analytics": {
           "payload": {
             "pe": "tnt",
             "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
           }
         }
       }]
     }
   }
   ```

   その後、ペイロードは [&#x200B; Data Insertion API](https://helpx.adobe.com/jp/analytics/kb/data-insertion-api-post-method-adobe-analytics.html) を介して [!DNL Analytics] に転送できます。

   +++

1. 導入を検証します。 JavaScript ライブラリを更新したら、ページを読み込み、[!DNL Target]呼び出しの`mboxMCSDID` パラメーター値が[!DNL Analytics] ページビュー呼び出しの`sdid` パラメーター値と一致することを確認します。 一致を確認することは、呼び出しの順序が必ずしも予測可能ではないシングルページアプリケーション（SPA）で特に重要です。

   >[!NOTE]
   >
   >A4Tが正しく機能するためには、これらの値のマッチングが必要です。

1. （オプション）以前の統合コードを削除します。 Adobeでは、導入を簡素化し、システム間の不一致を整理する必要を排除するために、以前の統合を削除することをお勧めします。 以前のSCからT&amp;Tへの統合用にデプロイされたコードは、`mboxLoadSCPlugin`を含め、すべて削除できます。

1. レポートオプションを有効にします。 [!DNL Target] UIで、**[!UICONTROL 管理]** > **[!UICONTROL レポート]**&#x200B;をクリックし、**[!UICONTROL アクティビティごとに選択]**&#x200B;または&#x200B;**[!UICONTROL Adobe Analytics]**&#x200B;のいずれかを選択します。

   * **[!UICONTROL アクティビティごとに選択]**&#x200B;すると、各アクティビティの作成時に[!DNL Target]から[!DNL Analytics]の選択が可能になります。
   * **[!UICONTROL Adobe Analytics]**&#x200B;は、作成されたすべてのアクティビティのレポートソースとして[!DNL Analytics]を設定します。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4timplementation.md}}
