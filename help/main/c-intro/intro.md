---
keywords: Target Standard;レコメンデーション;Target Premium;Automated Personalization;自動ターゲット;自動ターゲット;権限;Adobe Target とは;
description: Adobe [!DNL Target] Standard および Adobe [!DNL Target] Premium の基本について説明します。[!DNL Target] Premium には、標準製品では利用できない高度な機能が含まれています。
landing-page-description: Webサイト、モバイルサイト、アプリ、ソーシャルメディア、その他のデジタルチャネルの収益を最大化するように顧客体験をパーソナライズします。
short-description: Webサイト、モバイルサイト、アプリ、ソーシャルメディア、その他のデジタルチャネルの収益を最大化するように顧客体験をパーソナライズします。
title: Target とは？
feature: Overview
role: User, Leader
level: Beginner
exl-id: 0e729c71-618b-4ab8-93a3-d37e73ec2740
TQID: 'https://experienceleague.adobe.com/Mr8fwY1FNfJShSezC50YX1QeBagmuovUySsQUO8jPqo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1635'
ht-degree: 47%
---
# [!DNL Target]の概要 {#intro-target}

>[!BEGINSHADEBOX]

**このページ：** [!DNL Adobe Target]の概要、[!DNL Target Standard]と[!DNL Target Premium]の違い、ウェルカムキットとトレーニングリソースの場所について説明します。

>[!ENDSHADEBOX]


>[!CONTEXTUALHELP]
>id="target_sample_size_ab_daily_traffic"
>title="毎日のトラフィック"
>abstract="毎日、実験にエントリしているユーザーの数。 毎日のトラフィックがわからない場合は、上記の「トラフィックボリューム」を選択し、計算ツールで他の入力を使用して解決します。"

>[!CONTEXTUALHELP]
>id="target_sample_size_setup"
>title="テストを設定"
>abstract="これらのフィールドは、A/B テスト、期待される結果、結果に必要とされる確信度を定義します。 上記で選択した項目に関連付けられたフィールドは、自動的に解決されます。 残りの部分には、期待値を入力します。"

>[!CONTEXTUALHELP]
>id="target_sample_size_number_experiences"
>title="エクスペリエンス数"
>abstract="コントロールを含む、実験のバリアント数。 A/B テストは 2 つのアームがあります。 5 つのバリアントにコントロールを加えて、合計 6 つとなります。 統計的検出力を維持するには、アーム数が増えるにつれて、比例してより多くのトラフィックが必要になります。"

>[!CONTEXTUALHELP]
>id="target_sample_size_duration"
>title="A/B テストの期間"
>abstract="実験を行う日数。 実験期間を長くすると、データを収集する時間が増えるので、より小さい効果を確実に検出できます。 期間が短い場合、信頼できる結果を得るには、より大きい効果や、より多くの毎日のトラフィックが必要になります。"

>[!CONTEXTUALHELP]
>id="target_sample_size_minimum_detectable_effect"
>title="最小検出効果"
>abstract="検出する価値のある最小の改善点、行動する指標の最小の変化。 これは、ベースラインに対する変化率ではなく、割合ポイント単位での上昇幅です。 例えば、ベースラインが 5％で、1％ポイントの上昇率が重要な場合は、1 を入力します。"

>[!CONTEXTUALHELP]
>id="target_sample_size_expected_improvement"
>title="期待される改善"
>abstract="実験を生成すると期待される改善。"

>[!CONTEXTUALHELP]
>id="target_sample_size_variance"
>title="分散"
>abstract="指標の平均ではなく、指標の値の広がり。 クリック率のような指標（主に0 または 1）は分散が低いのに対し、ユーザーあたりの売上高のような指標（高額支出者が少数で、低額支出者が多数）は、はるかに分散が高くなることがあります。 わからない場合は、デフォルト値の 1 のままにしておきます。"

>[!CONTEXTUALHELP]
>id="target_sample_size_confidence_level"
>title="信頼性レベル"
>abstract="結果が単なるランダムな確率ではなく、その結果を真の結果とみなす必要がある、統計的有位差のしきい値となる確信度。 95％の信頼性レベルとは、偽陽性となる確率が最大で 5％であることを意味します。 値を高くすると偽陽性は減少しますが、より多くのデータが必要になります。"

