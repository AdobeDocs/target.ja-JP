---
keywords: レポート；統計的手法；統計計算；統計；平均；コンバージョン率；訪問者あたりの売上高；rpv；信頼区間；上昇率；ウェルチ t テスト；オフライン計算
description: '[!DNL Adobe Target]の手動[!UICONTROL A/B テスト &#x200B;] アクティビティで使用される統計計算について説明します。'
title: '[!UICONTROL A/B テスト &#x200B;] アクティビティで使用される統計計算について学習するにはどうすればよいですか？'
feature: Reports
role: User
level: Experienced
exl-id: 5f7377b9-0567-4b6f-8968-4696b2088d0a
TQID: 'https://experienceleague.adobe.com/LEFFg6KjhxYM0jMRGOPcHwLzZ07SOBh-Faf3JK3Pfn4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 0%
---
# A/Bn テストによる統計計算 {#statistical-calculations}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Target]がWelchのt テストとベイジアン手法を使用して、コンバージョン率、上昇率、手動A/Bn テストの信頼性をどのように計算しているかをご覧ください。

>[!ENDSHADEBOX]

この記事では、[!DNL Adobe Target]の手動A/Bn テストで使用される詳細な統計計算について説明します。 **[!UICONTROL コンバージョン率]**、**[!UICONTROL コンバージョン率の信頼区間]**、**[!UICONTROL 上昇率]**、**[!UICONTROL 上昇率]**&#x200B;の信頼区間、**[!UICONTROL 信頼性]**&#x200B;および&#x200B;**[!UICONTROL ベイジアン]**&#x200B;の決定指標の定義を提供します。

## 統計的手法

**[!UICONTROL A/B テスト]** （手動）アクティビティでは、2つの統計的手法がサポートされています。これらの手法は、[目標と設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology)のアクティビティごとに選択します。

