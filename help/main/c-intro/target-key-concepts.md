---
keywords: 概要とリファレンス;アクティビティタイプ;概要
description: Adobe Target の基本を学ぶ。 この記事では、Target、Target のアクティビティタイプおよびその他の機能について紹介します。
title: Target の主要概念
feature: Overview
role: User
level: Beginner
exl-id: c9555d79-d505-41ff-ba4b-ab94793f9efa
TQID: 'https://experienceleague.adobe.com/l4bZ9esCTiZNakTrNp89n5mAeFci5dp0HCLZYV-GleA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b077c1f1-7e5f-4dbf-a193-70e9fe784bb2
    internal-label: Analytics data
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: c2923fce-066f-4e68-bc28-ac56b57ccb5c
    internal-label: Custom segments
  - id: ca2e0bf6-f9f8-4b6b-a630-a3c4b1455817
    internal-label: Reusable audiences
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '1365'
ht-degree: 20%
---

# Target の主要概念 {#target-key-concepts}

>[!BEGINSHADEBOX]

**このページ：** アクティビティ、場所、エクスペリエンス、オファー、オーディエンスなど、[!DNL Adobe Target]の主要な概念について説明します。

>[!ENDSHADEBOX]

これらの概念は、[!DNL Adobe Target]のすべてのテストとパーソナライゼーションの構成要素です。 それぞれが何を説明しているのかを理解することで、アクティビティを容易に計画し、どのように連携しているかを確認することができます。

## アクティビティとテスト {#activities-and-tests}

アクティビティは、サイト訪問者が経験するエクスペリエンスを指定します。

例えば、アクティビティでは、女性の夏用シューズを強調表示するページと、より一般的な夏用アパレルを強調表示するページの2つのランディングページをテストできます。 アクティビティは、各ページを表示するタイミングを制御する条件と、成功するページを決定する指標を決定します。 アクティビティは、特定の日付、アクティビティの承認、後でアクティベート解除など、特定の条件が満たされたときに開始および終了します。

アクティビティを設計する際は、慎重に計画します。 アクティビティがいつ開始され、どのくらい続くかを決定し、オファーをリスト化して、各オファーにターゲットオーディエンスを割り当てます。

### アクティビティのタイプ {#activity-types}

