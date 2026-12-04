---
keywords: ウェルカムキット;Target ウェルカムキット;概要;概要;はじめに
description: Adobe Target を俯瞰的に見る。 利用可能なアクティビティ、チャネル、実装、統合などについて説明します。
title: 第 2 章： Target の概要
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
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2464'
ht-degree: 17%
---

# 第 2 章： Target の概要 {#welcome-kit-2}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Target]の概要（機能、チャネル、実装オプション、アクティビティ要素、アクティビティ作成ツール、ガバナンス機能、統合）について説明します。

>[!ENDSHADEBOX]

この章では、[!DNL Adobe Target]の概要を大まかに説明します。主な機能、使用できるブランドのタッチポイント、実装オプション、重要なユーザーインターフェイス機能とワークフロー、ガバナンス機能、および[!DNL Adobe Experience Cloud]全体での役割です。

>[!NOTE]
>
>[!DNL Adobe Target Premium] 機能として特に記載がない限り、この章で説明する項目は [!DNL Adobe Target Premium] と [!DNL Adobe Target Standard] の両方で利用できます。 詳細情報は、[Adobe Target の概要](/help/main/c-intro/intro.md)を参照してください。

## 機能とアクティビティ

テストとパーソナライゼーションは、[!DNL Target]が「アクティビティ」を作成する際に提供する2種類の機能です。 「テスト」という用語は、「最適化」と「パーソナライゼーション」を「ターゲティング」と同じ意味で使用されることがあります。

テストでは、デジタルエクスペリエンスの1つのバリエーションを他の1つ以上のバリエーションと比較して、最も多くの訪問者が望ましいアクションを起こすバリエーションを特定します。 [!DNL Target] は次のテスト機能があります：A/B テスト、多変量分析テスト（MVT）、自動配分。

パーソナライゼーション活動は、特定の訪問者のグループや個々の訪問者に合わせたデジタル体験を提供します。 [!DNL Target] では、次のパーソナライズ機能を提供します：エクスペリエンスのターゲット設定、自動ターゲット、Automated Personalization、レコメンデーション。

