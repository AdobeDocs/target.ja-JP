---
keywords: リダイレクトオファー；リダイレクトオファーの作成；html オファーの追加；リダイレクトですべてのURL パラメーターを渡す
description: 訪問者を別のページに送信するリダイレクトオファーを作成する方法と、アクティビティに適用する方法について説明します。
title: リダイレクトオファーの作成
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: b7b960cb-5057-455b-8fab-86dd37343a04
TQID: 'https://experienceleague.adobe.com/-kFkgCCbzb34aNAxW-Q1CqmyK9rETL0qVMQeEP9JtrY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1076'
ht-degree: 1%
---
# リダイレクトオファーの作成 {#create-redirect-offers}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;訪問者を別のページに送信するリダイレクト オファーの作成方法と、アクティビティで適用する方法について説明します。

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>リダイレクトオファーを使用するテストを開始する前に、実装コンサルタントに相談してください。

リダイレクトオファーでは、ページ内のコンテンツを変更するのではなく、訪問者を別のページに送信します。 これは、A/B テストでページ Aとページ Bを比較する、2つの完全に異なるページの比較に適しています。**[!UICONTROL A/B テスト]** アクティビティには2つのエクスペリエンスがあります。1つはデフォルトページ Aを指し、もう1つはリダイレクトオファーを使用して訪問者をページ Bに送信します。

リダイレクトオファーでは、ブラウザーをリダイレクトするJavaScript コードが実行されます。 このコードは`window.location.replace();` メソッドを使用するため、訪問者がリダイレクトされるページはブラウザー履歴に保存されません。 したがって、訪問者は引き続きブラウザーの「戻る」ボタンを使用できます。 ランディングページのリファラー値を渡すには、リダイレクトオファーの代わりにHTML オファーを使用します。

