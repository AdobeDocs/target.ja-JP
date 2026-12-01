---
keywords: アクティビティのガイド;アクティビティ;アクティビティタイプ;アクティビティの操作
description: '[!DNL Adobe Target] の様々なアクティビティタイプについて説明するインタラクティブな PDF をダウンロードします。'
title: '[!DNL Target]で使用できるアクティビティの種類はどれですか？'
feature: Activities
role: User
level: Beginner
exl-id: fa62592d-230a-4388-94bb-d9bc3bdfe973
TQID: 'https://experienceleague.adobe.com/-q-l6teGnZIZWbS7MR9-yCoBKnEbc156-YybqoYZ0a0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '1573'
ht-degree: 61%
---
# [!DNL Target] アクティビティタイプ {#activity-types-guide}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;各[!DNL Target] アクティビティの種類を比較します。それぞれのアクティビティの種類、使用目的、使用時期、どのマーケターに適しているか、統計的なアプローチ、およびその利点と考慮事項を比較します。

>[!ENDSHADEBOX]

[!DNL Adobe Target] の様々なアクティビティタイプについて説明するインタラクティブな PDF をダウンロードします。

>[!NOTE]
>
>最適なエクスペリエンスを実現するには、インタラクティブな [Adobe Target アクティビティガイド PDF](/help/main/assets/activities_guide_82817.pdf) をダウンロードしてください。他の人と共有することもできます。
>
>この記事には、[**[!UICONTROL Recommendations &#x200B;]**&#x200B;アクティビティ &#x200B;](/help/main/c-recommendations/recommendations.md)に関する情報は含まれていません。 ただし、**[!UICONTROL &#x200B; A/B テスト &#x200B;]**、**[!UICONTROL &#x200B;自動割り当て&#x200B;]**、**[!UICONTROL &#x200B;自動ターゲット &#x200B;]**、**[!UICONTROL &#x200B; エクスペリエンスのターゲット設定&#x200B;]**（XT）アクティビティ内に推奨事項を含めることができます。 詳しくは、[オファーとしてのレコメンデーション](/help/main/c-recommendations/recommendations-as-an-offer.md)をご覧ください。 この機能を使用するには、[Target Premium ライセンス](/help/main/c-intro/intro.md#premium)が必要です。

## 各アクティビティの機能 {#section_4ECAACC68723402EB3649033190E1BBC}

| アクティビティのタイプ | 詳細 |
|--- |--- |
| 手動&#x200B;**[!UICONTROL A/B テスト]**<P>![アイコン](/help/main/c-activities/assets/icon_ab.png) | 複数のエクスペリエンスを比較して、事前に指定したテスト期間内で最もコンバージョンが向上したエクスペリエンスを確認します。<P>詳しくは、[A/B テスト](/help/main/c-activities/t-test-ab/test-ab.md)を参照してください。 |
| **[!UICONTROL 自動配分]**<P>![アイコン自動配分](/help/main/c-activities/assets/icon_auto_allocate.png) | 複数のエクスペリエンスの中から勝者を特定し、その勝者エクスペリエンスにトラフィックを配分し直すことで、テストと学習を続けながらコンバージョンを増やしていきます。<P>詳しくは、[自動配分](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)を参照してください。 |
| **[!UICONTROL 自動ターゲット]**<P>![アイコン AT](/help/main/c-activities/assets/icon_auto_target.png) | 高度な機械学習を使用してコンテンツをパーソナライズし、コンバージョンを促進します。その際は、マーケターが定義した高パフォーマンスのエクスペリエンスを複数特定したうえで、個々の顧客プロファイルや同様の訪問者の過去の行動を基にして、各訪問者に詳細にカスタマイズしたエクスペリエンスを配信します。<P>詳しくは、[パーソナライズされたエクスペリエンスの自動ターゲット](/help/main/c-activities/auto-target/auto-target-to-optimize.md)を参照してください。 |
| **[!UICONTROL Automated Personalization]**（AP）<P>![アイコン AP](/help/main/c-activities/assets/icon_ap.png) | 高度な機械学習を使用して特定のオファーやメッセージを組み合わせて、個々の顧客プロファイルに合わせて各訪問者に様々なオファーのバリエーションを表示しながら、コンテンツをパーソナライズしてコンバージョンを促進していきます。<P>詳しくは、[Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md) を参照してください。 |
| **[!UICONTROL 多変量分析テスト]** （MVT）<P>![アイコン MVT](/help/main/c-activities/assets/icon_mvt.png) | ページ上の要素のオファーの組み合わせを比較し、特定のオーディエンスに対して最も効果が高い組み合わせを確認します。 事前に指定したテスト期間内で、コンバージョンを最も増やすことができたページ要素を見極めることもできます。<P>詳しくは、[多変量分析テスト](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)を参照してください。 |
| **[!UICONTROL エクスペリエンスのターゲット設定]**（XT）<P>![アイコン XT](/help/main/c-activities/assets/icon_xt.png) | マーケターが定義した一連のルールや条件を基にして、特定のオーディエンスにコンテンツを配信します。<P>詳しくは、[エクスペリエンスのターゲット設定](/help/main/c-activities/t-experience-target/experience-target.md)を参照してください。 |

## このタイプのアクティビティを使用する理由 {#section_46A70DD7CE3448749E635DDF5EAFC131}

| アクティビティタイプ | 理由 |
|--- |--- |
| 手動&#x200B;**[!UICONTROL A/B テスト]** | 高度に制御されたテストで、トラフィックを測定し、ルールではなく割合で分割します。テストデータを分析してオーディエンスに関するインサイトを抽出し、どのエクスペリエンスが最も効果的か見極めることができます。 |
| **[!UICONTROL 自動配分]** | 勝者エクスペリエンスを特定してトラフィックの配分を調整し、できるだけ早く訪問者に勝者エクスペリエンスを配信することで、コンバージョン率をより迅速に高められるよう支援します。 |
| **[!UICONTROL 自動ターゲット]** | 複数のエクスペリエンスの中から勝者を見つけ出し、特定の訪問者に最適なエクスペリエンスを配信します。 特定の期間、特定のエクスペリエンスを対象にアルゴリズムが訪問者のコンバージョンの傾向を推測するので、訪問者の興味の変化に合わせてターゲット設定が調節されていきます。 |
| **[!UICONTROL Automated Personalization]**（AP） | （単一のページまたは複数のページの要素を対象に、作成または事前定義された）一連のオファーをパーソナライズし、特定の訪問者を引き付けるうえで最も効果的な組み合わせを配信します。 |
| **[!UICONTROL Multivariate Testing]** （MVT） | 複数の要素に複数のオファーを表示し、結果として得られる一意のエクスペリエンスを特定の目標に対して同時にテストする方法です。最も効果が高い要素のバリエーションを判断できます。 「MVT」アクティビティでは、訪問者のインタラクションに最大のプラスまたはマイナスの影響を与える要素を明らかにすることもできます。 |
| **[!UICONTROL エクスペリエンスのターゲット設定]**（XT） | 定義した一連の配分ルールに基づいて、特定のコンテンツのターゲットを特定のオーディエンスに設定する方法です。 |

## どのようなマーケターが各タイプのアクティビティを利用すべきか？ {#section_A843D663D3E543FFB1A594266B560395}

| アクティビティタイプ | マーケティング担当者 |
|--- |--- |
| 手動&#x200B;**[!UICONTROL A/B テスト]** | 統計に関する知識が豊富。<P>結果を分析する際に、テスト期間が終わるまで待つことができる。 |
| **[!UICONTROL 自動配分]** | 時間に余裕がない。<P>最適なエクスペリエンスを迅速に特定し、配信する必要がある。<P>テストの実施途中に結果を「垣間見」たい。 |
| **[!UICONTROL 自動ターゲット]** | 効果的なエクスペリエンスが複数ある。<P>動的に変化するプロファイルに合わせて、特定の訪問者に最適なタイミングでエクスペリエンスを配信したい。 |
| **[!UICONTROL Automated Personalization]**（AP） | 1 つ以上のオファーがある。<P>独自の様々なプロファイルや行動において、特定の訪問者に対して最適なパーソナライズされたエクスペリエンスを生み出すオファーを組み合わせたいと考えています。 |
| **[!UICONTROL Multivariate Testing]** （MVT） | 統計に関する知識が豊富。<P>1 つ以上のオファーがある。<P>ページ要素のインタラクションに関連するコンバージョンの傾向を分析したい。 |
| **[!UICONTROL エクスペリエンスのターゲット設定]**（XT） | 特定のエクスペリエンスやコンテンツの一部を、特定のオーディエンスに配信する必要がある。 |

## 統計面の詳細 {#section_22CF2D07DB054505AB5EC702B99A5BB0}

| アクティビティのタイプ | 詳細 |
|--- |--- |
| 手動&#x200B;**[!UICONTROL A/B テスト]** | このテストでは、各対抗エクスペリエンスとコントロールエクスペリエンスを比較したうえで、全エクスペリエンスのパフォーマンスのランキングを決め、コントロールエクスペリエンスとの比較で勝者エクスペリエンスと敗者エクスペリエンスを特定します。 |
| **[!UICONTROL 自動配分]** | このテストでは、すぐに真の勝者が統計的に保証され、コンバージョンに至る可能性が高いオーディエンスに、その勝者のエクスペリエンスがより多く配信されるようになります。 |
| **[!UICONTROL 自動ターゲット]** | 最適化メカニズムでは、時間の経過と共に上昇率の増減を示し、どのエクスペリエンスにどの訪問者を配信するかを事前に決定することで、各エクスペリエンスの関連オーディエンスを特定します。 最適化メカニズムは、コンバージョン、セグメント、パラメーターおよびプロファイルスクリプトによって通知されます。 その段階で、上昇率とコンバージョン率を高めるために、どのアルゴリズムを利用するかが自動的に選択されます。 |
| **[!UICONTROL Automated Personalization]**（AP） | 最適化メカニズムによって、新規訪問者の行動や、類似する訪問者の過去の行動などに基づき、どのエクスペリエンスをどの訪問者に配信するかが常に調節され、オファーのパフォーマンスが同時並行で配信されているコントロール母集団と比較されます。 |
| **[!UICONTROL Multivariate Testing]** （MVT） | 特定の要素がコンバージョンに与える相対的な影響を把握するのに役立ちます。 |
| **[!UICONTROL エクスペリエンスのターゲット設定]**（XT） | この手法では、特定のエクスペリエンスか、コンテンツの特定部分のターゲットを特定のオーディエンスに設定するルールを定義します。 顧客はエクスペリエンスレベルで更新を加えることができます。 |

## 利点と注意点 {#section_56C46ABEF7B945DDA0C1E6D714377123}

| アクティビティタイプ | 利点 | 注意点 |
|--- |--- |--- |
| 手動&#x200B;**[!UICONTROL A/B テスト]** | A/B テストを実施することで、パフォーマンスが最も高いエクスペリエンスだけでなく、各エクスペリエンスのパフォーマンスを包括的に把握できます。 | **[!UICONTROL A/B テスト]**&#x200B;では、サンプルサイズに達する前にテスト結果を確認すると、不正確な結果に依存するリスクがあります（以前はピークを設定できません）。<P>**[!UICONTROL 自動割り当て]**&#x200B;とは異なり、A/B テストでは、一部のエクスペリエンスが他のエクスペリエンスよりもパフォーマンスが高いと認識した後でも、トラフィック配分は固定されたままになります。<P>**[!UICONTROL A/B テスト]** アクティビティのベストプラクティスについて詳しくは、[A/B テストを実行する期間](/help/main/c-activities/t-test-ab/sample-size-determination.md)および[10個の一般的なA/B テストの落とし穴と、それらを回避する方法](/help/main/c-activities/t-test-ab/common-ab-testing-pitfalls.md)を参照してください。 |
| **[!UICONTROL 自動配分]** | **[!UICONTROL 自動割り当て]**&#x200B;は、一般的なA/B テストのコストを削減します。これは、手動のA/B テストよりも全体的なコンバージョン率が高いためです。 **[!UICONTROL 自動割り当て]**&#x200B;により、パフォーマンスが最も高いエクスペリエンスに多くのトラフィックがプッシュされるため、コンバージョン率が高くなります。つまり、テスト期間の終了よりも早く、その勝者エクスペリエンスのメリットを実現できます（ピークを確認できます）。 | **[!UICONTROL 自動割り当て]**&#x200B;は、勝者を識別しますが、敗者を区別しません。 各エクスペリエンスのパフォーマンスを把握したい場合は、A/B テストの方が適しています。<P>**[!UICONTROL 自動割り当て]**&#x200B;機能は、「増分数とユーザーのアクティビティの維持」という1つの高度な指標設定でのみ機能します。 リピートコンバージョンをカウントしたくない場合は、A/B テストを使用することをお勧めします。 |
| **[!UICONTROL 自動ターゲット]** | **[!UICONTROL 自動ターゲット]**&#x200B;では、機械学習は、マルチページ体験を含むあらゆる種類の体験に適用されます。 **[!UICONTROL 自動ターゲット]** アクティビティを使用すると、使い慣れたA/B テストワークフローを使用しながら&#x200B;**[!UICONTROL Automated Personalization]**&#x200B;の値を取得することもできます。 | **[!UICONTROL 自動ターゲット]**&#x200B;では、オファーのコンテンツを頻繁または頻繁に変更する場合、アルゴリズムは変更のたびに十分な時間を必要とし、学習した内容を活用して、そのコンテンツを適切な訪問者に配信します。 |
| **[!UICONTROL Automated Personalization]**（AP） | **[!UICONTROL Automated Personalization]**&#x200B;を使用すると、すべてのオファーを1か所に集めることができ、アルゴリズムによってオファーの最適な組み合わせが決定されます。 個々のエクスペリエンスを指定したり作成したりする必要はありません。 **[!UICONTROL Automated Personalization]**&#x200B;は、**[!UICONTROL 自動ターゲット]**&#x200B;と同じマシンラーニングアルゴリズムを使用します。 | 複数のオファーを組み合わせる場合は、組み合わせ爆発が発生するので、膨大な量のトラフィックが必要になります。 **[!UICONTROL Automated Personalization]** アルゴリズムは多くの要素を考慮するため、最も多くのトラフィックを必要とします。<P>**[!UICONTROL Automated Personalization]**&#x200B;は、[Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) （A4T）でレポートを使用できません。 |
| **[!UICONTROL Multivariate Testing]** （MVT） | **[!UICONTROL Multivariate Testing]**&#x200B;では、複数の要素を同時にテストできます。 | **[!UICONTROL 多変量テスト]**&#x200B;は時間がかかり、複数の変数が存在するため、必ずしも自信を持って勝者エクスペリエンスを生成できるわけではありません。<P>多くの場合、テストの完了に必要なトラフィック量を確保することが課題になります。 **[!UICONTROL 多変量テスト]**&#x200B;のすべての実験は完全に因果関係を持つため、一度に変更する要素が多すぎると、テストが必要な組み合わせがすぐに多くなる可能性があります。<P>トラフィックがかなり多いサイトであっても、25 を超える組み合わせを含むテストは、妥当な時間内での完了が困難になる場合があります。 |
| **[!UICONTROL エクスペリエンスのターゲット設定]**（XT） | **[!UICONTROL エクスペリエンスのターゲット設定]**&#x200B;を使用すると、アクティビティの結果から導き出されたインサイトに素早く対応できます。<P>例えば、チャレンジャーがコントロールを上回らなかったA/B テストを実行したが、結果が示す場合、特定のセグメントの訪問者がコントロールを使用した場合よりも4倍多くコンバージョンしたことが判明した場合、**[!UICONTROL エクスペリエンスのターゲット設定]**&#x200B;を使用して、チャレンジャーのエクスペリエンスを特定のセグメントに誘導できます。 | **[!UICONTROL エクスペリエンスのターゲット設定]**&#x200B;では、複数のオーディエンスにわたるエクスペリエンスの割合の分割を制御できません。 |

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-target-activities-guide.md}}
