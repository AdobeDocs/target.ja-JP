---
keywords: 概要とリファレンス;アクティビティタイプ;概要
description: Adobe Target の基本を学ぶ。 この記事では、Target、Target のアクティビティタイプおよびその他の機能について紹介します。
title: Target の使い方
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
source-git-commit: 9cae5f17730b26a3c4f080bb63bbd4a25e4624e0
workflow-type: tm+mt
source-wordcount: '1540'
ht-degree: 84%
---
# Target の主要概念

[!DNL Adobe Target] の機能を理解するのに役立つ重要な概念に関する情報。

## アクティビティとテスト {#section_BEA0A0C51A8847579B566060206DE7E8}

アクティビティは、サイト訪問者が経験するエクスペリエンスを指定します。

例えば、夏用の婦人靴の情報をハイライトするランディングページと夏用の一般衣料をハイライトするランディングページの 2 つをテストするアクティビティを作成できます。 アクティビティによって、これらの各ランディングページをいつ表示するかを制御する条件や、成功度の高いページを判断する指標を定義できます。 アクティビティは、特定の条件が満たされた場合に開始し終了するように設定されます。 これらの条件には、特定の日付の間にアクティビティを開始および終了することや、アクティビティが承認されたときに開始し、非アクティブ化されたときに終了することなどが含まれます。

アクティビティを設計する際は、慎重に計画します。 アクティビティの開始時刻と期間を指定します。 その後、オファーの一覧を作成し、それぞれにターゲットとなるオーディエンスを割り当てます。

Target には、複数のアクティビティタイプがあります。 次の表は、各アクティビティタイプの概要と学習に役立つリンクを示しています。 目的に合わせて最適なアクティビティタイプを選択できるように、Target チームは [Adobe Target アクティビティガイド](/help/main/c-activities/target-activities-guide.md)も作成しました。

