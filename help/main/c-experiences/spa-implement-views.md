---
keywords: spa vec;triggerView;views;at.js 2.x;react；シングルページアプリ
description: at.js 2.xをインストールし、1つのページアプリケーションのビューでtriggerView （）を呼び出して、マーケターがAdobe [!DNL Target] VECでそれらを使用できるようにする方法を説明します。
title: SPA VECのビューの実装
feature: Visual Experience Composer (VEC)
role: Developer
level: Experienced
exl-id: 2eadb51c-4532-44af-8489-af74e9c8d130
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
source-wordcount: '604'
ht-degree: 4%
---
# SPA VECのビューの実装 {#implement-views}

>[!BEGINSHADEBOX]

**このページで：** マーケターが[!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** （VEC）でそれらを使用できるように、at.js 2.xをインストールし、単一ページアプリケーションのビューで`triggerView()`を呼び出す方法を説明します。

>[!ENDSHADEBOX]

VECは、SPAのコードで定義されているビューのみを検出します。 この1回限りの開発者設定により、マーケターはビューを使用してVECでA/BおよびXT テストを実行できます。

## at.js 2.xのインストール

at.js 2.xはSPAを念頭に置いて開発されました。 以前のバージョンのat.jsでは、SPAのビューとVECはサポートされていません。

**[!UICONTROL 管理]** > **[!UICONTROL 実装]**&#x200B;の[!DNL Target] インターフェイスからat.js 2.xをダウンロードします。

![実装の詳細ダイアログボックス](/help/main/c-experiences/assets/imp-200.png)

at.js 2.xは、[Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch.html?lang=ja){target=_blank}のタグを通じてデプロイすることもできます。 ただし、タグの[!DNL Adobe Target]拡張機能は現在最新ではなく、サポートされていません。

## 各ビューでtriggerView （）を呼び出します {#trigger-view}

A/BまたはXT テストを実行するSPAのビューを定義したら、各ビューに対してat.js 2.xの[triggerView （） &#x200B;](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-triggerview-atjs-2.html){target=_blank}関数を呼び出し、ビュー名をパラメーターとして渡します。 この呼び出しにより、マーケターはVEC内のそれらのビューのテストを設計および実行できます。

`triggerView()`がビューに対して呼び出されない場合、VECはそのビューを検出しないため、マーケターはA/BまたはXT テストでビューを使用できません。

**`adobe.target.triggerView(viewName, options)`**

この関数は、次の2つのパラメーターを取ります。

* `viewName` （文字列、必須）: ビューを表す任意の文字列。 この名前は、VECの&#x200B;**[!UICONTROL 変更]** パネルに表示されます。このパネルでは、マーケターがアクションを作成し、A/BおよびXT アクティビティを実行します。 名前は次のルールを満たす必要があります。

  * 末尾のスペースがなく、空ではありません。
  * すべてのページに対して一意です。
  * `/`で始まるか終わりません（以下の警告を参照）。
  * `{page: true}` オプションを使用すると、同じビューが連続して複数回トリガーされません。

* `options` （オブジェクト、オプション）：次のオプションが含まれます。

  * `page` （ブール値、オプション）：呼び出しをインプレッションとしてカウントするかどうかを制御します。 次の表に、値を示します。

>[!WARNING]
>
>ビュー名は通常、URL パスから抽出され、「home」と「`/home`」は異なるビュー名です。

| `page`値 | エフェクト |
|---|---|
| **TRUE** （既定値） | インプレッション数を増やすために、通知がEdge サーバーに送信されます。 |
| **FALSE** | インプレッション数を増分する通知は送信されません。 この値を使用すると、オファーを含むページのコンポーネントのみを再レンダリングできます。 |

次の例では、仮想e コマース SPAに対してReactで`triggerView()`を呼び出しています。

+++ ホームサイト

ホームサイト全体でA/B テストを実行するには、ビューに「ホーム」という名前を付け、URLから抽出します。

React![&#128279;](/help/main/c-experiences/assets/react1.png)の ホームサイト

```javascript
function targetView() {
  var viewName = window.location.hash; // or use window.location.pathName if router works on path and not hash

  viewName = viewName || 'home'; // view name cannot be empty

  // Sanitize viewName to get rid of any trailing symbols derived from URL
  if (viewName.startsWith('#') || viewName.startsWith('/')) {
    viewName = viewName.substr(1);
  }

  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

// react router v4
const history = syncHistoryWithStore(createBrowserHistory(), store);
history.listen(targetView);

// react router v3
<Router history={hashHistory} onUpdate={targetView} >
```

+++

+++ 製品サイト

例えば、訪問者が&#x200B;**[!UICONTROL さらに読み込む]**&#x200B;をクリックした後に価格ラベルの色を赤に変更するなど、製品サイトの2行目をパーソナライズするには、そのボタンをクリックするとビューがトリガーされます。

React![&#128279;](/help/main/c-experiences/assets/react4.png)の製品サイト

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Products extends Component {
  render() {
    return (
      <button type="button" onClick={this.handleLoadMoreClicked}>Load more</button>
    );
  }

  handleLoadMoreClicked() {
    var page = this.state.page + 1; // assuming page number is derived from component's state
    this.setState({page: page});
    targetView('PRODUCTS-PAGE-' + page);
  }
}
```

+++

+++ チェックアウト

選択した配信の環境設定に応じてコンテンツをパーソナライズするには、**[!UICONTROL 通常の配信]**&#x200B;が選択されている場合は「通常の配信」、**[!UICONTROL Express配信]**&#x200B;が選択されている場合は「Express配信」の環境設定ごとにビューが作成されます。

React![&#128279;](/help/main/c-experiences/assets/react6.png)の チェックアウト

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Checkout extends Component {
  render() {
    return (
      <div onChange={this.onDeliveryPreferenceChanged}>
        <label>
          <input type="radio" id="normal" name="deliveryPreference" value={"Normal Delivery"} defaultChecked={true}/>
          <span> Normal Delivery (7-10 business days)</span>
        </label>

        <label>
          <input type="radio" id="express" name="deliveryPreference" value={"Express Delivery"}/>
          <span> Express Delivery* (2-3 business days)</span>
        </label>
      </div>
    );
  }
  onDeliveryPreferenceChanged(evt) {
    var selectedPreferenceValue = evt.target.value;
    targetView(selectedPreferenceValue);
  }
}
```

+++

ビューを実装した後、マーケターはそれらのアクティビティを作成できます。 詳細については、[VEC](/help/main/c-experiences/spa-visual-experience-composer.md#create-spa-activities)でのアクティビティの作成を参照してください。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-implement-views.md}}
