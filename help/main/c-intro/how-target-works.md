---
keywords: Adobe Experience Platform Web SDK;aep web sdk;aep sdk;検索エンジンの最適化;検索エンジンの最適化;seo;エッジクラスター;セントラルクラスター;at.js;mbox.js;
description: JavaScript ライブラリ（AEP Web SDKおよびat.js）、アクティビティの種類、Adobe データセンター、SEO テスト、ボットなど、[!DNL Adobe Target]の仕組みについて説明します。
title: '[!DNL Target] の仕組み'
feature: Overview
role: User, Developer
level: Intermediate
exl-id: 8a93e061-0be7-4ecc-b511-2210094547f2
TQID: 'https://experienceleague.adobe.com/KZR3HivCPj0FVhB7fmt-WEjsniUsupTK1-52UqwtbKE'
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
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: a09a5a04-e30b-4d55-b031-38e6f5ec86db
    internal-label: Experience design
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2140'
ht-degree: 14%
---
# [!DNL Adobe Target] の仕組み {#how-target-works}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Target]がJavaScript ライブラリで実装される方法、各アクティビティタイプがコンテンツを提供する方法、[!DNL Target] Edge Network、SEO ガイドライン、およびボット検出がエクスペリエンスに与える影響について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target]の仕組みを理解することは、それを実装し、適切なアクティビティの種類を選択し、訪問者のエクスペリエンスを保護するのに役立ちます。 この記事では、JavaScript ライブラリ（[!DNL Adobe Experience Platform Web SDK]およびat.js）、アクティビティタイプ、[!DNL Target] Edge Network、ユーザーエクスペリエンスの保護、SEO ガイドライン、ボット検出について説明します。

## [!DNL Adobe Target] JavaScript ライブラリ {#libraries}

[!DNL Target]は、[!DNL Experience Platform Web SDK]またはat.jsを通じてweb サイトと統合します。

* **[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/ja/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}:**&#x200B;このクライアントサイドのJavaScript ライブラリを使用すると、[!DNL Adobe Experience Cloud]のお客様は[!DNL Experience Platform Edge Network]を通じて様々なサービスと対話できます。 [!DNL Adobe]様は、新しい[!DNL Target]のお客様が[!DNL Experience Platform Web SDK]を実装することを推奨しています。
* **[at.js](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/how-to-deployatjs){target=_blank}:**&#x200B;この[!DNL Target]の実装ライブラリは、web実装のページ読み込み時間を改善し、シングルページアプリケーションのより優れたオプションを提供します。 ライブラリは新しい機能で頻繁に更新されるので、[!DNL Adobe]では、すべてのat.js ユーザー[を最新バージョン &#x200B;](https://experienceleague-review.corp.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}に更新することをお勧めします。

>[!NOTE]
>
>mbox.js ライブラリは、[!DNL Target]のレガシー実装であり、2021年3月31日をもってサポートされなくなりました。 **[!UICONTROL Experience Platform Web SDK]** （推奨）または最新バージョンのat.jsにアップグレードします。

例えば、グローバルヘッダー内など、サイトのすべてのページで&#x200B;**[!UICONTROL Experience Platform Web SDK]**&#x200B;またはat.jsを参照します。 または、Adobe Experience Platform[&#128279;](https://experienceleague.adobe.com/ja/docs/experience-platform/tags/home){target=_blank}の タグを使用して[!DNL Target]を実装します。

次のリソースには、[!DNL Experience Platform Web SDK]またはat.jsの実装に関する詳細な情報が含まれています。

