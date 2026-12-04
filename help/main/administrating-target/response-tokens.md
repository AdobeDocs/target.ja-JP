---
keywords: 応答トークン；トークン；プラグイン；プラグイン；at.js；応答；platform web sdk;google analytics
description: Adobe [!DNL Target]で応答トークンを使用して、デバッグおよびサードパーティ製ツールとの統合に使用する特定の情報を出力する方法について説明します。
title: レスポンストークン
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: d0c1e914-3172-466d-9721-fe0690abd30b
TQID: https://experienceleague.adobe.com/Fm2VW0HmAPjf0ZCDawI-s1nPl3c-wjU-evhq-tSAKqA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1693'
ht-degree: 9%
---
# レスポンストークン {#response-tokens}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;応答トークンが[!DNL Target]の情報をページに出力する方法、それらをアクティブ化して値を読み取る方法、データをGoogle Analyticsに送信する方法、デバッグする方法について説明します。

>[!ENDSHADEBOX]

応答トークンは、ブランドのweb ページに[!DNL Adobe Target]に固有の情報を自動的に出力します。 この情報には、アクティビティ、オファー、エクスペリエンス、ユーザープロファイル、位置情報などの詳細が含まれます。 これらの詳細は、内部またはサードパーティのツールと共有したり、デバッグに使用したりするための追加の応答データを提供します。

応答トークンを使用すると、[!DNL Target]応答の一部として送信する変数（キーと値のペア）を選択できます。 変数はスイッチで有効になり、次に[!DNL Target]応答で送信され、ネットワーク呼び出しで検証できます。 応答トークンは&#x200B;**[!UICONTROL プレビュー]** モードでも機能します。

プラグインと応答トークンの重要な違いは、プラグインがJavaScriptを配信時に実行するページに配信するのに対し、応答トークンはイベントリスナーで読み取り、操作できるオブジェクトを配信することです。 応答トークンのアプローチはより安全であり、サードパーティ統合の開発とメンテナンスが簡単になります。

{{permissions-update}}

## 要件 {#requirements}

応答トークンは、[!DNL Platform Web SDK] バージョン 2.6.0以降およびat.js バージョン 1.1以降で使用できます。

