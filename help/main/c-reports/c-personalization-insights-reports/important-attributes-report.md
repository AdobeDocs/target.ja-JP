---
keywords: ターゲティング;AP レポート;Automated Personalizationレポート;自動ターゲット;自動的なターゲット;自動ターゲットレポート;自動的なターゲットのレポート;パーソナライゼーション;インサイト;FAQ;よくある質問;重要な属性
description: パーソナライゼーションモデルに影響を与えた上位の属性とその相対的な重要度を示す[!UICONTROL 重要な属性] レポートの使用方法について説明します。
title: 重要な属性レポートとは何ですか？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ja#premium newtab=true" tooltip="Target Premium に含まれる機能を確認してください。"
feature: Reports
role: User
level: Intermediate
exl-id: c1069ca7-e221-4865-a82e-6cff5b4c0055
TQID: 'https://experienceleague.adobe.com/4G8mYap2O5RW5wr9YvXEaHm2k-oNQVVCHyKv4ltaNHo'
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
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '1949'
ht-degree: 56%
---
# 重要な属性レポート

[!UICONTROL Automated Personalization] （AP）および[!UICONTROL 自動ターゲット &#x200B;] （AT）アクティビティのユーザーが利用できる2つの特殊なレポートの1つである、[!UICONTROL 重要な属性] レポートに関する情報。

>[!NOTE]
>
>[!UICONTROL Personalization インサイト &#x200B;] レポートを使用する場合は、次の点を考慮してください。
>
>* AP および AT アクティビティは、[!DNL Target Premium] ソリューションの一部です。 これらは、[!DNL Target Premium] ライセンスのない [!DNL Target Standard] には付属していません。
>
>* [!UICONTROL Personalization インサイト &#x200B;]のレポートは、コンバージョンの最適化目標を使用するAPおよびAT アクティビティでのみ使用できます。 アクティビティがライブになった後で最適化目標が売上高からコンバージョンに変更されたアクティビティもサポートされません。
>
>* [!UICONTROL Personalization インサイト &#x200B;] レポートは、[!UICONTROL &#x200B; レポート指標] ドロップダウンリストから[!UICONTROL プライマリ目標]が選択されている場合にのみ使用できます。
>
>* [!UICONTROL Personalization インサイト &#x200B;] レポートは、[&#x200B; デフォルト環境](/help/main/administrating-target/hosts.md)でのみサポートされています。
>
>* [!UICONTROL Personalization インサイト &#x200B;] レポートは、[!UICONTROL &#x200B; ライブ &#x200B;]状態で、少なくとも15日間アクティブ化されトラフィックを受信したアクティビティに対してのみ生成されます。

異なるアクティビティでは、モデルによるパーソナライゼーションの決定にとって重要な属性も多かれ少なかれ異なります。 このレポートは、モデルに影響を及ぼした上位の属性とそれら属性の相対的重要性を示します。

## [!UICONTROL 重要な属性] レポートにアクセス {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

1. **[!UICONTROL アクティビティ]**&#x200B;をクリックし、リストから目的の[Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview)または[自動ターゲット &#x200B;](/help/main/c-activities/auto-target/auto-target-to-optimize.md) アクティビティをクリックします。

   アクティビティが多い場合は、フィルター（![&#x200B; フィルターアイコン &#x200B;](/help/main/assets/icons/Filter.svg)）アイコンをクリックして、[!UICONTROL Type]、[!UICONTROL Status]、[!UICONTROL Reporting Source]、[!UICONTROL Experience Composer]、[!UICONTROL 指標タイプ &#x200B;]、[!UICONTROL Activity Source] ドロップダウンリストからオプションを選択して、リストをフィルタリングします。

1. 「**[!UICONTROL レポート]**」をクリックします。

   [Automated Personalizationの概要](/help/main/c-reports/personalization-reports/reports-ap.md)または[自動ターゲットの概要](/help/main/c-reports/personalization-reports/auto-target-summary-report.md) レポートが表示され、アクティビティのパフォーマンスに関する情報が最初の画面アイコンで表示されます。 追加の2つのアイコンは、2つの[!UICONTROL Personalization インサイト &#x200B;] レポートを表します。**[!UICONTROL 自動セグメント]** （![自動セグメントレポート &#x200B;](/help/main/assets/icons/AutomatedSegment.svg)）と&#x200B;**[!UICONTROL 重要な属性]** （![重要な属性アイコン &#x200B;](/help/main/assets/icons/ViewList.svg)）。


   [!UICONTROL 自動ターゲット &#x200B;]には、[!UICONTROL 概要] レポートのグラフィック表示に追加のグラフアイコンが表示されていることに注意してください。

   >[!IMPORTANT]
   >
   >[!UICONTROL 重要な属性] レポートは、アクティビティをアクティブ化してから少なくとも15日後まで利用できません。 この初期の期間では、このレポートにアクセスしたり、[!UICONTROL 重要な属性] アイコンをクリックしたりすることはできません。 アクティビティに十分なパーソナライズされたトラフィックがあると仮定して、15日が経過すると、[!UICONTROL 重要な属性] レポートが使用可能になります。

1. アクティビティのアクティベーションから15日後、**[!UICONTROL 重要な属性]** （![重要な属性アイコン &#x200B;](/help/main/assets/icons/ViewList.svg)）アイコンをクリックします。

1. 目的の日付範囲を選択します。

   [!UICONTROL 概要] レポート （パフォーマンスレポート）とは異なり、[!UICONTROL 重要な属性]を含む[!UICONTROL Personalization インサイト &#x200B;]は、15日、30日、60日の固定日付範囲でのみ使用できます。

   これらの固定日付範囲を使用すると、[!UICONTROL パーソナライゼーションインサイト]で十分に広い範囲のデータを使用して、アクティビティにおける短期的なパターンからインサイトを得る危険性を減らすことができます。 日付範囲について決定できるのは、「終了日」と「期間」の 2 つです。 「開始」がグレー表示されていることがわかります。 開始日は、選択した終了日と期間に基づいて自動的に変わります。

   使用可能な固定日付範囲には、[!UICONTROL &#x200B; プリセット日付範囲] ドロップダウンリストからアクセスできます。

1. [!UICONTROL 重要な属性]レポートデータを確認します。

1. （オプション）ダウンロード（![&#x200B; ダウンロードアイコン &#x200B;](/help/main/assets/icons/Download.svg)）アイコンをクリックして、[Excelやその他のツールでの分析用にCSV形式](/help/main/c-reports/c-report-settings/report-settings.md#section_77E65C50BAAF4AB79242DB3A8778ADEF)でレポートをダウンロードします。

   >[!NOTE]
   >
   >パーソナライゼーションインサイトの UI レポートには、限定された情報のみ含まれています。 重要な属性レポートの CSV ダウンロードには、さらに詳細な情報が含まれています。 重要な属性レポートのダウンロードには、上位 100 個の属性の完全なリストが含まれていますが、UI レポートには上位 10 個の属性のみ含まれています。 レポートで特定の属性を探していても、その属性が存在しない場合は、属性がアクティビティに影響を与えなかったという意味ではなく、上位100の属性のリストを作成しなかっただけです。

## 重要な属性レポートの解釈

レポートの要素と解釈方法について、次の表で説明します。

| 要素 | 詳細 |
|--- |--- |
| 棒グラフ | 画面上部にある多色の横向き棒グラフでは、これらの相対的重要度スコアを視覚化し、表内の各属性の横にあるドットの色にマッピングさせることができます。 棒グラフの特定の色にマウスポインターを置くと、その色で表される属性が表示されます。  上位 100 個の属性の重要度スコアを加算すると 100% になります。 Targetのパーソナライゼーションモデルで使用できる属性をさらに追加する方法について詳しくは、[TargetのPersonalization アルゴリズム用のデータのアップロード &#x200B;](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md)を参照してください。 |
| モデル属性ランキンググラフ | モデル属性ランキングには、各訪問者にどのようなコンテンツを表示するかを Target のパーソナライゼーションモデルで決定するうえで最も重要であった上位 10 個の属性が含まれています。 重要度スコアは、このアクティビティにおける Target のパーソナライゼーションモデルにとって特定の属性がどの程度重要であったかを、上位 100 個の属性を基準にして示します。 |

## 重要な属性に関する FAQ {#section_740910A52FA646B4AC9452F98C2F5719}

[!UICONTROL 重要属性] レポートの使用に関するよくある質問に対する回答については、次のFAQを参照してください。

### Personalization インサイトレポートは、まだ自分のアクティビティで使用できません。 なぜでしょうか？

[!UICONTROL Personalization インサイト &#x200B;] レポートがまだアクティビティで利用できない理由がいくつかあります。

* アクティビティをアクティブ化してからまだ 15 日経過していません。 自動セグメントと重要な属性レポートは、アクティビティを開始してから少なくとも15日後まで利用できません。 この初期の期間では、これらのレポートにアクセスしたり、自動セグメントと重要な属性アイコンをクリックしたりすることはできません。
* 指定した期間中、アクティビティに十分なトラフィックがありませんでした。 15 日が経過したら、パーソナライゼーションモデルを構築できるだけの[パーソナライズされた十分なトラフィック](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB)がアクティビティにあると仮定して、自動セグメントレポートと重要な属性レポートを使用できるようになります。
* お客様のアクティビティに売上高最適化目標があります。 現時点では、[!UICONTROL パーソナライゼーションインサイト]は、コンバージョン最適化目標のアクティビティにのみ使用できます。 今後のリリースで、売上高最適化目標のアクティビティもサポートする予定です。

### 属性とは？

属性は、訪問者または訪問者の特定の訪問に関する情報で、トラフィックのパーソナライズ方法を知るためにパーソナライゼーションアルゴリズムで使用されます。 例えば、ブラウザータイプ、場所、訪問時刻などが属性になります。

[!DNL Target] でパーソナライゼーションモデルで使用される属性について詳しくは、[Target のパーソナライゼーションアルゴリズムのデータ収集](/help/main/c-activities/t-automated-personalization/ap-data.md)を参照してください。 新しい属性を Target にアップロードして Target のパーソナライゼーションモデルで使用する方法について詳しくは、[データを Target に送信する方法](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=ja){target=_blank}を参照してください。

### モデルでトレーニングに使用しない1つ以上の属性が表示されます。 これらの属性をトレーニングモデルから削除できますか？ {#models-api}

[!UICONTROL &#x200B; モデル API]は、[!UICONTROL Automated Personalization] （AP）および[!UICONTROL 自動ターゲット &#x200B;] （AT）アクティビティのマシンラーニングモデルで使用される属性（機能とも呼ばれる）のリストを表示および管理できます。 APまたはAT アクティビティのモデルで使用される1つ以上の属性を除外する場合は、Models APIを使用して、これらの属性を「ブロックリスト」に追加できます。

詳しくは、*Adobe Target開発者ガイド*&#x200B;の[&#x200B; モデル APIの概要](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api.html?lang=ja){target=_blank}を参照してください。 APIを使用して属性をブロックするには、[&#x200B; モデル API](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api-overview.html?lang=ja){target=_blank}を参照してください。

### [!UICONTROL 自動セグメント &#x200B;]および[!UICONTROL 重要属性]の情報は、CSV ダウンロードと同じですか？

いいえ、UI レポートには、限定された情報のみ含まれています。 CSV ダウンロードには、追加の詳細情報が含まれています。 自動セグメントインサイトレポートのダウンロードには、UI に含まれている上位セグメント以外のセグメントのほか、オファーやエクスペリエンスに対するこれらのセグメントのパフォーマンスが含まれています。 重要な属性レポートには、上位 100 個の訪問者属性とそれらの相対的重要度が含まれていますが、UI には上位 10 個の訪問者属性のみ含まれます。

### カスタム日付範囲のPersonalization インサイトを表示できますか？

パーソナライゼーションインサイトレポート（[!UICONTROL 自動セグメント]と[!UICONTROL 重要な属性]の両方）は、15 日、30 日、45 日、60 日、90 日の固定日付範囲でのみ使用できます。 これらの固定日付範囲を使用すると、[!UICONTROL パーソナライゼーションインサイト]で十分に広い範囲のデータを使用して、アクティビティにおける短期的なパターンからインサイトを得る危険性を減らすことができます。 これらの期間は任意の終了日に対して選択できます（期間を満たすのに十分なデータがアクティビティにある場合）。

### [!UICONTROL Personalization インサイト &#x200B;]の作成方法

[!UICONTROL パーソナライゼーションインサイト]は、MAGIX（Model Agnostic Globally Interpretable Explanations）と呼ばれる、アドビの特許出願中の手法を使用して作成されます。 MAGIXについて詳しくは、[arXiv.org web サイト &#x200B;](https://arxiv.org/abs/1706.07160)に掲載されているAdobeのリサーチチームが公開した論文をご覧ください。

### レベニューベースモデルの目標/主要目標に対して[!UICONTROL Personalization インサイト &#x200B;]を使用できますか？

現時点では、[!UICONTROL パーソナライゼーションインサイト]は、コンバージョン最適化目標のアクティビティにのみ使用できます。 今後のリリースで、売上高最適化目標のアクティビティもサポートする予定です。

### 「重要属性」レポートの属性重要性スコアは何ですか。

レポートの「属性重要度ランキング」の重要度スコアを見れば、すべての訪問者を識別済みのセグメントに分類する方法をアルゴリズムで決定したとき、学習に使用された変数のうち最も重要であったものがわかります。 モデルで使用された上位 100 個の属性には、パーセントスコアが割り当てられています。

### 特定の自動セグメントの他のオファー/エクスペリエンスと比較して、コンバージョン率が低い一部のオファー/エクスペリエンスが多くのトラフィックを受け取るのはなぜですか？

自動セグメント内のコンバージョン率の低いオファーやエクスペリエンスの方が訪問数が多い場合、考えられる理由は、以下のようにいくつかあります。

* 特定の自動セグメントのオファー／エクスペリエンスの一部またはすべてについて、ビュー数が少ない。
* 特定のオファーやエクスペリエンスでモデルを作成しない、ボリュームの小さいアクティビティ。
* 一部のオファーやエクスペリエンスに対して、他よりも早くモデルが作成された、ボリュームの小さいアクティビティ。 例えば、追加のモデル が 22 日目に作成され、10 ～ 24 日のデータを調べる場合があります。
* どの訪問者にどのオファー／エクスペリエンスが表示されるかを制限する特定のオファーにターゲティングルールが設定されている。
* インサイトレポートに信頼区間がない。 ただし、コンバージョン率が十分に近い場合は、ポイント数が多くなるようにモデルがトラフィックを提供する場合がありますが、「統計的に異なる」数値ではありません。

トラフィックを提供するモデルがどのように機能するかを知ることは有用です。 各個人は、それぞれの合計プロファイルに基づいて提供されます。 ただし、インサイトレポートは、この動作を一般化して、人間が解釈しやすいものにします。 結果として、セグメントは相互に排他的ではありません。 同一人物が複数のセグメントに現れる可能性があるので、個々のセグメントでこのタイプの動作が表示されることになる可能性があります。

### Personalization Insightsの情報を活用する方法は何ですか？

* ターゲットとなる新しいオーディエンスを発見します。パフォーマンスが特に良い特定の自動セグメントが見つかったら、そのセグメントを他のレポートで再利用できるようにオーディエンスを作成することを検討するとよいでしょう。
* どのようなタイプの訪問者がどのエクスペリエンスに反応するかについての仮説を検証します。
* どのようなコンテンツがどのような種類の訪問者に対して機能したか、どのようなオファーがどの訪問者に効果的であったかについてのインサイトを得ます。
* パフォーマンスの悪いコンテンツを特定します。
* モデルの学習に最も重要であった属性を把握します。
* パーソナライゼーションモデルで使用される属性と、それらの重要度を確認します。
* Target に追加のデータポイントを渡して、パーソナライゼーションに役立つ情報を拡充する機会を特定します。

## 既知の問題

次の問題は現在、[!DNL Target] エンジニアリングチームによって調査中です。

* [!UICONTROL Automated Personalization] （AP）および[!UICONTROL 自動ターゲット &#x200B;] （AT）アクティビティの[!UICONTROL 重要な属性] レポートに[!DNL Adobe Experience Platform] セグメント名が表示されません。 （上位 3813 項目）

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-important-attributes-report.md}}
