---
keywords: AEM;Experience Manager;Adobe Experience Manager;統合;エクスペリエンスフラグメント;コンテンツフラグメント
description: '[!DNL Adobe Target] アクティビティで[!DNL Adobe Experience Manager] エクスペリエンスフラグメントとコンテンツフラグメントを使用する方法について説明します。'
title: AEM [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]と[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]の使用を開始する
feature: Integrations
role: User
level: Beginner, Intermediate
exl-id: 6f1a02da-8f59-4a8b-8e97-c20444ef53c8
TQID: https://experienceleague.adobe.com/OlgveSjoE0rh1orFsbEZVCSbjd3TKEk8fdBbbXtLxhA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 12%
---
# AEM [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]と[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]の使用を開始する {#aem-fragments}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Target]のアクティビティで[!DNL Adobe Experience Manager] （AEM） [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]と[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]がどのように使用されているか、および各フラグメントタイプが使用可能な場所について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Experience Manager] （AEM）で作成された[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;] （XF）と[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;] （CF）は、[!DNL Target]のアクティビティで使用して、最適化とパーソナライゼーションを支援できます。

## 概要 {#overview}

[!DNL Target]のアクティビティで[!DNL AEM]で作成された[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]と[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]を使用すると、[!DNL AEM]の使いやすさと機能と、[!DNL Target]の人工知能（AI）および機械学習（ML）機能を組み合わせて、エクスペリエンスを大規模にテストおよびパーソナライズできます。

[!DNL AEM]は、すべてのコンテンツとアセットを一元的に集約し、パーソナライゼーション戦略を促進します。 [!DNL AEM]を使用すると、コードを記述することなく、デスクトップ、タブレット、モバイルデバイス用のコンテンツを1か所で作成できます。 デバイスごとにページを作成する必要はありません。[!DNL AEM]は、コンテンツを使用してデバイスごとに各エクスペリエンスを自動的に調整するためです。

[!DNL Target]は、行動、コンテキスト、オフラインの変数を組み込んだ、ルールベースのAI主導の機械学習アプローチと組み合わせに基づいて、パーソナライズされたエクスペリエンスを大規模に提供します。

[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]と[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]は、コンテンツとエクスペリエンスの作成者と管理者を、[!DNL Target]を使用してビジネス成果を促進する最適化およびパーソナライゼーションの専門家にリンクします。

## 可用性と要件 {#availability}

これらの機能を使用するには、[!DNL Adobe Experience Manager] （AEM）のお客様アカウントが必要です。 フラグメントタイプごとに要件とコンポーザーが異なります。

| フラグメントのタイプ | 要件 | フラグメントを使用できるコンポーザー |
|---|---|---|
| [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;] | [&#x200B; エクスペリエンスフラグメントの要件](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements) | [Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) （VEC）と[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md) |
| [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;] | [&#x200B; コンテンツフラグメントの要件](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements) | [&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)のみ |

[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]と[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]の利用は、アクティビティタイプによって異なります。

| アクティビティタイプ | 選択可能な |
|---|---|
| [**[!UICONTROL A/B テスト]**](/help/main/c-activities/t-test-ab/test-ab.md) | ○ |
| [**[!UICONTROL 自動配分]**](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | ○ |
| [**[!UICONTROL 自動ターゲット]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | はい |
| [**[!UICONTROL Automated Personalization &#x200B;]**（AP） &#x200B;](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | はい |
| [**[!UICONTROL &#x200B; エクスペリエンスのターゲット設定&#x200B;]**（XT） &#x200B;](/help/main/c-activities/t-experience-target/experience-target.md) | はい |
| [**[!UICONTROL 多変量テスト &#x200B;]**（MVT） &#x200B;](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | × |
| [**[!UICONTROL レコメンデーション]**](/help/main/c-recommendations/recommendations.md) | × |

## エクスペリエンスフラグメントとコンテンツフラグメントの違い {#difference}

[!DNL Adobe Experience Manager] [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]と[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]は表面的には似ているように見えるかもしれませんが、各フラグメントタイプは異なるユースケースで重要な役割を果たします。

[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]と[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]の類似性と相違点、およびそれらを使用するタイミングと方法について詳しくは、[ コンテンツフラグメント ]と[[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html?lang=ja){target=_blank}を参照してください。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}