| 手法 | 詳細 | 対象 |
|--- |--- |--- |
| [&#x200B; ウェルチのt テスト &#x200B;](#welchs-t-test) | 固定サンプルサイズの仮説テストに基づいて、**[!UICONTROL 信頼性]**&#x200B;のパーセンテージと信頼区間をレポートするフリークエンティスト手法。 | **[!UICONTROL 収益]**&#x200B;または&#x200B;**[!UICONTROL エンゲージメント]**&#x200B;の主な目標を持つアクティビティに使用されます。 |
| [&#x200B; ベイジアン &#x200B;](#bayesian-statistics) | 各エクスペリエンスの目標指標の事後分布から計算された、**[!UICONTROL ビートコントロールの可能性]**&#x200B;や信頼性の高い間隔などの結果を確率として報告する手法。 | 主要目標指標が&#x200B;**[!UICONTROL コンバージョン]**&#x200B;のアクティビティでのみ使用できます。 |

## ウェルチのt検定 {#welchs-t-test}

次の節では、次の図に示すレポートの列の背後にある計算について説明します。

A/B テスト アクティビティの[!UICONTROL &#x200B; コンバージョン率]、[!UICONTROL 平均上昇率と信頼区間]、および[!UICONTROL 信頼性]を示す![Target レポート。](/help/main/c-reports/statistical-methodology/img/target_report.png)

### 訪問者あたりのコンバージョン率と収益（RPV）

次の図は、[!DNL Target] レポートの&#x200B;**[!UICONTROL コンバージョン率]**、**[!UICONTROL コンバージョン率]**&#x200B;の信頼区間、および&#x200B;**[!UICONTROL コンバージョン]**&#x200B;の数を示しています。 例えば、最初の行は、エクスペリエンス Aについて、**[!UICONTROL コンバージョン率]**&#x200B;は25.81%、**[!UICONTROL 信頼区間]**&#x200B;は±7.7%であり、32のコンバージョンが記録されたことを示しています。 124人の訪問者がこのエクスペリエンスを視聴したことを考えると、これは32/124 = 25.81%に相当します。

<p style="text-align:center;"><img width="25%" src="img/conv_rate.png"></p>

実験の各エクスペリエンス *ν*&#x200B;のコンバージョン率、つまり&#x200B;**平均**、*μ<sub>ν</sub>*&#x200B;は、指標の合計と、その指標に割り当てられた単位数の比率&#x200B;*N<sub>ν</sub>*&#x200B;として定義されます。

<p style="text-align:center;"><img width="125px" src="img/mean_definition.png"></p>

この式では、次のようになります。

* *Y<sub>iν</sub>*&#x200B;は、特定のエクスペリエンス *ν*&#x200B;に割り当てられた各ユニット *i*&#x200B;の指標の値です。

* 単位&#x200B;*i*&#x200B;の合計は、カウント方法の選択によって異なります。

  * **[!UICONTROL 訪問者]**&#x200B;がカウント方法として使用される場合、各ユニットは一意の訪問者であり、アクティビティのライフタイムのアクティビティにおける一意の参加者として定義されます。
  * **[!UICONTROL 訪問]**&#x200B;がカウント方法として使用される場合、各単位は一意の訪問であり、[!DNL Target] セッション中にエクスペリエンスの一意の参加者として定義されます（一意の`sessionId`）。 `sessionId`が変更されたとき、または訪問者がコンバージョンステップに達したとき、新しい訪問がカウントされます。
  * **[!UICONTROL アクティビティインプレッション]**&#x200B;がカウント方法として使用される場合、各単位は、訪問者がアクティビティの任意のページを読み込むたびに定義される一意のインプレッションです。

### 平均の信頼区間（コンバージョン率）

コンバージョン率の信頼区間とは、基礎データと一致する、考えられるコンバージョン率の範囲のことです。

実験を実行する場合、エクスペリエンスのコンバージョン率は、「真」のコンバージョン率の&#x200B;*推定*&#x200B;です。 この見積もりの不確実性を定量化するために、[!DNL Target]は信頼区間を使用します。 [!DNL Target]は常に95%の信頼区間を報告します。つまり、最終的に計算された信頼区間の95%に、エクスペリエンスの真のコンバージョン率が含まれます。

コンバージョン率&#x200B;*μ<sub>ν</sub>*&#x200B;の95%信頼区間は、次の値の範囲として定義されます。

<p style="text-align:center;"><img width="30%" src="img/confidence_interval.png"></p>

平均の標準誤差は、次のように定義されます。

<p style="text-align:center;"><img width="75px" src="img/se_conv_continuous.png"></p>

サンプル標準偏差の偏りのない推定値を使用します。

<p style="text-align:center;"><img width="200px" src="img/stdev_definition.png"></p>

キャンペーンがコンバージョン率キャンペーンの場合（つまり、コンバージョン指標がバイナリの場合）、標準エラーは次のように減少します。

<p style="text-align:center;"><img width="150px" src="img/se_conv.png"></p>

### 上昇率

次の図は、[!DNL Target]報告書の&#x200B;**[!UICONTROL 上昇率]**&#x200B;と&#x200B;**[!UICONTROL 上昇率]**&#x200B;の信頼区間を示しています。 数値は、リフト境界の範囲の平均を表し、矢印はリフトが正か負かを反映します。 信頼度が95%に達するまで、矢印はグレーで表示されます。 信頼度がこの閾値を通過すると、正または負の上昇率に基づいて、矢印は緑色または赤になります。

<p style="text-align:center;"><img width="35%" src="img/lift.png"></p>

エクスペリエンス *ν*&#x200B;と制御エクスペリエンス *ν<sub>0</sub>*&#x200B;との間の上昇率は、コンバージョン率の相対的な「差分」です。次のように定義されます。

<p style="text-align:center;"><img width="15%" src="img/lift_definition.png"></p>

個々のコンバージョン率は上記のように定義されています。 より簡単に：

```
Lift(Experience N) = (Performance_Experience_N - Performance_Control)/ Performance_Control
```

コントロールエクスペリエンス *ν<sub>0</sub>*&#x200B;のコンバージョン率が0の場合、上昇率はありません。

### [!DNL Confidence Interval of Lift]

**[!UICONTROL 平均リフトおよび信頼区間]**&#x200B;列のボックスプロットグラフは、平均値とリフト **の95%**&#x200B;信頼区間を表します。 非制御エクスペリエンスの信頼区間が制御エクスペリエンスの信頼区間と重なると、ボクスパートはグレーになります。 エクスペリエンスの信頼区間がコントロールエクスペリエンスの信頼区間の上下にある場合、ボクスプロットは緑または赤になります。

エクスペリエンス *ν*&#x200B;と制御エクスペリエンス *ν<sub>0</sub>*&#x200B;の間のリフトの標準エラーは、次のように定義されます。

<p style="text-align:center;"><img width="35%" src="img/se_lift.png" alt="指標の平均"></p>

リフトの95%信頼区間は次のようになります。

<p style="text-align:center;"><img width="40%" src="img/lift_CI.png"></p>

この計算では、「Delta」メソッドを使用します。このメソッドについては、このドキュメント [で詳しく説明しています](/help/main/assets/confidence_interval_lift.pdf)。

### [!UICONTROL 信頼性]

[!DNL Target] レポートの最後の列には、信頼性が表示されます。 現在の先行または勝者エクスペリエンスの横に&#x200B;**[!UICONTROL 信頼度]**&#x200B;の数値が報告されます。 この数値は、先行体験の&#x200B;**[!UICONTROL Confidence]**&#x200B;が少なくとも60%に達するまで報告されません。 アクティビティに2つのエクスペリエンスが存在する場合、その数は、エクスペリエンスが他のエクスペリエンスよりもパフォーマンスが高い信頼性レベルを表します。 2つ以上のエクスペリエンスが存在する場合、その数は、エクスペリエンスが定義された「コントロール」エクスペリエンスよりも優れたパフォーマンスを発揮しているという信頼性レベルを表します。 「コントロール」エクスペリエンスが勝者の場合、**[!UICONTROL Confidence]**&#x200B;の数値はレポートされません。

経験の信頼性は、帰無仮説が真であることを考えると、観察された結果として極端な結果を得る確率（パーセンテージとして表される）です。 p値に関しては、表示される信頼性は&#x200B;*1 - p値*&#x200B;です。 直感的には、信頼性が高いほど、コントロール可能なエクスペリエンスとコントロール不可なエクスペリエンスのコンバージョン率が等しい可能性が低いことを意味します。

[!DNL Target]は、テスト エクスペリエンスとコントロール エクスペリエンスの間で2つのテール **Welchのt-test**&#x200B;を実行し、2つのエクスペリエンスの手段が同じかどうかをテストします。 2つのグループのサンプルサイズと分散は、通常、実験の実行前には同じではないため、[!DNL Target]を使用すると、各エクスペリエンスに対してトラフィックの割合を均等に送信できます。 これらの理由から、各経験の分散は等しくないと仮定され、学生のt テストの代わりにウェルチのt テストが選択されます。

計算には4つのステップがあります。

1. *t* – 統計量を計算します。 これは、任意の2つの独立したランダム変数の平均の差として定義されます。*ν*&#x200B;と&#x200B;*ν<sub>0</sub>*&#x200B;は、その差の標準誤差で割られます。

   <p style="text-align:center;"><img width="100px" src="img/t_value.png"></p>

   ここでは、*μ<sub>v</sub>*&#x200B;および&#x200B;*μ<sub>v0</sub>*&#x200B;はそれぞれ&#x200B;*ν*&#x200B;および&#x200B;*ν<sub>0</sub>*&#x200B;の手段であり、*μ<sub>v</sub>*&#x200B;および&#x200B;*μ<sub>v0</sub>*&#x200B;の差の標準誤差は次のように与えられる：

   <p style="text-align:center;"><img width="150px" src="img/standard_error_diff.png"></p>

   ここでは、*σ<sup>2</sup><sub>v</sub>*&#x200B;と&#x200B;*σ<sup>2</sup><sub>v<sub>0</sub></sub>*&#x200B;はそれぞれ2つのエクスペリエンスの分散&#x200B;*ν*&#x200B;と&#x200B;*ν<sub>0</sub>*&#x200B;であり、*N<sub>v</sub>*&#x200B;と&#x200B;*N<sub>v<sub>0</sub></sub>*&#x200B;は&#x200B;*ν*&#x200B;と&#x200B;*ν<sub>のサンプルサイズですそれぞれ。</sub>*

1. 自由度を計算します。 ウェルチのt検定では、自由度は次のように計算される：

   <p style="text-align:center;"><img width="180px" src="img/degree_of_freedom.png"></p>

   *ν*&#x200B;および&#x200B;*ν<sub>0</sub>*&#x200B;の自由度は、次のように定義されます。

   <p style="text-align:center;"><img width="100px" src="img/df_v.png"></p>

   <p style="text-align:center;"><img width="100px" src="img/df_v0.png"></p>

1. *t* – 分布の末尾の領域からp値を計算します。

   <p style="text-align:center;"><img width="20%" src="img/p_value.png"></p>

1. [!DNL Target]で報告された信頼性を計算します：

   <p style="text-align:center;"><img width="20%" src="img/confidence.png"></p>

## ベイズ統計 {#bayesian-statistics}

近似分布からp値を計算する代わりに、**[!UICONTROL ベイジアン]** アクティビティのレポートでは、各エクスペリエンスの目標指標の事後分布から計算された結果を確率として表します。 その結果、固定サンプルサイズに達する前に結果をチェックする統計的ペナルティがなくなり、**[!UICONTROL ウェルチのt-test]**&#x200B;よりも小さいサンプルで収束が速くなるため、**[!UICONTROL ベイズ]**&#x200B;報告書を継続的に監視できます。

**[!UICONTROL ベイズ]**&#x200B;手法では、マーケターは過去の実験とコントロール バリアントの結果に基づいて仮説をフィードすることもできます。

**[!UICONTROL ベイズ]**&#x200B;手法は、主な目標指標が&#x200B;**[!UICONTROL コンバージョン]**&#x200B;のアクティビティでのみ使用できます。 **[!UICONTROL 収益]**&#x200B;または&#x200B;**[!UICONTROL エンゲージメント]**&#x200B;の主な目標を持つアクティビティでは、常に&#x200B;**[!UICONTROL ウェルチのt テスト]**&#x200B;を使用します。 方法論の選択について詳しくは、[目標と設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology)を参照してください。

### 平均上昇率と信頼区間

<p style="text-align:center;"><img width="35%" src="img/bayesian_1.png"></p>

平均上昇率と信頼性の高い間隔を合わせると、**[!UICONTROL ベイズ]** アクティビティのパフォーマンスの向上と不確実性が測定されます。 「平均上昇率」は、処理とコントロール間の平均変化率です。一方、「信頼性の高い」区間は、指定された確率で真の上昇率が低下する範囲を定義します。

### [!UICONTROL &#x200B; コントロールを打ち負かすチャンス &#x200B;]

<p style="text-align:center;"><img width="35%" src="img/bayesian_2.png"></p>

**[!UICONTROL ビートコントロールの確率]**&#x200B;は、エクスペリエンスの目標指標が&#x200B;**[!UICONTROL コントロール]** エクスペリエンスを上回る確率です（例：「92% chance B beats A」）。 これは、**[!UICONTROL ベイズ]** アクティビティの主な意思決定指標です。チャレンジャーエクスペリエンスは、**[!UICONTROL ビートコントロールのチャンス]**&#x200B;がアクティビティの決定閾値を満たす場合、**[!UICONTROL コントロール]**&#x200B;に代わる候補です。

## オフラインでの計算の実行

[&#x200B; ダウンロードされたCSV レポート &#x200B;](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md)には、生データのみが含まれています。 訪問者あたりの売上高、上昇率、A/B テストに使用された信頼性などの計算指標は含まれていません。

これらの統計量を計算するには、[!DNL Target] [信頼性計算ツール &#x200B;](/help/main/assets/complete_confidence_calculator.xlsx) Excel ファイルをダウンロードし、アクティビティの値を入力します。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-statistical-methodology-statistical-calculations.md}}
