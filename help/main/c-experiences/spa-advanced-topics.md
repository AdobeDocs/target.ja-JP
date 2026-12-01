---
keywords: spa vec;getOffers;applyOffers;A4T；ページ配信；ビュー
description: 最新のプロファイルデータを使用してビューを取得する方法、A4Tを使用してAdobe [!DNL Target] SPA VECのページ配信設定を行う方法について説明します。
title: SPA VECの高度なトピック
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: df418dc5-f41a-4094-b463-18e1a050c898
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
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 3%
---
# SPA VECの高度なトピック {#spa-advanced-topics}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;最新のプロファイルデータを含むビューを取得する方法を説明します。Analytics for Target （A4T）を使用して、SPA VECのページ配信設定を設定します。

>[!ENDSHADEBOX]

## 最新のプロファイルデータを使用したビューの取得 {#getoffers-applyoffers}

at.js 2.xでは、サイトの読み込み時にすべてのビューとアクションがキャッシュされるため、後続のユーザーアクションでサーバー呼び出しをトリガーしてオファーを取得することはありません。 最新のプロファイルデータに依存するビューを取得するには、最新のオーディエンスデータまたはプロファイルデータを使用して`getOffers()`および`applyOffers()`に電話をかけます。

+++ 例：通信SPA

例えば、通信会社は、at.js 2.xを使用し、次の目的を持つSPAを持っています。

* ログアウトまたは匿名ユーザーの場合は、`http://www.telecom.com/home`に「初月無料」ヒーローオファーなどの最新の会社プロモーションを表示します。
* ログインユーザーの場合は、「無料電話の対象となります」など、契約が発生するユーザーにアップグレードプロモーションオファーを表示します。 （`http://www.telecom.com/loggedIn/home`）。

開発者はビューに名前を付け、次のように`triggerView()`を呼び出します。

* `http://www.telecom.com/home`の場合、ビュー名は「ログアウトホーム」で、`triggerView("Logged Out Home")`が呼び出されます。
* `http://www.telecom.com/loggedIn/home`の場合、ビュー名は「Logged In Home」で、ルートの変更時に`triggerView("Logged In Home")`が呼び出されます。

マーケターは、VECで次のA/B アクティビティを実行します。

* `http://www.telecom.com/home`に表示されるパラメーター「`loggedIn= false`」を持つオーディエンスに対して、「初月無料」オファーを含むA/B アクティビティ。ビュー名はホームにログアウトされます。
* 「無料の電話の対象となります」というA/B アクティビティ `http://www.telecom.com/loggedIn/home`に表示されるパラメーター「`loggedIn=true`」を持つオーディエンスのオファー。ビュー名はホームにログインしています。

次のユーザーフローを考えてみましょう。

1. 匿名のログアウトユーザーがページにアクセスします。
1. at.js 2.xでは、パラメーター「`loggedIn = false`」がページ読み込み時に渡され、そのパラメーターに適合するアクティブなアクティビティのすべてのビューが取得されます。
1. at.js 2.xは、ログアウトホームビューと「初月無料」オファーを表示するアクションを取得し、それらをキャッシュに保存します。
1. `triggerView("Logged Out Home")`が呼び出されると、「初月無料」オファーがキャッシュから取得され、サーバーコールなしで表示されます。
1. ユーザーは&#x200B;**ログイン**&#x200B;をクリックし、資格情報を提供します。
1. Web サイトはSPAなので、完全なページ読み込みは発生しません。 ユーザーは`http://www.telecom.com/loggedIn/home`にルーティングされます。

問題はこの時点で発生します。 `triggerView("Logged In Home")`を呼び出すコードは、ルート変更時に配置されます。 キャッシュからビューとアクションを取得するようat.js 2.xに指示しますが、キャッシュ内のビューはログアウトホームのみです。 「無料の電話の対象です」と表示するには、ログインしたホーム ビューを取得する必要があります。 オファー： さらに、その後のあらゆるアクションはログインの観点から実行されるため、ログインしたユーザーに対してパーソナライズされたオファーを提供する必要があります。

at.js 2.xの`getOffers()`関数と`applyOffers()`関数がこの問題を解決します。

```javascript
adobe.target.getOffers({
  request: {
  prefetch: {
    "views": [
      {
        "parameters": {
          "loggedIn": true
        },
      }
    ]
  },
});
```

`getOffers()`の応答を`applyOffers()`に渡します。 「loggedIn = true」に関連付けられたすべてのビューとアクションは、at.js キャッシュを更新します。 つまり、at.js 2.xは、最新のオーディエンスデータをオンデマンドで使用して、ビュー、アクション、オファーを取得します。

+++

## Analytics for Target（A4T） {#spa-a4t}

at.js 2.xは、`triggerView()`関数を通じてSPAのA4Tをサポートしています。ただし、Adobe AnalyticsとExperience Cloud Visitor ID サービスが実装されている場合に限ります。 次の図にフローを示し、表に各ステップを示します。