| アクティビティタイプ | 詳細 |
|---|---|
| A/B テスト | web サイトやその他のデジタル顧客接点での体験やオファーのバリエーションを比較し、事前に指定したテスト期間中に、どのバリエーションが主要なビジネス指標を最も改善するのかを確認できます。 A/B テストは、新しいweb ページのレイアウト、サイトナビゲーションのアプローチ、コピー、画像、call-to-actionボタンなどのデジタルエクスペリエンスの個々の要素の大幅な処理など、大規模な変化に適しています。 [詳細情報](/help/main/c-activities/t-test-ab/test-ab.md) |
| 自動配分 | 複数のエクスペリエンスの中で最もパフォーマンスの高いエクスペリエンスを特定し、より多くのトラフィックを自動的に勝者に再割り当てすることで、テストの実行と学習を続けながらコンバージョンを向上させます。 [!DNL Adobe AI]による人工知能を使用しています。 [詳細情報](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) |
| 自動ターゲット<br>（Premium） | [!DNL Target]の[!DNL Adobe AI]を使用して、個々の顧客プロファイルと、類似のプロファイルを持つ以前の訪問者の行動に基づいて、各訪問者に対する複数のエクスペリエンスのベストを判断して配信します。 自動ターゲットでは、大規模にパーソナライズ機能を実行できます。 [詳細情報](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
| Automated Personalization<br>（Premium） | [!DNL Adobe AI]が提供する高度なマシンラーニングアルゴリズムと自動化を使用して、オファー内の画像、コピー、その他の要素のさまざまな組み合わせを確認し、コンバージョンの増加や訪問者あたりの収益など、ビジネス目標を最も効果的に達成する要素に基づいて、各訪問者に最適な組み合わせを提供します。 [詳細情報](/help/main/c-activities/t-automated-personalization/automated-personalization.md) |
| エクスペリエンスのターゲット設定（XT） | ユーザー定義のルールと基準にもとづいて、特定のオーディエンスにコンテンツを配信します。 **[!UICONTROL エクスペリエンスのターゲット設定]**&#x200B;は、特定のオーディエンスが価値があることが分かっていて、そのオーディエンスに響くエクスペリエンスの良い感覚がある場合に、特定のオーディエンスに特定のエクスペリエンスやコンテンツをターゲットにするのに役立ちます。 [詳細情報](/help/main/c-activities/t-experience-target/experience-target.md) |
| Multivariate Testing（MVT） | ページやデジタルエクスペリエンス上の要素のバリエーション（例：3つの異なる背景画像、2つのコピーのバリエーション、2つの異なるボタン色）のあらゆる可能な組み合わせを比較します。 MVTは、特定のオーディエンスに対してどの組み合わせが最も効果的で、どの要素が最も結果に影響を与えるかを決定します。 [詳細情報](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) |
| レコメンデーション<br>（Premium） | [!DNL Adobe AI]を使用して、顧客の以前のアクティビティと他の顧客のアクティビティに基づいて、顧客が興味を持つ可能性のある製品またはコンテンツを自動的に提案します。 [詳細情報](/help/main/c-recommendations/recommendations.md) |

各機能の使い方について詳しくは、[Target のアクティビティタイプ](/help/main/c-activities/target-activities-guide.md)を参照してください。

## チャネル

[!DNL Target]様は、web サイト、モバイルサイト、モバイルアプリなどの従来のデジタル顧客接点と、キオスク、電子メール、IoT デバイス、ゲーム機、AlexaやCortanaなどの音声アシスタントなどの顧客接点で、デジタル体験をテストおよびパーソナライズできます。 多くの企業は、web サイトから始めています。 しかし、最近の調査によると、モバイルデバイスからブランドを訪れる人が増えているため、モバイルチャネルの最適化が不可欠であることが示されています。 理想的なのは、あらゆる顧客接点をまたいで訪問者の体験を結びつけ、シームレスで一貫性のある体験を提供することです。

| チャネル | 詳細 |
|---|---|
| Web サイト | [!DNL Target]は、マルチページ、シングルページアプリケーション（SPA）、モバイル web サイトのページで、A/B テスト、Multivariate Testing、エクスペリエンスのターゲット設定、自動割り当て、自動ターゲット、Automated Personalization、Recommendations アクティビティを実行して、訪問者と顧客のエンゲージメントを向上させ、コンバージョンを増加させ、収益を増加させることができます。 |
| モバイル Web | [!DNL Target]は、モバイル web サイト ページ上のweb サイトと同じアクティビティ タイプをすべて実行して、訪問者と顧客のエンゲージメントを同様に向上させ、コンバージョンを増加させ、収益を増加させることができます。 |
| モバイルアプリ | [!DNL Target]は、ユーザーの行動とモバイルのコンテキストに基づいて、モバイルアプリのエクスペリエンスをテストおよびパーソナライズできます。 反復的なテスト、エクスペリエンスのターゲット設定、AIを活用したパーソナライゼーションを通じて、エンゲージメントとコンバージョンにつながるインタラクションを提供します。 モバイルアプリで[!DNL Target]を使用するには、Adobe Mobile Services SDKが必要です。 |
| あらゆる場所で IoT を活用 | [!DNL Target]は、サーバー側の実装を提供しています。従来のweb サイト、モバイルサイト、モバイルアプリで使用されているのと同じテストおよびパーソナライゼーション機能を、電子メールや、ブラウザーがない、またはJavaScript コードを使用していない顧客接点で使用できます。例えば、キオスク、セットトップボックス、ゲーム機、音声アシスタントなどの非従来型の顧客接点をテストおよびパーソナライズします。 |

## 導入

[!DNL Target]様は、従来のwebおよびモバイルの顧客接点や、ブラウザーが無い顧客接点、またはJavaScript コードを使用しない顧客接点など、様々なデジタル顧客接点でテストおよびパーソナライズできます。 場合によっては、内部または外部ポリシーには追加レベルの制御とセキュリティが必要であり、パフォーマンス上の理由からバックエンドサーバーで実行する必要があるプロセスもあります。 この様々な用途に対応するために、[!DNL Target]は、クライアントサイド、サーバーサイド、またはその2つの組み合わせなど、様々な方法で実装できます。

### クライアント側

クライアントサイド実装では、[!DNL Target]は、アクティビティに関連付けられたエクスペリエンスをクライアントブラウザーに直接配信します。 ブラウザーは、表示するエクスペリエンスを決定して表示します。 エクスペリエンスは、WYSIWYG エディター、**[!UICONTROL Visual Experience Composer]** （VEC）、または非ビジュアルインターフェイスである&#x200B;**[!UICONTROL フォームベースのExperience Composer]**&#x200B;を使用して作成できます。 [詳細情報](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html?lang=ja){target=_blank}

### サーバーサイド

サーバーサイド実装では、クライアントデバイスがサーバーを介してエクスペリエンスのリクエストを行い、サーバーはそのリクエストを[!DNL Target]に送信し、[!DNL Target]は応答をサーバーに返し、サーバーはクライアントデバイスに配信するエクスペリエンスを決定してレンダリングします。 エクスペリエンスをブラウザーに表示する必要はありません。 電子メールやキオスク、音声アシスタント、その他の視覚的ではないエクスペリエンスやブラウザー以外のデバイスに表示できます。 サーバーがクライアントと[!DNL Target]の間に配置されているため、このタイプの実装は、より高度な制御とセキュリティが必要な場合や、複雑なバックエンドプロセスをサーバー上で実行する必要がある場合にも最適です。 [詳細情報](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=ja){target=_blank}

### ハイブリッド実装

ハイブリッド実装では、特定のユースケースに最適なアプローチが選択されます。 例えば、クライアントサイドの実装では、ホームページのヒーローバナーにオファーをA/B テストできます。一方、サーバーサイドの実装では、クライアントブラウザーに表示する内部検索結果、スマートカーダッシュボードに表示するエクスペリエンス、音声アシスタントから配信する音声応答を決定します。

## アクティビティ要素

[!DNL Target]では、パーソナライゼーションアクティビティ、最適化アクティビティ、またはパーソナライゼーションアプローチを最適化するアクティビティを作成できます。 各アクティビティには、テストまたはパーソナライズされるエクスペリエンスやオファー、エクスペリエンスの配信先のオーディエンスや個人、アクティビティの影響を測定する指標、影響を視覚的に表示するレポートなど、重要な要素が含まれます。

| 要素の種類 | 詳細 |
|---|---|
| エクスペリエンス | オファー、画像、テキスト、ボタン、動画、ページ上のこれらの要素の組み合わせ、web ページ全体、またはfunnelなどの論理的な順序で購入できるページのセット。 また、音声アシスタント応答、カスタマーサービスのスクリプト、自動販売機のパーソナライズされたフレーバーであることもあります。 エクスペリエンスは、[!DNL Target]のアクティビティでテストまたはパーソナライズされます。 [詳細情報](/help/main/c-experiences/experiences.md) |
| オファー | 画像、テキスト、HTML、リンク、ビデオ、誘い文句（CTA：コールトゥアクション）ボタン、音声アシスタントの応答、その他の種類のコンテンツを含むコンテンツのブロック。 オファーには、割引、送料無料などがあります。 オファーは、web ページで表示できますが、音声アシスタントやゲーム機など、あらゆる顧客接点で体験することもできます。 オファーがテストされると、その成功は、他のオファーまたはオファーなしのオファーと比較して測定されます。 [詳細情報](/help/main/c-experiences/c-manage-content/manage-content.md) |
| オーディエンス | 新規訪問者、再訪問者、中西部からの再訪問者など、同じ特性を持つ人々のグループ。 オーディエンス機能は、特定のオーディエンス向けに異なるコンテンツやエクスペリエンスをターゲットにし、デジタルマーケティングを最適化するために、適切なメッセージを的確なオーディエンスにタイミングよく表示します。 訪問者がターゲットオーディエンスに当てはまる場合は、[!DNL Target] により、アクティビティ作成時に定義された条件に基づいて、そのユーザーに表示するエクスペリエンスが決定されます。 [詳細情報](/help/main/c-target/target.md) |
| 成功指標 | [!DNL Target] アクティビティでの特定のエクスペリエンスまたはオファーの成功を決定する主要なビジネス指標。 たとえば、成功指標は、新しいオファーが訪問者あたりの売上を増加させるのか、訪問者にショッピングカートに商品を追加するよう促すのかを示すことができます。 成功指標は、登録、注文、購入ファネル、訪問者や顧客のエンゲージメントに関する課題を特定するのに役立ちます。 [詳細情報](/help/main/c-activities/r-success-metrics/success-metrics.md) |
| レポート | データにもとづく意思決定を支援するアクティビティの進捗状況と結果に関する情報。 レポートデータは、テストを終了するタイミングを決定し、勝者となるエクスペリエンスやオファーを示し、次のアクションを決定するために必要なインサイトや知見を提供するのに役立ちます。 [詳細情報](/help/main/c-reports/reports.md) |

## アクティビティ作成ツール

[!DNL Target]には、テストとパーソナライゼーションのアクティビティを設定するための主な3つの方法が用意されています。**[!UICONTROL Visual Experience Composer]** （VEC）、**[!UICONTROL フォームベースのExperience Composer]**、**[!UICONTROL シングルページアプリケーション（SPA） Visual Experience Composer]**。 これらはすべて、エクスペリエンスの定義、オーディエンスの選択または定義、アクティビティの結果を測定するプライマリおよびセカンダリの成功指標の選択という3つのステップでアクティビティ設定プロセスを導きます。

| ツール | 詳細 |
|---|---|
| **[!UICONTROL Visual Experience Composer]** （VEC） | サイトのコンテキストでパーソナライズされたエクスペリエンスとオファーを作成およびテストできる、WYSIWYGのユーザーインターフェイス。 [!DNL Target]のアクティビティのエクスペリエンスとオファーは、web ページ（またはオファー）またはモバイル web ページのレイアウトとコンテンツをドラッグ&amp;ドロップ、スワップ、および変更することによって作成されます。 [詳細情報](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) |
| **[!UICONTROL フォームベースの Experience Composer]** | Visual Experience Composerが使用できない場合や実用的でない場合に、A/B テスト、エクスペリエンスのターゲット設定、Automated Personalization、Recommendations アクティビティのエクスペリエンスを作成する際に役立つ、非ビジュアルエクスペリエンスおよびオファー作成インターフェイス。 たとえば、フォームベースのコンポーザーでは、電子メール、キオスク端末、音声アシスタントで配信するエクスペリエンスやオファーを作成できます。 [詳細情報](/help/main/c-experiences/form-experience-composer.md) |
| **[!UICONTROL シングルページアプリケーション （SPA） Visual Experience Composer]** | SPA向けVECを使用すると、マーケターは継続的な開発の依存関係なしに、SPA上でテストを作成したり、コンテンツをパーソナライズしたりできます。 ReactやAngularなどの一般的なフレームワークで、A/B テストおよびエクスペリエンスのターゲット設定（XT）アクティビティを作成するために使用できます。 [詳細情報](/help/main/c-experiences/spa-visual-experience-composer.md) |

## ガバナンスと管理

[!DNL Target]には、適切なユーザーに適切な役割と関連するレベルのアクセスと権限を提供するための管理コンソールがあります。 **[!UICONTROL Target Premium]** ユーザーの場合、**[!UICONTROL エンタープライズ権限]**&#x200B;では、より詳細なガバナンスと制御が提供されます。

| ツール | 詳細 |
|---|---|
| **[!UICONTROL Adobe Admin Console for Enterprise]** | Adobe Targetにユーザーを追加し、Adobe Admin Consoleから権限を割り当てます。 [詳細情報](/help/main/administrating-target/c-user-management/c-user-management/user-management.md) |
| **[!UICONTROL エンタープライズ権限]**<br> （プレミアム） | エンタープライズ全体の[!DNL Target]へのユーザーアクセスを正式に管理する方法です。 ユーザーは[!DNL Target]に追加され、権限は役割に基づいて割り当てられ、ワークスペースは、異なる部門、グローバルな場所、チャネル、その他の論理グループに基づいてチーム用に作成されます。 ユーザーには、Observer、Editor、Publisher、またはApproverの役割を割り当てることができます。 [詳細情報](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) |

## 統合

[!DNL Target] は、多くのファーストパーティ、セカンドパーティ、サードパーティのシステムと統合できます。 これらの統合により、これらのシステムから利用可能な訪問者および顧客データにアクセスし、テストやパーソナライゼーションのためのオーディエンスの作成に使用できます。 [!DNL Adobe Experience Cloud] の一部として、[!DNL Target] は [!DNL Experience Cloud] ソリューションおよびそのコアサービスと緊密に統合されています。

| 統合 | 詳細 |
|---|---|
| Adobe Experience Cloud | [!DNL Target] には、エクスペリエンスを大幅にパーソナライズするために他の [!DNL Adobe Experience Cloud] ソリューションとともに組み込み機能が搭載されています。 [!DNL Target]は、[Adobe Analytics](/help/main/c-integrating-target-with-mac/a4t/a4t.md)、[Experience Cloud Audiences](/help/main/c-integrating-target-with-mac/mmp.md)、[Adobe Campaign](/help/main/c-integrating-target-with-mac/campaign-and-target.md)、[Adobe Audience Manager](/help/main/c-integrating-target-with-mac/audience-manager-target-integration.md) （AAM）、および[Adobe Experience Manager](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) （AEM）と共に使用できます。 |
| Target API（Premium） | [!DNL Target]では、[!DNL Adobe Target]をファーストパーティ、セカンドパーティ、サードパーティのシステムと統合するためのAPIが40を超えています。 [詳細情報](/help/main/api/api-overview.md) |

## 次の点に注意してください。

次のアイデアは、[第3章：テストとパーソナライゼーションのアイデアの開発](/help/main/c-intro/target-welcome-kit-3.md)に進む前に検討する価値があります。

### 最適化のベストプラクティス

* **優れた戦略：**&#x200B;目標と仮説が定義され、調整されています。 例えば、ローンの申し込み件数を増やすために、申し込みフォームのフィールド数を減らすと考えられています。
* **規律ある方法論：** テストは適切な場所から始まります。 たとえば、場所には十分なトラフィックが必要であり、ビジネスにとって重要な指標に影響を与える必要があります。
* **適切な設定：** アクティビティは、目的を達成するように設定されています。 たとえば、ローンの申し込み件数を増やすには、ローンに興味を持っている人をターゲットに設定し、「送信」ボタンのクリックを測定します。
* **徹底的な分析：** テスト アクティビティは完了まで実行され、結果は理解されます。 統計的な信頼度が95～99%になるまでアクティビティを実行します。 勝者エクスペリエンスが勝利した理由を文書化し、別の場所に学習を適用します。
* **反復テスト：**&#x200B;各アクティビティは、以前のアクティビティの学習内容に基づいて構築されます。 成果を上げている戦術が見つかった場合は、それを改善するか、それに合わせて変更を加えて、成功指標をさらに改善してみてください。

### 意見は結果に悪影響を及ぼす可能性があります

* 最高支払い者意見（HIPPO）、態度、偏りなどの意見は、有効性に悪影響を与える可能性があります。 たとえば、CEO は検索ボックスのサイズを小さくして、各ページのスペースを広げたいと考えています。 テストは、検索回数を減らすかどうかを示します。
* 「テストの見た目が気に入らない」という意見に基づいて行動すると、次のようになります。 「お客様はこの体験をまったく気に入らないでしょう。」 直感は有用ですが、A/B テストでは、必ずしも検出されるとは限らないことが繰り返し証明されています。
* 最適化に対するマインドセットは、「どのエクスペリエンスが優れているか楽しみです」のように聞こえます。 「テストするのに十分な選択肢があるでしょうか？」

### 前提条件が結果に悪影響を与える場合

* 群集性のメンタリティ（競合他社がこれを行っている）などの仮定は、有効性に悪影響を与える可能性があります。 例えば、すべての競合他社は画像を回転させるヒーローバナーを使用しているので、私たちもそうすべきです。
* 何かが機能している、または機能していない理由を想定したり、何かをテストする必要がないと仮定したりしても、同じ効果があります。 例えば、ホテルの客室は、デフォルトで最高から最低の価格で常にリストされます。
* 仮定に基づいて行動すると、「私たちはそれをテストする必要はありません、私たちは分析をチェックしました。」 分析を通じて明らかになるよりも多くの情報が得られる可能性があります。
* 最適化に対するマインドセットは、「あらゆる要素をテストする」ように聞こえます。

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-2.md}}
