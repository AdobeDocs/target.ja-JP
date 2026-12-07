---
keywords: ブラウザーオプション;タイプ;ブラウザータイプ;ブラウザー言語;言語;バージョン;ブラウザーバージョン
description: 特定のブラウザーまたは特定のブラウザーオプションを使用するユーザーがページにアクセスしたときにターゲティングするオーディエンスを[!DNL Adobe Target]で作成する方法について説明します。
title: ブラウザーの種類に基づいて訪問者をターゲティングできますか？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 8420bbe3-b58a-4ddb-89bb-0265dab6b5fc
TQID: https://experienceleague.adobe.com/D7cLw1OVT61u8SgkjpzEvWylcX1uz14Ia4rf8jAJyXs
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 8f73984fe921e25296d5b7d30f186936c127a3ea
workflow-type: tm+mt
source-wordcount: '831'
ht-degree: 21%
---
# [!UICONTROL ブラウザー] {#browser}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;使用しているブラウザー、言語またはバージョン、iPadとiPhoneの属性の更新方法に基づいて、オーディエンス内の訪問者をターゲティングまたは除外する方法を説明します。

>[!ENDSHADEBOX]

オーディエンスビルダーの[!UICONTROL &#x200B; ブラウザー] カテゴリは、特定のブラウザーまたは特定のブラウザーオプションを使用するユーザーがページにアクセスしたときにターゲットを設定します。 次のブラウザーをターゲットに設定できます。

* **[!UICONTROL Chrome]**
* **[!UICONTROL Firefox]**
* **[!UICONTROL Safari]**
* **[!UICONTROL Internet Explorer]**
* **[!UICONTROL Microsoft Edge]**
* **[!UICONTROL オペラ]**
* [!DNL iPad]
* [!DNL iPhone]

## ブラウザーのターゲティング方法の選択 {#how-to-target}

ブラウザーをターゲットにする方法は2つあります。

### 事前定義済みのオーディエンス {#pre-built-audience}

事前定義済みのオーディエンスを使用して、特定のブラウザーを使用してサイトにアクセスする訪問者のみをターゲティングします。 例えば、[!DNL Chrome]拡張機能の場合、[!DNL Chrome]人のユーザーのみをターゲットにします。

アクティビティを設定する際に、ドロップダウンリストからブラウザーを選択します。 このオプションは、特定のブラウザーを使用する訪問者のみをアクティビティのターゲットにします。

![Chrome ユーザーのターゲティング &#x200B;](/help/main/c-target/c-audiences/c-target-rules/assets/target-chrome.png)

### カスタマイズしたブラウザーオーディエンスルール {#customized-rule}

カスタマイズされたオーディエンスは、複数のブラウザーをターゲットにしたり、特定のブラウザー、ブラウザーバージョン、ブラウザー言語のルールや除外を設定したりできます。 この機能は、ブラウザーの属性に基づいてアクティビティをターゲティングする際に大きな柔軟性を提供します。

1. [!DNL Target] インターフェイスで、「**[!UICONTROL オーディエンス]**」 > 「**[!UICONTROL オーディエンスを作成]**」をクリックします。

1. オーディエンスに名前を付け、オプションの説明を追加します。

1. **[!UICONTROL ブラウザー]**&#x200B;をオーディエンスビルダーペインにドラッグ&amp;ドロップします。

   ![&#x200B; ルール > ブラウザー](assets/target_browser.png)

1. 「**[!UICONTROL Select]**」をクリックし、次のいずれかのオプションを選択します。 詳しくは、[&#x200B; ブラウザーオプション &#x200B;](#browser-options)を参照してください。

   * **タイプ：**&#x200B;特定のブラウザーをターゲットにするか除外します。
   * **言語：**&#x200B;特定の言語を使用するように設定されている特定のブラウザーをターゲットまたは除外します。
   * **バージョン：**&#x200B;特定のブラウザーのバージョンをターゲットにするか除外します。

1. （オプション）オーディエンスの追加ルールを設定します。

1. 「**[!UICONTROL Done]**」をクリックします。

次の例は、バージョン 91または92の[!DNL Microsoft Edge] ユーザーを含むオーディエンスを示しています。

![Target Edge 91または92](assets/target_edge.png)

## ブラウザーオプション {#browser-options}

ブラウザーの種類、言語、バージョンに基づいて、アクティビティの参加者をターゲティングまたは除外します。 複数のオプションは、OR を使用して接続できます。

| オプション | 次の目的で使用します | オペレーター |
| --- | --- | --- |
| **[!UICONTROL タイプ]** | 特定のブラウザーをターゲットにするか除外します。 1 つ以上のブラウザーを選択します。 | **[!UICONTROL Equals]**&#x200B;は、選択したブラウザーをターゲットにします。 **[!UICONTROL 次と等しくない]**&#x200B;は、選択したブラウザーを除外します。 |
| **[!UICONTROL 言語]** | 特定の言語を使用するように設定されているブラウザーをターゲットにするか除外します。 1 つ以上の言語を選択します。 | **[!UICONTROL Equals]**&#x200B;は、選択したブラウザー言語をターゲットにします。 **[!UICONTROL 次と等しくない]**&#x200B;は、選択したブラウザー言語を除外します。 |
| **[!UICONTROL Version]** | 特定のブラウザーのバージョンをターゲットにするか除外します。 | **[!UICONTROL 次と等しい]**、**[!UICONTROL 次と等しくない]**、**[!UICONTROL 次と等しい]**、**[!UICONTROL 次と等しい]**、**[!UICONTROL 次と等しい]**、**[!UICONTROL 次と等しい]** |

### 言語 {#language}

たとえば、オファーが英語でのみ利用可能な場合、言語を英語に設定してブラウザーをターゲットにします。 また、ページがダブルバイトが有効になっていない場合は、東アジア言語に設定されているブラウザーを除外します。

言語が場所よりも重要な場合、ブラウザーの言語を含めるまたは除外することで、地域に基づくターゲティングよりも正確に訪問者をターゲティングできます。 たとえば、英語で書かれた記事を提供するには、英語圏の国をターゲットにするか、英語に設定されているブラウザーをターゲットにします。 ブラウザーをターゲットにすることで、英語が第一言語でない国にいる英語話者に対して記事を提供できます。

以下のブラウザー言語は、英語、フランス語、ドイツ語、日本語、韓国語、ポルトガル語、ロシア語、スペイン語、繁体字中国語をターゲットにするか、除外することができます。

### バージョン {#version}

例えば、[!DNL Internet Explorer] バージョン 11以前でページが正しく表示されない場合は、これらのバージョンを除外するオーディエンスを作成します。 ブラウザーの種類が[!DNL Internet Explorer]に等しいルールを設定し、バージョンが11以下の2つ目のルールを追加します。

テキストフィールドにはメジャーバージョンのみ入力できます。 指定したバージョンには、そのリリースの任意のマイナーバージョンが含まれます。 例えば、バージョン 10が指定されている場合、バージョン 10.1の訪問者も含まれます。

### [!DNL Target] UIを使用して作成されたオーディエンス {#ui}

今後は、次の設定を使用できます。

* **ブラウザーが[!DNL Apple]**&#x200B;に一致：**[!UICONTROL モバイル]** > **[!UICONTROL デバイスベンダー]** **[!UICONTROL 一致]** [!DNL Apple]

  ![Apple](/help/main/r-release-notes/assets/apple.png)

* **ブラウザーがタブレット**&#x200B;と一致する場合：**[!UICONTROL モバイル]** > **[!UICONTROL はタブレット]** > **[!UICONTROL true]**&#x200B;です

  ![モバイルはタブレットです](/help/main/r-release-notes/assets/is-tablet.png)

* **For browser matches iPad**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Marketing Name]** **[!UICONTROL matches]** [!DNL iPad] with an And container with **[!UICONTROL Mobile]** > **[!UICONTROL Is Tablet]** is [!DNL true]

  ![iPad](/help/main/r-release-notes/assets/ipad.png)

* **For browser matches iPhone**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Marketing Name]** **[!UICONTROL matches]** [!DNL iPhone] with an And container with **[!UICONTROL Mobile]** > **[!UICONTROL Is Mobile Phone]** is [!DNL true]

  ![iPhone](/help/main/r-release-notes/assets/iphone.png)

条件が無効になっている場合など、他の多くの設定が可能です。 否定された条件の例には、次のようなものがあります。

* **For browser does not match iPhone**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Vendor]** **[!UICONTROL が]** **[!UICONTROL Apple]**&#x200B;と&#x200B;**[!UICONTROL Mobile]** > **[!UICONTROL Is Mobile Phone]**&#x200B;のOr コンテナが&#x200B;**[!UICONTROL false]**&#x200B;に一致しません

  ![携帯電話ではありません](/help/main/r-release-notes/assets/mobile-phone-false.png)

* **For browser does not match iPad**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Vendor]** **[!UICONTROL が]** **[!UICONTROL Apple]**&#x200B;と&#x200B;**[!UICONTROL Mobile]** > **[!UICONTROL Is Tablet]**&#x200B;のOr コンテナが&#x200B;**[!UICONTROL false]**&#x200B;に一致しません

  ![&#x200B; タブレットではありません](/help/main/r-release-notes/assets/tablet-false.png)

### プロファイルスクリプトを使用して作成されたオーディエンス {#profile-scripts}

`user.browserType`が従来の[!DNL Target Classic] オーディエンスまたはプロファイルスクリプトで使用されている場合は、次の変更を加えます。

* **BrowserTypeはiPhoneです：** `user.browserType=="iphone"`を`profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`に置き換えます。
* **BrowserTypeはiPhoneではありません：** `user.browserType!="iphone"`を`profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`に置き換えてください。
* **BrowserTypeはiPadです：** `user.browserType=="ipad"`を`profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`に置き換えます。
* **BrowserTypeはiPadではありません：** `user.browserType!="ipad"`を`profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`に置き換えてください。

## トレーニングビデオ {#training-video}

+++ オーディエンスの作成

このビデオでは、オーディエンスカテゴリの使用に関する情報を示します。

* オーディエンスの作成
* オーディエンスカテゴリの定義

>[!VIDEO](https://video.tv.adobe.com/v/3507771?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-browser.md}}
