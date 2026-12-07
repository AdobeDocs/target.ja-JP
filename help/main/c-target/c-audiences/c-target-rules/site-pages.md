---
keywords: サイトページ；ターゲットサイトページ；ターゲティング；現在のページ；現在のページ；前のページ；ターゲットの前ページ；ランディングページ；ターゲットランディングページ；http ヘッダー
description: サイトの特定のページにいる[!DNL Adobe Target]を使用して訪問者をターゲティングする方法について説明します。
title: サイトページに基づいて訪問者をターゲティングできますか？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 4c770b7b-775f-4483-aced-43f18a9a68c1
TQID: https://experienceleague.adobe.com/ROMKabnbH3yE-W61IQk9CtNpKMg7zA6-qdxu272EVOI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '967'
ht-degree: 9%
---
# サイトのページ {#site-pages}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;表示されたページ、そのページ、表示されたページ、またはリクエストのHTTP ヘッダーに基づいて、オーディエンス内の訪問者をターゲティングする方法を説明します。

>[!ENDSHADEBOX]

オーディエンスビルダーの[!UICONTROL &#x200B; サイトページ &#x200B;] カテゴリは、サイト上の特定のページにアクセスする[!DNL Adobe Target]を使用する訪問者をターゲットにします。

## サイトページをターゲットとするオーディエンスの作成 {#create}

訪問者が訪問したページや、リクエストのHTTP ヘッダー内の情報にもとづいて、訪問者をターゲティングするオーディエンスを作成します。

1. [!DNL Target] インターフェイスで、「**[!UICONTROL オーディエンス]**」 > 「**[!UICONTROL オーディエンスを作成]**」をクリックします。

1. オーディエンスに名前を付け、オプションの説明を追加します。

1. **[!UICONTROL サイトページ]**&#x200B;をオーディエンスビルダーペインにドラッグ&amp;ドロップします。

   ![サイトページオーディエンス](assets/target_site_pages.png)

1. **[!UICONTROL Select]** ドロップダウンリストをクリックし、[&#x200B; サイトページオプション &#x200B;](#site-page-options)で説明されているオプションのいずれかを選択し、必要に応じてルールを設定します。

   ルールの後続のドロップダウンリストで使用できるオプションと評価者は、選択したオプションによって異なります。 次の図は、**[!UICONTROL 現在のページ]**&#x200B;が選択されている場合に使用できるオプションを示しています。

   ![現在のページ &#x200B;](assets/current-page.png)

1. （オプション）オーディエンスの追加ルールを設定します。

1. 「**[!UICONTROL Done]**」をクリックします。

## サイトページオプション {#site-page-options}

**[!UICONTROL Select]**&#x200B;を選択すると、最初のドロップダウンリストで次のオプションを使用できます。

| オプション | ターゲット | 2番目のドロップダウンリストのオプション |
| --- | --- | --- |
| **[!UICONTROL 現在のページ]** | ユーザーが表示しているページ。 | **[!UICONTROL URL]**、**[!UICONTROL ドメイン]**、**[!UICONTROL クエリ]**、**[!UICONTROL サブドメイン]**、**[!UICONTROL トップレベルドメイン]**、**[!UICONTROL パス]**、**[!UICONTROL ハッシュ（#）フラグメント]** |
| **[!UICONTROL 前のページ]** | ユーザーが現在のページをクリックする前に表示していたページ。 | **[!UICONTROL URL]**、**[!UICONTROL ドメイン]**、**[!UICONTROL クエリ]**、**[!UICONTROL サブドメイン]**、**[!UICONTROL トップレベルドメイン]**、**[!UICONTROL パス]** |
| **[!UICONTROL ランディングページ]** | 訪問者がサイトにアクセスする際に最初に表示されるページ。 | **[!UICONTROL URL]**、**[!UICONTROL ドメイン]**、**[!UICONTROL クエリ]**、**[!UICONTROL サブドメイン]**、**[!UICONTROL トップレベルドメイン]**、**[!UICONTROL パス]**、**[!UICONTROL ハッシュ（#）フラグメント]** |
| **[!UICONTROL HTTP ヘッダー]** | [!DNL Target] リクエストのHTTP ヘッダー内の情報。 | [HTTP ヘッダー](#http-header)にリストされているHTTP ヘッダー |

[!DNL Target]がURLを評価する方法について詳しくは、[&#x200B; ターゲットとオーディエンスに関するFAQ](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md)を参照してください。

### 前のページ {#previous-page}

ユーザーがトラッキングするページを表示するには、前のページから現在のページまでクリックする必要があります。 ユーザーがブラウザーで新しいURLを入力した場合、前のページは追跡されません。 このページの実際の内容は、サイトのデザインによって異なります。 例えば、現在のページに特定の製品に関する情報が表示されている場合、前のページは、訪問者が特定の項目を選択するカテゴリーページ（例えば、特定の種類のカメラを複数表示するページ）であったり、最終的なページに至るホームページであったりします。

### ランディングページ {#landing-page}

ランディングページとは、サイトにアクセスしたときに訪問者が最初に目にするページのことです。 例えば、訪問者が Google 上のリンクをクリックしてカテゴリページが開いた場合は、そのカテゴリページがランディングページになります。 リンクがホームページにリンクする場合、ホームページはランディングページです。 ランディングページは訪問者のセッションで記憶されるので、サイトのより深いターゲットは、このセッションの訪問者のランディングページに基づくことができます。

>[!NOTE]
>
>`landing.url` サブドメインの変更またはダイレクトURLの置換時にオブジェクトがリセットされます。

### HTTP ヘッダー {#http-header}

このオプションは、[!DNL Target] リクエストのHTTP ヘッダー内の情報を評価します。 例えば、HTTP ヘッダーに言語情報が含まれている場合、`Accept-Language: es`条件を含むルールは、スペイン語でページにアクセスする訪問者をターゲットにします。

+++ 使用可能なHTTP ヘッダー

**[!UICONTROL Accept]**、**[!UICONTROL Accept-Charset]**、**[!UICONTROL Accept-Encoding]**、**[!UICONTROL Accept-Language]**、**[!UICONTROL Authorization]**、**[!UICONTROL Cache-Control]**、**[!UICONTROL Connection]**、**[!UICONTROL Content-Length]**、**[!UICONTROL Content-MDS]**、**[!UICONTROL Content-Type]**、**[!UICONTROL 日付]**、**[!UICONTROL Expect]**, **[!UICONTROL From]**, **[!UICONTROL Host]**, **[!UICONTROL If-Match]**, **[!UICONTROL If-Modified-Since]**, **[!UICONTROL If-None-Match]**, **[!UICONTROL If-Range]**, **[!UICONTROL If-Unmodified-Since]**, **[!UICONTROL Max-Forwards]**, **[!UICONTROL Pragma**&#x200B;[!UICONTROL , Proization **[!UICONTROL 範囲]**、**[!UICONTROL リファラー]**、**[!UICONTROL TE]**、**[!UICONTROL アップグレード]**、**[!UICONTROL ユーザーエージェント]**、**[!UICONTROL 経由]**&#x200B;および&#x200B;**[!UICONTROL 警告]**]&#x200B;**]**

+++

### ドメインとクエリ {#domain-query}

**[!UICONTROL 現在のページ]**、**[!UICONTROL 前のページ]**&#x200B;または&#x200B;**[!UICONTROL ランディングページ]**&#x200B;が選択されている場合、**[!UICONTROL ドメイン]**&#x200B;および&#x200B;**[!UICONTROL クエリ]**&#x200B;のオプションを使用できます。 これらのオプションを選択する際には、次の点を考慮してください。

* **ドメイン：**&#x200B;ページの完全ドメイン。 ドメインを指定する際には、ベストプラクティスとして、「次を含む」を使用することが推奨されます。 例えば、「Domain equals facebook.com」は`m.facebook.com`または`www.facebook.com`を受け付けません。 「ドメインにはfacebook.comが含まれています」は、facebook.comの任意のバリアントを受け入れます。
* **クエリ：**&#x200B;最初の疑問符（?）の後のURLの内容。

  `foo.html?e0a72cb2a2c7`

### ユーザー定義のクエリパラメーターとヘッダー {#user-defined}

サイトページのオーディエンスは、「ユーザー定義クエリパラメーター」または「ユーザー定義ヘッダー」を使用して作成することもできます。 それぞれの使い分けは次のとおりです。

* ユーザーが選択したルールが&#x200B;**[!UICONTROL 現在のページ]**、**[!UICONTROL ランディングページ]**&#x200B;または&#x200B;**[!UICONTROL 前のページ]**&#x200B;の場合のクエリパラメーター
* ユーザーが選択したルールがHTTP ヘッダーである場合のヘッダー

## トラブルシューティング {#ts}

* ランディングページオーディエンスを正しく機能させるには、at.js JavaScript ライブラリが`document.referrer`属性を使用してページから取得する`mboxReferrer` パラメーター（配信APIの場合は`context.address.referringUrl` パラメーター）をリクエストに設定する必要があります。 この`HTMLDocument`属性は、ユーザーがナビゲートしたページのURIを返します。 この属性の値は、ユーザーが直接ページに移動する際に空の文字列です（リンクではなく、ブックマークを介して）。

  この動作が要件と一致しない場合は、次のいずれかの操作を実行することを検討してください。

  * ターゲティング目的で使用する[mbox パラメーター](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=ja){target=_blank}を[!DNL Target]に渡します。
  * ランディングページアクティビティの代わりに[A/B テスト アクティビティ &#x200B;](/help/main/c-activities/t-test-ab/test-ab.md)を使用します。 A/B テスト アクティビティは、同じ訪問者のエクスペリエンスを切り替えません。
  * 代わりに[訪問者プロファイル &#x200B;](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md)を使用してください。

* コンマを含む文字列に「starts/ends with」評価子を使用する場合、これらの文字列は値の配列として評価され、コンマで区切られた各値が評価されます。 例えば、ヘッダーの値`Accept-Language: en,zh;q=0.9,en-IN;q=0.8,zh-CN;q=0.7`は次のような条件に適合します。

  * zhで始まり，
  * enから始まり，
  * 0.7で終わる
  * 0.8で終わります。

## トレーニングビデオ {#training-video}

+++ オーディエンスの作成

このビデオでは、オーディエンスカテゴリの使用に関する情報を示します。

* オーディエンスの作成
* オーディエンスカテゴリの定義

>[!VIDEO](https://video.tv.adobe.com/v/3507771?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-site-pages.md}}