[!DNL Target]には、複数のアクティビティ タイプが含まれています。 次の表に、各タイプの概要と、詳細を示すリンクを示します。 最適なアクティビティの種類を選ぶために、[!DNL Target]部門は[Adobe Target アクティビティガイド &#x200B;](/help/main/c-activities/target-activities-guide.md)も作成しました。

| アクティビティタイプ | 説明 |
|---|---|
| [A/B テスト](/help/main/c-activities/t-test-ab/test-ab.md) | 複数のバージョンのweb サイトコンテンツを比較し、事前に指定されたテスト期間中に、どのバージョンがコンバージョンを最も向上させるかを確認できます。 |
| [自動配分](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 2つ以上のエクスペリエンスの中から勝者を特定し、より多くのトラフィックを自動的に勝者に再割り当てしてコンバージョンを高める一方で、テストの実行と学習を継続します。 |
| [自動ターゲット](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | 高度なマシンラーニングを使用して、マーケターが定義した複数のエクスペリエンスを識別し、パフォーマンスを向上。 自動ターゲティングアクティビティは、個々の顧客プロファイルと、類似のプロファイルを持つ以前の訪問者の行動に基づいて、各訪問者に最もカスタマイズされたエクスペリエンスを提供し、コンテンツをパーソナライズしてコンバージョンを促進します。 |
| [Analytics データの使用](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md)（A4T） | レポートソースとして[!DNL Adobe Analytics]を使用するアクティビティを設定します。 このアクティビティの種類では、[!DNL Adobe Experience Cloud] アカウントが[!DNL Analytics]と[!DNL Target]の両方にリンクされている必要があります。 |
| [多変量分析テスト](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Multivariate Testing（MVT）は、ページ上の要素のオファーの組み合わせを比較し、特定のオーディエンスに対してどの組み合わせが最も効果的かを判断し、アクティビティの成功に最も影響を与える要素を特定します。 |
| [エクスペリエンスのターゲット設定](/help/main/c-activities/t-experience-target/experience-target.md) | エクスペリエンスのターゲット設定（XT）は、マーケターが定義したルールと基準に基づいて、特定のオーディエンスにコンテンツを配信します。 |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![（Target Premium）](/help/main/assets/premium.png) | Automated Personalization（AP）は、オファーやメッセージを組み合わせ、高度なマシンラーニング（機械学習）を利用して、コンテンツをパーソナライズし、コンバージョンを促進するために、個々の顧客プロファイルに基づいて、訪問者ごとに異なるバリエーションを照合します。 |
| [レコメンデーション](/help/main/c-recommendations/recommendations.md)<br>![（Target Premium）](/help/main/assets/premium.png) | サイト上の訪問者のアクティビティに応じて、web サイト訪問者に対する製品の推奨方法を決定します。<br>例えば、バックパックを購入するユーザーにハイキングシューズとトレッキングポールの購入を検討するように促すために、「これを購入したユーザーも購入した」アルゴリズムを使用して、一緒に購入されることが多いアイテムをレコメンデーションで表示できます。 訪問者にメディアサイトでの滞在時間を増やすよう促すために、「これを閲覧した人がその人を閲覧した」アルゴリズムを使用して、閲覧中の動画と類似した動画をレコメンデーションできます。 |

>[!NOTE]
>
>レコメンデーションは、A/B テスト（自動配分と自動ターゲットを含む）およびエクスペリエンスのターゲティングアクティビティに含めることができるようになりました。 [オファーとしてのレコメンデーション](/help/main/c-recommendations/recommendations-as-an-offer.md)を参照してください。 この機能を使用するには、[Target Premium ライセンス &#x200B;](/help/main/c-intro/intro.md#premium)が必要です。

## 場所 {#locations}

主に、位置情報はweb サイトのページです。 場所は、モバイルアプリ、メール、または最適化が実行されるその他の場所にすることもできます。

場所は、アクティビティおよびエクスペリエンスにとって必須の要素です。 各ロケーションでは、次のいずれかを行うか、両方を行うか、どちらか一方を行いません。

* 訪問者に合わせて、コンテンツを表示したり入れ替えたりします。
* 訪問者の行動をログに記録します。

[!DNL Target Standard]では、追跡する各ページに[!DNL Target]を有効にする`<head>` セクションに1行のコードが含まれている限り、ページ上の任意の要素を場所にすることができます。 このコード群は、情報を収集し、訪問者にターゲットを絞ったエクスペリエンスを提供するために必要なJavaScriptライブラリを呼び出します。

場所とオーディエンスを組み合わせることで、ターゲティング情報の選択肢はほぼ無限に広がります。 例えば、サイトにアクセスしたことのない訪問者に対しては、新規顧客向けの割引クーポンを提供し、過去にサイトにアクセスしたことのある訪問者に対しては、リピート顧客向けに最適化されたオファーを表示することができます。

また、位置情報により、web サイトを通じた訪問者の進捗状況や、訪問者がショッピングカートへの商品の追加や購入の完了など、特定の成功指標を完了したかどうかを追跡できます。

## エクスペリエンスとページデザイン {#experiences}

エクスペリエンスはレシピと呼ばれることもあり、ページやリンクなどの他のページ要素に表示されるコンテンツを定義します。

エクスペリエンスによって、特定のターゲット条件が満たされた場合に、特定の場所にどのオファーを表示するかが決まります。 例えば、ページ上部の再訪問者に対しては2日配送のオファーを、同じ場所で初めての訪問者に対しては10%の割引を表示することができます。

エクスペリエンスは、訪問者を目的の結果に導くために、オファー、画像アセット、ページ上に表示されるその他のHTML要素（リンクなど）で構成されます。 [!DNL Target]は、場所、オファー、およびエクスペリエンスを組み合わせて、特定のテスト中にサイトに表示されるコンテンツを決定します。

エクスペリエンスは、異なるページデザインにすることもできます。 例えば、あるエクスペリエンスでは、ページの上部に1つのリンクを配置し、別のエクスペリエンスでは異なるリンクを配置したり、同じリンクを異なる順序で配置したりできます。 また、テストでは、ある画像が他の画像よりもリフトを提供するか、広告がページの上部または別の場所でクリックされる可能性が高いかどうかを判断することもできます。

[!DNL Target]は、デジタルの顧客接点をまたいで各訪問者のエクスペリエンスを最適化し、異なるエクスペリエンスをテストして、最も成功したエクスペリエンスを判断します。 エクスペリエンスを注意深くターゲティングすることで、サイト訪問者はページの適切な場所で最も関連性の高いオファーを目にすることができ、訪問を成功させる可能性が高まります。

## オファー {#offers}

オファーとは、施策やアクティビティ中にweb ページに表示されるコンテンツのことです。 web ページをテストする際には、さまざまなオファーを提供して、各体験の成果を測定します。

オファーには、次のような様々な種類のコンテンツを含めることができます。

* 画像
* テキスト
* HTML
* リンク
* ボタン

例えば、web ページでは、訪問者が以前にサイトを訪問したことがあるかどうかに応じて、2つのオファーのいずれかを表示できます。

## オーディエンス {#audiences}

オーディエンスは、アクティビティのターゲットを定義し、ターゲティング可能な場所で使用されます。 特定の基準を満たすアクティビティ参入者向けに、ターゲットを絞ったコンテンツを最適化します。

[!DNL Target] オーディエンスは、定義された訪問者条件のセットです。 オファーは特定のオーディエンス（またはセグメント）をターゲットにすることができ、そのオーディエンスに属する訪問者のみが、そのオーディエンスをターゲットにしたエクスペリエンスを見ることができます。 たとえば、アクティビティでは、特定のブラウザーやオペレーティングシステムを使用する訪問者、特定の地域の訪問者、特定の検索エンジンからページにアクセスする訪問者などで構成されるオーディエンスをターゲットにすることができます。

オーディエンスを保存して複数のアクティビティで再利用することも、特定のアクティビティに対してオーディエンスを作成することもできます。

| オーディエンスタイプ | 説明 |
|---|---|
| 再利用可能なオーディエンス | 任意のアクティビティに対して選択できます。 これらのオーディエンスのいずれかを変更すると、そのオーディエンスを使用しているすべてのアクティビティに対して変更が適用されます。 |
| カスタムセグメント | キャンペーン固有セグメントとも呼ばれます。 Target Classicのキャンペーンに固有。 キャンペーンの一部として作成され、他のキャンペーンで再利用することはできません。 |
| 共有オーディエンス | [!DNL Adobe Experience Cloud]個のソリューション間で共有できます。 例については、[オーディエンス](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=ja) を参照してください。 |

訪問者プロファイルがサイトへの訪問者に関する情報を追跡する方法について詳しくは、[訪問者プロファイル &#x200B;](/help/main/c-target/c-visitor-profile/visitor-profile.md)を参照してください。

## トレーニングビデオ {#training-videos}

次のビデオには、このページで説明されている概念に関する詳細情報が含まれています。

+++ アクティビティの種類（9:03）

このビデオでは、[!DNL Target Standard/Premium] で利用できるアクティビティタイプについて説明しています。

* [!DNL Adobe Target] に含まれるアクティビティタイプの説明
* 目標達成に適したアクティビティタイプの選択
* すべてのアクティビティタイプを対象とする、ガイド付き 3 ステップワークフローの説明

>[!VIDEO](https://video.tv.adobe.com/v/30014?captions=jpn)

+++

+++ Adobe Targetでのオーディエンスの使用（6:21）

このビデオでは、[!DNL Target Standard/Premium] におけるオーディエンスの使用方法を説明します。

* 用語「オーディエンス」の説明
* 最適化のためにオーディエンスを使用する 2 つの方法の説明
* オーディエンスリストでのオーディエンスの検索
* アクティビティのオーディエンスへのターゲット設定
* アクティビティの受動的なレポート用でのオーディエンスの使用

>[!VIDEO](https://video.tv.adobe.com/v/29956?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
