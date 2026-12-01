---
keywords: ウェルカムキット;Target ウェルカムキット;概要;概要;はじめに
description: Adobe Target を俯瞰的に見る。 利用可能なアクティビティ、チャネル、実装、統合などについて説明します。
title: Target の概要はどこで確認できますか？
feature: Overview
role: User
level: Beginner
exl-id: 19238d4c-b7e1-418d-96e5-c46a3769f7bf
TQID: 'https://experienceleague.adobe.com/nPXW07lMjkfeUeuElqoTVYd7-JG7N7uVVZ-m9cOKE8w'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f599e456-545c-47e5-8e50-b7dfe3579517
    internal-label: Governance and control
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: a94ced60-8199-4549-b453-ede2acb4101e
    internal-label: Hybrid implementation
  - id: b06652e6-189f-46a9-90c5-677f6d9cc699
    internal-label: Adobe Admin Console for Enterprise
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '2620'
ht-degree: 72%
---
# 第 2 章：Adobe [!DNL Target] の概要

[!DNL Adobe Target] を使い始める前に、ソリューションの概要を理解しておくと役に立つでしょう。 この章では、ソリューションの主な機能、使用できるブランドのタッチポイント、実装オプション、重要なユーザーインターフェイス機能とワークフロー、ガバナンス機能、および全体的な[!DNL Adobe Experience Cloud]でのソリューションの役割について説明します。 [!DNL Adobe Target Premium] 機能として特に記載がない限り、この章で説明する項目は [!DNL Adobe Target Premium] と [!DNL Adobe Target Standard] の両方で利用できます。 詳細情報は、[Adobe Target の概要](/help/main/c-intro/intro.md)を参照してください。

## 機能とアクティビティ

テストとパーソナライゼーションは、[!DNL Target]が提供する2種類の機能です。また、[!DNL Target]で「アクティビティ」を作成する際に使用できます。 「テスト」という用語は「最適化」と同じ意味で使用され、「パーソナライゼーション」は「ターゲティング」と同じ意味で使用されます。

テストアクティビティでは、デジタルエクスペリエンスの 1 つのバリエーションと 1 つ以上のバリエーションを比較し、ほとんどの訪問者が望ましい行動をとった原因が何かを特定します。 [!DNL Target] は次のテスト機能があります：A/B テスト、多変量分析テスト（MVT）、自動配分。

パーソナライズ機能のアクティビティを使用すると、特定の訪問者グループまたは個々の訪問者に合わせてカスタマイズしたデジタルエクスペリエンスを提供できます。 [!DNL Target] では、次のパーソナライズ機能を提供します：エクスペリエンスのターゲット設定、自動ターゲット、Automated Personalization、レコメンデーション。

各機能の使い方について詳しくは、[Target のアクティビティタイプ](/help/main/c-activities/target-activities-guide.md)を参照してください。

