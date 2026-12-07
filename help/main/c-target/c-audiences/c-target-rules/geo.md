---
keywords: ターゲット設定;a4t;地理;ジオターゲティング;ジオターゲティングの精度;国;都道府県;市区町村;郵便番号;dma;携帯電話会社;cityコード;regionコード;countryコード;metro code;プロファイルスクリプト;ジオターゲティングプロファイルスクリプト;ジオターゲティングモバイル
description: ユーザーの地理的な場所に基づいてターゲットユーザーに[!DNL Adobe Target]でオーディエンスを作成する方法を説明します。
title: 場所に基づいて訪問者をターゲティングできますか？
feature: Audiences
role: User, Developer
level: Intermediate
solution: Target,Analytics
exl-id: e4a71a4d-e8f3-4f94-a1a7-fd250f4d5095
TQID: https://experienceleague.adobe.com/1ksd0-jtTMia-wqAfr6SxPqGVgd9t17dKSEyYrfYp1U
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1106'
ht-degree: 21%
---
# 地域 {#geo}

>[!BEGINSHADEBOX]

**このページでは：**&#x200B;地理的な場所に基づいてオーディエンスのユーザーをターゲティングする方法、正確な地域ターゲティングの方法、プロファイルスクリプトとトークンで地理情報を使用する方法について説明します。

>[!ENDSHADEBOX]

位置情報パラメーターは、訪問者の位置情報にもとづいて、アクティビティやエクスペリエンスをターゲティングします。 訪問者は、国、州/州、都市、郵便番号、緯度、経度、DMA、携帯電話会社に基づいて含めることも除外することもできます。 このデータは、各[!DNL Target]要求と共に送信され、訪問者のIP アドレスに基づいています。 これらのパラメーターは、他のターゲティング値と同様に選択されます。

## 地域ターゲティングでオーディエンスを作成する {#create}

アクティビティにアクセスする場所に基づいて、訪問者を含めたり除外したりするためのオーディエンスを作成します。

1. [!DNL Target] インターフェイスで、「**[!UICONTROL オーディエンス]**」 > 「**[!UICONTROL オーディエンスを作成]**」をクリックします。

1. オーディエンスに名前を付け、オプションの説明を追加します。

1. **[!UICONTROL 地域]**&#x200B;をオーディエンスビルダーペインにドラッグ&amp;ドロップします。

1. 「**[!UICONTROL 選択]**」をクリックして、次のいずれかのオプションを選択します。

   * **[!UICONTROL 国/地域]**
   * **[!UICONTROL 状態]**
   * **[!UICONTROL 市区町村]**
   * **[!UICONTROL 郵便番号]**
   * **[!UICONTROL 経度]**
   * **[!UICONTROL 緯度]**
   * **[!UICONTROL DMA]**
   * **[!UICONTROL 携帯電話会社]**

1. 演算子と適切な値を指定します。

1. （オプション）オーディエンスの追加ルールを設定します。

1. 「**[!UICONTROL Done]**」をクリックします。

次の図は、緯度が44°を超え、経度が22°未満のユーザーがアクティビティにアクセスすることをターゲットとするオーディエンスを示しています。

![target_geo image](assets/target_geo.png)

### 位置情報の決定方法 {#geo-determined}

訪問者の位置情報は、[!DNL Target]の位置情報リクエスト（mbox リクエスト）の元のIP アドレスから決定されます。 IP-to-geo 解決は、新しいセッションの最初の呼び出しに対して行われます。 つまり、セッション中に訪問者のIP アドレスが変更された場合でも、位置情報は最初の呼び出しのIP アドレスに基づいています。

**[!UICONTROL Mobile Carrier]**&#x200B;の場合、[!DNL Target]はIP アドレス登録データ（IP アドレスのブロックを所有するユーザー）を使用して、[Mobile Country Codes （MCC）とMobile Network Codes （MNC） &#x200B;](https://www.mcc-mnc.com)を使用して、適切なモバイル キャリアを決定します。

## 精度 {#accuracy}

地域ターゲティングの精度は、次のような要因によって異なります。

* WiFi 接続は、携帯電話ネットワークよりも正確です。 携帯電話基地局ベースのネットワーク接続では、有線または WiFi 接続に正確性で劣る可能性があります。
* 訪問者が携帯電話データ接続を使用している場合、位置情報の検索の精度は、場所、プロバイダーと[DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester)とのデータ関係、およびその他の要因によって影響を受ける可能性があります。
* 訪問者のIP アドレスは、訪問者のISPの場所にマッピングされる場合がありますが、これは訪問者の実際の場所と同じではない場合があります。

モバイルの位置情報の問題の一部は、[位置情報API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)を使用して解決できます。

