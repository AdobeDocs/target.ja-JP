---
keywords: visual experience composer オプション；experience composer オプション；experience オプション；オファー決定；オファー決定；ajo;journey optimizer
description: '[!DNL Adobe Journey Optimizer]で作成したオファー決定をアクティビティに追加する方法を説明します。'
title: オファー決定機能の利用方法？
feature: Integrations
role: User
level: Intermediate
exl-id: cec46d5c-bb5e-4cc9-8785-370f158d3f8e
badge: label="レガシー" type="Informative"
TQID: https://experienceleague.adobe.com/xEae4As4rNbPv-an3Iu8PCMzxftSAmN4iu0PEq6VDFQ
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1019'
ht-degree: 2%
---
# オファーの決定を使用

[!DNL Adobe Target]と[!DNL Adobe Journey Optimizer]件のオファー決定を使用して、webとモバイル上の訪問者に対する次善のオファーを決定し、配信します。

[!DNL Adobe Journey Optimizer]で作成されたオファー決定を[!DNL Target] アクティビティ（手動[!UICONTROL A/B テスト &#x200B;]または[!UICONTROL &#x200B; エクスペリエンスのターゲット設定]）に追加するには、[!UICONTROL Visual Experience Composer] （VEC）または[!UICONTROL &#x200B; フォームベースのComposer]を使用します。これにより、[!DNL Target]を利用したインバウンドチャネルで、訪問者にパーソナライズされたオファーをテストして配信できます。

[!DNL Adobe Journey Optimizer]とオファーの決定について詳しくは、*[!DNL Journey Optimizer]* ドキュメントの次のトピックを参照してください。

* [Journey Optimizer入門](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/get-started.html?lang=ja)

* [意思決定管理について](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/get-started-decision/starting-offer-decisioning.html?lang=ja)

## 前提条件

[!DNL Target]でオファー決定を使用するには、次のものが必要です。

* [!DNL Adobe Target Standard]または[!DNL Adobe Target Premium]が[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=ja){target=_blank}を使用して実装されました。

  at.jsまたはその他の[!DNL Target] SDKを使用して[!DNL Target]を実装する場合、この機能は使用できません。

* [!DNL Adobe Journey Optimizer Ultimate] （AJO + Offer Decisioning）または[!DNL Adobe Experience Platform]と[!UICONTROL Offer Decisioning] application service アドオン。

## 使用例

次の例は、[!DNL Target]/[!DNL Adobe Journey Optimizer]統合を使用して、[!DNL Target] アクティビティでオファー決定を使用する方法の使用例です。

### スポーツマーチャンダイジング

スポーツリーグのマーケターとして、ホームページ（デスクトップとモバイルの両方のweb サイト）でコンテンツをパーソナライズしたいと考えています。 複数のディメンションにもとづいてコンテンツをパーソナライズし、ショッピング関連のフランチャイズ商品にオファーを提示します。 次の項目に関心があります。

* 訪問者のお気に入りチーム
* 最近のアスリート/選手のアクティビティ（チームの移動、契約の更新、怪我など）

例えば、ドルトムント、フランクフルト、ボーフムの各地域と、これらのチームの暗黙的および明示的なファンであるユーザーに対して、パーソナライズされたエクスペリエンスを提供します。 指標として、商品サイトへの訪問数とクリック数を確認します。

デフォルトのエクスペリエンスとパーソナライズされたエクスペリエンスの間で[!UICONTROL A/B テスト &#x200B;] アクティビティ（50/50の分割）をデザインする場合（これには、各地域とチームに対するオファーのオファー決定が含まれます）。 このアクティビティを使用して、パーソナライズされたエクスペリエンスと制御のコンバージョンと上昇率を決定します。

### ゲームストリーミングプラットフォーム

ゲーム企業のマーケターは、ドイツ、フランス、メキシコ、ブラジルなど、様々な地域のデスクトップ PCやモバイルユーザー向けに、ゲームストリーミングプラットフォームのパーソナライズされたオファーを提供する必要があります。 訪問者がこれらの地域からデスクトップまたはモバイルのweb サイトにアクセスする場合、現地の言語でゲームストリーミングのオファーと、現地通貨に対応する価格を提供する必要があります。

[!DNL Adobe Journey Optimizer]では、ターゲット地域ごとにパーソナライズされたホームページ ヒーローオファーと、デフォルトのホームページ ヒーローオファーを含むフォールバックオファーを作成できます。 その後、これらのオファーとその適格性ルールを組み込んだオファー決定を作成できます。 次に、[!DNL Target]で、[!DNL Experience Targeting] （XT） アクティビティを作成し、そのオファー決定をデスクトップまたはモバイル web サイトに挿入して、訪問者にパーソナライズされたエクスペリエンスを提供できます。

## オファー決定を使用するエクスペリエンスを作成します。

1. [!UICONTROL Visual Experience Composer] （VEC）で手動[!UICONTROL A/B テスト &#x200B;]または[!UICONTROL Experience Targeting] （XT）アクティビティを編集または作成する際に、ページ要素をクリックして[&#x200B; オプションメニュー](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)を表示します。

   Visual Experience Composerの![&#x200B; オプション メニュー](assets/options-menu1.png)

   >[!NOTE]
   >
   >[[!UICONTROL &#x200B; フォームベースのExperience Composer]](/help/main/c-experiences/form-experience-composer.md)で[!UICONTROL Offer Decisions]を使用するエクスペリエンスを作成することもできます。

1. 「**[!UICONTROL コンテンツを置き換え]**」をクリックし、「**[!UICONTROL オファー決定]**」をクリックします。

   [!UICONTROL &#x200B; オファー決定] オプションは、[手動[!UICONTROL A/B テスト &#x200B;]](/help/main/c-activities/t-test-ab/test-ab.md#types)または[[!UICONTROL &#x200B; エクスペリエンスのターゲット設定]](/help/main/c-activities/t-experience-target/experience-target.md) （XT）アクティビティの編集または作成時にのみ使用できます。 このオプションは、他のアクティビティタイプでは使用できません。 メニューで使用できるオプションは、選択した要素によって異なります。

   Visual Experience Composerの![&#x200B; オプション メニュー](assets/options-menu.png)

1. VECの右側にある「**[!UICONTROL オファー決定を追加]**」パネルで、目的のサンドボックスを選択し、「オファー決定を選択」をクリックします。

   [!DNL Adobe Experience Platform]の[&#x200B; サンドボックス &#x200B;](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/overview.html?lang=ja){target=_blank}を使用すると、インスタンスを仮想環境に分割できます。 たとえば、実稼動環境とステージング環境があるとします。 [!DNL Adobe Journey Optimizer]の[&#x200B; プレースメント &#x200B;](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/create-components/creating-placements.html?lang=ja){target=_blank}は、適切なオファーコンテンツを適切な場所に表示するのに役立ちます。

   オファー決定を追加ダイアログボックスの![&#x200B; サンドボックスと配置ドロップダウンリスト &#x200B;](/help/main/c-integrating-target-with-mac/ajo/assets/sandbox-placement.png)

1. 目的のオファーのプレースメントとオファーの決定を選択し、**[!UICONTROL 追加]**&#x200B;をクリックします。

   ![&#x200B; オファー決定ダイアログボックスを選択](/help/main/c-integrating-target-with-mac/ajo/assets/select-offer-decision.png)

   Web サイトがVECに表示され、新しく作成されたオファー決定が[!UICONTROL 変更] パネルに表示されます。 [!UICONTROL &#x200B; オファー決定] パネルの下部にある[!UICONTROL &#x200B; オファーのプレビュー]の下にあるオファーをクリックして、オファーの決定を確認できます。

   <!--You can examine the various offers contained in the offer by clicking the appropriate icon at the bottom of the [!UICONTROL Offer Preview] dialog box, including the fallback offer. A fallback offer is the default offer displayed when a visitor is not eligible for any of the personalized offers in the collection.-->

   ![&#x200B; オファープレビュー](assets/offer-preview2.png)

1. 3部構成のガイド付きワークフローの[!UICONTROL &#x200B; ターゲティング &#x200B;]および[!UICONTROL 目標と設定]の手順を完了して、アクティビティの作成を完了します。

   >[!IMPORTANT]
   >
   >[!DNL Target] アクティビティがパーソナライズされていることを確認するには、現在のアクティビティの開始日/終了日が[!DNL Adobe Journey Optimizer]のオファー決定の開始日/終了日と一致していることを確認してください。 [!DNL Target]の開始日/終了日がオファー決定の開始日/終了日範囲外の場合、デフォルトの[!DNL Target] コンテンツが訪問者に表示されます。

## メモと制限事項

オファーの決定を操作する際には、次の情報を考慮してください。

* Offer Decisioning統合は、[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=ja){target=_blank}に基づいて[!DNL Target]実装で機能します。 この機能は、at.jsまたはその他の[!DNL Target] SDKを使用して[!DNL Target]を実装する場合は使用できません。

* [!DNL Target]/[!DNL Adobe Journey Optimizer]統合では、[手動[!UICONTROL A/B テスト &#x200B;]](/help/main/c-activities/t-test-ab/test-ab.md#types)および[[!UICONTROL &#x200B; エクスペリエンスのターゲット設定]](/help/main/c-activities/t-experience-target/experience-target.md) （XT）アクティビティのみをサポートしています。 この機能は、他のアクティビティタイプでは使用できません。

* アクティビティでオファー決定を使用している場合、[[!UICONTROL Analyticsをレポートソース &#x200B;]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) （A4T）として使用することはできません。 アクティビティでオファー決定を使用する場合は、アクティビティのセットアップ中に[!UICONTROL 目標と設定] ページのレポートソースとして[!DNL Target]を選択します。

* text/html コンテンツタイプのオファーは、deliveryURL コンテンツ配信をサポートしていません。 deliveryURLは、[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)を通じてサポートされますが、これは、クライアントがコンテンツの明示的な取得と作成を担当する場合に限られます。

* [!DNL Target] レポートでは、オファー決定レベルのレポートは提供されていません。

* オファー決定を含む[!DNL Target]個のエクスペリエンスの[QA リンク &#x200B;](/help/main/c-activities/c-activity-qa/activity-qa.md)を視覚化すると、これらのオファー決定の[!DNL Adobe Journey Optimizer]で設定された頻度の上限に影響します。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-offer-decision.md}}
