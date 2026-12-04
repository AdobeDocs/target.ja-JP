---
keywords: リモートオファー；キャッシュされたコンテンツ；動的コンテンツ；url タイプ
description: '[!DNL Target]外でホストされるコンテンツを配信するリモート オファーを作成する方法、およびキャッシュされたリモート オファーと動的なリモート オファーの選択方法について説明します。'
title: リモートオファーを作成
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: 6a5283ee-c1fb-49f7-8e7f-c23ccde26ade
TQID: 'https://experienceleague.adobe.com/maKcis5ROOKMcc3-axxGv1qJIQzC6o-Qc-Cjl8clQ1I'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1278'
ht-degree: 6%
---
# リモートオファーを作成 {#create-remote-offers}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Target]以外でホストされているコンテンツを配信するリモート オファーを作成する方法と、キャッシュされたリモート オファーと動的なリモート オファーを選択する方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target]外でホストされているコンテンツは、リモート オファーに保持されます。 [!DNL Target]さんがこのコンテンツを参照し、web サイトに配信します。 コンテンツは、使いやすさやセキュリティ上の理由から、コンテンツ管理システム（CMS）または別のシステムに格納できます。

リモートオファーの例には、次のようなものがあります。

* クロスセルのさまざまなバージョン
* 動的な買い物かごのメッセージ
* フォーム
* カルキュレーター
* 金利の更新
* 電子メール
* キオスク
* 音声アシスタント

