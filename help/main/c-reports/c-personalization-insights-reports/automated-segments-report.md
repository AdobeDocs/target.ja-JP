---
keywords: ターゲティング;AP レポート;Automated Personalization レポート;自動ターゲット;自動的なターゲット;自動ターゲットレポート;自動的なターゲットのレポート;パーソナライゼーション;インサイト;自動セグメント;FAQ, よくある質問
description: 自動セグメント レポートを表示して、Adobe [!DNL Target]のパーソナライゼーションモデルで定義された様々なセグメントが、アクティビティ内のオファー/エクスペリエンスに対してどのように応答するかを説明します。
title: セグメント自動レポートとは何ですか？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ja#premium newtab=true" tooltip="Target Premium に含まれる機能を確認してください。"
feature: Reports
role: User
level: Intermediate
exl-id: d21517b7-770b-4618-9899-7ac4948c2a8b
TQID: 'https://experienceleague.adobe.com/ZC68Nd--YErTUrEfPs3GOVUsG03-QiTjos81TPRr2Yg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 5c7f22c154f78902d88cd2b752aa615487a2dc55
workflow-type: tm+mt
source-wordcount: '1223'
ht-degree: 31%
---

# [!UICONTROL 自動セグメント &#x200B;] レポート {#automated-segments-report}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、**[!UICONTROL 自動セグメント]** レポートにアクセスして解釈する方法を説明します。このレポートは、APまたはAT アクティビティのオファーやエクスペリエンスに対して、様々な訪問者がどのように反応するかを示しています。

>[!ENDSHADEBOX]

**[!UICONTROL Automated Segments]** レポートは、**[!UICONTROL Personalization]** （AP）および&#x200B;**[!UICONTROL 自動ターゲット]** （AT）アクティビティのユーザーが利用できる2つの&#x200B;**[!UICONTROL Automated Personalization インサイト]** レポートのうちの1つです。 APまたはAT アクティビティ内のオファーやエクスペリエンスに対する訪問者の反応は異なります。このレポートでは、[!DNL Target] パーソナライゼーションモデルによって定義されたさまざまな自動セグメントがそれに対してどのように反応したかを示します。

レポートを表示するためにアクティビティが満たす必要がある要件については、[考慮事項](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations)を参照してください。

## レポートを読む {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