>[!CONTEXTUALHELP]
>id="target_sample_size_statistical_power"
>title="統計的検出力"
>abstract="効果が真に存在する場合にその効果を検出する確率、実験の感度。 80％の検出力とは、真の効果を検出する確率が 80％であることを意味します。 検出力を高くすると偽陰性は減少しますが、より多くのトラフィックやより長いランタイムが必要になります。"

>[!CONTEXTUALHELP]
>id="target_sample_size_traffic_mode"
>title="トラフィックモード"
>abstract="ユーザーが実験にエントリする仕組み。 継続的：ユーザーは実験期間にわたって毎日エントリします。 結果が出るにつれて、トラフィックは自動的にパフォーマンスの高いバリアントにシフトします。"

>[!CONTEXTUALHELP]
>id="target_sample_size_metric_type"
>title="指標タイプ"
>abstract="測定している指標の種類。 割合：クリック数やコンバージョン数など、各ユーザーが実行するかしないかというバイナリ結果に対して、これを使用します。 数値：売上高やページビュー数など、ユーザーごとに値が大きく異なる場合に対して、これを使用します。"

>[!CONTEXTUALHELP]
>id="target_sample_size_auto_daily_traffic"
>title="毎日のトラフィック"
>abstract="毎日、実験にエントリしているユーザーの数。 数日間にわたって実行される継続的な実験に使用され、結果が出るにつれて、トラフィックは自動的にパフォーマンスの高いバリアントにシフトします。"

>[!CONTEXTUALHELP]
>id="target_sample_size_baseline_metric_rate"
>title="ベースライン指標率"
>abstract="実験開始前の現在のパフォーマンス、コントロールアームの平均。 常に必須です。 割合指標の場合は、割合として入力します。訪問者の 5％が「今すぐ購入」をクリックした場合は、5 を入力します。 カウント指標の場合は、小数値をそのまま入力します。"


[!DNL Adobe Experience Cloud]の一部である[!DNL Adobe Target]は、web、モバイルサイト、アプリ、ソーシャルメディア、その他のデジタルチャネルをまたいで顧客体験をパーソナライズするためのツールを提供しています。 [!DNL Target]は収益の最大化に役立ち、[!DNL Target Standard]または[!DNL Target Premium]としてライセンスできます。

次の図は、2つのライセンスの機能をまとめたものです。

![Adobe Targetの概要：Target StandardとTarget Premiumの機能](/help/main/c-intro/assets/target-overview.png)

## [!UICONTROL Target Standard] {#section_ACD5EFF17AAB4E979CBEFA0145CCD905}

[!DNL Target Standard]は[!DNL Adobe Target]のフロントエンドです。 これにより、A/B テストやルールベースのターゲティングアクティビティを視覚的に作成、管理できます。 [!DNL Target]では、[**[!UICONTROL Visual Experience Composer]**](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) （VEC） ワークフロー内および外部でのカスタムコード挿入がサポートされています。 [!DNL Target Standard]では、サイトと[!DNL Target]間のすべての通信を管理する各ページに1行のコードを配置して、デジタルプロパティの実装戦略を簡素化できます。

業界のベストプラクティスは[!DNL Target Standard]に統合されているため、新規ユーザーと経験豊富なユーザーの両方に適しています。 データと結果を共有し、[!DNL Adobe Experience Cloud]を使用してチームメンバーと共同作業を行うことができます。

## [!DNL Target Premium] {#premium}

