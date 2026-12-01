---
keywords: 概要およびリファレンス
description: Adobe [!DNL Target]とAdobe Campaignを使用してメールコンテンツを最適化する方法について説明します。
title: Target と Adobe Campaign の統合
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 605b8fe4-e32f-43bc-9131-245008b655e1
TQID: https://experienceleague.adobe.com/RMW9ijj8UqzrDr1-PKwwfw5aWfH4YmtSi1HR7rLDSZ4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '422'
ht-degree: 29%
---
# [!DNL Target]とAdobe Campaignの統合 {#campaign-target-integration}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Target]と[!DNL Adobe Campaign]が連携してメールコンテンツを最適化する方法について説明します。これには、制限や、[!DNL Target]のオファーをメールに含める手順が含まれます。

>[!ENDSHADEBOX]

[!DNL Target] （[!DNL Adobe Campaign]付き）は、メールコンテンツを最適化します。 [!DNL Target]にリダイレクト オファーが作成され、[!DNL Adobe Campaign]がメール オファーを管理します。 例えば、男性と女性の受信者に対して、異なるオファーを表示できます。

## 統合の仕組み {#how-it-works}

電子メールを開いた際に、統合が実施されます。 お客様が電子メールを開くと、[!DNL Target]への呼び出しが行われ、コンテンツの動的バージョンが表示されます。 コンテンツは、すべてのブラウザーでサポートされる静的な画像で構成されます。 [!DNL Target]は、オーディエンスレベルまたはセッションレベルでオファーに対する反応を追跡し、そのデータは[!DNL Target]件のレポートで利用できます。

[!DNL Target]は次のデータを追跡できます：

* ユーザーエージェント
* IP アドレス
* 地理的な場所
* [!DNL Target]の訪問者IDに関連付けられているセグメント （法的承認が必要です）
* [!DNL Campaign] データマートからのデータ

両方のソリューションを使用して、統合のさまざまな部分を設定します。

| 解決策 | 統合の一部 |
|---|---|
| [!DNL Target] | 生の箱と体験 |
| [!DNL Campaign] | 配信 |

>[!NOTE]
>
>rawboxと[!DNL Target]を使用する場合は、[Target に mbox 呼び出しを送信する権限のあるホストを指定する許可リストの作成](/help/main/administrating-target/hosts.md#allowlist)の重要なセキュリティ通知を参照してください。

## 制限事項 {#limitations}

統合には次の制限があります。

* コンテンツは、画像しか使用できないため、パーソナライズできません。
* トラッキングは[!DNL Adobe Campaign]で統合されていません。
* 統合されたユーザーエクスペリエンスは存在しません。

## 始める前に {#section_FF19BF1BCA064260930BF6C141313B0E}

[!DNL Adobe Campaign]を使用してターゲット電子メール オファーを設定する前に、[!DNL Target]で次の設定を行います。

* 2つ以上の[!DNL Target] リダイレクト オファー

  [&#x200B; リダイレクトオファーの作成](/help/main/c-experiences/c-manage-content/offer-redirect.md)を参照してください。

* 各オファーのエクスペリエンスと目的の[成功指標](/help/main/c-activities/r-success-metrics/success-metrics.md)を含む[!DNL Target] アクティビティ。

  [URL にリダイレクト](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md)を参照してください。

統合の[!DNL Campaign]部分を設定する前に、[!DNL Target]でアクティビティを開始します。

## [!DNL Adobe Campaign]件の電子メールに[!DNL Target]件のオファーを含める {#section_B201BBE27A704E18AF0D553F35695837}

[!DNL Target]件のオファーが、[!DNL Adobe Target]様が提供する動的画像として[!DNL Adobe Campaign]のメールに含まれています。

1. [!DNL Adobe Campaign]にメールを作成します。

1. 電子メールのプロパティで、**[!UICONTROL 含める]**／**[!UICONTROL Adobe Target によって提供される動的画像]**&#x200B;をクリックします。

1. 共有アセットからデフォルト画像を選択します。

1. 場所（rawbox）を指定します。

1. 受信者の性別など、その他の決定パラメーターを追加します。

1. 各オファーに少なくとも 1 人の受信者を選択して（この場合、男性および女性）、電子メールをプレビューします。

1. [!DNL Campaign]で、アクティビティとテナントの名前を制御するために使用する[!DNL Target] Edge サーバーを定義します。

1. [!DNL Experience Cloud]のリソースにアクセスできるように、[!DNL Adobe Experience Cloud]に使用する外部アカウントを指定してください。

詳しくは、[!DNL Adobe Campaign] ドキュメントを参照してください。

## ビデオ：[!DNL Target]と[!DNL Campaign]の統合 {#video}

>[!VIDEO](https://video.tv.adobe.com/v/3508007?captions=jpn)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-campaign-and-target.md}}
