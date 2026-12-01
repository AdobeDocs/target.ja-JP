---
keywords: json オファー；json オファーの作成
description: '[!DNL Adobe Target]でJSON オファーを作成する方法と、ページまたはアプリケーションでコンテンツを取得する方法について説明します。'
title: JSON オファーの作成
feature: Experiences and Offers
role: User, Developer
level: Experienced
exl-id: 793665a4-4cd6-458f-8225-ba23e503a115
TQID: 'https://experienceleague.adobe.com/BI7N44iK4Ce2xOiz1vgh4O9efGZFAvK83RsL1368ItU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '540'
ht-degree: 3%
---
# JSON オファーの作成 {#create-json-offers}

>[!BEGINSHADEBOX]

**このページ：** [!DNL Adobe Target]でJSON オファーを作成する方法と、ページまたはアプリケーションでコンテンツを取得する方法について説明します。

>[!ENDSHADEBOX]

JSON オファーは、[!UICONTROL &#x200B; フォームベースのExperience Composer]で使用するために、[!DNL Adobe Target]の[!UICONTROL &#x200B; オファーライブラリ &#x200B;]で作成されます。 フォームベースのアクティビティでは、SPA フレームワークまたはサーバーサイド統合で使用するために、[!DNL Target]決定でJSON形式でオファーを送信する必要があるユースケースをサポートしています。

## JSONの考慮事項

JSON オファーには、次の情報が適用されます。

* JSON オファーは現在、[!UICONTROL A/B テスト &#x200B;]、[!UICONTROL Automated Personalization] （AP）、[!UICONTROL &#x200B; エクスペリエンスのターゲット設定] （XT）アクティビティでのみ使用できます。
* JSON オファーは、[&#x200B; フォームベースのアクティビティ &#x200B;](/help/main/c-experiences/form-experience-composer.md)でのみ使用できます。
* JSON オファーは、[&#x200B; サーバーサイド APIとMobile Node.js、Java、.NET、およびPython SDK](https://experienceleague.adobe.com/ja/docs/target-dev/developer/server-side/server-side-overview){target=_blank}を使用して直接取得できます。
* ブラウザーでは、`setJson` アクションでアクションをフィルタリングすることで、[getOffer （） &#x200B;](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}を通じてat.js 1.2.3以降でのみ、JSON オファーを取得できます。
* JSON オファーは、文字列ではなくネイティブの JSON オブジェクトとして配信されます。 これらのオブジェクトの消費者は、文字列として処理してJSON オブジェクトに変換する必要がなくなりました。
* HTML オファーなどの他のオファーとは異なり、JSON オファーは視覚的ではないため、自動的には適用されません。 開発者は、[getOffer （） &#x200B;](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}でオファーを明示的に取得するコードを記述する必要があります。

## JSON オファーの作成 {#section_BB9C72D59DEA4EFB97A906AE7569AD7A}

JSON オファーは、[!DNL Target]決定がSPA フレームワークまたはサーバーサイド統合に送信するJSON コンテンツを保持します。

1. 「**[!UICONTROL オファー]**」 > 「**[!UICONTROL コードオファー]**」をクリックします。

1. 「**[!UICONTROL オファーを作成]**」 > 「**[!UICONTROL JSON オファー]**」をクリックします。

   ![1つのリダイレクトオファーを選択し、「追加」ボタンをクリックしたリダイレクトオファーダイアログの変更](assets/json_offer.png)

1. オファーの名前を入力します。

1. （条件付き） [[!DNL Target Premium]  アカウント &#x200B;](/help/main/c-intro/intro.md#premium)の場合、[&#x200B; ワークスペース &#x200B;](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#workspace)を選択します。
1. （条件付き）プロファイル属性を選択します。

   Real-Time CDP プロファイル属性は、[!DNL Target]と共有して、HTMLおよびJSON オファーで使用できます。 [Real-Time CDP プロファイル属性を [!DNL Target]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#rtcdp-profile-attributes)と共有するを参照してください。

1. **[!UICONTROL コード]** ボックスにJSON コードを入力するか、貼り付けます。

   ![名前フィールドとWorkspace フィールド、プロファイル属性リストとAdobe Experience Platform フォルダーとAdobe Target フォルダー、およびコードボックスを含むJSON オファーダイアログを作成する](/help/main/c-experiences/c-manage-content/assets/json-example.png)

1. 「**[!UICONTROL 作成]**」をクリックします。

[!UICONTROL Offers] ライブラリにJSON オファーのみを表示するには、**[!UICONTROL フィルターを表示]** アイコン （![&#x200B; フィルターを表示アイコン &#x200B;](/help/main/assets/icons/Filter.svg)）をクリックし、**[!UICONTROL JSON オファー]** チェックボックスを選択します。

## アクション配列の構造 {#section_A54F7BB2B55D4B7ABCD5002E0C72D8C9}

JSON オファーは、[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)で作成されたアクティビティでのみサポートされます。 現在、JSON オファーは、ダイレクト APIまたはSDK呼び出しでのみ使用できます。

成功コールバックに渡されるアクションは、オブジェクトの配列です。 例えば、1つのJSON オファーに次のコンテンツを含めることができます。

```json
{ 
  "demo": {"a": 1, "b": 2} 
}
```

アクション配列には、次の構造があります。

```javascript
[ 
 { 
   action: "setJson", 
   content: [{ 
     "demo": {"a": 1, "b": 2} 
   }] 
 }  
]
```

JSON オファーを抽出するには、アクションを繰り返し実行し、`setJson` アクションを含むアクションを見つけ、コンテンツ配列を繰り返します。

## 例：属性へのアクセス {#section_85B07907B51A43239C8E3498EF58B1E5}

この例では、次のJSON オファーがweb ページに配信されます。

```json
{ 
    "_id": "5a65d24d8fafc966921e9169", 
    "index": 0, 
    "guid": "7c006504-c6f7-468d-a46f-f72531ea454c", 
    "isActive": true, 
    "balance": "$2,075.06", 
    "picture": "https://placehold.it/32x32", 
    "tags": [ 
      "esse", 
      "commodo", 
      "excepteur"
    ], 
    "friends": [ 
      { 
        "id": 0, 
        "name": "Carla Lyons" 
      }, 
      { 
        "id": 1, 
        "name": "Ollie Mooney" 
      } 
    ], 
    "greeting": "Hello, Stephenson Fernandez! You have 4 unread messages.", 
    "favoriteFruit": "strawberry" 
} 
  
```

次のコードは、`greeting`属性にアクセスします。

```javascript
adobe.target.getOffer({   
  "mbox": "name_of_mbox", 
  "params": {}, 
  "success": function(offer) {           
        console.log(offer[0].content[0].greeting); 
  },   
  "error": function(status, error) {           
      console.log('Error', status, error); 
  } 
});
```

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-create-json-offer.md}}
