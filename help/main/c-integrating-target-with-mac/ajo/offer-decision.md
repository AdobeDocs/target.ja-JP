---
keywords: visual experience composer オプション；experience composer オプション；experience オプション；オファー決定；オファー決定；ajo;journey optimizer
description: '[!DNL Adobe Journey Optimizer]で作成したオファー決定をアクティビティに追加する方法を説明します。'
title: オファーの決定を使用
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
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1008'
ht-degree: 2%
---
# オファーの決定を使用 {#offer-decision}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Journey Optimizer]で作成したオファー決定を[!DNL Target] アクティビティに追加する方法（要件、サンプルユースケース、制限事項を含む）について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Journey Optimizer]件の[!DNL Adobe Target]件のオファー決定により、webおよびモバイル上の訪問者に対して次善のオファーを決定して配信します。

[!DNL Adobe Journey Optimizer]で作成されたオファー決定は、**[!UICONTROL Visual Experience Composer]** （VEC）または&#x200B;**[!UICONTROL Form-Based Composer]**&#x200B;のいずれかを使用して[!DNL Target]のインバウンドチャネルで訪問者にパーソナライズされたオファーをテストして配信するために、[!DNL Target]のアクティビティ（**[!UICONTROL A/B テスト]**&#x200B;または&#x200B;**[!UICONTROL Experience Targeting]**）に追加できます。

[!DNL Adobe Journey Optimizer]とオファーの決定について詳しくは、[Journey Optimizerの使用を開始](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/get-started.html?lang=ja)および[意思決定管理について](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/get-started-decision/starting-offer-decisioning.html?lang=ja)を参照してください。

## 要件 {#requirements}

次の要件は、[!DNL Target]でのオファー決定の使用に適用されます。

