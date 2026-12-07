---
keywords: ターゲティング;mobile;target mobile;deviceAtlas;iPhone;iPhoneモデル;device Atlas;displaywidth;display width;display height;デバイスの種類;displayHeight;phone;タブレット;デバイスモデル
description: ターゲットモバイルデバイスに[!DNL Adobe Target]でオーディエンスを作成する方法を説明します。
title: モバイルオプションに基づいて訪問者をターゲティングできますか？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 73d5c80c-bfa2-4806-8c04-652781b70bf2
TQID: https://experienceleague.adobe.com/oCyCtd21XayR3G4ClrQwyqcrgyxS4nmUONE-iIwavOY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '873'
ht-degree: 23%
---
# モバイル {#mobile}

>[!BEGINSHADEBOX]

**このページ：** オーディエンスでモバイルデバイスをターゲティングする方法、モバイルターゲティングの仕組み、特定のデバイスをターゲティングする際に考慮すべき事項について説明します。

>[!ENDSHADEBOX]

オーディエンスビルダーの[!UICONTROL Mobile] カテゴリは、モバイルデバイス、デバイスの種類、デバイスベンダー、画面サイズなどのパラメーターに基づいてモバイルデバイスをターゲットにします。

例えば、電話を使用してページにアクセスするユーザーと、コンピューターを使用してアクセスするユーザーに異なるコンテンツを表示するには、**[!UICONTROL Mobile]** オーディエンスを選択し、**[!UICONTROL Is Mobile Phone]** オプションを選択します。 電話の種類や画面のサイズ（ピクセル単位）など、アクティビティにとって重要な特定の詳細を追加できます。

## モバイルデバイスをターゲットにしたオーディエンスの作成 {#create}

オーディエンスを作成し、訪問者が使用するデバイスに応じて異なるコンテンツを表示します。

1. [!DNL Target] インターフェイスで、「**[!UICONTROL オーディエンス]**」 > 「**[!UICONTROL オーディエンスを作成]**」をクリックします。

1. オーディエンスに名前を付け、オプションの説明を追加します。

1. **[!UICONTROL Mobile]**&#x200B;をオーディエンスビルダーペインにドラッグ&amp;ドロップします。

