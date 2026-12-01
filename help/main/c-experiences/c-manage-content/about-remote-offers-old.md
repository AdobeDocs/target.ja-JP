---
keywords: リモートオファー；リモートオファー選択マトリックス；キャッシュされたコンテンツ；動的コンテンツ；url タイプ
description: Adobe [!DNL Target]でリモートオファーを使用して、外部コンテンツ（CMSまたはその他のシステムのコンテンツ）をホストする方法を説明します。 リモートオファーを利用する理由。
title: リモートオファーの作成方法
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: 6a5283ee-c1fb-49f7-8e7f-c23ccde26ade
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
source-git-commit: 227570cabfbc788a00fff746867b0ddb01569605
workflow-type: tm+mt
source-wordcount: '1107'
ht-degree: 38%
---
# リモートオファーを作成

リモートオファーを使用すると、[!DNL Adobe Target] 外にあり、[!DNL Target] が参照してユーザーのウェブサイトに提供するコンテンツをホスティングすることができます。 このコンテンツは、使いやすさやセキュリティ上の理由から、コンテンツ管理（CMS）システムやその他のシステムに保存されている場合があります。

>[!NOTE]
>
>リモートオファーは、[!UICONTROL &#x200B; オファー]/[!UICONTROL &#x200B; コードオファー] ページまたは[Forms ベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)で作成できます。 Visual Experience Composer （VEC）でリモート オファーを作成または適用することはできません。 コンテンツは[!DNL Target] リクエストの場所に挿入されるため、これらはグローバル [!DNL Target] リクエストには適していない可能性が高くなります。
>
>[!DNL Target Classic]には、同様の機能が含まれています：[!UICONTROL &#x200B; サイトでのオファー]および[!UICONTROL 外部テストのオファー&amp;ターゲット &#x200B;]。

リモートオファーの例をいくつか挙げます。

* 様々なバージョンのクロス販売
* 動的な買い物かごのメッセージ
* フォーム
* カルキュレーター
* 金利の更新
* 電子メール
* キオスク
* 音声アシスタント

## リモートオファーのベストプラクティス {#section_7718512D08E14121B6F6B8C38134F4BC}

アクティビティでリモートオファーを使用する際のベストプラクティス：

* オファーが[!DNL Target] リクエストと同じドメインに存在する場合、[!UICONTROL Cached] オプションを使用すると、オファーの場所を説明する際に相対URLを使用できます。

  つまり、ステージングサーバーから実稼動サーバーにアクティビティを移動する際、URL を手動で変更しなくても、そのコンテンツに自動的にアクセスできるようになります。

* サーバーが動的に生成するデータでテストをおこなう場合は、「[!UICONTROL 動的]」オプションを選択することをお勧めします。
* 既存のリモートオファーコンテンツの外見のテストをおこなう予定であれば、[!UICONTROL Visual Experience Composer] を使用し、コンテンツ管理システムから戻されるコンテンツの外観と操作性を変更します。
* 特定のケースに最適なオファーを選択するには、[Remote Offer Selection Matrix](#reference_B23BEDD29DDD47709A7651AFD27E776B) （以下）を使用してください。 ご質問がある場合は、アカウント担当者にお問い合わせください。

## コードオファーページからリモートオファーを作成する

1. 「**[!UICONTROL オファー]**」をクリックしてから、「**[!UICONTROL コードオファー]**」タブを選択します。

   ![&#x200B; オファー/ コードオファー](/help/main/c-experiences/c-manage-content/assets/offers-code-offers.png)

1. **[!UICONTROL 作成]**／**[!UICONTROL リモートオファー]**&#x200B;をクリックします。

   ![&#x200B; リモートオファーダイアログボックスを作成](/help/main/c-experiences/c-manage-content/assets/remote_offer_ui.png)

1. オファーのわかりやすい名前を入力します。

   わかりやすい名前を付けると、後で [!UICONTROL アセット] ライブラリからオファーをすばやく見つけることができます。

1. リダイレクト URL タイプを指定します。

   詳しくは、以下の「[&#x200B; リダイレクト URL タイプ：キャッシュ済み」または「動的](#url-type)」を参照してください。

1. リモートオファーのリモート URLを指定します。

1. 「**[!UICONTROL Save]**」をクリックします。

## フォームベースのExperience Composerを使用したリモートオファーの作成

1. [&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)を使用してアクティビティを作成する際に、**[!UICONTROL コンテンツ]** セクションを表示する場所を選択します。

   フォームベースのExperience Composerの![&#x200B; コンテンツセクション &#x200B;](/help/main/c-experiences/c-manage-content/assets/form-based-content.png)

1. 「**[!UICONTROL デフォルトコンテンツ]**」ドロップダウンリストをクリックし、「**[!UICONTROL リモートオファーの変更]**」をクリックします。

   ![&#x200B; リモートオファーオプションの変更](/help/main/c-experiences/c-manage-content/assets/change-remote-offer.png)

1. **[!UICONTROL 作成]**／**[!UICONTROL リモートオファー]**&#x200B;をクリックします。

   ![&#x200B; リモートオファーダイアログボックスを作成](/help/main/c-experiences/c-manage-content/assets/remote_offer_ui.png)

1. オファーのわかりやすい名前を入力します。

   わかりやすい名前を付けると、後で [!UICONTROL アセット] ライブラリからオファーをすばやく見つけることができます。

1. リダイレクト URL タイプを指定します。

   詳しくは、以下の「[&#x200B; リダイレクト URL タイプ：キャッシュ済み」または「動的](#url-type)」を参照してください。

1. リモートオファーのリモート URLを指定します。

1. 「**[!UICONTROL Save]**」をクリックします。

## リダイレクト URL タイプ：キャッシュまたは動的 {#url-type}

次の情報は、2つのオプションの違いを理解するのに役立ちます。

### キャッシュ URL

キャッシュされたリモート オファーのコンテンツは[!DNL Target]から提供されます。

2時間ごとに、[!DNL Target]はリモート URLでコンテンツを取得し、そのコンテンツを[!DNL Target]内に保存します。 訪問者がリモート オファーを含むエクスペリエンスを含むサイトを読み込むと、そのオファーは[!DNL Target]様によって配信されます。

[!DNL Target]にログインしたユーザーがコンテンツを変更できないため、キャッシュされたリモート オファーはセキュリティを強化します。 コンテンツを変更するには、コンテンツ管理または他のシステムにログインしてそこでコンテンツを変更する必要があります。

キャッシュされたリモートオファーには、絶対または相対 URL を指定することができます。

### 動的URL

動的なリモート オファーは、[!DNL Target]からではなく、コンテンツ管理またはその他のシステムから提供されます。

訪問者がリモートオファーを含むエクスペリエンスを含むサイトを読み込むたびに、コンテンツを定期的にキャッシュしてから[!DNL Target]によって配信することは望ましくないかもしれません。 代わりに、コンテンツをホストしているシステムを呼び出し、返されるオファーがユーザーごとに動的（または異なる）ように、特定の情報を渡す可能性があります。 例えば、あるユーザーが、動的リモートオファーのエクスペリエンスを含むクレジットカード用ウェブサイトにログインしたら、そのユーザーのアカウント情報をパラメーターとして URL に渡すことができます。 そうすると、ウェブサイトは、アカウントの残高など、ユーザーに特化した情報を提供することができます。

「**[!UICONTROL パラメーターを追加]**」をクリックして、1つ以上の[!DNL Target]要求または要求パラメーターを追加できます。

## アクティビティでのリモートオファーの使用

[!UICONTROL &#x200B; フォームベースのExperience Composer]を使用してリモート オファーを適用する必要があります。 現在、VECを使用してリモート オファーを適用することはできません。

[!DNL Adobe Target] [!UICONTROL &#x200B; フォームベースのExperience Composer]は、[!UICONTROL A/B テスト &#x200B;]、[!UICONTROL &#x200B; エクスペリエンスのターゲット設定] （XT）、[!UICONTROL Automated Personalization] （AP）、[!UICONTROL Recommendations]のアクティビティで使用できるビジュアル以外のエクスペリエンスおよびオファー作成インターフェイスです。ビジュアル エクスペリエンス Composerが使用できない場合や使用が実用的でない場合に使用できます。 例えば、[!UICONTROL &#x200B; フォームベースのExperience Composer]を使用して、リモートオファーを使用するエクスペリエンスを作成できます。

1. [!UICONTROL &#x200B; フォームベースのExperience Composer]でアクティビティを作成または編集します。

   詳細な手順については、[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)を参照してください。

1. 必要に応じて、目的の場所を指定し、オーディエンスの絞り込みを追加します。

1. 「**[!UICONTROL コンテンツ]**」セクションのドロップダウンリストをクリックし、「**[!UICONTROL リモートオファーの変更]**」をクリックします。

   ![&#x200B; リモートオファーオプションの変更](/help/main/c-experiences/c-manage-content/assets/change-remote-offer.png)

1. [!UICONTROL &#x200B; リモートオファーを選択] ダイアログボックスから目的のリモートオファーを選択し、**[!UICONTROL 完了]**&#x200B;をクリックします。

1. アクティビティの設定を終了します。

## ダイナミックリモートオファーの仕組み {#concept_CC2A969420B34364A9FA78C1CE251818}

動的なオファーでは、動的なページテクノロジーを使用してオファーに値を渡します。

オファーはページのレンダリング後に実行されます。 非表示のiframeがデータを収集し、それをフレームからコピーして、ページに挿入し、渡された値を読み込みます。

![remote_offer_howitworks_2 image](assets/remote_offer_howitworks_2.jpeg)

## リモートオファーの選択指標 {#reference_B23BEDD29DDD47709A7651AFD27E776B}

リモートオファーには[!UICONTROL キャッシュ]と[!UICONTROL 動的]の 2 つのタイプがあり、リモートオファー選択のマトリックスは、どちらのタイプを選択するか判断するのに役立ちます。

| 機能 | キャッシュ | 動的 |
|--- |--- |--- |
| 訪問者がリクエストするたびに更新 | × | ○ |
| コンテンツの更新 | 2 時間ごとにキャッシュ | リクエストのたびにすぐに更新 |
| 読み込み時間 | 高速 | リクエスト処理が原因となり低速 |
| ページ上での JavaScript の確認 | ○ | 不可（URL 経由で渡すことは可能） |
| オファーへの JavaScript の追加 | ○ | ○ |
| オファーの URL | 絶対的または相対的 | 相対 |
| リクエストするコンピューター | Adobe サーバー | 訪問者の Cookie を処理する訪問者のコンピューター |

## トレーニングビデオ：フォームベースのコンポーザー![&#x200B; チュートリアルバッジ &#x200B;](/help/main/assets/tutorial.png)

このビデオでは、リモートオファーの作成に使用できるフォームベースのコンポーザーのデモを紹介します。

* フォームベースの Experience Composer を使用したアクティビティの作成
* フォームベースの Experience Composer と Visual Experience Composer のどちらを使用するかの理解
* 場所のターゲット設定の調整

>[!VIDEO](https://video.tv.adobe.com/v/3507881?captions=jpn)
