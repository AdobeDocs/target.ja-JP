---
keywords: FAQ;よくある質問;analytics for target;A4T;リダイレクト;リダイレクトオファー;adobe-mc-sdid;adobe_mc_ref
description: Analytics for [!DNL Target] （A4T）を使用する際のリダイレクトオファーの使用に関する質問に対する回答を検索します。 A4Tは、[!DNL Target]件のアクティビティに対するAnalytics レポートを有効にします。
title: リダイレクトオファー - A4T FAQ
feature: Analytics for Target (A4T)
role: Developer, User
level: Intermediate, Experienced
exl-id: 4706057f-bd8b-4562-94e0-be22b2e19297
TQID: 'https://experienceleague.adobe.com/hB-Umhf7zuD0T13ArxfxId2JA1SAi7siLBdPQklWLmA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1316'
ht-degree: 14%
---
# リダイレクトオファー - A4T FAQ {#a4t-faq-redirect-offers}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Analytics]をレポートソース （A4T）として使用するアクティビティでリダイレクトオファーを使用する場合に関するよくある質問（要件、リダイレクト URL パラメーター、データの不一致など）に対する回答を説明します。

>[!ENDSHADEBOX]

このページでは、[!DNL Adobe Analytics]が[!DNL Adobe Target] （A4T）のレポートソースとして使用される場合のリダイレクトオファーの使用に関するよくある質問に回答します。

## サポートと要件

+++ A4Tでのリダイレクトオファーのサポート

