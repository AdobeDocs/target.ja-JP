---
keywords: analytics トラッキングサーバー；A4T;Adobe Experience Cloud デバッガー；Adobe Experience Platform デバッガー；レポートソース；開発者ツール
description: Analytics for [!DNL Target] （A4T）を古いバージョンのat.jsで使用するアクティビティにAnalytics トラッキングサーバーを指定する方法について説明します。
title: Analytics トラッキングサーバーの使用
feature: Analytics for Target (A4T)
role: User, Developer
level: Intermediate
exl-id: 8066d6a6-661e-428b-9d5c-18537a80fb43
TQID: 'https://experienceleague.adobe.com/mJM5kZPQfnWodzwQ3qDKxu1e1Oq2Y53fA2LpSB4SVSc'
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
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 8%
---
# [!DNL Analytics] トラッキングサーバーの使用 {#analytics-tracking-server}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、A4T アクティビティに[!DNL Analytics]追跡サーバーを指定する必要がある場合、その識別方法と入力する場所について説明します。

>[!ENDSHADEBOX]

古いバージョンのat.jsで[!DNL Adobe Target] （A4T）の[!DNL Adobe Analytics]を使用するアクティビティには、[!DNL Analytics] トラッキングサーバーが必要です。 [!DNL Target]からのデータが[!DNL Analytics]の正しい場所に確実に送信されるようにするには、A4Tでは、[!DNL Target]からのすべての呼び出しで[!DNL Analytics] トラッキングサーバーを送信する必要があります。 複数のトラッキングサーバーを使用する実装の場合は、ブラウザーの[!DNL Adobe Experience Platform Debugger]または開発者ツールを使用して、アクティビティに適したトラッキングサーバーを判断します。

>[!NOTE]
>
>at.js バージョン 0.9.1 （またはそれ以降）を使用したアクティビティの作成中に、トラッキングサーバーを指定する必要はありません。 at.js ライブラリはトラッキングサーバーの値を自動的に[!DNL Target]に送信するため、**[!UICONTROL 目標と設定]** ページの&#x200B;**[!UICONTROL トラッキングサーバー]** フィールドは、アクティビティの作成中に空のままにすることができます。

[!DNL Target] チームは、at.js 1.*x*&#x200B;とat.js 2.*x*&#x200B;の両方をサポートしています。 いずれかのメジャーバージョンのat.jsの最新のアップデートにアップグレードして、サポートされているバージョンが実行されていることを確認します。 詳しくは、[at.js のバージョンの詳細](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=ja){target=_blank}を参照してください。

## サーバータイプのトラッキング {#tracking-server-types}

リクエストのホスト名は、トラッキングサーバーを識別します。 次の表に、トラッキングサーバーの種類を示します。

| タイプ | それをどのように認識するか | 例 |
|---|---|---|
| ファーストパーティトラッキングサーバー | リクエストのホスト名がページのドメインと一致します。 | `adobe.com`では、`adobe.com`が1st パーティ追跡サーバーです。 |
| サードパーティ追跡サーバー | ホスト名は通常`[company].sc.omtrdc.net`で、companyは会社名で、常に`sc.omtrdc.net`で終わります。 | `[company].sc.omtrdc.net` |
| CNAMEの実装 | CNAME ファーストパーティ追跡サーバー。 | https （セキュア）要求の`sstats.adobe.com`。 http （安全でない） ページの`stats.adobe.com`。 |

## トラッキングサーバーを探す {#find-tracking-server}

アクティビティが配信されるページでトラッキングサーバーを表示して、正しいトラッキングサーバーが選択されていることを確認します。 デフォルトのトラッキングサーバーを各アカウントに指定することもできます。 デフォルトを指定または変更するには、カスタマーケアへのお問い合わせ。

### デバッガーの使用 {#use-debugger}

1. アクティビティが作成されたページから、[!DNL Adobe Experience Platform Debugger]を開きます。

   デバッガーがインストールされていない場合は、[Adobe Experience Platform Debuggerの概要](https://experienceleague.adobe.com/docs/platform-learn/data-collection/debugger/overview.html?lang=ja)を参照してください。

1. 左側のナビゲーションメニューで「**[!UICONTROL Analytics]**」をクリックします。 [!DNL Analytics] トラッキングサーバーは、デバッガーの&#x200B;**[!UICONTROL ホスト名]** セクションにあります。

   ![Screen_DebuggerTrackServ画像](assets/Screen_DebuggerTrackServ.png)

### ブラウザーの開発者用ツールの使用 {#use-developer-tools}

1. アクティビティが作成されたページから、ブラウザーの開発者ツールを開きます。 Google Chromeで、右上隅の3つの垂直方向の省略記号> **その他のツール** > **開発者ツール**&#x200B;をクリックします。

   ![Chrome開発者向けツール &#x200B;](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-dev-tools.png)

1. 「**[!UICONTROL ネットワーク]**」タブをクリックします。

1. `/ss,`にフィルターを適用して、[!DNL Analytics]要求を表示します。 トラッキングサーバーは、リクエストのホスト名です。

   ![Chrome開発者向けツールと/ss検索](/help/main/c-integrating-target-with-mac/a4t/assets/chrome-search.png)

## トラッキングサーバーに入る {#enter-tracking-server}

トラッキングサーバーを識別したら、アクティビティの設定に入力します。

1. フィールドの内容すべてをコピーします。

1. アクティビティの&#x200B;**[!UICONTROL 目標と設定]** ページの&#x200B;**[!UICONTROL レポート設定]** セクションで、**[!UICONTROL トラッキングサーバー]** フィールドにトラッキングサーバー情報を貼り付けます。

   >[!NOTE]
   >
   >「**[!UICONTROL Analytics]**」をアクティビティの「**[!UICONTROL レポートSource]**」として選択し、**[!UICONTROL トラッキングサーバー]** フィールドを使用できるようにします。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-analytics-tracking-server.md}}
