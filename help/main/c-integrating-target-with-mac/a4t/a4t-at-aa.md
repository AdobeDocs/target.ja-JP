---
keywords: a4t;A4T;TargetのレポートソースとしてのAnalytics;TargetのAnalytics
description: '[!DNL Analytics]をレポートソース （A4T）として使用する[!DNL Target]で[!UICONTROL 自動配分]および[!UICONTROL 自動ターゲット &#x200B;] アクティビティを作成する方法について説明します。'
title: '[!UICONTROL 自動配分]および[!UICONTROL 自動ターゲット &#x200B;] アクティビティに対するA4T サポート'
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 3302f26d-c445-4779-8435-be142d5cea8c
TQID: 'https://experienceleague.adobe.com/VVbjMp7jYDyslZ8ubn8ntPufLK8nKGI9k3ZGh1DLWWs'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 4%
---
# [!UICONTROL 自動配分]および[!UICONTROL 自動ターゲット &#x200B;] アクティビティに対するA4T サポート {#a4t-auto-allocate-auto-target}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Analytics]をレポートソース（A4T）として使用する&#x200B;**[!UICONTROL 自動配分]**&#x200B;および&#x200B;**[!UICONTROL 自動ターゲット]** アクティビティを設定する方法、サポートされている目標指標、適用される制限事項について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target]から[!DNL Adobe Analytics]への統合は、[Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) （A4T）と呼ばれ、**[!UICONTROL 自動配分]**&#x200B;および&#x200B;**[!UICONTROL 自動ターゲット]** アクティビティをサポートしています。 A4T統合により、次のことが可能になります。

