---
keywords: レコメンデーション
description: '[!DNL Target] （A4T）のAnalyticsの実装要件と、この統合を実装する前に考慮すべき事項について説明します。'
title: at.jsでA4Tを実装する前に
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 1c98b20b-4dd1-4011-b0cd-5096471af095
TQID: 'https://experienceleague.adobe.com/KtHxPpwI1XiyK-Wz8BegBgsBfdPpcW8f9v08jCgVv0k'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '924'
ht-degree: 13%
---
# at.js を使用して Analytics for Target（A4T）を実装する前に {#before-implement-a4t}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、at.jsで[!DNL Analytics for Target] （A4T）を実装する前に、ライブラリのバージョン、プロビジョニング手順、データ収集の変更を確認できます。

>[!ENDSHADEBOX]

[!DNL Adobe Target] （A4T）のレポートソースとして[!DNL Adobe Analytics]を有効にすると、データ収集プロセスのいくつかの側面が変更されます。 次の節を確認すると、統合を使用するかどうかを決定し、レポート作成プロセスに対する影響を評価するのに役立ちます。

>[!NOTE]
>
>このページは、at.js実装にのみ適用されます。 [!DNL Adobe Experience Platform Web SDK]を使用したTarget向け&#x200B;**[!UICONTROL Analytics for Target]** （A4T）の実装について詳しくは、[Target向けAdobe Analytics （A4T）のExperience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/a4t/overview-a4t.html?lang=ja){target=_blank}へのログインを参照してください。

## 実装の必要システム構成 {#section_A0D2EF18033D4C3997B08A6EBB34C17A}

A4T統合には、次のライブラリバージョンまたはそれ以降のバージョンが必要です。 必要なバージョンは、リダイレクトオファーをA4Tで使用するかどうかに応じて異なり、行は操作の順序に従います。

| ライブラリ | リダイレクトオファーなし | リダイレクトオファーで |
|---|---|---|
| [!DNL Experience Cloud Visitor ID Service] （visitorAPI.js） | 1.8.0 | 2.3.0 |
| [!DNL Adobe Target] （at.js） | 0.9.1 | 1.6.2 |
| Adobe Analytics （appMeasurement.js） | 1.7.0 | 2.1 |

at.js 1.8.0+ および at.js 2.x+ は、Adobe Audience Manager（AAM）パラメーターを渡す際、2.5.0 よりも古いバージョンの訪問者 API では動作しなくなりました。

>[!NOTE]
>
>リストされているバージョンは、A4Tの実装に必要な&#x200B;**最小** at.js バージョンです。 [!DNL Target] チームは、現在のバージョンと2番目の最新バージョンの2つのバージョンのみを[!DNL at.js]で管理しています。 サポートされているバージョンを実行するには、必要に応じて[!DNL at.js]をアップグレードします。 各バージョンについて詳しくは、[at.js バージョンの詳細](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=ja){target=_blank}を参照してください。

ライブラリのダウンロードとデプロイメントの手順は、[Analytics for Target Implementation](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)で確認できます。 [!DNL Platform Web SDK]を使用したA4Tの実装について詳しくは、[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=ja){target=_blank}を参照してください。

## プロビジョニング {#provisioning}

[!DNL Analytics]がレポートソースとして選択されている場合、統合は新しいアクティビティで有効になります。 このページで説明した実装の変更が行われた後も、既存のアクティビティは影響を受けません。

[!DNL Analytics]を[!DNL Target]のレポートソースとして設定するには、いくつかの実装ステップと、その後のプロビジョニングステップが含まれます。 導入前にプロセス全体を読むことをお勧めします。 手順が完了したら、アカウントの統合が有効になると、[!DNL Analytics]をレポートソースとして使用できます。

