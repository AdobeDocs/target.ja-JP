---
keywords: 動的データ、アセット、データ、オファー、パーソナライズオファー、パーソナルオファー、トークン置換
description: '[!DNL Adobe Target]がサーバーサイドで置き換える動的な値を含むオファーに訪問者とアクティビティ情報を表示する方法について説明します。'
title: 動的データをオファーに渡す
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: b8f9c6eb-1000-41a2-aa3f-bc42c1ef5669
TQID: 'https://experienceleague.adobe.com/SzzxgYAYlWviRCrG-LhAixFJbgHEN73shrt7jZOmp4Y'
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '587'
ht-degree: 14%
---
# 動的データをオファーに渡す {#pass-dynamic-data}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Target]がサーバーサイドで置き換える動的な値を含むオファーで、訪問者とアクティビティ情報を表示する方法について説明します。

>[!ENDSHADEBOX]

オファーは、[!DNL Adobe Target] プロファイルに保存されている訪問者情報を表示できます。 アクティビティの名前やエクスペリエンスの名前などのアクティビティ情報も、同様に使用できます。 ひとつのオファーから、各訪問者の興味関心、過去の行動、全体的なプロファイルにもとづいて、パーソナライズされたコンテンツが返されます。

訪問者の好み、行動、ステータスをプロファイルに保存し、次の訪問時にメッセージを繰り返すことができます。 ダイナミックオファーも拡張できます。アクティビティ内の単一のオファーに、すべての訪問者に対してパーソナライズされたメッセージが表示されます。 訪問者の意図が変化すると、web サイトのコンテンツがその変化を自動的に反映します。

## ビジネスケース

* 割引オファーを昇格して、最後に購入した製品を「再入力」または「補充」することができます。 カタログ内の各項目に対して個別のオファーを提供するのではなく、動的なテキストを含む1つのオファーで、プロファイルから「最後に購入した製品」が読み取られ、オファーにリンクが表示されます。
* 訪問者が`keyword=world cup`さんとランディングページに到着します。 オファーには、「*ワールドカップ*」という語句が表示されます。
* （1）訪問者のカートに最後に追加されたアイテム（Nike Air Max 1000s）、（2）訪問者の色の好み（黒）、（3）訪問者のお気に入りの靴以外のカテゴリ（パーカー）などの情報で、レコメンデーションラベルをパーソナライズします。 例:「クールな『黒』『パーカー』で、あなたの『Nike Air Max 1000』をコーディネートしましょう！」

## 例

at.js 2.xでは、プロファイルパラメーターは[targetPageParams （） &#x200B;](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparams.html?lang=ja)を持つページ読み込み要求で渡されます。

```javascript
targetPageParams = function() {
  return {
    "profile.keyword": "World Cup"
  };
};
```

オファーは次のパラメーターを使用します。

* HTML オファーコード：`Get your ${profile.keyword} information here!`
* 訪問者に表示されるテキスト：ここでワールドカップ情報を入手してください！

## トークンの置換に使用できる値 {#token-values}

次の値は、オファー内のコンテンツに置き換えることができます。

| 値 | 例 |
|--- |--- |
| in-mbox プロファイルパラメーター | `${profile.age}` |
| script プロファイルパラメーター | `${user.lifetimeSpend}` |
| mbox パラメーター | `${mbox.favoriteColor}` |
| キャンペーン情報 | `${campaign.name}`、`${campaign.recipe.name}`、`${campaign.id}`、`${campaign.recipe.id}`、および `${campaign.recipe.trafficType}` |
| 一意の訪問者ID | `${user.pcId}` |
| 一意のセッション ID | `${user.sessionId}` |
| 訪問者の最初のセッション（trueまたはfalse） | `${user.isFirstSession}` |
| 過去の行動 | `${user.endpoint.lastPurchasedEntity}`, `${user.endpoint.lastViewedEntity}`, `${user.endpoint.mostViewedEntity}`, `${user.endpoint.categoryAffinity}` |

デバッグの目的では、`${campaign.name}`、`${campaign.id}`、`${campaign.recipe.name}`、`${campaign.recipe.id}`、`${offer.name}`、`${offer.id}`などの情報をコンソールに記録できます。

[!DNL Recommendations]個のデザインについては、[&#x200B; デザインの概要](/help/main/c-recommendations/c-design-overview/design-overview.md)の追加例を参照してください。

## 実装

mboxに渡されるプロファイルパラメーターは、次の構文を使用します。

```text
${profile.parameter}
```

プロファイルスクリプトで作成されたプロファイルパラメーターは、次の構文を使用します。

```text
${user.parameter}
```

[!DNL Recommendations] デザインでは、動的属性は、ドル記号（$）の前にバックスラッシュ（\）を付けて適切にレンダリングされます。

```text
\${user.endpoint.lastViewedEntity}
```

これらの変数はサーバーサイドの値に置き換えられるため、表示に引用符やその他のJavaScriptは必要ありません。

オファーに公開される値には、次の構文を使用してデフォルト値を設定することもできます。

```text
${user.testAttribute default="All Items!"}
```

`testAttribute`が存在しないか空白の場合、「すべての項目！」を選択します。 書き出されています。 空の属性値が有効で、デフォルトではなく書き出す必要がある場合は、次を使用します。

```text
${user.testAttribute default="All Items!" show_blank="true"}
```

表示された値はエスケープすることも、エスケープ解除することもできます。 例えば、アポストロフィを持つ値をエスケープして、ページ上のJavaScriptを壊さないようにすることができます。オファーはJavaScriptで書かれるので、1つのアポストロフィを引用符と混同することができます。 次に例を示します。

```text
${user.encodedValue encode="unescape"}
```

```text
${user.unencodedValue encode="escape"}
```

オファーのコンテンツで使用されるオファーパラメーター（`offer.name`, `offer.id`）は、エクスペリエンスレベルで評価されます。 オファーがエクスペリエンスに設定された複数のオファーの1つである場合、パラメーターは最後に追加されたオファーの値を取ります。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-passing-profile-attributes-to-the-html-offer.md}}