* [自動割り当て](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) マルチアームドバンディット機能により、トラフィックを勝者エクスペリエンスに誘導します。
* [自動ターゲット &#x200B;](/help/main/c-activities/auto-target/auto-target-to-optimize.md) アンサンブルマシンラーニングアルゴリズムは、各訪問者に最適なエクスペリエンスを選択します。 **[!UICONTROL 自動ターゲット]**&#x200B;は、各ユーザーのプロファイル、行動、コンテキストに基づいて最適なエクスペリエンスを選択し、一方[!DNL Adobe Analytics]目標メトリックと[!DNL Adobe Analytics]のレポートおよび分析機能を使用します。

## 始める前に {#before-you-begin}

A/B テストおよびエクスペリエンスのターゲット設定アクティビティ [&#128279;](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md)で使用するには、A4Tを実装する必要があります。 `analyticsLogging = client_side`を使用する場合、`sessionId`値も[!DNL Analytics]に渡す必要があります。 詳しくは、[Analytics for Target （A4T） レポート &#x200B;](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html?lang=ja){target=_blank}を参照してください。

## アクティビティの設定 {#set-up-activity}

次の手順では、[!DNL Analytics]をレポートソースとして使用する&#x200B;**[!UICONTROL 自動配分]**&#x200B;または&#x200B;**[!UICONTROL 自動ターゲット]** アクティビティを作成します。

1. [A/B テスト ]&#x200B;**アクティビティ (/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)を作成しているときに、**&#x200B;[!UICONTROL &#x200B; ターゲティング &#x200B;]&#x200B;**ページの**&#x200B;[!UICONTROL &#x200B; トラフィック配分&#x200B;]&#x200B;**コントロールをクリックし、右側のペインで**&#x200B;[!UICONTROL &#x200B;最適なエクスペリエンスに自動配分&#x200B;]&#x200B;**または**&#x200B;[!UICONTROL &#x200B;自動ターゲットを選択してパーソナライズされたエクスペリエンスに割り当てます&#x200B;]&#x200B;**。**

   ![トラフィック配分方法の設定](/help/main/c-activities/assets/auto-target.png)

   メソッドの詳細については、[[!UICONTROL 自動配分]の概要](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)および[自動ターゲットの概要](/help/main/c-activities/auto-target/auto-target-to-optimize.md)を参照してください。 詳細な手順については、[自動配分アクティビティの作成](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)および[自動ターゲットアクティビティの作成](/help/main/c-activities/auto-target/create-auto-target.md)を参照してください。

1. **[!UICONTROL 目標と設定]** ページで、**[!UICONTROL レポートSource]**&#x200B;の&#x200B;**[!UICONTROL Adobe Analytics]**&#x200B;を選択し、最適化目標に対応する会社とレポートスイートを選択します。

   ![目標と設定ページのSource セクションを報告](/help/main/c-integrating-target-with-mac/a4t/assets/a4t-select.png)

1. トラッキングサーバーとサンドボックスを指定します。

1. **[!UICONTROL プライマリ目標]**&#x200B;指標を選択してください。 指標の種類については、[&#x200B; サポートされている目標指標](#supported)を参照してください。

   * [!DNL Adobe Target]を使用して最適化目標を指定するには、**[!UICONTROL コンバージョン]**&#x200B;を選択します。
   * 最適化目標として[!DNL Analytics]指標を使用するには、**[!UICONTROL Analytics指標を使用]**&#x200B;を選択してから、[!DNL Analytics]から指標を選択します。 すぐに使用できる[!DNL Analytics] コンバージョン指標または[!DNL Analytics] カスタムイベントを使用できます。

1. アクティビティを保存してアクティブ化します。

   **[!UICONTROL 自動割り当て]**&#x200B;は、選択した指標を使用してアクティビティを最適化し、訪問者を目標指標を最大化するエクスペリエンスに誘導します。 **[!UICONTROL 自動ターゲット]**&#x200B;は、選択した指標を使用してアクティビティを最適化し、訪問者をパーソナライズされた最適なエクスペリエンスに誘導します。

1. 選択した[!DNL Adobe Analytics]指標によるアクティビティのレポートを表示するには、「**[!UICONTROL レポート]**」タブを使用します。 「**[!UICONTROL Analyticsで表示]**」をクリックして、データをさらに分析し、レポートデータをセグメント化します。

## サポートされている目標指標 {#supported}

**[!UICONTROL 自動配分]**&#x200B;および&#x200B;**[!UICONTROL 自動ターゲット]**&#x200B;の&#x200B;**[!UICONTROL A4T]**&#x200B;では、次のいずれかの指標タイプを最適化の主要目標指標として使用できます。

* [!DNL Adobe Target] コンバージョン指標
* [!DNL Adobe Analytics] コンバージョン指標
* [!DNL Adobe Analytics]個のカスタムイベント

>[!NOTE]
>
>**[!UICONTROL Analytics指標を使用]**&#x200B;を選択した後、**[!UICONTROL ユニーク訪問者コンバージョン率を最大化]**&#x200B;を選択して、使用可能な[!DNL Adobe Analytics] コンバージョン指標を表示し、**[!UICONTROL 訪問者ごとの指標値を最大化]**&#x200B;して[!DNL Adobe Analytics]のカスタムイベントを探索します。

[!DNL Target]では、**[!UICONTROL A4T]**&#x200B;が&#x200B;**[!UICONTROL 自動配分]**&#x200B;および&#x200B;**[!UICONTROL 自動ターゲット]** アクティビティに使用されている場合、二項イベントまたは連続イベントに基づいて指標を使用できます。

| 指標タイプ | 説明 | 例 |
|---|---|---|
| 二項イベントに基づく指標 | 二項式イベントは、発生するか、発生しません。 これらのイベントは、ベルヌーイ、バイナリまたは離散的なイベントとも呼ばれます。 | クリック、コンバージョン、注文 |
| 継続的なイベントにもとづく指標 | これらの指標は、非二項指標や非ベルヌーイ指標とも呼ばれます。 | 収益、注文商品数、セッション期間、セッション内ページビュー数 |

### サポートされていない指標 {#unsupported-metrics}

>[!IMPORTANT]
>
>[!DNL Adobe Target Standard/Premium] 22.15.1 リリース（2023年3月8日および9日）の時点で、[!DNL Target]は現在サポートされていない指標（次の表に示す）で既存のアクティビティを引き続きサポートします。 2023年9月9日以降、これらの指標は既存のアクティビティでサポートされなくなり、サポートされていない指標を使用するすべてのアクティビティは廃止され、既存のアクティビティを新しい動作に強制的に移行します。

+++ [!UICONTROL 自動割り当て] アクティビティへの影響

| 指標名 | でサポートされなくなりました： |
| --- | --- |
| **[!UICONTROL averagepagedepth]** | コンバージョン率、指標値の最大化 |
| **[!UICONTROL averagetimespentonsite]** | コンバージョン率、指標値の最大化 |
| **[!UICONTROL バウンスする]** | コンバージョン率、指標値の最大化 |
| **[!UICONTROL バウンス]** | コンバージョン率、指標値の最大化 |
| **[!UICONTROL エントリ]** | コンバージョン率、指標値の最大化 |
| **[!UICONTROL 終了]** | コンバージョン率、指標値の最大化 |
| **[!UICONTROL ページビュー]** | 指標値の最大化 |
| **[!UICONTROL 再読み込み]** | 指標値の最大化 |
| **[!UICONTROL 訪問者]** | コンバージョン率、指標値の最大化 |
| **[!UICONTROL 訪問回数]** | 指標値の最大化 |

+++

+++ [!UICONTROL 自動ターゲット &#x200B;]活動への影響

| 指標名 | でサポートされなくなりました： |
| --- | --- |
| **[!UICONTROL cartremovals]** | 指標値の最大化 |
| **[!UICONTROL ページビュー]** | 指標値の最大化 |
| **[!UICONTROL 訪問者]** | コンバージョン率、指標値の最大化 |
| **[!UICONTROL 訪問回数]** | 指標値の最大化 |

+++

## 制限事項とメモ {#limitations}

**[!UICONTROL 自動配分]**&#x200B;と&#x200B;**[!UICONTROL 自動ターゲット]**&#x200B;の両方のアクティビティには、いくつかの制限とメモが適用されます。 その他の制限事項や注意は、どちらかのアクティビティタイプに適用されます。

### 自動配分と自動ターゲット {#both}

* [!DNL Adobe Analytics]が&#x200B;**[!UICONTROL 自動配分]**&#x200B;または&#x200B;**[!UICONTROL 自動ターゲット]**&#x200B;のレポートソースである場合、レポートは常に[!DNL Analytics]で表示する必要があります。
* アクティビティがアクティブ化された後、レポートソースを[!DNL Analytics]から[!DNL Target]に、またはその逆に変更することはできません。
* 計算指標は、主な目標指標としてサポートされていませんが、主な目標指標としてカスタムイベントを選択することで、意図した結果を達成できることがよくあります。 例えば、「訪問者あたりのフォーム完了数」などの指標に対して最適化するには、「フォーム完了数」に対応するカスタムイベントを主要な目標指標として選択します。 [!DNL Target]は、訪問ごとにコンバージョン指標を自動的に正規化して、トラフィック配分の不均等を考慮します。そのため、正規化を実行するために計算指標は必要ありません。

### 自動配分 {#aa}

+++ トレーニング頻度

**[!UICONTROL 自動割り当て]** モデルは、通常どおり1時間ごとにトレーニングを続けます。

+++

+++ アトリビューションモデル

[!DNL Target]は、A4Tを使用する&#x200B;**[!UICONTROL 自動配分]** アクティビティに[!DNL Adobe Analytics]のデフォルトのアトリビューションモデルを使用します。

+++

+++ 信頼

**[!UICONTROL 自動配分]** アクティビティが使用する信頼式は、[!DNL Adobe Analytics] **[!UICONTROL A4T]** パネルにデフォルトで表示される式とは異なります。 [ここで説明したように](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)、**[!UICONTROL 自動配分]**&#x200B;は、通常の&#x200B;**[!UICONTROL A/B テスト]** アクティビティよりも保守的な信頼区間を使用します。 これらの保守的な信頼性レベルは、データの繰り返し評価（ピーク）を補償します。 その結果、[!DNL Adobe Analytics]のデフォルト レポートでは、**[!UICONTROL 自動配分]** アルゴリズムが使用する間隔よりも信頼区間が狭くなります。 アルゴリズムが期待するエクスペリエンスは、より多くのユニーク訪問者を受け取るエクスペリエンスから決定できます。

+++

+++ 勝者ステータス

現在、[!DNL Analysis Workspace]の&#x200B;**[!UICONTROL A4T]** パネルでは、[&#x200B; 「まだ勝者なし」および「勝者」バッジ &#x200B;](/help/main/c-activities/automated-traffic-allocation/determine-winner.md)を利用できません。 これらのバッジは、[!DNL Target]で同じレポートが表示されている場合にも使用できません。 A4Tを使用する&#x200B;**[!UICONTROL 自動配分]** アクティビティの[!DNL Target] レポートに表示される勝者「星」バッジは無視する必要があります。 このバッジは、**[!UICONTROL 自動配分]**&#x200B;が使用する計算ではなく、通常の信頼計算を反映しています。

+++

### 自動ターゲット {#at}

+++ トレーニングの頻度とデータ遅延

**[!UICONTROL 自動ターゲット]**&#x200B;のモデルは、通常どおり24時間ごとにトレーニングを続けます。 ただし、[!DNL Analytics]から取得されたコンバージョンイベントデータは、さらに6～24時間遅れます。 その結果、[!DNL Target]によるトラフィックの分布は、[!DNL Analytics]で記録された最新のイベントを追跡します。 この遅延は、アクティビティが最初にアクティブ化されてから最初の48時間で最も大きな影響を及ぼします。 5日間が経過すると、アクティビティのパフォーマンスは、[!DNL Analytics]のコンバージョン動作をより密接に反映します。

ほとんどのトラフィックがアクティビティの最初の5日以内に発生する短期間のアクティビティには、**[!UICONTROL 自動ターゲット]**&#x200B;の代わりに&#x200B;**[!UICONTROL 自動割り当て]**&#x200B;を使用することを検討してください。

+++

+++ セッション長

[!DNL Analytics]が&#x200B;**[!UICONTROL 自動ターゲット]** アクティビティのデータソースである場合、セッションは6時間が経過した後に終了します。 6時間後に発生したコンバージョンはカウントされません。

詳しくは、[&#x200B; アトリビューションモデルとルックバックウィンドウ &#x200B;](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/attribution/models.html?lang=ja)を参照してください。

+++

## チュートリアル {#tutorials}

[!DNL Adobe Analytics] **[!UICONTROL Analysis Workspace]**&#x200B;は広範な分析機能を提供しますが、**[!UICONTROL 自動配分]**&#x200B;および&#x200B;**[!UICONTROL 自動ターゲット]** アクティビティを正しく解釈するには、デフォルトの&#x200B;**[!UICONTROL Analytics for Target]** パネルに対していくつかの変更が必要です。 変更は、実験アクティビティ（手動A/Bと&#x200B;**[!UICONTROL 自動配分]**）とパーソナライゼーションアクティビティ（**[!UICONTROL 自動ターゲット]**）の違いのために必要です。 次の各チュートリアルでは、[!DNL Analysis Workspace]のアクティビティを分析するために推奨される変更について説明します。

| アクティビティタイプ | チュートリアル |
|---|---|
| **[!UICONTROL 自動配分]** | [自動配分アクティビティ用にAnalysis WorkspaceでA4T レポートを設定する方法](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-allocate-activities.html?lang=ja){target=_blank} |
| **[!UICONTROL 自動ターゲット]** | [自動ターゲットアクティビティ用にAnalysis WorkspaceでA4T レポートを設定する方法](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html?lang=ja){target=_blank} |

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t-at-aa.md}}