| 要件 | 詳細 |
|---|---|
| 実装 | [!DNL Adobe Target Standard]または[!DNL Adobe Target Premium]が[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=ja){target=_blank}を使用して実装されました。 [!DNL Target]がat.jsまたはその他の[!DNL Target] SDKで実装されている場合、この機能は使用できません。 |
| [!DNL Adobe Journey Optimizer] | [!DNL Adobe Journey Optimizer Ultimate] （AJO + Offer Decisioning）、または[!DNL Adobe Experience Platform]と&#x200B;**[!UICONTROL Offer Decisioning]** application service アドオン。 |
| アクティビティのタイプ | [!DNL Target]/[!DNL Adobe Journey Optimizer]統合では、[手動&#x200B;**[!UICONTROL A/B テスト &#x200B;]**](/help/main/c-activities/t-test-ab/test-ab.md#types)および[**[!UICONTROL &#x200B; エクスペリエンスのターゲット設定]**](/help/main/c-activities/t-experience-target/experience-target.md) （XT）アクティビティのみをサポートしています。 この機能は、他のアクティビティタイプでは使用できません。 |

## 使用例 {#sample-use-cases}

次の例は、[!DNL Target]/[!DNL Adobe Journey Optimizer]統合を使用して、[!DNL Target] アクティビティでオファー決定を配信する方法を示しています。

### スポーツマーチャンダイジング

スポーツリーグのマーケターが、（デスクトップとモバイルの両方のweb サイトの）ホームページでコンテンツをパーソナライズしたいと考えています。 コンテンツは複数のディメンションに基づいてパーソナライズされ、関連するフランチャイズ商品を購入するためのオファーが表示されます。 寸法は次のとおりです。

* 訪問者のお気に入りのチームは
* 最近のアスリートや選手のアクティビティ（チームの移動、契約の更新、怪我など）

たとえば、ドルトムント、フランクフルト、ボーフムの各地域と、これらのチームの暗黙的および明示的なファンであるユーザーには、パーソナライズされた体験が提供されます。 マーケターは、指標として、商品サイトへの訪問とクリックを重視します。

マーケターは、デフォルトのエクスペリエンスとパーソナライズされたエクスペリエンスの間の&#x200B;**[!UICONTROL A/B テスト]** アクティビティ（50/50の分割）をデザインします（これには、各地域とチームに対するオファーのオファー決定が含まれます）。 このアクティビティは、パーソナライズされたエクスペリエンスと制御のコンバージョンと上昇率を決定します。

### ゲームストリーミングプラットフォーム

ゲーム企業のマーケターは、ドイツ、フランス、メキシコ、ブラジルなど、様々な地域のデスクトップ PCやモバイルユーザーに、ゲームストリーミングプラットフォーム向けにパーソナライズされたオファーを提供したいと考えています。 訪問者がこれらの地域からデスクトップまたはモバイルサイトにアクセスすると、ゲームストリーミングのオファーが現地の言語で、対応する価格で現地の通貨で配信されます。

[!DNL Adobe Journey Optimizer]では、対象の地域ごとにパーソナライズされたホームページ ヒーローオファーを作成し、デフォルトのホームページ ヒーローオファーを含むフォールバックオファーを作成できます。 これらのオファーとその適格性ルールを組み込んだオファー決定を作成できます。 次に、[!DNL Target]で[!DNL Experience Targeting] （XT）アクティビティを作成し、そのオファー決定をデスクトップまたはモバイルサイトに挿入して、訪問者にパーソナライズされたエクスペリエンスを提供できます。

## オファー決定を使用するエクスペリエンスの作成 {#create-experience}

パーソナライズされたオファーをテストして配信するには、[!DNL Target] アクティビティのエクスペリエンスにオファー決定を追加します。

1. **[!UICONTROL Visual Experience Composer]** （VEC）で手動&#x200B;**[!UICONTROL A/B テスト]**&#x200B;または&#x200B;**[!UICONTROL Experience Targeting]** （XT）アクティビティを編集または作成する際に、ページ要素をクリックして[&#x200B; オプションメニュー](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)を表示します。

   Visual Experience Composerの![&#x200B; オプション メニュー](assets/options-menu1.png)

   >[!NOTE]
   >
   >**[!UICONTROL Offer Decisions]**&#x200B;を使用するエクスペリエンスは、[**[!UICONTROL &#x200B; フォームベースのExperience Composer]**](/help/main/c-experiences/form-experience-composer.md)でも作成できます。

1. 「**[!UICONTROL コンテンツを置き換え]**」をクリックし、「**[!UICONTROL オファー決定]**」をクリックします。

   **[!UICONTROL オファー決定]** オプションは、[手動&#x200B;**[!UICONTROL A/B テスト &#x200B;]**](/help/main/c-activities/t-test-ab/test-ab.md#types)または[**[!UICONTROL &#x200B; エクスペリエンスのターゲット設定]**](/help/main/c-activities/t-experience-target/experience-target.md) （XT）アクティビティの編集または作成時にのみ使用できます。 このオプションは、他のアクティビティタイプでは使用できません。 メニューで使用できるオプションは、選択した要素によって異なります。

   Visual Experience Composerの![&#x200B; オプション メニュー](assets/options-menu.png)

1. VECの右側にある&#x200B;**[!UICONTROL オファー決定を追加]** パネルで、目的のサンドボックスを選択し、**[!UICONTROL オファー決定を選択]**&#x200B;をクリックします。

   [!DNL Adobe Experience Platform]の[&#x200B; サンドボックス &#x200B;](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/overview.html?lang=ja){target=_blank}は、インスタンスを仮想環境に分割します。 例えば、実稼動環境とステージング環境が存在する場合があります。 [!DNL Adobe Journey Optimizer]の[&#x200B; プレースメント &#x200B;](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/create-components/creating-placements.html?lang=ja){target=_blank}は、適切なオファーコンテンツを適切な場所に表示するのに役立ちます。

   オファー決定を追加ダイアログボックスの![&#x200B; サンドボックスと配置ドロップダウンリスト &#x200B;](/help/main/c-integrating-target-with-mac/ajo/assets/sandbox-placement.png)

1. 目的のオファーのプレースメントとオファーの決定を選択し、**[!UICONTROL 追加]**&#x200B;をクリックします。

   ![&#x200B; オファー決定ダイアログボックスを選択](/help/main/c-integrating-target-with-mac/ajo/assets/select-offer-decision.png)

1. Web サイトがVECに表示され、新しく作成されたオファー決定が&#x200B;**[!UICONTROL 変更]** パネルに表示されます。 **[!UICONTROL オファー決定]** レールの下部にある&#x200B;**[!UICONTROL オファーのプレビュー]**&#x200B;の下にあるオファーをクリックすると、オファーの決定を確認できます。

   <!--You can examine the various offers contained in the offer by clicking the appropriate icon at the bottom of the [!UICONTROL Offer Preview] dialog box, including the fallback offer. A fallback offer is the default offer displayed when a visitor is not eligible for any of the personalized offers in the collection.-->

   ![&#x200B; オファープレビュー](assets/offer-preview2.png)

1. 3部構成のガイド付きワークフローの&#x200B;**[!UICONTROL ターゲティング]**&#x200B;および&#x200B;**[!UICONTROL 目標と設定]**&#x200B;の手順を完了して、アクティビティの作成を完了します。

   >[!IMPORTANT]
   >
   >[!DNL Target] アクティビティがパーソナライズされていることを確認するには、現在のアクティビティの開始日と終了日が、[!DNL Adobe Journey Optimizer]のオファー決定の開始日と終了日と一致していることを確認してください。 [!DNL Target]の開始日と終了日がオファー決定の日付範囲外である場合、デフォルトの[!DNL Target] コンテンツが訪問者に表示されます。

## メモと制限事項 {#limitations}

オファーの決定を操作する際には、次の情報を考慮してください。

* [[!UICONTROL &#x200B; レポートソースとしてのAnalytics]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) （A4T）は、オファー決定がアクティビティで使用されている場合は使用できません。 アクティビティでオファーの決定が使用されている場合、アクティビティの設定中に&#x200B;**[!UICONTROL 目標と設定]** ページのレポートソースとして[!DNL Target]を選択します。
* text/html コンテンツタイプのオファーは、deliveryURL コンテンツ配信をサポートしていません。 deliveryURLは、[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)でのみサポートされます。この場合、クライアントはコンテンツの明示的な取得と作成を担当します。
* [!DNL Target] レポートでは、オファー決定レベルのレポートは提供されていません。
* オファー決定を含む[!DNL Target]個のエクスペリエンスの[QA リンク &#x200B;](/help/main/c-activities/c-activity-qa/activity-qa.md)を視覚化すると、これらのオファー決定の[!DNL Adobe Journey Optimizer]で設定された頻度の上限に影響します。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-offer-decision.md}}
