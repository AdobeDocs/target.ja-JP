---
keywords: ajo;adobe journey optimizer;adobe journey optimizer targetとの統合；レコメンデーション；ターゲットレコメンデーション；統合
description: '[!DNL Adobe Target Recommendations]を[!DNL Adobe Journey Optimizer]と統合します。'
title: Target RecommendationsとAdobe Journey Optimizerの統合
feature: Integrations
role: User
level: Intermediate
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ja#premium newtab=true" tooltip="Target Premium に含まれる機能を確認してください。"
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ja#beta newtab=true" tooltip="[!DNL Adobe Target]のBeta機能について。"
hide: true
hidefromtoc: true
exl-id: 81bbbd51-47fc-4e23-a1cb-7c18fea1c159
TQID: https://experienceleague.adobe.com/JA--Ll80bDZwn9WtGqIb-z3YxyJLOvOYPzuhZeKA17w
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '701'
ht-degree: 5%
---
# [!DNL Adobe Target Recommendations]と[!DNL Adobe Journey Optimizer]の統合 {#recs-ajo-integration}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Target Recommendations]と[!DNL Adobe Journey Optimizer]の統合方法（要件と使用例を含む）について説明します。

>[!ENDSHADEBOX]

このページでは、[!DNL Adobe Target Recommendations]と[!DNL Adobe Journey Optimizer]を統合して、連続性があり、コンテキストに即して、パーソナライズされた顧客体験を提供するためのユースケースとガイダンスを提供します。

この統合により、コンバージョンを促進し、パーソナライズされたレコメンデーションを含むメールメッセージの影響を把握することができます。

## 要件 {#requirements}

次の要件は、[!DNL Target Recommendations]と[!DNL Adobe Journey Optimizer]の統合に適用されます。

| 要件 | 詳細 |
|---|---|
| [!DNL Adobe Target] | [[!DNL Adobe Target Premium]](/help/main/c-intro/intro.md#premium)は[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/ja/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}を使用して実装されました。 この機能は、[!DNL Target Standard] ライセンスでは利用できないか、[!DNL Target]がat.jsまたはその他の[!DNL Target] SDKで実装されている場合は利用できません。 |
| [!DNL Adobe Journey Optimizer] | [[!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target=_blank} をクリックしてレポートスイートを変更することもできます。 |

## 使用例 {#sample-use-cases}

次の使用例は、[!DNL Target Recommendations]と[!DNL Adobe Journey Optimizer]を統合する場合に考えられる使用例の一部です。

### カート放棄後にパーソナライズされた電子メール

カートの放棄後、[!DNL Adobe Journey Optimizer]からパーソナライズされたメールが送信されます。 このユースケースは、顧客がweb サイトにアクセスし、ショッピングカートに商品を追加し、購入プロセスを完了することなくサイトを離れることに基づいています。

指定された期間（数時間または1日）が経過すると、[!DNL Journey Optimizer]のカスタムアクションは、[!DNL Target Recommendations]に電話して、[&#x200B; カートベースのレコメンデーション &#x200B;](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md) アルゴリズムを使用して、放棄されたショッピングカートの内容を決定します。 その後、[!DNL Journey Optimizer]は、購入プロセスが完了しなかったことを知らせるパーソナライズされた電子メールを、放棄されたアイテムの画像とリンクとともに訪問者に送信します。

例えば、訪問者がアパレル企業のweb サイトにアクセスし、ショッピングカートに冬用のコート 2枚とスウェットシャツ 1枚を追加したとします。 訪問者はその後、気が散ってweb サイトを離れたり、購入に自信がなくブラウザーやアプリを閉じたりします。

### サイト訪問後に一括メールを送信して、閲覧された項目を訪問者にリマインドする

サイト訪問後に[!DNL Adobe Journey Optimizer]から一括メールが送信され、どの項目が表示されたかを訪問者に通知します。 このユースケースは、訪問者がweb サイトにアクセスし、さまざまな商品を閲覧し、ショッピングカートに商品を追加することなくサイトやアプリを離れることに基づいています。

指定された期間が経過すると、各訪問者の[!DNL Adobe Experience Cloud Identifier] （ECID）、各訪問者の[!DNL Target] プロファイル、および[&#x200B; ユーザーベースの](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md) アルゴリズムを使用して、各訪問者が閲覧した項目を決定するために[!DNL Target Recommendations]に対してカスタムアクションが呼び出されます。 [!DNL Journey Optimizer]次に、[!DNL Adobe Journey Optimizer]は、資格のあるオーディエンスの各メンバーに、訪問者が閲覧したアイテムへの画像とリンクを含むパーソナライズされた電子メールを送信して、訪問者に再訪問と購入を依頼します。

このシナリオでは、**[!UICONTROL Experience Cloud訪問者ID]** （ECID）と各訪問者の[!DNL Target] プロファイルの内容を使用して、最近表示されたアルゴリズムに基づいてレコメンデーションを生成します。

例えば、訪問者が小売企業のweb サイトにアクセスし、複数の腕時計を閲覧したとします。 この訪問者の[!DNL Target] プロファイルが、閲覧済みの時計のリストで更新されます。 ECIDと訪問者の[!DNL Target] プロファイルを使用して、[!DNL Target]様が[!DNL Journey Optimizer]様にレコメンデーションを送信します。 次に、[!DNL Journey Optimizer]は、最近閲覧したアルゴリズムを使用して、この訪問者が閲覧した時計の画像とリンクを含むメールを送信します。 別の訪問者には、その訪問者が閲覧したアイテムの画像とリンクが含まれたパーソナライズされたメールが届きます。 各メールメッセージは、訪問者一人ひとりにパーソナライズされています。

### サイト訪問後に適格な訪問者に一括メールを送信し、人気のある商品を提案

[!DNL Adobe Journey Optimizer]は、サイト訪問後に適格な訪問者に一括メールを送信して、人気のあるアイテムを提案します。 このユースケースは、訪問者がweb サイトにアクセスしたものの、特定の項目が表示されなかったことに基づいています。 特定のオーディエンスに適格なすべての訪問者にメールが一括で送信されます。

例えば、訪問者は特定の時計を閲覧しません。 例えば、訪問者がサイト内をクリックし、カテゴリーページやブログ記事を閲覧したとします。 その結果、[!DNL Target] プロファイルには、最近閲覧した項目に関する特定の情報がありません。 このような状況では、[!DNL Target Recommendations]は[&#x200B; バックアップの推奨事項](/help/main/c-recommendations/c-algorithms/backup-recs.md)を使用して、web サイト上の人気アイテムの画像とリンクを含むメールを[!DNL Journey Optimizer]が送信して、訪問者が再訪問して購入できるようにします。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-recs-ajo-integration.md}}