>[!IMPORTANT]
>
>A4Tを使用する前に、統合のアカウントをプロビジョニングする必要があります。 プロビジョニングをリクエストするには、[Marketing Cloud統合プロビジョニングフォーム &#x200B;](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}を使用します。 プロビジョニングのプロセスには、最大で 5 営業日かかる場合があります。

### 共有オーディエンス {#shared-audiences}

プロビジョニングフォームには、「**[!UICONTROL プロビジョニングを要求している機能]**?」の下の「**[!UICONTROL 共有オーディエンス]**」オプションが含まれています。 フォームに入力する前に、次の情報に注意してください。

![リクエストフォーム](/help/main/c-integrating-target-with-mac/a4t/assets/request-form.png)

**[!UICONTROL 共有オーディエンス]**&#x200B;をリクエストすると、**[!UICONTROL Target]**&#x200B;と&#x200B;**[!UICONTROL Adobe Audience Manager]** （AAM）が情報を共有できるようになります（この場合はオーディエンス）。

>[!IMPORTANT]
>
>**[!UICONTROL Target]**&#x200B;とAAMの連携には追加費用が発生します。 AAMでの各&#x200B;**[!UICONTROL Target]**&#x200B;呼び出しには課金されます。

## データ収集の変更 {#data-collection-changes}

次の節では、統合が訪問者の識別、データ [!DNL Analytics]の待ち時間、およびA4Tが依存する補足IDにどのような影響を与えるかを説明します。

### 訪問者 ID サービス {#visitor-id-service}

[!DNL Visitor ID service] は、[!DNL Adobe Experience Cloud] をまたいで共有 [!DNL Visitor ID] を作成します。 [!DNL Target] mboxPC IDまたは[!DNL Audience Manager] UUIDは置き換えられませんが、[!DNL Analytics]が新規訪問者を識別する方法は置き換えられます。 サービスが正しく設定されると、再訪問[!DNL Analytics]人の訪問者も古い[!DNL Analytics] IDで識別されます。 また、[!DNL Target] mboxPCidは無傷のままであるため、[!DNL Visitor ID service]にアップグレードしても[!DNL Target]訪問者プロファイルデータが失われることはありません。

[!DNL Visitor ID service]は、[!DNL Analytics]および[!DNL Target] ページコードの前に実行する必要があります。 他のすべての [!DNL Experience Cloud] ソリューションのタグの上に `VisitorAPI.js` が表示されていることを確認してください。

### 遅延 {#section_9489BE6FD21641A4844E591711E3F813}

統合が有効になると、[!DNL Analytics]の遅延がさらに5 ～ 10分増加します。 この増加により、[!DNL Analytics]と[!DNL Target]のデータを同じヒットに保存できるようになり、ページとサイトセクションごとにアクティビティを分類できます。

この増加は、ライブストリームおよびリアルタイムレポートを含む[!DNL Analytics]のすべてのサービスとツールに反映され、次のシナリオに適用されます。

* ライブストリーム、リアルタイムレポートおよびAPI リクエスト、およびトラフィック変数の現在のデータの場合、追加データ IDを持つヒットのみが遅延されます。
* コンバージョン指標、最終版データ、データフィードに関する現在のデータでは、すべてのヒットが5～7分遅れます。

統合が完全に実装されていない場合でも、[!DNL Experience Cloud]訪問者ID サービスが実装された後に、待ち時間の増加が開始されます。

### 追加の ID {#section_2C1F745A2B7D41FE9E30915539226E3A}

A4Tが正しく機能するためには、A4T アクティビティがコンテンツの配信または目標指標の記録に使用する[!DNL Target]呼び出しごとに、補足IDを共有する対応する[!DNL Analytics] ヒットが必要です。

[!DNL Analytics]と[!DNL Target]の両方のデータを含むヒットには、追加のデータ IDが含まれます。 このIDは、[Adobe Experience Cloud Debugger](https://experienceleague.adobe.com/docs/debugger/using/experience-cloud-debugger.html?lang=ja)で`sdid` パラメーター（例：`sdid=2F3C18E511F618CC-45F83E994AEE93A0`）として表示されます。 IDは、次の条件を満たすたびに生成されます。

* 訪問者ID サービスが実装されます。

[&#x200B; トラブルシューティング &#x200B;](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md)の場合、[!DNL Analytics]回のヒット時に補足IDが存在することを確認します。

## クライアントサイド分析ログ {#client-side}

at.jsで[!DNL Experience Cloud Visitor ID Service]とappMeasurement.jsがページ上にある場合、適切な補足IDがページから含まれている限り、[!DNL Analytics]と[!DNL Target]はレポートと分析のためにバックエンドでイベントを正しくステッチします。 A4Tが正しく機能するために追加の操作は必要ありません。

場合によっては、[!DNL Target]に関連する分析データを[!DNL Analytics]に送信するタイミングと方法をより詳細に制御する必要があります。 例えば、社内分析ツールは内部目的で使用できますが、組織の他のメンバーが引き続き[!DNL Analytics]をビジュアルレポートソースとして使用できるように、そのツールを通じてデータを[!DNL Analytics]に送信する必要があります。 詳細については、[at.js](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#section_73961BAD5BB4430A95E073DE5C026277)の実装手順で、すべてのサイトページでat.jsを参照する手順を参照してください。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-before-implement.md}}