* [[!DNL Adobe Experience Platform Web SDK] 拡張機能](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/sdk/overview.html?lang=ja){target=_blank}
* [&#x200B; [!DNL Adobe Experience Platform]を使用して [!DNL Target] を実装](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch){target=_blank}

訪問者が[!DNL Target]用に最適化されたページをリクエストするたびに、リアルタイムのリクエストがターゲティングシステムに送信され、提供するコンテンツが決定されます。 このリクエストは、マーケターが管理するアクティビティとエクスペリエンスによって管理され、ページが読み込まれるたびに実行されます。 コンテンツはサイト訪問者一人ひとりをターゲットにすることで、レスポンス率、獲得率、売上を最大化します。 コンテンツをパーソナライズすることで、訪問者の反応やインタラクション、購買を促進できます。

## アクティビティのタイプ {#activity-types}

[!DNL Target]では、ページ上の各要素は、複数の要素を含めることができる単一のエクスペリエンスの一部です。 表示されるコンテンツは、アクティビティのタイプによって異なります。

| アクティビティ | コンテンツの選択方法 | 詳細 |
|---|---|---|
| **[!UICONTROL A/B テスト]** | コンテンツは、各エクスペリエンスに設定されたトラフィック割り当て率に従って、割り当てられたエクスペリエンスからランダムに選択されます。 | [A/B テストの作成](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
| **[!UICONTROL 自動配分]** | 2つ以上のオプションの中から勝者エクスペリエンスを特定し、勝者により多くのトラフィックを自動的に再割り当てします。これにより、テストの実行と学習を続けながらコンバージョンを向上させます。 | [[!UICONTROL 自動配分]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
| **[!UICONTROL 自動ターゲット]** （AT） | 高度なマシンラーニング（機械学習）を利用して、パフォーマンスが高く、マーケターが定義した複数のエクスペリエンスから選択し、個々の顧客プロファイルや、類似のプロファイルを持つ以前の訪問者の行動にもとづいて、各訪問者に最もカスタマイズされたエクスペリエンスを提供します。 | [自動ターゲット](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
| **[!UICONTROL Automated Personalization]**（AP） | オファーやメッセージを組み合わせ、高度なマシンラーニング（機械学習）を利用して、訪問者ごとに異なるバリエーションを提供。 APは、個々の顧客プロファイルにもとづいてコンテンツをパーソナライズし、売上を向上させます。 | [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) |
| **[!UICONTROL エクスペリエンスのターゲット設定]**（XT） | マーケターが定義したルールと基準にもとづいて、特定のオーディエンスにコンテンツを配信します。 XTは、訪問者を評価して、訪問者が基準を満たしているかどうかを判断します。 資格のある訪問者がアクティビティに参加し、その訪問者に合わせて設計されたエクスペリエンスを確認します。 ひとつのアクティビティで、複数のルールを使用して複数のオーディエンス向けのエクスペリエンスを提供できます。 | [エクスペリエンスのターゲット設定](/help/main/c-activities/t-experience-target/experience-target.md#get-started-xt) |
| **[!UICONTROL 多変量分析テスト]** （MVT） | ページ要素のオファーの組み合わせを比較して、特定のオーディエンスに対してどの組み合わせが最も効果的かを判断し、アクティビティの成功に最も影響を与える要素を特定します。 | [多変量分析テスト](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md#get-started-mvt) |
| **[!UICONTROL レコメンデーション]** | 過去の行動やアルゴリズムにもとづいて、顧客が関心を持つ可能性のある製品やコンテンツを自動的に表示し、顧客が見つけられない可能性のある関連項目に誘導します。 | [レコメンデーション](/help/main/c-recommendations/recommendations.md) |

基本的なA/B テストでは、最初はランダム分岐によってトラフィックが不均等に分配されますが、トラフィックが増えるにつれて均等になります。 例えば、2つのエクスペリエンスを使用すると、開始エクスペリエンスがランダムに選択され、トラフィックが少ない場合、1つのエクスペリエンスに対する訪問者の割合が歪む可能性があります。 各エクスペリエンスに対して指定された割合ターゲットに基づいて、表示するエクスペリエンスを選択するための乱数が生成されます。 結果として得られるパーセンテージはターゲットと正確には一致しないかもしれませんが、トラフィック量が多いほど分割が近くなります。

A/B テストでは、次のようなコンテンツが提供されます。

1. お客様は、ブラウザーに表示されるサーバーからページをリクエストします。
1. 1st パーティ Cookieは、お客様のブラウザーに設定され、お客様の行動を保存します。
1. ページから、ターゲティングシステムが呼び出されます。
1. アクティビティルールに基づいてコンテンツが表示されます。

<!--
## How [!DNL Target] counts server-call usage {#usage}

[!DNL Target] counts only server calls that provide value to customers. The following table shows how [!DNL Target] counts endpoints, single mbox, batch mbox calls, execute, prefetch, and notification calls.

The following information helps you understand the counting strategy used for [!DNL Target] server calls, as shown in the table below:

* **Count Once**: Counts once per API call.
* **Count the Number of mboxes**: Counts the number of mboxes under the array in the payload of a single API call.
* **Ignore**: Is not counted at all.
* **Count the Number of Views (Once)**: Counts the number of views under the array in the payload. In a typical implementation, a view notification has only one view under the notifications array, making this equivalent to counting once in most implementations.

|Endpoint|Fetch type|Options|Counting strategy|
|--- |--- |--- |-- |
|`rest//v1/mbox`|Single|[!UICONTROL execute]|Count once|
|`rest/v2/batchmbox`|Batch|[!UICONTROL execute]|Count the number of mboxes|
||Batch|[!UICONTROL prefetch]|Ignore|
||Batch|[!UICONTROL notifications]|Count the number of mboxes|
|`/ubox/[raw\|image\|page]`|Single|[!UICONTROL execute]|Count once|
|`rest/v1/delivery`<p>`/rest/v1/target-upstream`|Single|[!UICONTROL execute] > [!UICONTROL pageLoad]|Count once|
||Single|[!UICONTROL prefetch] > [!UICONTROL pageLoad]|Ignore|
||Single|[!UICONTROL prefetch] > [!UICONTROL views]|Ignore|
||Batch|[!UICONTROL execute] > [!UICONTROL mboxes]|Count the number of mboxes|
||Batch|[!UICONTROL prefetch] > [!UICONTROL mboxes]|Ignore|
||Batch|[!UICONTROL notifications] > [!UICONTROL views]|Count the number of views (once)|
||Batch|[!UICONTROL notifications] > [!UICONTROL pageLoad]|Count once|
||Batch|[!UICONTROL notifications] > type ([!UICONTROL conversions])|Count once|
||Batch|[!UICONTROL notifications] > [!UICONTROL mboxes]|Count the number of mboxes|

-->

## Edge ネットワーク {#edge-network}

*エッジ*&#x200B;は、場所に関係なく、コンテンツを要求する訪問者に最適な応答時間を保証する、地理的に分散された配信アーキテクチャです。

応答時間を改善するために、[!DNL Target] Edge はアクティビティロジック、キャッシュされたプロファイル、およびオファー情報のみをホストします。 アクティビティとコンテンツのデータベース、[!DNL Analytics]個のデータ、API、マーケターのユーザーインターフェイスは、[!DNL Adobe]個の中央クラスターに格納されています。 更新は[!DNL Target] エッジに送信されます。このエッジは、中央クラスターと自動的に同期され、キャッシュされたアクティビティデータが継続的に更新されます。 すべての1:1 モデリングは各エッジにも保存されるため、複雑なリクエストをローカルで処理できます。

各Edge クラスターには、訪問者のコンテンツリクエストに対応し、分析データを追跡するために必要なすべての情報が含まれています。 すべてのターゲティングリクエストを一元的に処理する代わりに、リクエストは訪問者に最も近いEdge クラスターで処理されます。これにより、ネットワークとインターネットのトラベル時間の影響を軽減できます。

詳しくは、『[Adobe Target セキュリティの概要](https://www.adobe.com/content/dam/cc/en/security/pdfs/AdobeTargetSecurityOverview.pdf)』ホワイトペーパーを参照してください。

[!DNL Target]は、世界中のAdobeが所有するデータセンターとAdobeがリースするデータセンターでホストされています。 中央クラスターロケーションにはデータ収集とデータ処理センターの両方が格納され、Edge クラスターロケーションにはデータ収集センターのみが格納されます。 個々のレポートスイートは特定のデータ処理センターに割り当てられています。

お客様のサイトアクティビティデータは、最も近い7つのEdge クラスターによって収集されます。 その後、このデータは、処理のために事前に決定された中央クラスターの宛先（オレゴン、ダブリン、またはシンガポール）に送信されます。 訪問者プロファイルデータは、サイト訪問者に最も近いエッジクラスターに保存されます。

![各種の Target サーバーを示すマップ](/help/main/c-intro/assets/target-servers.png)

次の表に、Amazon Web Services（AWS）でホストされている[!DNL Target] クラスターの場所を示します。

| 場所 | 中央クラスター | Edge クラスター |
|---|---|---|
| オレゴン（米国） | ○ | ○ |
| ダブリン（アイルランド） | ○ | ○ |
| シンガポール共和国 | ○ | ○ |
| ムンバイ（インド） | × | ○ |
| 東京（日本） | × | ○ |
| バージニア（米国） | × | ○ |
| シドニー（オーストラリア） | × | ○ |

[!DNL Target Recommendations] サービスはオレゴンの [!DNL Adobe] データセンターでホストされています。

>[!IMPORTANT]
>
>現在、[!DNL Target]には中国のEdge クラスターがないため、この地域の[!DNL Target]人のお客様に対する訪問者のパフォーマンスが制限されています。 ファイアウォールとEdge Clustersの欠如は、サイトエクスペリエンスに影響を与え、レンダリングとページ読み込み時間が遅くなる可能性があります。 マーケターは、[!DNL Target] オーサリング UIを使用する際に遅延が発生する可能性もあります。

必要に応じて、[!DNL Target]個のEdge クラスターに許可リストに加えるできます。 詳しくは、[Target のエッジノードを許可リストに登録する](https://experienceleague.adobe.com/ja/docs/target-dev/developer/implementation/privacy/allowlist-edges){target=_blank}を参照してください。

## ユーザーエクスペリエンスの保護 {#protected-user-experience}

[!DNL Adobe]は、ターゲティングインフラストラクチャを可能な限り利用でき、パフォーマンスを維持するために動作します。 ただし、訪問者のブラウザーと[!DNL Adobe]台のサーバーとの間の通信が切断されると、コンテンツ配信が中断される可能性があります。

サービスの中断や接続性の問題を防ぐために、すべての場所は、クライアントによって定義されたデフォルトのコンテンツを含めるように設定されています。 このデフォルトコンテンツは、訪問者のブラウザーが[!DNL Target]に接続できない場合に表示されます。 ブラウザーが定義されたタイムアウト期間内に接続できない場合（デフォルトは15秒）、ページに変更は加えられず、代わりにデフォルトの場所コンテンツが表示されます。

[!DNL Adobe]は、パフォーマンスの最適化と保護によってユーザーエクスペリエンスを保護します：

* [!DNL Adobe]は、Adobe サービスレベル契約で保証されている業界標準に基づいて、パフォーマンスのベンチマークを保証します。
* エッジネットワークによって、タイムリーなデータ配信を実現しています。
* [!DNL Adobe]は、アプリケーションを保護するために多階層アプローチを採用しており、お客様に最高レベルの可用性と信頼性を提供しています。
* [!DNL Target] コンサルティングは、導入支援と継続的な製品サポートを行っています。

## SEO フレンドリーなテスト {#seo}

[!DNL Adobe Target] はテストのための検索エンジンガイドラインに従っています。 [!DNL Google]はユーザーテストを推奨し、A/Bおよび&#x200B;**[!UICONTROL Multivariate Testing]**&#x200B;はオーガニック検索エンジンのランキングに影響を与えないと述べています。 詳しくは、[Googleのドキュメント &#x200B;](https://developers.google.com/search/docs/crawling-indexing/website-testing)を参照してください。

* **クローキングなし：** クローキングでは、ボットを特定して別のコンテンツを入力することにより、1つのコンテンツのセットをユーザーに表示し、別のセットを検索エンジンボットに表示します。

  [!DNL Target]は、検索エンジン ボットを任意のユーザーと同じように処理するように設定されています。 したがって、ボットをランダムに選択してテストのバリエーションを「参照」すると、アクティビティにボットを含めることができます。

* **Rel=&quot;canonical&quot;:**&#x200B;を使用するA/B テストで、バリエーションに異なるURLが必要になる場合があります。 このような場合、すべてのバリエーションには、元の（コントロール） URLを参照するrel=&quot;canonical&quot; タグを含める必要があります。 例えば、[!DNL Adobe]が各バリエーションに対して異なるURLを使用してホームページをテストする場合、各バリエーションの`<head>` タグにホームページの次の正規タグを配置する必要があります。

  `<link rel="canonical" href="https://www.adobe.com/jp" />`

* **302 （一時的）リダイレクトを使用：** テストのバリエーション ページに個別のURLを使用する場合、[!DNL Google]は302 リダイレクトを使用して、テストのバリエーションにトラフィックを誘導することをお勧めします。 302 リダイレクトは、テストの実行中にのみ、リダイレクトが一時的でアクティブであることを検索エンジンに通知します。

  302 リダイレクトはサーバーサイドのリダイレクトですが、[!DNL Target]やほとんどの最適化プロバイダーはクライアントサイド機能を使用しています。 したがって、[!DNL Target]は[!DNL Google]のリダイレクトの推奨事項に完全に準拠していません。 しかし、これはテストのほんの一部に影響します。 [!DNL Target]を通じてテストを実行するための標準的なアプローチでは、単一のURL内のコンテンツを変更するため、リダイレクトは不要になります。 テストのバリエーションに複数のURLが必要な場合、[!DNL Target]はJavaScript `window.location` コマンドを使用します。このコマンドでは、リダイレクトが301または302のいずれであるかを指定しません。

  [!DNL Adobe]は、検索エンジンのガイドラインに完全に準拠するためのソリューションを積極的に探しています。 テスト用に個別のURLを必要とするクライアントの場合、[!DNL Adobe]は、規範的なタグを正しく実装することで、関連するリスクが軽減されると考えています。

* **必要な期間のみ実験を実行：** [!DNL Adobe]は、統計的有意性に到達するために必要な時間として「必要な期間」を定義します。 [!DNL Target]には、テストがこのポイントに達したタイミングを判断するためのベストプラクティスと[!DNL Adobe Target] [&#x200B; サンプルサイズ計算](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6)が用意されています。 [!DNL Adobe]は、勝つテストのハードコードされた実装をテストワークフローに組み込み、適切なリソースを割り当てることをお勧めします。

  [!DNL Target]を使用して勝者テストを「公開」することは、恒久的なソリューションとしては推奨されません。 勝者テストが常に100%のユーザーに対して公開されている場合、このアプローチは、勝者テストをハードコーディングしながら一時的に使用できます。

  テスト内容が変更されました。 ボタンの色などの軽微な更新は、オーガニック検索の順位には影響しませんが、テキストの変更はハードコーディングする必要があります。

  また、テストしたページのアクセシビリティも考慮してください。 そのページが検索エンジンからアクセスできず、オーガニック検索でのランク付けを意図していなかった場合、これらの考慮事項は適用されません。 例えば、メールキャンペーン専用のランディングページがあります。

Googleでは、テスト内のバリエーションは、多くの場合、検索結果のスニペットやページのランキングにほとんど影響を与えません。 [!DNL Adobe]は、テストのバリエーション内の元のコンテンツの意味を意図せずに変更することは困難であると感じています。 ただし、[!DNL Adobe]は、ページ上のキーワードテーマを認識し、それらのテーマを維持することをお勧めします。 ページコンテンツの変更、特に関連キーワードの追加または削除は、オーガニック検索でのURLのランキングを変更する可能性があります。 [!DNL Adobe]は、テストプロトコルの一部としてSEO パートナーとエンゲージすることも推奨しています。

## ボット {#bots}

[!DNL Target]は、[DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester/)指標「isRobot」を使用して、リクエストヘッダーで渡されたユーザーエージェント文字列に基づいて既知のボットを検出します。

>[!NOTE]
>
>[!DNL Server-Side] リクエストの場合、[リクエストの「コンテキスト」ノード](https://developers.adobetarget.com/api/delivery-api/#tag/Delivery-API)に渡された値は、ボット検出用のユーザーエージェント文字列よりも優先されます。

ボット生成として特定されたトラフィックには、引き続きコンテンツが配信されます。 ボットは通常のユーザーと同様に扱われ、[!DNL Target]がSEO ガイドラインに準拠していることを確認します。 ただし、ボットトラフィックが通常のユーザートラフィックのように扱われる場合、A/B テストやパーソナライゼーションアルゴリズムが歪む可能性があるため、[!DNL Target] アクティビティ内の既知のボットトラフィックは異なる方法で処理されます。 ボットトラフィックを削除することで、ユーザーアクティビティをより正確に測定できます。

既知のボットトラフィックの場合、[!DNL Target]は次を実行しません：

* 訪問者プロファイルの作成または取得
* プロファイル属性のログ記録またはプロファイルスクリプトの実行
* [!DNL Adobe Audience Manager]（AAM）セグメントの検索（該当する場合）
* **[!UICONTROL Recommendations]**、**[!UICONTROL 自動ターゲット]**、**[!UICONTROL Automated Personalization]**、**[!UICONTROL 自動割り当て]** アクティビティのパーソナライズされたコンテンツのモデリングまたは配信にボットトラフィックを使用する
* レポート用のアクティビティ訪問の記録
* [!DNL Adobe Experience Cloud] プラットフォームに送信されたログデータ

既知のボットトラフィックに対して、**[!UICONTROL Analytics for Target]** （A4T）を使用する場合、[!DNL Target]は次を実行しません。

* [!DNL Analytics] にイベントを送信

`client_side` ログを使用する際の既知のボットトラフィックの場合、[!DNL Target]は次を返しません。

* `tnta payload`

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-how-target-works.md}}
