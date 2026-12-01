---
keywords: FAQ;よくある質問;Analytics for Target;A4T;上昇率;アドホック;Report Builder;信頼性
description: '[!DNL Target] （A4T）にAnalyticsを使用する際の上昇率と信頼性に関する質問に対する回答を検索します。 A4Tは、[!DNL Target]件のアクティビティに対するAnalytics レポートを有効にします。'
title: 上昇率と信頼性 - A4T FAQ
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 42fd179b-944a-4a0a-b299-85ea4a7ea244
TQID: 'https://experienceleague.adobe.com/QirHdzsM8SfNeGdQPEPM51KUqD5TDFUQmaB4th4-htY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '537'
ht-degree: 4%
---
# 上昇率と信頼性 - A4T FAQ {#a4t-faq-lift-and-confidence}

>[!BEGINSHADEBOX]

**このページ：** [!DNL Analytics]が[!DNL Target] （A4T）のレポートソースとして使用される場合の、上昇率と信頼性に関するよくある質問に対する回答を説明します。

>[!ENDSHADEBOX]

このページでは、[!DNL Adobe Analytics]が[!DNL Adobe Target] （A4T）のレポートソースとして使用される場合の上昇率と信頼性に関するよくある質問に回答します。

+++ A4Tのオフライン計算

A4Tに対してオフライン計算を実行できますが、[!DNL Analytics]のデータ書き出しを行う手順が必要です。 詳細については、[A/Bn テストでの統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)を参照してください。

+++

+++ 上昇率と信頼性の計算方法

**上昇率**&#x200B;は、コントロールページの結果とテストに成功したバリアントの差のパーセントです。

**Confidence**&#x200B;は、確率で、パーセントで表されます。つまり、`1 - p-value`と等しくなり、`p-value`はt テストから計算されます。 詳細については、[A/Bn テストでの統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)を参照してください。

+++

+++ 計算指標では上昇率と信頼性を使用できません

計算された指標は、現在、上昇率と信頼度の関数ではサポートされていません。 [!DNL Analytics]は、訪問者レベルではなく、集計レベルで指標を計算します。 信頼度は、特に訪問者単位の計算です。

非計算（標準）イベントは、上昇率と信頼性でサポートされています。 これらはリフト関数の分子になります。 分子は計算自体にはできません。 分母は、正規化指標（インプレッション数、訪問数、訪問者数）です。 標準イベントの例には、注文、収益、アクティビティコンバージョン、カスタムイベント 1 ～ 1000などがあります。 コンバージョン率（注文/訪問者）やRPV （収益/訪問者）などの一般的な最適化指標は、上昇率と信頼度でサポートされています。

サポートされていない指標やユースケースの例には、次のようなものがあります。

* 平均注文額（訪問者あたりの収益/注文）。 分子が計算指標であるため、AOVはサポートされていません。 代わりに、AOVの影響指標として、訪問者あたりの売上高とコンバージョン率の2つを検討することをお勧めします。
* 標準イベントの合計である計算指標。 例えば、10の異なるリードフォームを10の個別のイベントで追跡し、合計リード送信数を取得するためにまとめることができます。 これらのイベントを追跡する推奨される方法は、[!DNL Analytics]に1つのリード送信イベントを実装し、eVarを使用してリードフォームの種類を収集することです。 この方法では、必要な変数が少なく、単一のリード送信指標を上昇率と信頼度の関数で使用できます。

+++

+++ A4Tでの信頼度計算

[!DNL Adobe Analytics]はすべての指標を非バイナリとして扱うため、通常のt テストでのバイナリ指標の使用とは異なる方法で信頼度とp値を計算します。 具体的には、A4Tが使用する計算は、各ユーザーが連続した指標の結果（各ユーザーに対して1または0だけでなく）を持つことを可能にするため、各エクスペリエンスに対する分散（または関連する標準偏差）を適切に計算する必要があります。 極端な注文は考慮されません。 また、信頼度計算では、複数のオファーに対してBonferroni補正は適用されません。

+++

+++ Ad Hoc AnalysisとReport Builderの機能の信頼性と向上

上昇率と信頼性は、Ad Hoc AnalysisまたはReport Builderでは機能せず、連続変数に対して手動で計算することはできません。 バイナリ指標に対して手動で計算することができます。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-lift-and-confidence.md}}
