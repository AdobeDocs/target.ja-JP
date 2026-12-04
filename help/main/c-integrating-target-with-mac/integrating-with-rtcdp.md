---
keywords: Real-time Customer Data Platform;RTCDP;パーソナライズ機能;AEP オーディエンス;Adobe Experience Platform オーディエンス;プロファイル属性
description: '[!DNL Target]/[!DNL Real-Time Customer Data Platform] （RTCDP）統合を使用して、より豊富な顧客データとより効果的なパーソナライゼーションを提供する方法について説明します。'
title: Real-Time Customer Data Platformとの統合
feature: Integrations
role: User, Admin, Developer
level: Intermediate
exl-id: 1c066b62-91a2-4b8c-807a-3cc56fca7778
TQID: https://experienceleague.adobe.com/0Zw98ulFxHFH-PdV8tmocpOXYCKR2ciKtqFKwD44iiM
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
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1141'
ht-degree: 40%
---
# [!DNL Real-Time Customer Data Platform] との統合 {#rtcdp-integration}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Target]/[!DNL Real-Time Customer Data Platform] （RTCDP）統合が、より豊富な顧客データを提供し、より効果的なパーソナライゼーションを実現する方法について説明します。これには、実装シナリオ、セグメント評価時間、プロファイル属性、ビデオなどが含まれます。

>[!ENDSHADEBOX]

## 概要 {#overview}

[!DNL Real-Time Customer Data Platform]（RTCDP）は、[!DNL Adobe Experience Platform] にビルドされ、企業が複数のエンタープライズソースから既知の匿名データを統合するのに役立ちます。 RTCDPなら、あらゆるチャネルやデバイスをまたいで、パーソナライズされた顧客体験をリアルタイムで提供するのに利用できる顧客プロファイルを構築できます。