レポートにアクセスするには、[&#x200B; レポートにアクセス &#x200B;](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports)の手順に従い、**[!UICONTROL 自動セグメント]** （![自動セグメント レポート &#x200B;](/help/main/assets/icons/AutomatedSegment.svg)）アイコンをクリックします。 このレポートは、アクティビティをアクティブ化してから少なくとも15日後まで利用できません。

使用可能な日付範囲は、15日、30日、60日です。 レポートをCSV形式でダウンロードすると、UIに含まれる上位セグメント以外の自動セグメントが追加され、それらのセグメントがオファーやエクスペリエンスに対してどのように実行されたかもダウンロードに含まれます。

## レポートの解釈

レポートの要素と解釈方法について、次の表で説明します。

| 要素 | 詳細 |
|--- |--- |
| 左側パネル | 左側のパネルには、このアクティビティの[!DNL Target]個のパーソナライゼーションモデルによって特定された、最大100個の自動セグメントが一覧表示されます。 自動セグメントはオーディエンスに似ていますが、マーケターではなく[!DNL Target] パーソナライゼーションモデルによって定義されます。 それぞれの自動セグメントは特定の属性の特定の値（または値の範囲）で構成されます。<br>自動セグメントは重複する可能性があります。 自動セグメントは、1 つ、2 つ、3 つまたは 4 つの属性で定義することができます。 詳しくは、以下の例を参照してください。<br> パーソナライゼーションモデル [!DNL Target]について詳しくは、[&#x200B; ランダムフォレスト アルゴリズム &#x200B;](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)を参照してください。 モデルが自動セグメントの作成に使用する属性について詳しくは、[TargetのPersonalization アルゴリズムのデータ収集](/help/main/c-activities/t-automated-personalization/ap-data.md)を参照してください。 |
| 中央グラフ | 中央のグラフには、ハイライト表示された自動セグメントに対するアクティビティのコンテンツのパフォーマンスが表示されます。 左側パネルで異なるセグメントをクリックすると、中央グラフが更新されます。 |
| 円グラフ | 中央パネルの上部にある円グラフには、自動セグメントのサイズと、アクティビティでのパーソナライズされた合計訪問数が表示されます。 パーソナライズされた訪問には、[!DNL Target] パーソナライゼーションモデルがオファーまたはエクスペリエンスを選択したトラフィックのみが含まれます。 制御トラフィック、勝者モデル全体が提供するトラフィック、モデルのトレーニングを継続するために使用されるランダムトラフィックは除外されます。 セグメントのサイズは、パーソナライズされた訪問のみに基づいています。<br>![円グラフ &#x200B;](/help/main/c-reports/assets/pie.png) |
| 2 軸棒グラフ | 2 軸棒グラフには、その特定の自動セグメントのオファーまたはエクスペリエンス別に、訪問およびコンバージョンの情報が表示されます。 |
| ピンクのバー | ピンクのバーはコンバージョン率を表し、グラフの下部の軸を使用します。 バーにマウスポインターを合わせると、詳細が表示されます。 |
| 青のバー | 青のバーは訪問数を表し、グラフの上部の軸を使用します。 バーにマウスポインターを合わせると、詳細が表示されます。 |
| グレーの点線 | 灰色の点線は、あらゆるオファーやエクスペリエンス、自動セグメントをまたいで、アクティビティ内のあらゆるパーソナライズされた訪問のコンバージョン率を表しています。 |

### 自動セグメントの例1

この自動セグメントは、1 つの属性にのみ基づいて定義されています。 この自動セグメントに含まれている訪問者には、平日の勤務時間外や週末に、この AP アクティビティが発生しました。

![自動セグメント レポートの例1](/help/main/c-reports/assets/automated_segment_example_1.png)

### セグメントの自動作成の例2

この自動セグメントは 2 つの属性に基づいて定義されています。 この自動セグメントに含まれていてこの AP アクティビティを経験した訪問者は、現在の訪問のページビュー数が 3 未満で、緯度 42.57°から 47.29°までの範囲（米国を拠点とする企業の場合は、ほぼニューハンプシャー／オレゴン州とワシントン／メイン州の間）に位置していました。

![自動セグメント レポートの例2](/help/main/c-reports/assets/automated_segment_example_2.png)

## よくある質問

次の質問は、**[!UICONTROL 自動セグメント]** レポートに適用されます。 **[!UICONTROL Personalization インサイト]**&#x200B;の両方のレポートに適用される質問については、[よくある質問](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions)を参照してください。

+++ 自動セグメントとは？

自動セグメントはオーディエンスに似ていますが、マーケターではなく[!DNL Target] パーソナライゼーションモデルによって定義されます。

自動セグメントは特定の属性の特定の値（または値の範囲）で構成されます。 [&#x200B; レポートの解釈](#interpret-the-report)の例を参照してください。 セグメントは相互に排他的ではなく、重複しています。

[!DNL Target] パーソナライゼーション モデルの基礎となるランダム フォレスト パーソナライゼーション アルゴリズムについて詳しくは、[&#x200B; ランダム フォレスト アルゴリズム &#x200B;](/help/main/c-activities/t-automated-personalization/algo-random-forest.md)を参照してください。

+++

+++ 自動セグメントの順序を決定するものは何ですか？

セグメントのサイズと、アクティビティのコンテンツに対するセグメントのパフォーマンスに基づいて、セグメントごとにスコアが計算されます。 これらの入力の組み合わせによって自動セグメントの順序が決まるため、異なるコンテンツに対する反応に大きな違いを持つ大きなセグメントが、セグメントリストの上部に表示されます。

セグメントカード内の属性の順序は、ロジックに基づいていません。 カードの順序は、上記のランキングにのみ基づいています。

+++

+++ 「Any Card Clicked」を使用すると、マルチカード AP エクスペリエンスのすべてのカードで同じコンバージョン率が表示されるのはなぜですか？

**[!UICONTROL Automated Personalization]**&#x200B;では、最適化とレポートは、個々のカードやコンポーネントのレベルではなく、エクスペリエンスレベルで評価されます。 **[!UICONTROL Any Card Clicked]**&#x200B;成功指標は、訪問者がエクスペリエンス内の少なくとも1つのカードをクリックした場合、1回のコンバージョンを記録します。

クリックはエクスペリエンス全体に起因しているため、そのエクスペリエンス内のすべてのカードは、**[!UICONTROL 自動セグメント]**&#x200B;を含む、レポートに同じコンバージョン数とコンバージョン率を表示できます。 この動作は期待されており、**[!UICONTROL Automated Personalization]**&#x200B;が個々のカードではなくコンテンツの組み合わせを最適化する方法を反映しています。

+++

+++ 自動セグメントレポートにオファーやエクスペリエンスが表示されないのはなぜですか？

AP および AT アクティビティでは、オファーごとに 1 つのモデル（AP の場合）およびエクスペリエンスごとに 1 つのモデル（AT の場合）を構築します。 これらのアクティビティでは、パーソナライズされたトラフィックの提供を開始し、構築された 2 つのモデルで&#x200B;**[!UICONTROL パーソナライゼーションインサイト]**&#x200B;を作成します。 **[!UICONTROL Personalization インサイト]**&#x200B;にオファーまたはエクスペリエンスがすべて表示されない場合は、これらの特定のオファーまたはエクスペリエンス用にモデルが構築されていない可能性があります。 確認するには、アクティビティの&#x200B;**[!UICONTROL 概要]** レポートを表示します。 オファーやエクスペリエンスの横に表示される時計のアイコンは、そのモデルがまだ構築されていないことを示します。

+++

+++ Automated Segments レポートの訪問者トラフィックの合計がAPまたはAT概要レポートと一致しないのはなぜですか？

**[!UICONTROL Personalization インサイト]** レポートには、[!DNL Target]個のパーソナライゼーションモデルによって選択されたコンテンツを見た訪問者のみが含まれます。 勝者モデル全体によって提供される制御トラフィックやトラフィックは考慮されません。 このタイプのトラフィックは、パーソナライズされたトラフィックと呼ばれます。

APおよびATのサマリーパフォーマンスレポートには、制御トラフィックとターゲットトラフィックが含まれます。 ターゲットトラフィックには、パーソナライズされたトラフィックのほか、勝者モデル全体を使用して提供されたトラフィックや、学習の継続に使用されるランダム提供のトラフィックも含まれます。

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-automated-segments-report.md}}