| アクティビティタイプ | 詳細 |
| --- | --- |
| A/B テスト | Web サイト上の複数のエクスペリエンスやオファーのバリエーション、または他のデジタル顧客のタッチポイントを比較して、事前に指定したテスト期間中に主要ビジネス指標を最も改善するバリエーションを調べます。 A/B テストは、新しい web ページレイアウト、サイトナビゲーションに対するアプローチの違い、コピー、画像、誘い文句（CTA：コールトゥアクション）ボタンなどのデジタルエクスペリエンスの個々の要素の扱いが大幅に異なるなど、変更が大きい場合に適しています。 [詳細情報](/help/main/c-activities/t-test-ab/test-ab.md) |
| 自動配分 | 2 つ以上のエクスペリエンスの中から勝者を特定したうえで、自動的にその勝者に配分するトラフィックを増やしてコンバージョンを促進します。その間もテストによる学習は続けられます。 [!DNL Adobe Adobe AI] を活用した人工知能を使用します。 [詳細情報](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) |
| 自動ターゲット<br>（Premium） | [!DNL Target]のAdobe AIを活用して、個々の顧客プロファイルと、類似のプロファイルを持つ以前の訪問者の行動に基づいて、各訪問者に対する複数のエクスペリエンスの最適なエクスペリエンスを判断して配信します。 自動ターゲットでは、大規模にパーソナライズ機能を実行できます。 [詳細情報](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
| Automated Personalization<br>（Premium） | [!DNL Adobe Adobe AI] を活用した高度な機械学習アルゴリズムと自動化機能を使用して、オファーでの画像、コピー、その他の要素の様々な組み合わせを確認し、訪問者あたりのコンバージョンや売上高の増加など、ビジネス目標を最も達成できる最適な組み合わせを各訪問者に提供します。 [詳細情報](/help/main/c-activities/t-automated-personalization/automated-personalization.md) |
| エクスペリエンスのターゲット設定（XT） | ユーザーが定義した一連のルールや条件を基にして、特定のオーディエンスにコンテンツを配信します。 **[!UICONTROL エクスペリエンスのターゲット設定]**&#x200B;は、特定のオーディエンスに対する特定のエクスペリエンスやコンテンツのターゲット設定に役立ちます。オーディエンスが価値を持ち、どのエクスペリエンスがオーディエンスの心に響くのかを理解している場合に役立ちます。 [詳細情報](/help/main/c-activities/t-experience-target/experience-target.md) |
| Multivariate Testing（MVT） | ページ上の要素やデジタルエクスペリエンスの要素の組み合わせをすべて比較します。例えば、3 種類の背景画像、2 種類のコピー画像、2 種類のボタンの色などです。 MVT は、特定のオーディエンスに対して最も高いパフォーマンスを発揮するコンビネーションと、結果に最も影響を与える要素を決定します。 [詳細情報](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) |
| レコメンデーション<br>（Premium） | Adobe AIを活用して、顧客の過去の行動や、他の顧客の行動にもとづいて、関心の高い可能性のある商品やコンテンツを自動的に提案。 [詳細情報](/help/main/c-recommendations/recommendations.md) |

## チャネル

[!DNL Target]を使用して、web サイト、モバイルサイト、モバイルアプリなどの従来のデジタル接点だけでなく、キオスク、電子メール、IoT デバイス、ゲーム機、AlexaやCortanaなどの音声アシスタントなど、様々な顧客接点のほぼどこでもデジタル体験をテストし、パーソナライズすることができます。 多くの企業が、Web サイトで[!DNL Target] を使い始めています。 しかし、最近の調査では、モバイルデバイスからブランドにアクセスする人が増えていることが示されています。 モバイルチャネルの最適化が重要となっています。 あらゆる顧客接点をまたいで訪問者の体験を結びつけ、シームレスで一貫性のある体験を提供することが理想です。

| チャネル | 詳細 |
| --- | --- |
| Web サイト | [!DNL Target] を使用すれば、複数ページ、単一ページアプリケーション（SPA）、モバイル web サイトのページで A/B テスト、Multivariate Testing、エクスペリエンスのターゲット設定、自動配分、自動ターゲット、Automated Personalization、レコメンデーションの各アクティビティを実行して、訪問者と顧客のエンゲージメントを向上させ、コンバージョンと売上高を増やすことができます。 |
| モバイル Web | [!DNL Target] を使用すれば、モバイル Web サイトページで、Web サイトと同じアクティビティタイプをすべて実行し、訪問者と顧客のエンゲージメントを向上させ、コンバージョンと売上高を増やすことができます。 |
| モバイルアプリ | [!DNL Target] を使用して、ユーザーの行動やモバイルのコンテキストに基づいてモバイルアプリのエクスペリエンスをテストおよびパーソナライズできます。 [!DNL Target] では、反復的なテストやエクスペリエンスのターゲット設定、AI を活用したパーソナライゼーションを通じてエンゲージメントやコンバージョンにつながるインタラクションを提供することができます。 モバイルアプリで [!DNL Target] を使用するには、Adobe Mobile Services SDKを使用する必要があります。 |
| あらゆる場所で IoT を活用 | [!DNL Target]は、サーバー側の実装を提供しています。これにより、従来のweb サイト、モバイルサイト、モバイルアプリで使用しているアクティビティと同じテストおよびパーソナライゼーション機能を、電子メールや、ブラウザーがないタッチポイント、またはJavaScript コードを使用しないタッチポイントで使用できます。 たとえば、キオスク端末、セットトップボックス、ゲーム機、音声アシスタントなど、従来型の顧客接点をテストし、パーソナライズすることができます。 |

## 導入

多くの場合、[!DNL Target]を使用して、従来のwebやモバイルなどの様々なデジタル接点だけでなく、ブラウザーがない顧客接点やJavaScript コードを使用しない顧客接点も含め、様々なデジタル接点をテストしてパーソナライズすることをお勧めします。 場合によっては、内部または外部ポリシーで、より高度な制御とセキュリティが必要になることがあります。 また、パフォーマンス上の理由からバックエンドサーバー上でプロセスを実行する必要がある場合もあります。 この様々な用途を満たすために、[!DNL Target] をクライアントサイド、サーバーサイドまたはそれらの組み合わせなど、さまざまな方法で実装する機能を提供します。

| 実装タイプ | 詳細 |
| --- | --- |
| クライアント側 | [!DNL Target] の実装では、[!DNL Target] はアクティビティに直接関連付けられたエクスペリエンスをクライアントブラウザーへと直接配信します。 ブラウザーは、表示するエクスペリエンスを決定して表示します。 クライアントサイドでは、WYSIWYG エディター、**[!UICONTROL Visual Experience Composer]** （VEC）、または非ビジュアルインターフェイスである&#x200B;**[!UICONTROL フォームベースのExperience Composer]**&#x200B;を使用して、テストおよびパーソナライズされたエクスペリエンスを作成できます。 [詳細情報](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=ja){target=_blank} |
| サーバーサイド | このタイプの [!DNL Target] 実装では、クライアントデバイスがサーバーを通じてエクスペリエンスをリクエストし、サーバーは [!DNL Target] にリクエストを送信すると、[!DNL Target] がサーバーに応答を返し、サーバーはクライアントデバイスにどのエクスペリエンスを配信するかを決定します。 エクスペリエンスは、ブラウザーで表示する必要はありません。電子メールやキオスクに表示したり、音声アシスタントを使用したり、非視覚的なエクスペリエンスや非ブラウザーベースのデバイスを使用したりして、表示できます。 サーバーはクライアントと [!DNL Target] の間に位置するので、より優れたコントロールおよびセキュリティが必要であったり、サーバーで実行したい複雑なバックエンド処理がある場合、このタイプの実装も理想的です。 [詳細情報](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=ja){target=_blank} |
| ハイブリッド実装 | この実装では、特定の使用事例に最も適した実装アプローチを選択します。 例えば、クライアントサイドの実装を使用してホームページのヒーローバナー内のオファーで A/B テストを実行したり、サーバーサイドの実装を使用してクライアントブラウザーに表示する内部検索結果やスマートカーダッシュボードに表示するエクスペリエンス、音声アシスタントから配信する音声応答を決定したりできます。 |

## アクティビティ要素

[!DNL Target]では、パーソナライゼーションアクティビティ、最適化アクティビティまたはパーソナライゼーションアプローチを最適化するアクティビティを作成できます。 各アクティビティには、テストやパーソナライズをおこなうエクスペリエンスやオファー、エクスペリエンスの配信先のオーディエンスや個人、アクティビティの影響を測定する指標、影響を視覚的に表示するレポートなど、重要な要素が含まれます。

| 要素の種類 | 詳細 |
| --- | --- |
| エクスペリエンス | オファー、画像、テキスト、ボタン、ビデオ、ページ上のこれらの様々な要素の組み合わせ、Web ページ全体、または購入ファネルやその他のページの論理的シーケンスを形成するページのセットです。 また、音声アシスタント応答、カスタマーサービスのスクリプト、自動販売機のパーソナライズされたフレーバーであることもあります。 [!DNL Target] アクティビティのエクスペリエンスをテストまたはパーソナライズします。 [詳細情報](/help/main/c-experiences/experiences.md) |
| オファー | 画像、テキスト、HTML、リンク、ビデオ、誘い文句（CTA：コールトゥアクション）ボタン、音声アシスタントの応答、その他の種類のコンテンツを含むコンテンツのブロック。 オファーには、割引、送料無料などがあります。 オファーは Web ページに表示できますが、音声アシスタントやゲーム機など、お客様のタッチポイントを通して提供される場合もあります。 オファーをテストする際には、成功を他のオファーと比較して測定するかどうかを測定します。 [詳細情報](/help/main/c-experiences/c-manage-content/manage-content.md) |
| オーディエンス | 新規訪問者、再訪問者、中西部からの再訪問者など、同じ特性を持つ人々のグループ。 オーディエンス機能を使用すると、様々なコンテンツやエクスペリエンスを特定のオーディエンスにターゲット設定することで、的確なメッセージを最適な対象者にタイミングよく表示し、デジタルマーケティングを最適化できます。 訪問者がターゲットオーディエンスに当てはまる場合は、[!DNL Target] により、アクティビティ作成時に定義された条件に基づいて、そのユーザーに表示するエクスペリエンスが決定されます。 [詳細情報](/help/main/c-target/target.md) |
| 成功指標 | 主要ビジネス測定は、[!DNL Target] アクティビティにおける特定のエクスペリエンスやオファーの成功を判定できるようにします。 例えば、新しいオファーが訪問者あたりの売上高を増加させたり、買い物かごに品目を追加したりするかどうかを判断できます。 成功指標は、登録、注文または購入ファネルの問題を見つけるのに役立ちますが、単に訪問者やお客様のエンゲージメントにも役立ちます。 [詳細情報](/help/main/c-activities/r-success-metrics/success-metrics.md) |
| レポート | データに基づいた意思決定を支援する、アクティビティの進行状況および結果に関する情報。 レポートデータは、テストを終了するタイミングの決定に役立ち、どのエクスペリエンスやオファーが勝者かを示し、次のアクションを決定するために必要なインサイトや知識を提供できます。 [詳細情報](/help/main/c-reports/reports.md) |

## アクティビティ作成ツール

[!DNL Target]では、テストおよびパーソナライゼーションアクティビティを設定するための主な3つの方法として、[!UICONTROL Visual Experience Composer] （VEC）、[!UICONTROL &#x200B; フォームベースのExperience Composer]、[!UICONTROL &#x200B; シングルページアプリケーション （SPA） Visual Experience Composer]があります。 どちらも、エクスペリエンスの定義、オーディエンスの選択と定義、アクティビティの結果を測定するプライマリとセカンダリの成功指標の選択という3つのステップでアクティビティの設定プロセスを導きます。

| ツール | 詳細 |
| --- | --- |
| [!UICONTROL Visual Experience Composer] （VEC） | サイトコンテキストでパーソナライズされたエクスペリエンスおよびオファーを簡単に作成およびテストできる、WYSIWYG ユーザーインターフェイスです。 Web ページ（またはオファー）またはモバイル Web ページのレイアウトやコンテンツをドラッグ＆ドロップ、入れ替え、変更することで、[!DNL Target] アクティビティのエクスペリエンスおよびオファーを作成できます。 [詳細情報](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) |
| [!UICONTROL フォームベースの Experience Composer] | Visual Experience Composerが使用できない場合や使用が実用的でない場合に、A/B テスト、エクスペリエンスのターゲット設定、Automated Personalization、Recommendations アクティビティで使用するエクスペリエンスを作成する際に役立つ、非ビジュアルエクスペリエンスおよびオファー作成インターフェイス。 例えば、フォームベースのコンポーザーを使用して、電子メールの配信、キオスクおよび音声アシスタント用のエクスペリエンスおよびオファーを作成できます。 [詳細情報](/help/main/c-experiences/form-experience-composer.md) |
| [!UICONTROL &#x200B; シングルページアプリケーション （SPA） Visual Experience Composer] | SPA VEC を使用すると、開発部門に継続的に依存することなく、マーケターが自ら SPA でテストを作成したりコンテンツをパーソナライズしたりできます。 VEC では、React や Angular などの人気あるフレームワークで A/B テストやエクスペリエンスのターゲット設定（XT）アクティビティを作成することが可能です。 [詳細情報](/help/main/c-experiences/spa-visual-experience-composer.md) |

## ガバナンスと管理

適切な人に適切な役割と [!DNL Target] への役割に応じたアクセスレベルと権限を提供するために、管理コンソールがあります。 [!UICONTROL Target Premium]のユーザーに対して、より詳細なガバナンスと制御を提供します
[!UICONTROL &#x200B; エンタープライズ権限]を持つ。

| ツール | 詳細 |
| --- | --- |
| [!UICONTROL Adobe Admin Console for Enterprise] | Adobe Target にユーザーを追加し、Adobe Admin Console から権限を割り当てます。 [詳細情報](/help/main/administrating-target/c-user-management/c-user-management/user-management.md) |
| [!UICONTROL &#x200B; エンタープライズ権限]s<br> （プレミアム） | 管理する企業全体の [!DNL Target] へのユーザーアクセスの正式な手段。 [!DNL Target] にユーザーを追加し、その役割に基づいて権限を割り当て、異なる部署、世界規模での所在地、チャネルおよび他の論理グループに基づいて、チーム用にワークスペースを作成します。 ユーザーに監視者、編集者、発行者、承認者の役割を割り当てることができます。 [詳細情報](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) |

## 統合

[!DNL Target] は、多くのファーストパーティ、セカンドパーティ、サードパーティのシステムと統合できます。 この
統合は、これらのシステムから利用可能な訪問者データや顧客データにアクセスし、テストやパーソナライゼーション用のオーディエンスを作成するのに役立ちます。 [!DNL Adobe Experience Cloud] の一部として、[!DNL Target] は [!DNL Experience Cloud] ソリューションおよびそのコアサービスと緊密に統合されています。

| 統合 | 詳細 |
| --- | --- |
| Adobe Experience Cloud | [!DNL Target] には、エクスペリエンスを大幅にパーソナライズするために他の [!DNL Adobe Experience Cloud] ソリューションとともに組み込み機能が搭載されています。 [!DNL Target] を [Adobe Analytics](/help/main/c-integrating-target-with-mac/a4t/a4t.md)、[Experience Cloud Audiences](/help/main/c-integrating-target-with-mac/mmp.md)、[Adobe Campaign](/help/main/c-integrating-target-with-mac/campaign-and-target.md)、[Adobe Audience Manager](/help/main/c-integrating-target-with-mac/audience-manager-target-integration.md)（AAM）および [Adobe Experience Manager](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)（AEM）とともに活用します。 |
| Target API（Premium） | [!UICONTROL Target]には、Adobe Targetをファーストパーティ、セカンドパーティ、サードパーティのシステムと統合するために使用できる40以上のAPIが用意されています。 [詳細情報](/help/main/api/api-overview.md) |

## 次の点に注意してください。

次の章「テストとパーソナライゼーションのアイデアを開発する」に進む前に、次のアイデアについて検討してください。

### 最適化のベストプラクティス

* **優れた戦略**：目標と仮説は何ですか？ 目標と仮設は釣り合いが取れていますか？ 例えば、ローン申請の送信件数を増やしたいと考え、申し込みフォームのフィールド数を減らせば件数が増えるのではないかと想定します。
* **規律のとれた方法論**：適切な場所でテストを開始しているか。 例えば、十分なトラフィックがあり、ビジネスに重要な指標に影響を与える場所が必要となります。
* **適切な設定**：アクティビティは、目的を達成するよう設定されているか。 例えば、ローンの申し込み件数を増やそうとしている場合、ローンに興味を持っている人をターゲットにし、「送信」ボタンのクリック数を測定する必要があります。
* **詳細な分析**：テストアクティビティは完了まで実行されたか。 どのような結果がでたか？ 95％～99％の統計的信頼性が達成されるまでアクティビティを実行します。 勝者エクスペリエンスが勝利したと思われる理由を文書化し、学習内容を別の場所に適用します。
* **反復テスト**：以前のアクティビティの知識を基に構築しているか。 勝者戦術が見つかった場合は、その戦術を改善するか、成功指標をさらに改善するために効果的な変更を加えます。

### 結果に悪影響を与える可能性がある意見

* 効果に悪影響を与える可能性のある意見。 最高有料人物の意見（HIPPO）、態度、偏り。 たとえば、CEO は検索ボックスのサイズを小さくして、各ページのスペースを広げたいと考えています。 検索回数を減らさないようにテストする必要があります。
* 意見に基づいて行動しているか。 テストの見た目は気に入りません。 顧客はこの体験をまったく好きではありません。 直感は有用ですが、A/B テストでは、必ずしも検出されるとは限らないことが繰り返し証明されています。
* 直観とともに最適化の理念も持ち合わせてますか？ どのような体験が得られるのか楽しみです。 テストを行うのに十分なオプションはありますか？

### 前提条件が結果に悪影響を与える場合

* 効果に悪影響を与える可能性のある前提条件。 群れ意識（競合他社はこのようにしている）。 例：すべての競合他社が回転する画像のヒーローバナーを使用しているので、私たちも使用する必要があります。
* つまり、何かが機能している、または機能していない理由を知っていると仮定します。 何かをテストする必要がないと仮定します。 例えば、デフォルトでは常に高い順から低い順でホテルの客室をリストします。
* 前提に基づいて行動していますか？ テストは不要で、分析を確認しました。 （はい。ただし、分析で明らかになる内容以上に、ストーリーに関する情報が多い可能性があります。）
* 直観とともに最適化の理念も持ち合わせてますか？ 私たちはすべてをテストします。

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-2.md}}