| Target SDK | 推奨アクション |
|---|---|
| [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=ja){target=_blank} | [!DNL Platform Web SDK] バージョン 2.6.0以降を使用してください。 最新バージョンのダウンロードについて詳しくは、[SDKのインストール &#x200B;](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html?lang=ja){target=_blank}を参照してください。 各バージョンの新機能について詳しくは、[&#x200B; リリースノート &#x200B;](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=ja)を参照してください。 |
| [at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=ja){target=_blank} | at.js バージョン 1.1以降を使用します。 最新バージョンのダウンロードについて詳しくは、[at.jsのダウンロード &#x200B;](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-without-a-tag-manager.html?lang=en){target=_blank}を参照してください。 各バージョンの新機能について詳しくは、[at.js バージョンの詳細](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=ja){target=_blank}を参照してください。<br>at.jsを使用しているお客様は、応答トークンを使用してプラグインから移動することをお勧めします。 mbox.js （現在は非推奨）に存在していたものの、at.jsには存在しない内部メソッドに依存する一部のプラグインは、配信されますが、失敗します。 |

## 応答トークンの使用 {#using-response-tokens}

応答トークンは、アクティブ化された後にのみ[!DNL Target]応答とともに送信されるため、その値はネットワーク呼び出しで検証され、内部またはサードパーティのツールで使用できます。

1. 要件が満たされていることを確認してください：[!DNL Platform Web SDK] バージョン 2.6.0 （以降）またはat.js バージョン 1.1 （以降）。

1. [!DNL Target]で、**[!UICONTROL 管理]** > **[!UICONTROL 応答トークン]**&#x200B;をクリックします。

   s![一般設定セクション &#x200B;](assets/response_token_create.png)

1. `activity.id`や`offer.id`など、必要な応答トークンをアクティブ化します。

   デフォルトでは次のパラメーターを使用できます。

   <table>
   <thead><tr><th>タイプ</th><th>パラメーター</th><th>メモ</th></tr></thead>
   <tbody>
   <tr><td rowspan="9">ビルトインプロファイル</td><td><code>profile.activeActivities</code></td><td>訪問者が対象とする<code>activityIds</code>の配列を返します。 ユーザーが該当するたびに増分されます。 例えば、2つの異なるアクティビティを配信する2つの[!DNL Target] リクエストを含むページでは、2番目のリクエストには両方のアクティビティが含まれます。</td></tr>
   <tr><td><code>profile.isFirstSession</code></td><td>「true」または「false」を返します。</td></tr>
   <tr><td><code>profile.isNewSession</code></td><td>「true」または「false」を返します。</td></tr>
   <tr><td><code>profile.daysSinceLastVisit</code></td><td>訪問者の最後の訪問からの日数を返します。</td></tr>
   <tr><td><code>profile.tntId</code></td><td>訪問者のtntIDを返します。</td></tr>
   <tr><td><code>profile.marketingCloudVisitorId</code></td><td>訪問者のExperience Cloud訪問者IDを返します。</td></tr>
   <tr><td><code>profile.thirdPartyId</code></td><td>訪問者のサードパーティ IDを返します。</td></tr>
   <tr><td><code>profile.categoryAffinity</code></td><td>訪問者のお気に入りのカテゴリを返します。</td></tr>
   <tr><td><code>profile.categoryAffinities</code></td><td>訪問者の上位5つのカテゴリの配列を文字列として返します。</td></tr>
   <tr><td>アクティビティ</td><td><code>activity.name</code><br><code>activity.id</code><br><code>experience.name</code><br><code>experience.id</code><br><code>offer.name</code><br><code>offer.id</code></td><td>現在のアクティビティの詳細です。<br> オファーパラメーターの値は、エクスペリエンスレベルで評価されることに注意してください。</td></tr>
   <tr><td>地域</td><td><code>geo.country</code><br><code>geo.countryCode</code><br><code>geo.state</code><br><code>geo.city</code><br><code>geo.zip</code><br><code>geo.dma</code><br><code>geo.domainName</code><br><code>geo.ispName</code><br><code>geo.connectionSpeed</code><br><code>geo.mobileCarrier</code></td><td>アクティビティでの地域ターゲティングについて詳しくは、<a href="/help/main/c-target/c-audiences/c-target-rules/geo.md">地域</a>を参照してください。</td></tr>
   <tr><td rowspan="2">Traffic Allocation Method<br> （適用対象：<b>[!UICONTROL Auto-Target]</b>および<b>[!UICONTROL Automated Personalization]</b> アクティビティのみ）</td><td><code>experience.trafficAllocationId</code></td><td>訪問者が「対象」トラフィックからエクスペリエンスを受け取った場合は0を返し、訪問者が「対象」トラフィック分布からエクスペリエンスを受け取った場合は1を返します。</td></tr>
   <tr><td><code>experience.trafficAllocationType</code></td><td>「control」または「targeted」を返します。</td></tr>
   </tbody>
   </table>

   ユーザープロファイル属性と顧客属性もリストに表示されます。

   >[!NOTE]
   >
   >特殊文字を含むパラメーターはリストに表示されません。 英数字とアンダースコアのみサポートされます。

1. 必要に応じて、[!DNL Target] リクエストを通じて渡されていないため、[!DNL Target] UIに読み込まれていないプロファイルパラメーターを追加して、応答トークンとして使用します。 「**[!UICONTROL 応答トークンを追加]**」をクリックし、トークン名を入力してから「**[!UICONTROL アクティブ化]**」をクリックします。
1. アクティビティを作成します。

## 応答をリッスンし、応答トークンを読み取る {#listen}

[!DNL Target]応答をリッスンし、応答トークンを読み取るプロセスは、実装で[!DNL Platform Web SDK]またはat.jsを使用するかどうかに応じて異なります。

### Handle オブジェクトクラスを使用する![Adobe Experience Platform Web SDK バッジ &#x200B;](/help/main/assets/platform.png) [!DNL Platform Web SDK] {#platform-web-sdk}

[!DNL Target]件の応答をリッスンして応答トークンを読み取るには、メタデータオブジェクトとデータオブジェクトを持つHandle オブジェクトクラスを使用します。

次のレスポンスの例では、[!DNL Platform Web SDK] カスタムイベントハンドラーをHTML ページに直接追加しています。 この表は、コードで使用されるオブジェクトについて説明しています。

| オブジェクト | 情報 |
|---|---|
| 種類 – Personalization.decision | [!DNL Target]またはOffer Decisioning プロバイダーによって決定されたかどうか。 |
| DecisionProvider - TGT | TGT-[!DNL Target]。 [!DNL Target]は、応答トークンのメタデータと値をページに提供します。 |
| Meta | ページに渡されるメタデータ。 |
| データ | ページに渡されるメタデータの値。 |

```html
<html>

<head>
 ...
 <script src="alloy.js"></script>
 <script>
  {
   "requestId": "4d0a7cfd-952c-408c-b3b8-438edc38250a",
   "handle": [{
    "type": "personalization:decisions",
    "payload": [{
     "id": "....",
     "scope": "__view__",
     "scopeDetails": {
      "decisionProvider": "TGT",
      "activity": {
       "id": "..."
      },
      "experience": {
       "id": "...."
      }
     },
     "items": [{
      "id": "123",
      "schema": "https://ns.adobe.com/personalization/dom-action",
      "meta": {
       "activity.id": "...",
       "activity.name": "...",
       "profile.foo": "...",
       "profile.bar": "..."
      },
      "data": {
       "id": "123",
       "type": "setHtml",
       "selector": "#foo",
       "prehidingSelector": "#foo",
       "content": "<div>Hello world</div>"
      }
     }]
    }]
   }]
  }
  });
 </script>
</head>

<body>
 ...
</body>

</html>
```

### カスタムイベントを使用した![at.js バッジ &#x200B;](/help/main/assets/atjs.png) at.js {#atjs-custom-events}

[at.js カスタムイベント &#x200B;](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/atjs-custom-events.html?lang=en){target=_blank}を使用して[!DNL Target]応答をリッスンし、応答トークンを読み取ります。

以下のコードサンプルは、[!DNL at.js] カスタムイベントハンドラーを HTML ページに直接追加します。

```html
<html> 
  <head> 
    .... 
    <script src="at.js"></script> 
    <script> 
      document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) { 
        console.log("Request succeeded", e.detail); 
      }); 
    </script> 
  <head> 
  <body> 
  ... 
  </body> 
</html>
```

## 応答トークンに関するFAQ {#response-token-faqs}

+++ 応答トークンをアクティブ化または非アクティブ化するには、どの役割が必要ですか？

応答トークンは、[!DNL Target] **[!UICONTROL 管理者]**&#x200B;の役割を持つユーザーのみがアクティブ化または非アクティブ化できます。

+++

+++ [!DNL Platform Web SDK] 2.6.0 （またはそれ以前）を実行している場合はどうなりますか？

応答トークンへのアクセス権がありません。

+++

+++ at.js 1.0 （またはそれ以前）を実行している場合はどうなりますか？

応答トークンは表示されますが、at.jsはそれらを使用できません。

+++

+++ [!DNL Target Classic] プラグインと応答トークンの両方を同時にアクティブにできますか？

プラグインと応答トークンは並行して利用できます。 ただし、プラグインは今後サポート終了となります。

+++

+++ 応答トークンは、すべての[!DNL Target]回の応答を通じて配信されますか、または[!DNL Target]回の応答を通じてのみアクティビティを配信しますか？

応答トークンは、アクティビティを配信する[!DNL Target]件の応答を通じてのみ配信されます。

+++

+++ 私の[!DNL Target Classic] プラグインにはJavaScriptが含まれています。 応答トークンを使用してその機能をレプリケートするにはどうすればよいですか？

応答トークンに移行する場合、このタイプのJavaScriptはコードベースまたはタグ管理ソリューションに保持する必要があります。 コードは[!DNL Platform Web SDK]または[!DNL at.js]個のカスタムイベントでトリガーでき、応答トークンの値をJavaScript関数に渡します。

+++

+++ プロファイルまたは顧客属性パラメーターが応答トークンリストに表示されないのはなぜですか？

[!DNL Target]は通常、15分ごとにパラメーターを更新します。 更新はユーザーのアクションによって異なり、応答トークンページが表示されたときにのみデータが更新されます。 パラメーターが応答トークン リストに表示されない場合、[!DNL Target]はまだデータを更新していません。

英数字とアンダースコア以外の文字が含まれている場合、パラメーターもリストに表示されません。 現時点では、サポートされるのは英数字とアンダースコアのみです。

+++

+++ 削除されたプロファイルスクリプトまたはプロファイルパラメーターを使用する場合、応答トークンは引き続きコンテンツを配信しますか？

レスポンストークンはユーザープロファイルから情報を抽出し、その情報を配信します。 プロファイルスクリプトまたはパラメーターを削除しても、プロファイルスクリプトに対応するデータが残っているユーザープロファイルから情報が削除されません。 応答トークンは引き続きコンテンツを配信します。 プロファイルにその情報が保存されていないユーザー、または新しい訪問者の場合、データがプロファイルに存在しないため、トークンは配信されません。

[!DNL Target]は、トークンを自動的にオフにしません。 プロファイルスクリプトが削除され、トークンを配信する必要がなくなったら、トークンをオフにします。

+++

+++ プロファイルスクリプトの名前を変更しました。 なぜ、そのスクリプトを使用するトークンは古い名前でもアクティブなのですか？

前の回答で説明したように、応答トークンは、ユーザー用に保存されたプロファイル情報に対して機能します。 プロファイルスクリプトの名前が変更されても、web サイトを訪問したユーザーには、プロファイルに古いプロファイルスクリプトの値が保存され、トークンはその古い値を引き続き取得します。 新しい名前でコンテンツを配信するには、前のトークンをオフにして、新しいトークンをオンにします。

+++

+++ 変更された属性がリストから削除されるのはいつですか？

[!DNL Target]は属性を定期的に更新し、次の更新時に切り替えられない属性はすべて削除されます。 ただし、オンに切り替えられ、その後削除された属性は、オフに切り替わるまで属性リストに残ります。 例えば、トークンとして使用され、削除されたプロファイルスクリプトは、トークンがオフに切り替わるまでリストに残ります。 [!DNL Target]は、切り替えられた属性が削除または名前が変更された場合にのみ、リストから削除します。

+++

## Google Analyticsへのデータ送信 {#google-analytics}

以下の節では、[!DNL Target] データをGoogle Analytics 4に送信する方法について説明します。 応答トークンによって送信されたデータは、他のサードパーティ統合にも送信できます。

### ![AEP バッジ &#x200B;](/help/main/assets/platform.png) Platform Web SDKを介してGoogle Analyticsにデータを送信する {#ga-platform-web-sdk}

データは、次のコードをHTML ページに追加することで、[!DNL Platform Web SDK] バージョン 2.6.0以降を介してGoogle Analyticsに送信できます。

>[!NOTE]
>
>応答トークンのキーと値のペアが`alloy("sendEvent"` オブジェクトの下にあることを確認してください。

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>
<script type="text/javascript">
    alloy("sendEvent", {
 
 
    })
    .then(({ renderedPropositions, nonRenderedPropositions }) => {
        // concatenate all the propositions
        const propositions = [...renderedPropositions, ...nonRenderedPropositions];
        // extractResponseTokens() extract the meta from item -> meta
        const tokens = extractResponseTokens(propositions);
        const activityNames = [];
        const experienceNames = [];
        const uniqueTokens = distinct(tokens);
    
    
        uniqueTokens.forEach(token => {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });
 
        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });
</script>
```

### ![at.js バッジ &#x200B;](/help/main/assets/atjs.png) at.js経由でGoogle Analyticsにデータを送信する {#ga-atjs}

データは、次のコードをHTML ページに追加することで、at.jsを介してGoogle Analyticsに送信できます。

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>

<script type="text/javascript">
    document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) {
        var tokens = e.detail.responseTokens;

        if (isEmpty(tokens)) {
            return;
        }

        var activityNames = [];
        var experienceNames = [];
        var uniqueTokens = distinct(tokens);

        uniqueTokens.forEach(function(token) {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });

        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });

    function isEmpty(val) {
        return (val === undefined || val == null || val.length <= 0) ? true : false;
    }

    function key(obj) {
        return Object.keys(obj)
        .map(function(k) { return k + "" + obj[k]; })
        .join("");
    }

    function distinct(arr) {
        var result = arr.reduce(function(acc, e) {
            acc[key(e)] = e;
            return acc;
        }, {});

        return Object.keys(result)
        .map(function(k) { return result[k]; });
    }
</script>
```

## デバッグ {#debugging}

応答トークンは、[のコードを使用してGoogle Analyticsでデバッグできます。at.js](#ga-atjs)を介してGoogle Analyticsにデータを送信します。

デバッグ目的のttMeta プラグインと同等のものを作成するには、次のコードをHTML ページに追加します。

```javascript
<script type="text/javascript" > 
  document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function (e) { 
    window.ttMETA= typeof(window.ttMETA)!="undefined" ? window.ttMETA : []; 
 
    var tokens=e.detail.responseTokens; 
 
    if (isEmpty(tokens)) { 
      return; 
    } 
     
    var uniqueTokens = distinct(tokens); 
 
    uniqueTokens.forEach(function(token) { 
      window.ttMETA.push({ 
        'CampaignName': token["activity.name"], 
        'CampaignId' : token["activity.id"], 
        'RecipeName': token["experience.name"], 
        'RecipeId': token["experience.id"], 
        'OfferId': token["offer.id"], 
        'OfferName': token["offer.name"], 
        'MboxName': e.detail.mbox}); 
      console.log(ttMETA); 
    }); 
  }); 
 
  function isEmpty(val){ 
    return (val === undefined || val == null || val.length <= 0) ? true : false; 
  } 
 
  function key(obj) { 
     return Object.keys(obj) 
    .map(function(k) { return k + "" + obj[k]; }) 
    .join(""); 
  } 
 
  function distinct(arr) { 
    var result = arr.reduce(function(acc, e) { 
      acc[key(e)] = e; 
      return acc; 
    }, {}); 
   
    return Object.keys(result) 
    .map(function(k) { return result[k]; }); 
  } 
</script>
```

## トレーニングビデオ {#training-video}

+++ 応答トークンとat.js カスタムイベント

次のビデオでは、応答トークンとat.js カスタムイベントを使用して、[!DNL Target]からサードパーティシステムにプロファイル情報を共有する方法を説明します。

[!DNL Target] **[!UICONTROL 管理]** メニューUI （旧称&#x200B;**[!UICONTROL セットアップ]**）は、パフォーマンスの向上、新機能のリリース時に必要なメンテナンス時間の短縮、製品全体でのユーザーエクスペリエンスの向上を目的として再設計されました。 ビデオの情報は正しいですが、オプションは少し異なる場所にあります。 ビデオは`option.name`と`option.id`について言及しており、それぞれ`offer.name`と`offer.id`に置き換えられています。

>[!VIDEO](https://video.tv.adobe.com/v/34066?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-response-tokens.md}}