以下の表に、[DigitalEnvoy](https://www.digitalelement.com/solutions/) が有線または WiFi インターネット接続用に提供する IP ベースの地理情報の精度を示します。 世界の正確性は、国レベルで99.9%以上、都市レベルで97%以下です。 精度情報は、携帯電話基地局ベースのネットワークには適用されません。

| 国 | 都道府県 | 市区町村 | 地域 |
|--- |--- |--- |--- |
| 米国 | 99.99％ | 96％ | 94％ |
| カナダ | 99.99％ | 96％ | 94％ |
| ヨーロッパ | 99.99％ |  |  |
| 英国 | 99.99％ |  | 87％ |
| ドイツ | 99.99％ | 95％ | 93％ |
| スカンジナビア | 99％ | 90 ％代前半 | 80 ％代半ば |
| スペイン | 99.99％ | 90％前後 | 90 ％代半ばから後半 |
| アジア | 99％ | 90％代半ば | 90 ％代前半 |
| 日本 | 99.99％ | 90％代半ば | 90 ％代前半 |
| オーストラリア | 99.99％ | 94％ | 91％ |

## プロファイルスクリプトとトークンでの位置情報の使用 {#profile-scripts-tokens}

地理情報はプロファイルスクリプトで使用でき、`profile.geolocation`値はオファー、プラグイン、その他の場所でトークンとして直接使用できます。

| 値 | プロファイルスクリプト | トークン |
| --- | --- | --- |
| 国 | `profile.geolocation.country` | `${profile.geolocation.country}` |
| 都道府県 | `profile.geolocation.state` | `${profile.geolocation.state}` |
| 市区町村 | `profile.geolocation.city` | `${profile.geolocation.city}` |
| 郵便番号 | `profile.geolocation.zip` | `${profile.geolocation.zip}` |
| DMA | `profile.geolocation.dma` | `${profile.geolocation.dma}` |
| ドメイン名 | `profile.geolocation.domainName` | `${profile.geolocation.domainName}` |
| ISP名 | `profile.geolocation.ispName` | `${profile.geolocation.ispName}` |
| 接続速度 | `profile.geolocation.connectionSpeed` | `${profile.geolocation.connectionSpeed}` |
| 携帯電話会社 | `profile.geolocation.mobileCarrier` | `${profile.geolocation.mobileCarrier}` |
| 緯度 | | `${profile.geolocation.latitude}` |
| 経度 | | `${profile.geolocation.longitude}` |

例えば、「北米から」というターゲット式は、次のコードで記述できます。

`return profile.geolocation.country == 'united states' || profile.geolocation.country == 'canada' || profile.geolocation.country == 'mexico';`

## 地域ターゲット設定に関するFAQ {#faq}

地域ターゲティングに関するよくある質問を紹介します。

+++ 緯度と経度を指定するにはどうすればよいですか？

* 緯度と経度の値は、度数の数値にする必要があります。
* 緯度と経度の値には、最大で小数点以下桁の精度を指定できます。
* 緯度は -90 から 90 の間の値にする必要があります。
* 経度は -180 から 180 の間の値にする必要があります。

+++

+++ 地域ターゲティングは、モバイルデバイスでどのように機能しますか？

ほとんどのモバイルデバイスユーザーはWiFi経由でコンテンツにアクセスします。つまり、[!DNL Target]のIP ベースの地域ターゲティングはデスクトップと同じくらい正確です。 セルタワーベースの接続では、訪問者のIP アドレスが信号を受け取るタワーに基づいているため、精度が低下する可能性があります。 モバイルの位置情報の問題の一部は、[位置情報API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)を使用して解決できます。

+++

+++ Geo機能は、AOLからの訪問者をどのように処理しますか？

AOLがトラフィックをプロキシする方法により、[!DNL Target]は国レベルでのみターゲットにできます。 たとえば、フランスをターゲットにしたキャンペーンでは、フランスのAOL ユーザーをターゲットにすることに成功しています。 しかし、パリをターゲットにしたキャンペーンは、パリのAOL ユーザーをターゲットにすることはできません。 具体的にAOL ユーザーをターゲットにするには、地域フィールドを「aol」に設定します。 例えば、US AOL ユーザーは、国が「米国」と、地域が「aol」と正確に一致するという2つのターゲティング条件を指定してターゲットにすることができます。

+++

+++ 地域ターゲティングでは、どのような場所の精度が提供されますか？

* 国 - グローバル
* 州/県/地域 - グローバル
* 市区町村 - グローバル
* 郵便番号 - 米国、ドイツ、カナダ
* DMA/ITV（英国） - 米国、英国
* 携帯電話会社 - グローバル

+++

+++ 訪問者が別の場所から来たかのように、アクティビティをテストするにはどうすればよいですか？

* **at.js 1.*x***: `mboxOverride.browserIp` URL パラメーターを使用して、別の場所のIP アドレスでIP アドレスを上書きします。 例えば、ある企業が英国を拠点としているものの、そのグローバルキャンペーンがニュージーランドのオークランドの訪問者をターゲットにしている場合、`60.234.0.39`がオークランドのIP アドレスであると仮定して、このスタイルのURLを使用します。

  `https://www.mycompany.com?mboxOverride.browserIp=60.234.0.39`

  アクティビティをテストする前にCookieをクリアします。

  >[!NOTE]
  >
  >`mboxOverride.browserIp`はat.js 1.*x*&#x200B;でのみサポートされています。 この機能は、at.js 2.*x*&#x200B;ではサポートされていません。

* **at.js 2.*x***: at.js 2.*x*でIP アドレスを上書きするには、ブラウザー拡張機能/プラグイン（ChromeまたはFirefox用のX-Forwarded-For Headerなど）をインストールします。 この拡張機能は、ページリクエストのx転送用ヘッダーを渡します。

+++

+++ プエルトリコや香港などの地域は、どのように地域ターゲット構造にマッピングされているのでしょうか？

プエルトリコや香港などの地域は、個別の「国」として扱われます。

+++

+++ 位置情報ターゲティング機能を使用してアクティビティをターゲットにした場合、[!DNL Target]は郵便番号などの情報を取得（および保存）しますか？

いいえ、[!DNL Target]はセッション中にのみ位置情報データを使用します。その後、データは破棄されます。

+++

## トレーニングビデオ {#training-video}

+++ オーディエンスの作成

このビデオでは、オーディエンスカテゴリの使用に関する情報を示します。

* オーディエンスの作成
* オーディエンスカテゴリの定義

>[!VIDEO](https://video.tv.adobe.com/v/3507771?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-geo.md}}