![&#x200B; ターゲットフロー](/help/main/c-experiences/assets/atjs-spa-flow.png)

| 手順 | 説明 |
| --- | --- |
| 1 | `triggerView()`がSPAで呼び出され、ビューをレンダリングし、ビューに関連付けられたビジュアル要素を変更するアクションを適用します。 |
| 2 | ビューのターゲットコンテンツは、キャッシュから読み取られます。 |
| 3 | ターゲティングされたコンテンツは、デフォルトのコンテンツのちらつきはなく、できるだけ早く表示されます。 |
| 4 | 通知リクエストがターゲットプロファイルストアに送信され、アクティビティおよび増分指標で訪問者がカウントされます。 |
| 5 | Analytics データはデータ収集サーバーに送信されます。 |
| 6 | ターゲットデータは、SDIDを通じてAnalytics データと照合され、Analytics レポートストレージに処理されます。 Analytics データは、A4T レポートを通じてAnalyticsとTargetの両方で表示できます。 |

>[!NOTE]
>
>ビューがトリガーされるたびにインプレッション数をカウントするためにAdobe Analyticsに通知を送信しないようにするには、`{page: false}`を`triggerView()`関数に渡します。 このオプションは、常に再レンダリングするコンポーネントに対してビューが複数回トリガーされる場合に、インプレッション数が増えるのを防ぎます。 次に例を示します。
>
>`adobe.target.triggerView("PRODUCTS-PAGE-2", {page:false})`

## SPA VEC のページ配信設定 {#page-delivery-settings}

**[!UICONTROL ページ配信]**&#x200B;設定は、[!DNL Target] アクティビティがオーディエンスに対して適格で実行されるタイミングを決定するルールを設定します。 VECの3段階のガイド付きアクティビティ作成ワークフローからこれらを開くには、**[!UICONTROL エクスペリエンス]** ステップに移動し、**[!UICONTROL 設定]** （歯車アイコン）/**[!UICONTROL ページ配信]**&#x200B;をクリックします。

![ページ配信オプションダイアログボックス](/help/main/c-experiences/assets/page-delivery.png)

上記の&#x200B;**[!UICONTROL ページ配信]**&#x200B;設定を使用すると、訪問者が`https://www.adobe.com/jp/products`を含む任意のURLで`https://www.adobe.com/jp` *または*&#x200B;に直接移動したときに、[!DNL Target] アクティビティが修飾され、実行されます。 この設定は、ページとのあらゆるやり取りがページの再読み込みを呼び出すマルチページアプリケーションで機能します。なぜなら、at.jsは、ユーザーが移動するURLに適格なアクティビティを取得するからです。

SPAの動作は異なるため、**[!UICONTROL ページ配信]**&#x200B;の設定では、すべてのアクションをSPA VEC アクティビティで定義されたビューに適用できるように設定する必要があります。

### 使用例

この例では、次の変更が行われました。

![SPA VEC 変更パネル](/help/main/c-experiences/assets/page-delivery-example.png)

* 背景色は、URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`の下にあるホームビューで変更されました。
* URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`の下にある製品ビューでボタンの色が変更されました。

**[!UICONTROL ページ配信]**&#x200B;設定に、at.js 2.*x*&#x200B;のSPAに`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`のみを含める場合を考えてみましょう。

![ページ配信ダイアログボックス](/help/main/c-experiences/assets/spa-page-delivery.png)

次の図は、at.js 2.*x*&#x200B;のページ読み込み要求のTarget フローを示しています。

![Target フロー - at.js 2.0 ページ読み込みリクエスト](/help/main/c-experiences/assets/page-load-request.png)

+++ ユーザージャーニー1

* ユーザーは直接`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`に移動します。
* at.js 2.*x*&#x200B;は、Edgeに対してクエリを実行し、そのURLに対してアクティビティを実行する必要があるかどうかを確認します。
* 手順6では、[!DNL Target] Edgeはホームビューと商品ビューのアクションを返し、それらをブラウザーにキャッシュします。

**結果**: ユーザーはホームビューで緑色の背景色を見ることができます。 次にユーザーが`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`に移動すると、アクションが製品ビューの下のブラウザーにキャッシュされるので、ボタンの青い背景色が表示されます。

製品ページに移動しても、ページ読み込みがトリガーされませんでした。

+++

+++ ユーザージャーニー2

* ユーザーは直接`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`に移動します。
* at.js 2.*x*&#x200B;は、Edgeに対してクエリを実行し、そのURLに対してアクティビティを実行する必要があるかどうかを確認します。
* そのURLに適格なアクティビティはありません。
* アクティビティが修飾されないので、at.js 2.*x*&#x200B;のトリガーに対してアクションとビューがキャッシュされません。

**結果**: `triggerView()`が製品ビューに対して定義され、SPA VECの製品ビューに対してアクションが実行された場合でも、期待されるアクションは表示されません。 **[!UICONTROL ページ配信]**&#x200B;設定に`https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`が含まれているルールはありません。

+++

### ベストプラクティス

利用者はSPAの任意のURLにアクセスし、他のページに移動できるため、ユーザージャーニーの管理が困難になります。 ルールがSPA全体をカバーするように、ベース URLを含む&#x200B;**[!UICONTROL ページ配信]** ルールを指定します。 A/B テストまたはエクスペリエンスのターゲット設定（XT）アクティビティが実行されるページに到達するために、ユーザーが実行する可能性のあるすべてのジャーニーとパスを考慮する必要はありません。

例えば、前の例の問題を解決するには、**[!UICONTROL ページ配信]**&#x200B;設定でベース URLを指定します。

![ページ配信ダイアログボックス](/help/main/c-experiences/assets/conclusion.png)

このルールを使用すると、訪問者がSPAにアクセスした場所にアクションが適用され、次にホームビューまたは製品ビューに移動します。

SPA VECのビューにアクションが追加されると、ポップアップメッセージが表示され、**[!UICONTROL ページ配信]** ルールを考慮するようユーザーに通知されます。 このメッセージは、新しいアクティビティごとに最初のアクションがビューに追加されると表示され、組織内の全員がこれらのルールの正しい適用方法を確実に学習するのに役立ちます。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-advanced-topics.md}}