1. 「**[!UICONTROL Select]**」をクリックし、次のいずれかのオプションを選択します。 複数のモバイルデバイスプロパティを選択でき、複数の選択をOR演算子で結合します。

   * デバイスのマーケティング名
   * デバイスモデル
   * デバイスのベンダー
   * モバイルデバイス
   * 携帯電話
   * タブレット
   * OS
   * 画面の高さ（px）
   * 画面の幅 (px)

   >[!NOTE]
   >
   >モバイルデバイスキャリアによるターゲティングは、[地域の設定](/help/main/c-target/c-audiences/c-target-rules/geo.md#geo)で利用できます。

1. （オプション）オーディエンスの追加ルールを設定します。

1. 「**[!UICONTROL Done]**」をクリックします。

次の図は、Googleで製造されたモバイルデバイスを使用する訪問者をターゲットとするオーディエンスを示しています。

![モバイルデバイスをターゲット設定](assets/target_mobile.png)

## モバイルターゲティングの仕組み {#how-it-works}

モバイルターゲットは、DotMobi 社のサービスである [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester) から提供されます。 DeviceAtlas は、メーカーやネットワーク通信業者を含む非常に多くのソースから収集したデータに基づいて構築された、モバイルデバイスの包括的なデータベースです。 その後、このデータを検証、相互参照、検証し、大規模で正確なモバイルデバイスデータベースを構築します。

デバイス検出は、ユーザーエージェント文字列を分析することで実行されます。 Apple などの一部のデバイス製造業者は、UA に十分な情報を提供しないことで、この機能を無効にしています。 例えば、Apple デバイスは、UAでデバイスモデル固有のトークンを共有しません。 その結果、iPhone モデル（iPhone 12 Pro、iPhone 12、iPhone 11 Pro Maxなど）を簡単なキーワードベースの方法で検出することはできません。

### Apple デバイス用に収集されたパラメーター {#apple-parameters}

iPhoneやその他のApple デバイスを正確に検出するために、[!DNL Target]は次のパラメーターを使用して追加のデータを収集します。

| パラメーター | タイプ | 説明 |
|--- |--- |--- |
| devicePixelRatio | 文字列 | ブラウザー上の物理的なピクセルとデバイスに依存しないピクセル（dips）の比率。 例えば、「1.5」や「2」などです |
| screenOrientation | 文字列 | デバイスとブラウザーの JavaScript エンジンは、デバイスオリエンテーションに対応します。 横または縦にすることができます。 |
| webGLRenderer | 文字列 | グラフィックドライバーのブラウザーレンダラーです。 |

>[!NOTE]
>
>Mobile SDKをご利用のお客様は、この機能を適用するために何もする必要はありません。 at.jsを使用する顧客は、[at.js バージョン 1.5.0](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=ja){target=_blank} （以降）にアップグレードする必要があります。

（at.js または Mobile SDK を使用していない）カスタム統合を使用しているユーザーは、これらのパラメーターを手動で収集して mbox パラメーターとして渡すことができます。

## 注意点 {#considerations}

モバイルデバイスをターゲティングする場合は、次の情報を考慮してください。

### IOS 12.2以降を実行しているデバイスをターゲットにする

IOS 12.2で導入された新しい変更により、**[!UICONTROL Device Marketing Name]**&#x200B;および&#x200B;**[!UICONTROL Device Model]**&#x200B;によって定義されたルールを使用して、iPhone モデルを指定するオーディエンスを作成することが影響を受けます。 [!DNL Target]は、iOS 12.2以降がインストールされたiPhoneを持つユーザーをターゲットにできなくなりました。 ただし、これらのユーザーがiOS 12.2 （またはそれ以降）を持っていない場合、iPhone モデルのターゲティングは引き続き正しく機能します。

IOS 12.2 （以降）のアップデートは、次のモデルの識別には影響しません。これらのモデルは、iPhone、iPhone 3G、iPhone 3GS、iPhone 4、iPhone 4s、iPhone 5、iPhone 5c、iPad、iPad 2、iPad / Retina display、iPad Retina （第4世代）、iPod Touch 4、およびiPod Touch 5へのアップグレードをサポートしていないためです。

### Safari 14.0.2以降を実行しているデバイスをターゲットにする

MacOSでSafari バージョン 14.0.2 （またはそれ以降）を実行しているデバイスにモバイルルールを使用する場合、AppleのユーザーエージェントとDeviceAtlasに関する既知の問題により、[!DNL Target]はMacおよびiPad デバイスでSafariを誤って識別します。 この問題は将来対処されるだろう。

### ユーザーエージェントを上書きするカスタムスクリプト {#custom-scripts-overwrite-user-agent}

モバイルデバイスターゲティングはUser-Agent文字列に依存しているため、[!DNL Target]が読み込まれる前に`navigator.userAgent`を変更するページ上のカスタムスクリプトは、デバイスターゲティングが失敗する可能性があります。

Web サイトに、必要な特定のイベントではなく、すべてのイベントをリッスンするカスタムスクリプトがある場合、スクリプトは意図せず[!DNL Web SDK] イベントをインターセプトして`navigator.userAgent`を上書きする可能性があります。 その結果、[!DNL Target]は訪問者の実際のデバイスではなく誤ったデバイス情報を受け取り、期待されるエクスペリエンスは配信されません。

モバイルデバイスのターゲティングが期待どおりに動作しない場合は、ページ上のカスタムスクリプトまたはイベントリスナーが`navigator.userAgent`を変更しているかどうかを確認し、それらのリスナーが[!DNL Target]またはWeb SDK イベントを誤って傍受しないように、可能な限り絞り込みます。

## トレーニングビデオ {#training-video}

+++ オーディエンスの作成

このビデオでは、オーディエンスカテゴリの使用に関する情報を示します。

* オーディエンスの作成
* オーディエンスカテゴリの定義

>[!VIDEO](https://video.tv.adobe.com/v/3507771?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-mobile.md}}
