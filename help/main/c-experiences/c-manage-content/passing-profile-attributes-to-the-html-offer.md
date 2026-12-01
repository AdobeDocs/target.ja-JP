---
keywords: 動的データ、アセット、データ、オファー、パーソナライズオファー、パーソナルオファー、トークン置換
description: '[!DNL Adobe Target]のオファーに動的データを渡す方法について説明します。'
title: 動的データをオファーに渡すにはどうすればよいですか？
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
source-git-commit: 28d8fe7a7465ca7b725f504720045ec4bf0519d9
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 55%
---
# 動的データをオファーに渡す

[!DNL Adobe Target] プロファイルに保存されている訪問者情報を動的に表示できます。 同様に、アクティビティの名前（アクティビティ名やエクスペリエンス名など）を使用し、訪問者の関心、過去の行動、プロファイル全体に基づいてパーソナライズされたコンテンツを動的に返す単一オファーを作成することもできます。

## ビジネスケース

* 割引オファーを昇格して、最後に購入した製品を「再入力」または「補充」することができます。 カタログ内のアイテムごとに個別のオファーを作成する代わりに、動的テキストを使用してオファーを作成し、プロファイルから「最後に購入した製品」を読み取り、オファーにリンクを表示できます。
* 訪問者が、`keyword=world`&#x200B;`cup` を含むランディングページに到達します。 この場合、「*ワールドカップ*」という用語をオファーに表示します。
* （1）訪問者のカートに最後に追加された商品（Nike Air Max 1000台）、（2）訪問者の色設定（黒）、（3）訪問者のお気に入りの靴ではないカテゴリー（パーカー）などの情報で、レコメンデーションラベルをパーソナライズします。 例:「クールな『黒』『パーカー』で、あなたの『Nike Air Max 1000』をコーディネートしましょう！」

## 技術的利点

訪問者固有の環境設定、行動、ステータスは訪問者のプロファイルに保存できるため、次の訪問でこのメッセージを繰り返すことができます。 動的オファーを使用すると、すべての訪問者に対してパーソナライズされたメッセージを表示するアクティビティ内で単一のオファーを設定できるようになるので、より大きな規模で実現できます。 訪問者の意図が変わると、あなたの Web サイトのコンテンツは自動的にそれらの変更を反映します。

## 例

* `mboxCreate("landingpage"`, `"profile.keyword=World Cup");`

* HTML オファーコード：`Get your ${profile.keyword} information here!`
* 訪問者は、ここでワールドカップの情報を入手してください！

次の値はトークンで置き換えることができます。

| 値 | 例 |
|--- |--- |
| in-mbox プロファイルパラメーター | `${profile.age}` |
| script プロファイルパラメーター | `${user.lifetimeSpend}` |
| mbox パラメーター | `${mbox.favoriteColor}` |
| キャンペーン情報 | `${campaign.name}`、`${campaign.recipe.name}`、`${campaign.id}`、`${campaign.recipe.id}`、および `${campaign.recipe.trafficType}` |
| ユニーク訪問者 ID | `${user.pcId}` |
| 一意のセッション ID | `${user.sessionId}` |
| 訪問者の最初のセッション（true または false） | `${user.isFirstSession}` |
| 過去の行動 | `${user.endpoint.lastPurchasedEntity}`, `${user.endpoint.lastViewedEntity}`, `${user.endpoint.mostViewedEntity}`, `${user.endpoint.categoryAffinity}` |

デバッグ目的でコンソールに `${campaign.name}`、`${campaign.id}`、`${campaign.recipe.name}`、`${campaign.recipe.id}`、`${offer.name}`、`${offer.id}`、`${campaign.name}` などの情報を記録します。

[!DNL Recommendations]件のデザインについては、[&#x200B; デザインの概要](/help/main/c-recommendations/c-design-overview/design-overview.md)の追加例を参照してください。

## 実装

mboxに渡されるプロファイルパラメーターの場合は、次の構文を使用します。

`${profile.parameter}`

プロファイルスクリプトで作成されたプロファイルパラメーターの場合は、次の構文を使用します。

`${user.parameter}`

[!DNL Recommendations] デザインで動的属性を使用する場合、動的値を適切にレンダリングするには、ドル記号（$）の前にバックスラッシュ（\）を挿入する必要があります。

`\${user.endpoint.lastViewedEntity}`

これらの変数はサーバー側の値で置き換えられるので、引用符やその他の JavaScript がなくても正しく表示されます。

デフォルト値は、オファーに公開する値に指定することもできます。 構文は次のようになります。

`${user.testAttribute default="All Items!"}`

`testAttribute`が存在しないか空白の場合、「すべての項目！」を選択します。 書き出されています。 空白の属性値が有効で、デフォルト値を表示する代わりに空白の属性値を書き出す必要がある場合は、次の構文を使用できます。

`${user.testAttribute default="All Items!" show_blank="true"}`

表示する値をエスケープしたり、エスケープ解除したりすることもできます。 例えば、値にアポストロフィがある場合は、値をエスケープして、ページのJavaScriptを壊さないようにすることができます。 （オファーは JavaScript で書き出されるので、シングルアポストロフィが引用符と見なされて問題になる可能性があります）。 例：

`${user.encodedValue encode="unescape"}`

`${user.unencodedValue encode="escape"}`

オファーのコンテンツで使用されるオファーパラメーター（offer.name、offer.id）の場合：

そのオファーがエクスペリエンスに設定された複数のオファーの1つである場合、最後に追加されたオファーの値がパラメーターの値に入力されます。 つまり、これらのパラメーターはエクスペリエンスレベルで評価されます。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-passing-profile-attributes-to-the-html-offer.md}}