>[!NOTE]
>
>* リダイレクトオファーは、**[!UICONTROL オファー]**/**[!UICONTROL コードオファー]** ページまたは[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)で作成できます。 **[!UICONTROL Visual Experience Composer]** （VEC）では作成または適用できません。これは、[!DNL Target]要求の場所にコンテンツが挿入されているためです。これは、グローバル [!DNL Target]要求には適していない可能性が高いためです。
>
>* AJAX mbox （`mboxUpdate`）ではリダイレクト オファーを使用できません。
>
>* [**[!UICONTROL Analyticsをレポートソース &#x200B;]**](/help/main/c-integrating-target-with-mac/a4t/a4t.md) （A4T）として使用するアクティビティでオファーをリダイレクトするには、最小要件を満たす実装が必要であり、さらに重要な情報が適用されます。 [&#x200B; リダイレクトオファー – A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)を参照してください。
>
>* リダイレクトするエクスペリエンスを設定するには、[URLへのリダイレクト &#x200B;](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url)を参照してください。


## リダイレクト URLとオプション {#redirect-url-and-options}

リダイレクトオファーのURLとオプションは、訪問者が送信される場所と、宛先ページに渡される情報を定義します。 このページの作成手順はどちらも使用します。

リダイレクト URLは絶対URLである必要があります。

>[!NOTE]
>
>リダイレクトオファーでは、リダイレクト URLも訪問者を同じアクティビティに認定する場合、無限ループが発生します。 ループを防ぐには、リダイレクト URLにクエリパラメーターを追加し（例：`?redirect=true`）、アクティビティオーディエンスまたはテンプレートルールでこのパラメーターが存在しないことを確認します。 その場合、訪問者はリダイレクト後にアクティビティの再選定を行いません。

リダイレクトオファーをカスタマイズするには、次のオプションを使用します。

* **[!UICONTROL すべてのURL パラメーターを含める]:**&#x200B;前のページに存在するすべてのURL パラメーターをリダイレクトされたページに反映します。

  例えば、メンズページからメンズシャツのカテゴリーページへのリダイレクトでは、訪問者がメール、バナー広告、検索広告、オーガニック広告などでサイトに到達したかどうかを追跡するURLの動的パラメーターを保持できます。 このオプションを有効にすると、`https://www.mycompany.com/mensShirts.html`のみがURL ボックスに入力されたときに、ページ `https://www.mycompany.com/mens.html?emailId=123`のリダイレクト オファーが自動的に`https://www.mycompany.com/mensShirts.html?emailId=123`になります。

* **[!UICONTROL Mbox セッション ID]:**&#x200B;を渡すと、リダイレクトに`sessionId`が自動的に含まれます。 このオプションは、別のドメインにリダイレクトする場合に必要ですが、テストは電子メールからクリックするか、あるドメインから別のドメインをクリックする場合にのみ行われます。 `sessionId`は訪問者のCookieと一致するため、訪問者は引き続き追跡され、適切なコンテンツが表示されます。

  ファーストパーティおよびサードパーティのCookieの設定により、ドメインを渡す際にmbox セッション IDを渡す必要はありません。 このIDはサードパーティ Cookieに保持されるため、URLに不要です。

## [!UICONTROL &#x200B; コードオファー] ページからリダイレクトオファーを作成します {#create-from-code-offers}

**[!UICONTROL コードオファー]** ページで作成されたリダイレクトオファーは、訪問者を別のページに送信します。例えば、A/B テストで2つの完全に異なるページを比較します。

1. 「**[!UICONTROL オファー]**」をクリックしてから、「**[!UICONTROL コードオファー]**」タブを選択します。

1. 「**[!UICONTROL オファーを作成]**」 > 「**[!UICONTROL オファーをリダイレクト]**」をクリックします。

   「オファーを作成」メニューが開き、「オファーをリダイレクト」がハイライト表示されたオファーページの「![&#x200B; コードオファー」タブ &#x200B;](assets/offer_redirect_1.png)

1. オファーのわかりやすい名前を入力します。

   わかりやすい名前を付けると、**[!UICONTROL Assets]** ライブラリでオファーをすばやく見つけることができます。

1. （条件付き） [[!DNL Target Premium]  アカウント &#x200B;](/help/main/c-intro/intro.md#premium)の場合、[&#x200B; ワークスペース &#x200B;](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace)を選択します。

1. リダイレクト先のコンテンツまたは宛先の絶対URLを入力します。

1. リダイレクトオファーをカスタマイズするオプションを選択します。 [&#x200B; リダイレクト URLとオプション &#x200B;](#redirect-url-and-options)を参照してください。

   ![名前、Workspaceおよびリダイレクト URL フィールドを含むリダイレクト オファーを作成ダイアログと、「すべてのURL パラメーターを含める」および「mbox セッション IDを渡す」トグルが強調表示されている](assets/offer_redirect_2.png)

1. 「**[!UICONTROL 作成]**」をクリックします。

## [!UICONTROL &#x200B; フォームベースのExperience Composer]でリダイレクトオファーを作成します {#create-from-form-composer}

[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)でアクティビティを構築している間にリダイレクトオファーを作成して、そのアクティビティ内の場所の訪問者を別のページに送信することもできます。

1. アクティビティの作成中に、**[!UICONTROL コンテンツ]** セクションを表示する場所を選択します。

1. **[!UICONTROL コンテンツ]** ドロップダウンリストをクリックし、**[!UICONTROL 詳細アクション]** アイコン （![詳細アクション アイコン &#x200B;](/help/main/assets/icons/MoreSmallList.svg)）をクリックしてから、**[!UICONTROL リダイレクトオファーの変更]**&#x200B;をクリックします。

   「リダイレクトの変更」オファーがハイライト表示されたフォームベースのExperience Composer内の場所の![&#x200B; コンテンツメニュー](assets/offer_redirect_3.png)

1. 「**[!UICONTROL オファーを作成]**」 > 「**[!UICONTROL オファーをリダイレクト]**」をクリックします。

   ![&#x200B; オファーを作成メニューを開き、「オファーをリダイレクト」がハイライト表示されたリダイレクトオファーの変更ダイアログ &#x200B;](assets/offer_redirect_4.png)

1. オファーのわかりやすい名前を入力します。

   わかりやすい名前を付けると、**[!UICONTROL Assets]** ライブラリでオファーをすばやく見つけることができます。

1. リダイレクト先のコンテンツまたは宛先の絶対URLを入力します。

1. リダイレクトオファーをカスタマイズするオプションを選択します。 [&#x200B; リダイレクト URLとオプション &#x200B;](#redirect-url-and-options)を参照してください。

   ![名前、Workspaceおよびリダイレクト URL フィールドを含むリダイレクト オファーを作成ダイアログと、「すべてのURL パラメーターを含める」および「mbox セッション IDを渡す」トグルが強調表示されている](assets/offer_redirect_2.png)

1. 「**[!UICONTROL 作成]**」をクリックします。

## アクティビティでのリダイレクトオファーの使用 {#use-redirect-offers}

リダイレクトオファーは、エクスペリエンスとオファーを作成するための非ビジュアルなインターフェイスである[[!UICONTROL &#x200B; フォームベースのExperience Composer]](/help/main/c-experiences/form-experience-composer.md)で適用されます。 このコンポーザーは、**[!UICONTROL Visual Experience Composer]**&#x200B;が利用できない場合や実用的でない場合（リダイレクトオファーを使用するエクスペリエンスを作成する場合など）、**[!UICONTROL A/B テスト]**、**[!UICONTROL エクスペリエンスのターゲット設定]** （XT）、**[!UICONTROL Automated Personalization]** （AP）、**[!UICONTROL Recommendations]**&#x200B;の各アクティビティで便利です。 現在、**[!UICONTROL Visual Experience Composer]** （VEC）ではリダイレクト オファーを適用できません。

1. **[!UICONTROL フォームベースのExperience Composer]**&#x200B;でアクティビティを作成または編集します。

   詳細な手順については、[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)を参照してください。

1. 場所を指定し、必要に応じてオーディエンスの絞り込みを追加します。

1. **[!UICONTROL コンテンツ]** ドロップダウンリストをクリックし、**[!UICONTROL 詳細アクション]** アイコン （![詳細アクション アイコン &#x200B;](/help/main/assets/icons/MoreSmallList.svg)）をクリックしてから、**[!UICONTROL リダイレクトオファーの変更]**&#x200B;をクリックします。

   「リダイレクトの変更」オファーがハイライト表示されたフォームベースのExperience Composer内の場所の![&#x200B; コンテンツメニュー](assets/offer_redirect_3.png)

1. 「**[!UICONTROL リダイレクトオファーの変更]**」ダイアログボックスでリダイレクトオファーを選択し、**[!UICONTROL 追加]**&#x200B;をクリックします。

   ![1つのリダイレクトオファーを選択し、「追加」ボタンをクリックしたリダイレクトオファーダイアログの変更](assets/offer_redirect_5.png)

1. アクティビティの設定を終了します。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}