[!BADGE &#x200B; プレミアム &#x200B;]{type=Positive}

[!DNL Target Premium]は、[!DNL Target Standard]にプレミアム機能を追加するためのライセンスを必要とする高度な製品です。 [!DNL Target] ガイドのすべての[!DNL Target Premium]記事には、各ページの上部または影響を受けるテキストの近くにある&#x200B;**[!UICONTROL Premium]** バッジが含まれています。 **[!UICONTROL Premium]** バッジはクリック可能で、このセクションにリンクしています。

[!DNL Target Premium]には次の機能が含まれています：

| 機能 | 詳細 |
|--- |--- |
| [**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview)（AP） | 高度なマシンラーニングアルゴリズムを使用して、パーソナライズされたエクスペリエンスを提供し、デジタルインタラクションのコンバージョン率を向上させます。 APは訪問者のアクティビティを記録し、類似の訪問者にコンテンツをターゲティングするためのプロファイルを構築します。 個人および人口向けのコンテンツに対する反応を追跡し、モデリングを利用して、既知のあらゆる情報にもとづいて各訪問者を自動的にターゲティングします。 APは完全に自動化され、最小限の人間の分析で継続的に学習します。 訪問者が興味を持ちそうな商品を決定するモデルを構築し、訪問者プロファイルに情報を収集して保存します。 複数のアルゴリズムが、自社のシステムに最適なモデルを実現します。 |
| [**[!UICONTROL 自動ターゲット]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | 高度なマシンラーニング（機械学習）を利用して、マーケターが定義したエクスペリエンスを識別し、パフォーマンスを向上。 その後、個々の顧客プロファイルや、類似のプロファイルを持つ以前の訪問者の行動にもとづいて、各訪問者に最もカスタマイズされた体験を提供します。 **[!UICONTROL 自動ターゲット]**&#x200B;は、コンテンツのパーソナライズとコンバージョンの促進に役立ちます。 |
| [**[!UICONTROL レコメンデーション]**](/help/main/c-recommendations/recommendations.md) | 過去のユーザーアクティビティにもとづいて、顧客が興味を持ちそうな商品やコンテンツを自動的に表示するアクティビティ。 **[!UICONTROL 推奨事項]**&#x200B;は、顧客が知らない可能性のある関連項目に顧客を誘導するのに役立ちます。 [推奨事項の例](#recommendations-examples)を参照してください。 |
| [**[!UICONTROL &#x200B; オファーとしてのレコメンデーション &#x200B;]**](/help/main/c-recommendations/recommendations-as-an-offer.md) | **[!UICONTROL A/B テスト]**、**[!UICONTROL 自動割り当て]**、**[!UICONTROL 自動ターゲット]**、**[!UICONTROL エクスペリエンスのターゲット設定]** （XT）アクティビティ内に推奨事項を含めることができます。 [オファーとしてのレコメンデーション](#recommendations-as-an-offer)を参照してください。 |
| [**[!UICONTROL Enterprise ユーザーの権限]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions) | 異なるプロジェクトを作成し、各プロジェクトに対して1人のユーザーに異なる権限を割り当てることができます。 [&#x200B; エンタープライズユーザー権限](#enterprise-user-permissions)を参照してください。 |

### 推奨事項の例 {#recommendations-examples}

レコメンデーションは、サイト上での顧客のアクティビティに応じて、顧客に商品をどのように提案するかを決定します。 次の表に、例を示します。

| 目標 | レコメンデーション |
|--- |--- |
| リュックサックを購入した顧客に、ハイキングシューズやトレッキングポールの購入を勧めます。 | 「これを購入した人が他に購入したもの」という条件を使用して、よく一緒に購入される品目を表示するレコメンデーションを作成します。 |
| 訪問者が現在視聴している動画と類似した動画コンテンツをレコメンデーションすることで、メディアサイトでの滞在時間を延ばすことができます。 | 「これを閲覧した人が他に閲覧したもの」という条件を使用して、他のビデオを提案するレコメンデーションを作成します。 |
| 銀行の預金プランに関する情報を閲覧した顧客に、IRA アカウントに関する情報も読むことを提案します。 | 「この商品を閲覧した人も購入した」という基準を使用して、1つの商品を閲覧した後に購入した他の商品をレコメンデーションに最初の商品を表示せずに表示するレコメンデーションを作成します。 |

### オファーとしてのレコメンデーション {#recommendations-as-an-offer}

[**[!UICONTROL &#x200B; オファーとしてのレコメンデーション &#x200B;]**](/help/main/c-recommendations/recommendations-as-an-offer.md)を使用すると、**[!UICONTROL A/B テスト]**、**[!UICONTROL 自動配分]**、**[!UICONTROL 自動ターゲット]**、**[!UICONTROL エクスペリエンスのターゲット設定]** （XT）アクティビティ内にレコメンデーションを含めることができます。 次の機能を提供します。

* 同じアクティビティ内のレコメンデーションと非レコメンデーションのコンテンツをテストおよびターゲット設定します。
* 複数のレコメンデーションの順序を含め、ページ上のレコメンデーションの配置を試します。
* **[!UICONTROL 自動配分]**&#x200B;を使用して、最もパフォーマンスの高いレコメンデーションエクスペリエンスにトラフィックを自動的にプッシュします。
* **[!UICONTROL 自動ターゲット]**&#x200B;を使用して、個々のプロファイルに基づいて、カスタマイズされたレコメンデーションエクスペリエンスに訪問者を動的に割り当てます。

### Enterprise ユーザーの権限 {#enterprise-user-permissions}

[**[!UICONTROL &#x200B; エンタープライズ ユーザー権限]**](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#enterprise-permissions)を使用すると、異なるプロジェクト（[!DNL Adobe Admin Console for Enterprise]の「製品プロファイル」と呼ばれます）を作成できます。 1人のユーザーに異なる権限を割り当てて、各プロジェクトに対するユーザーのアクセス権を定義できます。

これらのプロジェクトは、[!DNL Adobe Analytics]でのレポートスイートの動作と比較できます。 各プロジェクトは、プロパティのセットに適用する特定の役割を持つ特定のユーザーを持つことができます。 その結果、ユーザーの表示、編集、承認、および公開アクセスを制限できます。 地域、環境（開発／ステージ／実稼動）、チャネル、その他のカスタム条件に基づいて、ユーザーを制限できます。

## Betaの機能 {#beta}

[!BADGE ベータ]{type=Informative}

[!DNL Adobe Target] チームは、多くの場合、テストとフィードバックの目的で一部の顧客の新機能を有効にします。 テスト期間が完了すると、これらの機能は今後[!DNL Target Standard/Premium] リリースのすべての顧客に対して有効になり、リリースノートで発表されます。

Betaの機能について説明する[!DNL Target] ガイドの記事には、各ページの上部または影響を受けるテキストの近くにあるBeta バッジが含まれています。 Beta バッジはクリック可能で、このセクションへのリンクが含まれています。

## レコメンデーション Classic {#section_9554068100054D2DBDB298CBE5A0E413}

>[!IMPORTANT]
>
>[!DNL Recommendations Classic] はレガシー製品で、新規のお客様にはライセンスが付与されなくなりました。 最高の[!DNL Recommendations] エクスペリエンスを得るには、[Target Premium](#premium) セクションに記載されている[!DNL Adobe Target Premium]で利用可能な[!DNL Recommendations] アクティビティにアップグレードしてください。

[!DNL Recommendations Classic]は、web サイトでの以前のユーザーアクティビティに基づいて、顧客が興味を持つ可能性のある製品またはコンテンツを自動的に表示します。 レコメンデーションは、顧客が気づかないような商品を顧客に知らせることで、web サイトでの売上を向上させるのに役立ちます。

詳しくは、『[Recommendations Classic ドキュメント](/help/main/assets/adobe-recommendations-classic.pdf)』を参照してください。

## Experience League: Adobe [!DNL Target] ウェルカムキット {#kit}

ウェルカムキットを使用して、[!DNL Adobe Target]で最適化およびパーソナライゼーションプログラムを構築します。 ウェルカムキットには、最初の[!DNL Target] アクティビティの準備と開始に役立つ重要な情報、ツール、リソース、および短期的な短期間の成功と長期的な最適化戦略のアイデアが含まれています。

[Adobe Target ウェルカムキット](/help/main/c-intro/target-welcome-kit.md)

## トレーニングビデオ：アクティビティタイプ （9:03） ![概要バッジ &#x200B;](/help/main/assets/overview.png)

次のビデオでは、[!DNL Target Standard/Premium] で使用できるアクティビティタイプと、サイトの目標を達成するため [!DNL Target] でおこなう 3 ステップのガイド付きワークフローを説明します。 ビデオを視聴した後、次のことができます。

* [!DNL Adobe Target]に含まれるアクティビティの種類を説明します。
* 目標を達成するために適切なアクティビティタイプを選択します。
* すべてのアクティビティタイプに適用される3段階のガイド付きワークフローについて説明します。

>[!VIDEO](https://video.tv.adobe.com/v/30014?captions=jpn)

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-intro.md}}