| アクティビティタイプ | 説明 |
|--- |--- |
| [A/B テスト](/help/main/c-activities/t-test-ab/test-ab.md) | A/B テストでは、Web サイトのコンテンツの2つ以上のバージョンを比較し、事前に指定されたテスト期間中に、どのバージョンがコンバージョンを最も向上させるかを確認します。<br>**注：** A/B テスト アクティビティに[のレコメンデーションを含めることができるようになりました](/help/main/c-recommendations/recommendations-as-an-offer.md)。 この機能を使用するには、[Target Premium ライセンス](/help/main/c-intro/intro.md#premium)が必要です。 |
| [自動配分](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | 自動配分は、2つ以上のエクスペリエンスの中から勝者を特定し、テストを実行して学習し続ける間に、勝者に自動的に多くのトラフィックを再配分してコンバージョンを増加させます。<br>**メモ：**&#x200B;自動配分アクティビティ [&#128279;](/help/main/c-recommendations/recommendations-as-an-offer.md)にのレコメンデーションを含めることができるようになりました。 この機能を使用するには、[Target Premium ライセンス](/help/main/c-intro/intro.md#premium)が必要です。 |
| [自動ターゲット](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png) | 自動ターゲットでは、高度な機械学習を使用して、マーケターが定義したパフォーマンスの高い複数のエクスペリエンスを特定します。 自動ターゲットアクティビティは、コンテンツをパーソナライズしてコンバージョンを促進するために、個々の顧客プロファイルと、類似のプロファイルを持つ以前の訪問者の行動に基づいて、各訪問者に最もカスタマイズされたエクスペリエンスを提供します。<br>**注：**&#x200B;自動ターゲットアクティビティに[のレコメンデーションを含めることができるようになりました](/help/main/c-recommendations/recommendations-as-an-offer.md)。 この機能を使用するには、[Target Premium ライセンス](/help/main/c-intro/intro.md#premium)が必要です。 |
| [Analytics データの使用](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md)（A4T） | レポートソースとして [!DNL Adobe Analytics] を使用するようアクティビティを設定することができます。 このタイプのアクティビティでは、[!DNL Adobe Experience Cloud] アカウントを [!DNL Analytics] と [!DNL Target] の両方にリンクする必要があります。 |
| [多変量分析テスト](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | Multivariate Testing（MVT）では、ページ上の要素内のオファーの組み合わせを比較し、特定のオーディエンスに対して最も効果が高い組み合わせと、アクティビティの成功に最も効果が高い要素を特定します。 |
| [エクスペリエンスのターゲット設定](/help/main/c-activities/t-experience-target/experience-target.md) | エクスペリエンスのターゲット設定（XT）は、マーケターが定義した一連のルールと条件に基づいて、特定のオーディエンスにコンテンツを配信します。<br>**注：** エクスペリエンスのターゲット設定アクティビティに[件のレコメンデーションを含めることができるようになりました](/help/main/c-recommendations/recommendations-as-an-offer.md)。 この機能を使用するには、[Target Premium ライセンス](/help/main/c-intro/intro.md#premium)が必要です。 |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![（Target Premium）](/help/main/assets/premium.png) | Automated Personalization（AP）では、オファーやメッセージを組み合わせて、高度な機械学習を使用することで、個々の顧客プロファイルに合わせて各訪問者に様々なバリエーションを表示しながら、コンテンツをパーソナライズしてコンバージョンを促進していきます。 |
| [レコメンデーション](/help/main/c-recommendations/recommendations.md)<br>![（Target Premium）](/help/main/assets/premium.png) | レコメンデーションでは、Web サイトでのユーザーのアクティビティを基にして、そのユーザーに商品を提案する方法を決定します。<br>例えば、リュックサックを購入した顧客に対して、ハイキングシューズやトレッキング用のステッキの購入を提案できます。 特定の商品を購入した顧客が購入している他の商品を特定できるアルゴリズムを使用して、多くの場合同時に購入されている商品を示すレコメンデーションを作成できます。 または、「これを閲覧したユーザー」アルゴリズムを使用して、訪問者が視聴している動画と同様の動画をレコメンデーションすることで、メディアサイトでの時間を増やすように促すことができます。<br>**注：** A/B テスト（自動配分と自動ターゲットを含む）とエクスペリエンスのターゲット設定（XT）アクティビティ内にレコメンデーションを含めることができるようになりました。 [オファーとしてのレコメンデーション](/help/main/c-recommendations/recommendations-as-an-offer.md)を参照してください。 |

## 場所 {#section_F18FBF1ED23340ED9F39C51971A4E874}

場所とは、主に Web サイト上のページを指します。 また、モバイルアプリ、電子メールなど、最適化を実行する任意の場所を指すこともあります。

場所は、アクティビティおよびエクスペリエンスにとって必須の要素です。 それぞれの場所では、次のいずれか 1 つまたは両方を実行するか、どちらも実行しないかを決めることができます。

* 訪問者に合わせて、コンテンツを表示したり入れ替えたりします。
* 訪問者の行動をログに記録します。

[!DNL Target Standard] では、追跡する各ページの `<head>` セクションに [!DNL Target] を有効化する 1 行のコードが含まれている限り、ページ上の任意の要素を場所にできます。 このコードの行は、情報を収集し、訪問者に対してターゲット設定したエクスペリエンスを提供するために必要な JavaScript ライブラリを呼び出します。

場所をオーディエンスと組み合わせて使用することで、情報のターゲティングをおこなうための無数ともいえる選択肢が提供されます。 例えば、過去にサイトを訪問したことがない新規訪問者に対しては、割引クーポンを表示できます。 同様に、リターン訪問者には、ページを変更して、リターン訪問者に適したオファーを表示できます。

また、場所を使用して、web サイト全体を通した訪問者の進行状況を追跡することもできます。 また、場所を使用して、訪問者が特定の成功指標（買い物かごへの商品の追加や購入の完了など）を達成したかどうかを追跡できます。

## エクスペリエンスとページデザイン {#section_B806FB752EC1470784755C1EB3D4AC70}

エクスペリエンス（レシピとも呼ばれます）は、ページに表示するコンテンツやリンクなどその他のページ要素を定義します。

エクスペリエンスによって、特定のターゲット条件が満たされた場合に、特定の場所にどのオファーを表示するかが決まります。 例えば、リターン訪問者がサイトにアクセスした場合に、配送日数が 2 日のオファーをページの最上部に表示するようにエクスペリエンスを指定できます。 また、初回訪問者がページを表示したときには、同じ場所に 10％割引を表示するようにエクスペリエンスを指定することもできます。

エクスペリエンスは、訪問者の行動を期待する結果につなげられるように、ページ上に表示するオファー、画像アセット、その他の HTML 要素（リンクなど）で構成されます。 [!DNL Target] は、場所、オファーおよびエクスペリエンスを組み合わせて、特定のテスト中にサイトに表示するコンテンツを指定します。

エクスペリエンスは、異なるページデザインにすることもできます。 例えば、あるエクスペリエンスではページ上部に一連のリンクを表示し、別のエクスペリエンスでは異なるリンクを表示したり、同じリンクを異なる順序で表示したりすることができます。 特定の画像が別の画像よりも高い上昇率をもたらすかどうかや、広告がページの上部にある場合とその他の場所にある場合でどちらがクリックされる確率が高いかなどをテストできます。

[!DNL Target]は、デジタルの顧客接点をまたいで各訪問者のエクスペリエンスを最適化し、最も成功するエクスペリエンスを判断するために異なるエクスペリエンスをテストします。 エクスペリエンスのターゲット設定を慎重に行うことによって、サイトの訪問者に最も関連のあるオファーをページ上の適切な場所に表示でき、訪問が成功となる可能性を高めることができます。

## オファー {#section_973D4CC4CEB44711BBB9A21BF74B89E9}

オファーは、キャンペーンまたはアクティビティの間に web ページに表示されるコンテンツです。

Web ページをテストする場合は、場所の様々なオファーを使用して各エクスペリエンスの成功を測定します。

オファーには、次のような様々な種類のコンテンツを含めることができます。

* 画像
* テキスト
* HTML
* リンク
* ボタン

例えば、サイトの新規訪問者であるかどうかに応じて、1 つの Web ページに 2 つのオファーのいずれかを表示することができます。

*エクスペリエンス*&#x200B;によって、特定の条件が満たされた場合にどのコンテンツを表示するかが決まります。

## オーディエンス {#section_3F32DA46BDF947878DD79DBB97040D01}

特定の条件に適合するアクティビティ参加者に対してコンテンツをターゲット設定し、最適化します。

オーディエンスはアクティビティのターゲットを定義するもので、ターゲット設定が可能なあらゆる場所で使用されます。

[!DNL Target] オーディエンスは、定義された訪問者条件のセットです。 オファーは、特定のオーディエンス（セグメント）をターゲットにできます。 特定のオーディエンスをターゲットとしたエクスペリエンスは、そのオーディエンスに属する訪問者のみに表示されます。

例えば、特定のブラウザーやオペレーティングシステムを使用する訪問者で構成されたオーディエンスに対して、アクティビティをターゲット設定できます。

また、1 つの地域からの訪問者や、特定の検索エンジンからページにアクセスした人をターゲットとすることができます。

オーディエンスを保存して複数のアクティビティで再利用することも、特定のアクティビティに対してオーディエンスを作成することもできます。

| オーディエンスのタイプ | 説明 |
|--- |--- |
| 再利用可能なオーディエンス | 任意のアクティビティに対して、再利用可能なオーディエンスを選択できます。 これらのオーディエンスのいずれかを変更すると、そのオーディエンスを使用しているすべてのアクティビティに対して変更が適用されます。 |
| カスタムセグメント | 「カスタムセグメント」（別名「キャンペーン固有のセグメント」）は、Target Classic のキャンペーンに固有のものです。 キャンペーンの一部として作成され、他のキャンペーンで再利用することはできません。 |
| 共有オーディエンス | オーディエンスは、[!DNL Adobe Experience Cloud] ソリューション全体で共有できます。 例については、[オーディエンス](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=ja) を参照してください。 |

訪問者プロファイルによるサイト訪問者情報の追跡に関する詳細については、「[訪問者プロファイル](/help/main/c-target/c-visitor-profile/visitor-profile.md#concept_5E53D1A6DF224D7BAE76F4AE390B9DA1)」を参照してください。

## トレーニングビデオ：

以下のビデオは、この記事で説明した概念についてさらに詳しく説明しています。

### アクティビティの種類（9:03） ![概要バッジ &#x200B;](/help/main/assets/overview.png)

このビデオでは、[!DNL Target Standard/Premium] で利用できるアクティビティタイプについて説明しています。

* [!DNL Adobe Target] に含まれるアクティビティタイプの説明
* 目標達成に適したアクティビティタイプの選択
* すべてのアクティビティタイプを対象とする、ガイド付き 3 ステップワークフローの説明

>[!VIDEO](https://video.tv.adobe.com/v/30014?captions=jpn)

### Adobe Targetでのオーディエンスの使用（6:21） ![概要バッジ &#x200B;](/help/main/assets/overview.png)

このビデオでは、[!DNL Target Standard/Premium] におけるオーディエンスの使用方法を説明します。

* 用語「オーディエンス」の説明
* 最適化のためにオーディエンスを使用する 2 つの方法の説明
* オーディエンスリストでのオーディエンスの検索
* アクティビティのオーディエンスへのターゲット設定
* アクティビティの受動的なレポート用でのオーディエンスの使用

>[!VIDEO](https://video.tv.adobe.com/v/29956?captions=jpn)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