RTCDPについて詳しくは、[Real-Time Customer Data Platformの概要](https://experienceleague.adobe.com/docs/experience-platform/rtcdp/overview.html?lang=ja){target=_blank}を参照してください。

>[!NOTE]
>
>このページでは、[!DNL Target]/RTCDPの統合に焦点を当てています。 2026年8月現在、Experience Platform宛先カタログの基になる&#x200B;**[!UICONTROL Adobe Target]**&#x200B;の宛先は、Real-Time CDPを持たない[!DNL Adobe Journey Optimizer]の組織でも利用できます。 各エンタイトルメント タイプで使用できる機能について詳しくは、[&#x200B; エンタイトルメント &#x200B;](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=ja#entitlement){target=_blank}を参照してください。

主な機能は以下のとおりです。

* エッジにおける Real-Time CDP/[!DNL Adobe Experience Platform] と [!DNL Target] の直接統合（[!DNL Audience Core services] への依存を排除 - AAM）
* ガバナンスとポリシーの適用が可能な&#x200B;**[!UICONTROL Target Edge Destinations Card]**
* Real-time CDP セグメントと共有プロファイル属性

## 実装シナリオ {#implementation-scenarios}

次の表に、ソリューションと実装方法の組み合わせごとに使用可能なパーソナライゼーションのユースケースのタイプ（次のセッションまたは同じページ）を示します。

| 実装 | 解決策 | ユースケース有効 |
| --- | --- | --- |
| **[!UICONTROL at.js]** | [!DNL Adobe Audience Manager]（AAM）と [!DNL Target] | 次のセッションのパーソナライズ機能 |
| **[!UICONTROL at.js]** | [!DNL RTCDP]（Premium または Ultimate）と [!DNL Target] | 次のセッションのパーソナライズ機能 |
| **[!UICONTROL at.js]** | [!DNL RTCDP]（任意の SKU）、[!DNL AAM]、[!DNL Target] | 次のセッションのパーソナライズ機能 |
| [!DNL Adobe Experience Platform Web SDK] または [!DNL Experience Platform Server-Side API] | [!DNL RTCDP]（任意の SKU）と [!DNL Target] | <ul><li>次のセッションのパーソナライズ機能</li><li>エッジを介した同じページのパーソナライズ機能</li><li>セグメントの共有時に適用されるガバナンス</li></ul> |
| [!DNL Adobe Experience Platform Web SDK] または [!DNL Experience Platform Server-Side API] | [!DNL RTCDP]（任意の SKU）、[!DNL AAM]、[!DNL Target] | <ul><li>次のセッションのパーソナライズ機能<ul><li>[!DNL AAM] セグメント</li><li>[!DNL AAM] を介したサードパーティセグメント</li></ul></li><li>エッジを介した同じページのパーソナライズ機能<ul><li>[!DNL RTCDP] セグメント</li><li>セグメントの共有時に適用されるガバナンス</li></ul></li></ul> |
| **[!UICONTROL at.js]**&#x200B;と[!DNL Platform Web SDK]の混在 | [!DNL RTCDP]（任意の SKU）と [!DNL Target] | <ul><li>次のセッションのパーソナライズ機能<ul><li>**[!UICONTROL at.js]**&#x200B;のすべてのページ</li></ul></li><li>同じページのパーソナライズ機能<ul><li>[!DNL Platform Web SDK] を使用するすべてのページの場合</li></ul></li></ul> |
| **[!UICONTROL at.js]**&#x200B;と[!DNL Platform Web SDK]の混在 | [!DNL RTCDP]（任意の SKU）、[!DNL AAM]、[!DNL Target] | <ul><li>次のセッションのパーソナライズ機能<ul><li>**[!UICONTROL at.js]**&#x200B;のすべてのページ</li><li>[!DNL AAM] セグメント</li><li>[!DNL AAM] を介したサードパーティセグメント</li></ul></li></ul> |

## セグメント評価時間 {#segment-evaluation-time}

次の表は、様々な実装シナリオから発生するイベントのセグメント評価時間を示しています。

| シナリオ | エッジセグメント（ミリ秒評価） | ストリーミングセグメント（分単位の評価） | バッチセグメント評価 |
| --- | --- | --- | --- |
| [!DNL Adobe Experience Platform] SDK からのイベント／データ | ○ | ○ | 該当なし |
| **[!UICONTROL at.js]**&#x200B;からのイベント | × | ○ | 該当なし |
| [!DNL Target Mobile] SDK からのイベント | × | ○ | 該当なし |
| バッチアップロードからのイベント | × | × | ○ |
| オフラインデータ（ストリーム）からのイベント | × | ○ | ○ |

## [!DNL Adobe Experience Platform] のオーディエンスの使用 {#aep}

[!DNL Adobe Experience Platform]で作成された[&#x200B; オーディエンス &#x200B;](/help/main/c-target/c-audiences/audiences.md)を使用すると、よりインパクトのあるパーソナライゼーションにつながる、より豊富な顧客データが得られます。

[!DNL Target] を [!DNL Real-Time Customer Data Platform] に接続することで、顧客は web パーソナライゼーションを強化できます。 この統合により、以前は[!DNL Target]がアクセスできなかった可能性のある新しいセグメントが開かれ、顧客のweb訪問の最初のページでリアルタイムのミリ秒単位のパーソナライゼーションが可能になります。 [!DNL Adobe Experience Platform]で作成されたオーディエンスとプロファイル属性を使用すると、利用可能なデータポイントが拡張され、より詳細なパーソナライゼーションが可能になります。

この統合により、Real-Time CDP での主なユースケースのロックが解除されます。

* 同じページ／次のヒットのパーソナライズ化
* 初回／不明なユーザーのパーソナライズ化

## Real-Time CDP プロファイル属性の [!DNL Target] との共有 {#rtcdp-profile-attributes}

Real-Time CDP プロファイル属性は、HTML オファーおよび [JSON オファー](/help/main/c-experiences/c-manage-content/create-json-offer.md)で使用するために [!DNL Target] と共有できます。

### 機能の制限事項と考慮事項 {#limitations}

次の点に留意してください。

* 特定のオファー内の属性は、同じ&#x200B;**[!UICONTROL Experience Platform]** サンドボックスから取得する必要があります。 つまり、オファーに異なる&#x200B;**[!UICONTROL Experience Platform]** サンドボックスの属性を含めることはできません。
* 特定のオファー内の属性は、異なるソースから取得できます。つまり、[!DNL Target] プロファイルと&#x200B;**[!UICONTROL Experience Platform]** プロファイルです。 つまり、[!DNL Target]から来るか、**[!UICONTROL Experience Platform]** プロファイルから来るかを問わず、属性を組み合わせることができます。
* オファーを定義する場合、属性に明示的な値がない場合に備えて、**[!UICONTROL Real-Time CDP プロファイル属性]**&#x200B;にデフォルト値を割り当てることができます。 例えば、パーソナライゼーションサービスで使用されている属性が同意ポリシーやガバナンスポリシーによってブロックされている場合は、代わりにデフォルト値を使用できます。
* [!DNL Target]は、オファーで使用される[!DNL Adobe Experience Platform] プロファイル属性の「文字列」データタイプのみをサポートしています。 「マップ」および「配列」タイプの属性はまだサポートされていません。

### JSON サンプルのユースケース {#json-sample}

オンラインマーケターは、リアルタイムのパーソナライゼーションを提供するために、AEP/統合プロファイルが[!DNL Target]と属性値を共有することを望んでいます。 **[!UICONTROL Real-Time CDP プロファイル属性]**&#x200B;を使用すると、**[!UICONTROL Experience Platform]**&#x200B;属性の値を、トークンの置換を使用して[!DNL Target] オファーに表示できます。 例えば、顧客のお気に入りの色に応じたパーソナライゼーションは`${aep.profile.favoriteColor}`を使用し、ロイヤルティ層とロイヤルティポイント値はトークン `${aep.loyalty.tier}`と`${aep.loyalty.points}`を使用します。

AEP/統合プロファイル属性を[!DNL Target]と共有するJSON オファーは、次のように作成されます。

1. [JSON オファーの作成中](/help/main/c-experiences/c-manage-content/create-json-offer.md)、**[!UICONTROL プロファイルサンドボックス名の選択]** リストから、目的のサンドボックスを選択します。

1. **[!UICONTROL プロファイル属性を選択]** リストから、目的の属性を選択します。

1. （オプション）「**[!UICONTROL デフォルト値を挿入]**」リストから、目的の値を選択します。

1. 「**[!UICONTROL Add]**」をクリックします。

## 詳細情報 {#more-information}

詳しくは、次のトピックを参照してください。

* [宛先リリースノート](https://experienceleague.adobe.com/docs/experience-platform/release-notes/latest.html?lang=ja#destinations){target=_blank}
* [同じページおよび次のページのパーソナライゼーションのパーソナライゼーション宛先の設定](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/configure-personalization-destinations.html?lang=ja){target=_blank}
* [Adobe Target 接続](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/personalization/adobe-target-connection.html?lang=ja){target=_blank}
* [属性のマップ](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-profile-request-destinations.html?lang=ja#map-attributes){target=_blank}
* [エッジのパーソナライゼーション宛先に対するオーディエンスのアクティブ化](https://experienceleague.adobe.com/docs/experience-platform/destinations/ui/activate/activate-edge-personalization-destinations.html?lang=ja){target=_blank}
* [&#x200B; [!DNL Adobe Target] およびカスタム Personalizationの宛先を通じた同一ページおよび次ページのパーソナライゼーション](https://experienceleague.adobe.com/docs/experience-platform/destinations/destinations-faq.html?lang=ja#same-next-page-personalization){target=_blank}

## ビデオおよびブログ投稿 {#videos-blogs}

次のビデオとブログ投稿では、[!DNL Target]およびRTCDPでの高度なパーソナライゼーションについて詳しく説明しています。

+++ ビデオ：Real-Time CDP と [!DNL Adobe Target] による次のヒットのパーソナライゼーション

このビデオでは、[!DNL Real-Time Customer Data Platform]と[!DNL Adobe Target]の次のヒットをパーソナライズする方法を説明します。 [!DNL Real-Time CDP]の[!DNL Adobe Target]宛先では、[!DNL Adobe Target]の[!DNL Experience Platform] セグメントを、ガバナンスとプライバシーをサポートした同ページのパーソナライゼーションと次ページのパーソナライゼーションに使用できます。

詳しくは、[Real-Time CDPとAdobe Targetを使用した次のヒットのパーソナライゼーション &#x200B;](https://experienceleague.adobe.com/docs/platform-learn/tutorials/experience-cloud/next-hit-personalization.html?lang=ja){target=_blank}を参照してください。

>[!VIDEO](https://video.tv.adobe.com/v/342979?captions=jpn&quality=12&learn=on)

+++

+++ ビデオ：[!DNL Real-Time Customer Data Platform] での [!DNL Adobe Target] の宛先の設定

このビデオでは、[!DNL Real-Time CDP]から[!DNL Target]までのセグメントとプロファイル属性の送信を開始するように、[!DNL Real-Time Customer Data Platform]の[!DNL Adobe Target]宛先を設定する方法を示します。

>[!VIDEO](https://video.tv.adobe.com/v/3449794/?captions=jpn&learn=on)

+++

+++ ビデオ：セグメントとプロファイル属性のアクティブ化

このビデオでは、[!DNL Adobe Real-Time Customer Data Platform]から[!DNL Adobe Target]までのセグメントとプロファイル属性をアクティブ化して、web サイト、モバイルアプリ、その他のデジタルプロパティでリアルタイムにパーソナライズされたコンテンツを表示する方法を説明します。

>[!VIDEO](https://video.tv.adobe.com/v/3447356/?captions=jpn&learn=on)

+++

+++ ビデオ：[!DNL Target] での [!DNL Real-Time CDP] セグメントの使用

このビデオでは、[!DNL Adobe Target]の[!DNL Real-Time Customer Data Platform] セグメントを使用して、web サイトとモバイルアプリでパーソナライズされたエクスペリエンスを配信する方法を説明します。

>[!VIDEO](https://video.tv.adobe.com/v/3446828/?captions=jpn&learn=on)

+++

+++ ビデオ：[!DNL Adobe Target] での [!DNL Real-Time CDP] プロファイル属性の使用

このビデオでは、[!DNL Adobe Target]の[!DNL Adobe Real-Time Customer Data Platform]個のプロファイル属性を使用して、web サイトとモバイルアプリでパーソナライズされたエクスペリエンスを配信する方法を説明します。

>[!VIDEO](https://video.tv.adobe.com/v/3451894/?captions=jpn&learn=on)

+++

+++ [!DNL Adobe Target] のブログとビデオ：同じページの強化されたパーソナライゼーション

[[!DNL Adobe]様が [!DNL Adobe Target] および [!DNL Real-time Customer Data Platform]の同一ページ拡張Personalizationを発表しました](https://blog.adobe.com/en/publish/2021/10/05/adobe-announces-same-page-enhanced-personalization-with-adobe-target-real-time-customer-data-platform){target=_blank}

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-integrating-with-rtcdp.md}}