>[!NOTE]
>
>リモートオファーは、**[!UICONTROL オファー]**/**[!UICONTROL コードオファー]** ページまたは[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)で作成できます。 **[!UICONTROL Visual Experience Composer]** （VEC）では作成または適用できません。これは、[!DNL Target]要求の場所にコンテンツが挿入されているためです。これは、グローバル [!DNL Target]要求には適していない可能性が高いためです。

## リモートオファーのベストプラクティス {#section_7718512D08E14121B6F6B8C38134F4BC}

アクティビティのリモートオファーには、次のベストプラクティスが適用されます。

* リモートオファーは、次の場所でサポートされています。

  * A/B アクティビティ
  * エクスペリエンスのターゲット設定（XT）アクティビティ
  * フォームベースワークフロー

* 次の場所では、リモートオファーはサポートされていません。

  * [&#x200B; プレミアム機能](/help/main/c-intro/intro.md#premium):Automated Personalization（AP）、自動ターゲット、および推奨事項
  * VECに依存し、VECはリモート オファーをサポートしないMultivariate Testing（MVT）

* オファーが[!DNL Target]要求と同じドメインに存在する場合、**[!UICONTROL オンサイトキャッシュ]** オプションを使用すると、オファーの場所の相対URLを許可できます。 アクティビティがステージングサーバーから実稼動環境に移動しても、URLを手動で変更することなくコンテンツにアクセスできます。

* サーバーによって動的に生成されたデータを含むテストの場合は、**[!UICONTROL オンサイト動的]** オプションが適切な選択肢になる可能性があります。
* 既存のリモートオファーコンテンツの外観のみをテストするには、**[!UICONTROL Visual Experience Composer]**&#x200B;を使用して、コンテンツ管理システムから返されるコンテンツの外観を変更します。
* [&#x200B; リモート オファー選択マトリックス &#x200B;](#reference_B23BEDD29DDD47709A7651AFD27E776B)は、特定のケースに最適なオファーの種類を選択するのに役立ちます。 ご不明な点は、アカウント担当者にお問い合わせください。

## [!UICONTROL &#x200B; オンサイトキャッシュ &#x200B;]および[!UICONTROL &#x200B; オンサイト動的] URL {#url-type}

リモートオファーのURL タイプによって、コンテンツが[!DNL Target]から提供されるか、それをホストするシステムから提供されるかが決まります。

### [!UICONTROL &#x200B; オンサイトキャッシュ済み] URL {#onsite-cached}

キャッシュされたリモート オファーのコンテンツは[!DNL Target]から提供されます。

2時間ごとに、[!DNL Target]はリモート URLでコンテンツを取得し、[!DNL Target]内に保存します。 訪問者がリモート オファーを含むエクスペリエンスを持つサイトを読み込むと、[!DNL Target]がオファーを配信します。

キャッシュされたリモート オファーは、セキュリティを強化します。[!DNL Target]にログインしているユーザーは、コンテンツを変更できません。 コンテンツを変更するには、コンテンツ管理システムまたは他のシステムにログインして、そこで変更する必要があります。

キャッシュされたリモートオファーは、絶対URLまたは相対URLを受け入れます。

### [!UICONTROL &#x200B; オンサイトの動的] URL {#onsite-dynamic}

動的なリモート オファーは、[!DNL Target]からではなく、コンテンツ管理システムまたは他のシステムから提供されます。

訪問者がサイトを読み込むたびに[!DNL Target]によって定期的にキャッシュおよび配信されるコンテンツの代わりに、動的リモートオファーは、コンテンツをホストするシステムを呼び出します。 その呼び出しで特定の情報を渡すことができるため、返されるオファーは、ユーザーごとに動的または異なる可能性があります。 例えば、ユーザーが動的なリモートオファーを含むエクスペリエンスを使用してクレジットカードのweb サイトにログインすると、ユーザーのアカウント情報を含むパラメーターをURLに渡すことができます。 続いて、web サイトは口座残高などの利用者固有の情報を提供できます。

1つ以上の[!DNL Target]要求または要求パラメーターを追加するには、「**[!UICONTROL パラメーターを追加]**」をクリックします。

### ダイナミックリモートオファーの仕組み {#concept_CC2A969420B34364A9FA78C1CE251818}

動的なリモートオファーでは、サイトの動的ページテクノロジーを使用して、オファーに値を渡します。

オファーは、ページのレンダリング後に実行されます。 非表示のiFrameがデータを収集し、フレームからコピーして、渡された値を持つページに挿入します。

![訪問者のブラウザー、web サイト、Target間の動的なリモート オファーの5つのステップの図](assets/remote_offer_howitworks_2.png)

1. 訪問者のブラウザーは、サーバーにページをリクエストします。
1. ブラウザーは、mboxを含むページをレンダリングします。
1. `mboxCreate`呼び出しには、動的コンテンツのレンダリングに必要なパラメーターが含まれています。
1. [!DNL Target]は、動的コンテンツの場所とそのパラメーターを含むURLを返し、mbox領域にiFrameを設定します。
1. ブラウザーはURLをリクエストし、ページ内のコンテンツをレンダリングします。

### リモートオファーの選択指標 {#reference_B23BEDD29DDD47709A7651AFD27E776B}

リモートオファー選択マトリックスは、選択するリモートオファーのタイプを決定するのに役立ちます：**[!UICONTROL オンサイトキャッシュ]**&#x200B;または&#x200B;**[!UICONTROL オンサイトダイナミック]**。

| 機能 | オンサイトのキャッシュ | オンサイトの動的 |
|--- |--- |--- |
| 訪問者がリクエストするたびに更新 | × | ○ |
| コンテンツの更新 | 2時間ごとにキャッシュ | リクエストのたびにすぐに更新 |
| 読み込み時間 | 高速 | リクエスト処理が原因となり低速 |
| ページ上での JavaScript の確認 | ○ | 不可（URL 経由で渡すことは可能） |
| オファーへの JavaScript の追加 | ○ | ○ |
| オファーの URL | 絶対的または相対的 | 相対 |
| リクエストするコンピューター | Adobe サーバー | 訪問者のCookieを保持する訪問者のコンピューター |

## [!UICONTROL &#x200B; コードオファー] ページからリモートオファーを作成します {#create-from-code-offers}

**[!UICONTROL Code Offers]** ページで作成されたリモート オファーは、CMSまたは別のシステムでホストされているコンテンツを参照するため、[!DNL Target]はアクティビティでこのコンテンツを配信できます。

1. 「**[!UICONTROL オファー]**」をクリックしてから、「**[!UICONTROL コードオファー]**」タブを選択します。
1. 「**[!UICONTROL オファーを作成]**」 > 「**[!UICONTROL リモートオファー]**」をクリックします。

   ![1つのリダイレクトオファーを選択し、「追加」ボタンをクリックしたリダイレクトオファーダイアログの変更](assets/remote_offer_2.png)

1. 「**[!UICONTROL リモートオファーを作成]**」ダイアログで、オファーのわかりやすい名前を入力します。

   わかりやすい名前を付けると、**[!UICONTROL Offers]** ライブラリでオファーをすばやく見つけることができます。

1. （条件付き） [[!DNL Target Premium]  アカウント &#x200B;](/help/main/c-intro/intro.md#premium)の場合、[&#x200B; ワークスペース &#x200B;](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace)を選択します。

1. URL タイプ（**[!UICONTROL オンサイトキャッシュ]**&#x200B;または&#x200B;**[!UICONTROL オンサイトダイナミック]**）を選択します。 [&#x200B; オンサイトのキャッシュ済みURLとオンサイトの動的URL](#url-type)を参照してください。

   ![1つのリダイレクトオファーを選択し、「追加」ボタンをクリックしたリダイレクトオファーダイアログの変更](assets/remote_offer_1.png)

1. オファーのリモート URLを入力します。

1. 「**[!UICONTROL 作成]**」をクリックします。

## [!UICONTROL &#x200B; フォームベースのExperience Composer]でリモートオファーを作成する {#create-from-form-composer}

[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)でアクティビティを構築している間に、リモートオファーを作成して、ホストされているコンテンツをそのアクティビティの場所で直接使用することもできます。

1. アクティビティの作成中に、**[!UICONTROL コンテンツ]** セクションを表示する場所を選択します。

1. **[!UICONTROL コンテンツ]** ドロップダウンリストをクリックし、**[!UICONTROL 詳細アクション]** アイコン （![詳細アクション アイコン &#x200B;](/help/main/assets/icons/MoreSmallList.svg)）をクリックしてから、**[!UICONTROL リモートオファーの変更]**&#x200B;をクリックします。

   ![1つのリダイレクトオファーを選択し、「追加」ボタンをクリックしたリダイレクトオファーダイアログの変更](assets/remote_offer_3.png)

1. 「**[!UICONTROL オファーを作成]**」 > 「**[!UICONTROL リモートオファー]**」をクリックします。

   ![1つのリダイレクトオファーを選択し、「追加」ボタンをクリックしたリダイレクトオファーダイアログの変更](assets/remote_offer_4.png)

1. オファーのわかりやすい名前を入力します。

   わかりやすい名前を付けると、**[!UICONTROL Assets]** ライブラリでオファーをすばやく見つけることができます。

1. （条件付き） [[!DNL Target Premium]  アカウント &#x200B;](/help/main/c-intro/intro.md#premium)の場合、[&#x200B; ワークスペース &#x200B;](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#create-workspace)を選択します。

1. URL タイプ（**[!UICONTROL オンサイトキャッシュ]**&#x200B;または&#x200B;**[!UICONTROL オンサイトダイナミック]**）を選択します。 [&#x200B; オンサイトのキャッシュ済みURLとオンサイトの動的URL](#url-type)を参照してください。

   ![1つのリダイレクトオファーを選択し、「追加」ボタンをクリックしたリダイレクトオファーダイアログの変更](assets/remote_offer_1.png)

1. オファーのリモート URLを入力します。

1. 「**[!UICONTROL 作成]**」をクリックします。

## アクティビティでのリモートオファーの使用 {#use-remote-offers}

[[!UICONTROL &#x200B; フォームベースのExperience Composer]](/help/main/c-experiences/form-experience-composer.md)を使用して、リモートのオファーを適用します。これは、エクスペリエンスとオファーを作成するための視覚的ではないインターフェイスです。 このコンポーザーは、**[!UICONTROL Visual Experience Composer]**&#x200B;が利用できない場合や実用的でない場合（例：リモートオファーを使用するエクスペリエンスを作成する場合など）、**[!UICONTROL A/B テスト]**、**[!UICONTROL Experience Targeting]** （XT）、**[!UICONTROL Automated Personalization]** （AP）、**[!UICONTROL Recommendations]**&#x200B;の各アクティビティで便利です。 現在、**[!UICONTROL Visual Experience Composer]** （VEC）ではリモート オファーを適用できません。

1. **[!UICONTROL フォームベースのExperience Composer]**&#x200B;でアクティビティを作成または編集します。

   詳細な手順については、[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)を参照してください。

1. 場所を指定し、必要に応じてオーディエンスの絞り込みを追加します。

1. **[!UICONTROL コンテンツ]** ドロップダウンリストをクリックし、**[!UICONTROL 詳細アクション]** アイコン （![詳細アクション アイコン &#x200B;](/help/main/assets/icons/MoreSmallList.svg)）をクリックしてから、**[!UICONTROL リモートオファーの変更]**&#x200B;をクリックします。

   ![1つのリダイレクトオファーを選択し、「追加」ボタンをクリックしたリダイレクトオファーダイアログの変更](assets/remote_offer_3.png)

1. **[!UICONTROL リモートオファーを変更]** ダイアログボックスでリモートオファーをSelectし、**[!UICONTROL 追加]**&#x200B;をクリックします。

1. アクティビティの設定を終了します。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}