[!DNL Analytics for Adobe Target] （A4T）は、次の実装で[&#x200B; リダイレクトオファー](/help/main/c-experiences/c-manage-content/offer-redirect.md#task_33C80CD722564303B687948261484F94)をサポートしています。

| 実装 | サポート |
|---|---|
| [!DNL at.js] | はい。 [!DNL Analytics]をレポートソースとして使用するアクティビティでリダイレクトオファーを使用するには、実装が「A4Tを使用したリダイレクトオファーの最小要件」に記載されている最小要件を満たす必要があります。 |
| [!DNL Adobe Experience Platform Web SDK] | はい。 [!DNL Platform Web SDK]経由のA4Tは、リダイレクト オファーをサポートしています。 |

+++

+++ A4Tを使用したリダイレクトオファーの最小要件

実装は、次の最小要件を満たす必要があります。

* [!DNL Experience Cloud Visitor ID Service]: [!DNL visitorAPI.js] バージョン 2.3.0以降。
* [!DNL Adobe Analytics]: [!DNL appMeasurement.js] バージョン 2.1。
* [!DNL Adobe Target]: [!DNL at.js] バージョン 1.6.2以降。

これら 3 つのライブラリを、リダイレクトオファーを使用するページと訪問者のリダイレクト先となるページの両方に含める必要があります。

+++

+++ Visual Experience ComposerとフォームベースのExperience Composerのサポート

はい。組み込みのリダイレクト オファーを使用している限り、[[!UICONTROL Visual Experience Composer]](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) （VEC）と[[!UICONTROL Form-Based Experience Composer]](/help/main/c-experiences/form-experience-composer.md)の両方が[!DNL at.js]および[!DNL Platform Web SDK]でサポートされます。

カスタムコードをリダイレクトに使用する場合、[&#x200B; リダイレクト URL パラメーター](#redirect-url-parameters)で説明されているリダイレクト URL （`adobe_mc_sdid`および`adobe_mc_ref`）に関連付けられている2つの新しいパラメーターを入力する必要があります。

+++

+++ カスタムオファーまたはHTML リダイレクトオファー

いいえ。組み込みのリダイレクト オファーは、[!DNL Analytics]をレポートソース （A4T）として使用するアクティビティに使用する必要があります。 これは[!DNL at.js]と[!DNL Platform Web SDK]に適用されます。 [!DNL Target]の観点から、HTML オファーは不透明です。[!DNL Target]は、HTMLの特定の部分にリダイレクトをインスタンス化するJavaScriptが含まれていることを知ることはできません。

+++

## リダイレクト URL パラメーター {#redirect-url-parameters}

+++ リダイレクト URLに新しいクエリ文字列パラメーターが追加されました

次のクエリ文字列パラメーターが、リダイレクトオファーに関連付けられます。

| パラメーター | 説明 |
|--- |--- |
| `adobe_mc_sdid` | `adobe_mc_sdid` パラメーターは、補足データ ID （SDID）とExperience Cloud組織IDをデフォルトページから新しいページに渡します。 これらのIDにより、A4Tは、デフォルトページの[!DNL Target] リクエストと、新しいページの[!DNL Analytics] リクエストを「結合」することができます。<br>URLでSdidを渡す予定の形式（ハイブリッド アプリの場合、または1つのアプリからweb サイトまたは1つのweb サイトから別のweb サイトへ）は`ex. adobe_mc_sdid=SDID=123\|MCORGID=123456789@AdobeOrg\|TS=1498569322`です |
| `adobe_mc_ref` | `adobe_mc_ref` パラメーターは、デフォルトのページの参照 URL を新しいページに渡します。 AppMeasurement.js バージョン 2.1 （以降）で使用する場合、[!DNL Analytics]はこのパラメーター値を新しいページの参照URLとして使用します。 |

これらのパラメーターは、VECの組み込みリダイレクト オファーとフォームベースのExperience Composerが使用され、訪問者ID サービスがページに実装されると、リダイレクト URLに自動的に追加されます。 カスタムリダイレクトコードをVECまたはフォームベースのコンポーザーで使用する場合、これらのパラメーターをカスタムコードで渡す必要があります。

+++

+++ 参照URLを新しいページに渡す必要がある理由

訪問者が、リダイレクトアクティビティがライブになっているサイト （`www.mysite.com/index.html`）のホームページへの[!DNL `www.google.com`]のリンクをクリックし、その後、新しいページ （`www.mysite.com/index2.html`）にリダイレクトされるとします。

以前は、新しいページの[!DNL Analytics] リクエストで、[!DNL `www.google.com`]ではなく[!DNL `www.mysite.com/index.html`]の参照URLが報告されていました。 そのため、参照 URL に関連付けられた [!DNL Analytics] のレポート（例えば、マーケティングチャネルレポート）が不正確になっており、 報告書は、訪問が[!DNL `www.google.com`]から来たという事実を失っていました。

[!DNL at.js] バージョン 0.9.6 （以降）および[!DNL AppMeasurement.js] 2.1 （以降）では、新しいページの[!DNL Analytics] リクエストで[!DNL `www.google.com`]の参照URLが報告されます。

+++

+++ URLからパラメーターを削除するWeb サーバー

IT チームと協力して、`adobe_mc_sdid`および`adobe_mc_ref`個のパラメーターを許可リストに加えるします。

+++

+++ A4Tを使用せず、追加のパラメーターを使用せずにアクティビティをリダイレクトします

次のすべてに該当する場合は、カスタムコード付きのリダイレクトを使用します。

* A4Tはリダイレクトアクティビティでは使用されません。
* 訪問者ID サービスが実装されます。
* パラメーターをURLに自動的に追加することはできません。

ただし、ベストプラクティスとして、`adobe_mc_ref` パラメーターをURLに保持して、リファラー情報を[!DNL Analytics]に正しく報告することができます。

+++

+++ adobe_mc_refおよびadobe_mc_sdid パラメーターの二重URL エンコーディング

A4Tとリダイレクトのオファーを使用すると、[!DNL Target]は`adobe_mc_ref`と`adobe_mc_sdid`のパラメーターをURLに追加します。 これらの値は既に URL エンコードされています。 多くの場合、すべてが期待通りに機能します。 ただし、一部の顧客では、クエリ文字列パラメーターを再度エンコードしようとするロードバランサーまたはweb サーバーが存在する場合があります。

このダブルエンコーディングでは、Visitor APIは`adobe_mc_sdid`値をデコードしようとするとSDID値を抽出できず、新しいSDIDを生成します。 このプロセスにより、誤ったSDID値が[!DNL Target]と[!DNL Analytics]に送信され、[!DNL Analytics]件のレポートでリダイレクトの分割が不均等になります。

[!DNL Adobe]では、これらの値が何らかの形で変換されないように、`adobe_mc_ref`と`adobe_mc_sdid`を許可リストに加えるするように、IT チームと話し合うことをお勧めします。

+++

## データの不一致とカウント

+++ A4TとAnalytics間のデータの相違

データに多少相違があることが予想されます。 詳しくは、[A4T を使用する場合と使用しない場合とでの Target と Analytics 間での予想されるデータの相違](/help/main/c-integrating-target-with-mac/a4t/understanding-expected-data-variances.md)を参照してください。

+++

+++ A4T アクティビティのリダイレクトオファーによるトラフィック分布の相違を最小限に抑える

**[!UICONTROL Analytics for Target]** （A4T）で構成されたアクティビティでリダイレクトオファーを使用する場合、トラフィック分布の変動の程度が大きいと報告された顧客数は限られています。

次の点に留意してください。

* [!DNL Target]と[!DNL Analytics]の呼び出しの順序が正しくないと、バリエーションの程度が高くなる可能性があります。

  [!DNL Target]呼び出しは、ソースページ（リダイレクトが発生する場所）と宛先ページ（リダイレクトが終了する場所）の[!DNL Analytics]呼び出しの前に行う必要があります。

* リダイレクトオファーがA4T リダイレクトアクティビティで使用されていることを確認します。
* （リダイレクトが発生する）ソースページに複数の[!DNL Target]場所のリクエストがある場合、[!DNL Adobe]は最初の[!DNL Target]場所のリクエストでリダイレクトアクティビティを実行することを推奨します。

  最初の[!DNL Target]の場所リクエストでリダイレクトアクティビティを実行すると、他の[!DNL Target]の場所リクエストで発生し、レポートでカウントされるアクティビティの選定の可能性が低下します。 リダイレクトされた訪問者は、エクスペリエンスが表示されないので、他のアクティビティのレポートでカウントする必要はありません。

+++

+++ 元のページとリダイレクトページでカウントされたページビュー

at.js バージョン 1.6.3以降を使用する場合、両方のページのページビュー数は問題ありません。 この競合状態は、以前のバージョンを使用する顧客にのみ影響します。 [!DNL Target] チームは、現在のバージョンと2番目の最新バージョンの2つのバージョンのat.jsを管理しています。 [&#x200B; サポートされているバージョン &#x200B;](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=ja){target=_blank}が実行されていることを確認するために、必要に応じてat.jsをアップグレードします。

サポートされていない以前のバージョンのat.jsでは、最初のページでリダイレクトが実行される前に[!DNL Analytics]呼び出しが実行される競合状態が発生する可能性があります。 この場合、元のページとリダイレクトページのページビューがすべてカウントされる可能性があります。 その結果、訪問者がこの最初のページを実際に「見た」ことがない場合、最初のページに追加のページビューが表示されます。

次の方法をお勧めします。

* フォームベースのExperience Composerを使用してリダイレクトアクティビティを構築し、コードがページ上で実行される場所により、ページリダイレクトの速度を上げます。
* リダイレクトが元のページを返すデフォルトのエクスペリエンスも含め、あらゆるエクスペリエンスに対してリダイレクトオファーを作成します。 各エクスペリエンスにリダイレクトオファーを作成することで、カウント間違いが発生した場合に、あらゆるエクスペリエンスで発生するようにします。 レポートと分析はテストに対して引き続き有効です。

デフォルト（コントロール）エクスペリエンスを含め、アクティビティ内のすべてのエクスペリエンスにリダイレクトオファーを使用する理由は、すべてのエクスペリエンスに同じ条件を適用することです。 例えば、デフォルトエクスペリエンスにリダイレクトオファーがなく、他のエクスペリエンスリダイレクトオファーがある場合、リダイレクトオファーのないエクスペリエンスは、速度の点で有利です。

リダイレクトオファーは、一時的なシナリオ（テストなど）にのみ推奨されます。 リダイレクトオファーは、恒常的なシナリオ（パーソナライゼーションなど）には推奨されません。 「勝者」が決定されたら、リダイレクトを削除して、ページ読み込みのパフォーマンスを向上させます。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-redirect-offers.md}}
