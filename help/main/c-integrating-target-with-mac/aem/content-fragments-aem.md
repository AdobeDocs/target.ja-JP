---
keywords: エクスペリエンス;json;AEM;Adobe Experience Manager;Adobe Target への書き出し;コンテンツフラグメント;フラグメント;CF;cf;ヘッドレス;パーソナライゼーション;実験
description: '[!DNL Adobe Target]のアクティビティで[!DNL Adobe Experience Manager] [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]を使用する方法について説明します。'
title: AEM [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 2057d9fe-c0f9-41d5-82e1-529db9ef7ca5
TQID: https://experienceleague.adobe.com/tb500kFSZoR3czs10Gs3EIOWEX2ybnd7tSWwDmWSMWQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '661'
ht-degree: 13%
---
# AEM [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;] {#aem-content-fragments}

>[!BEGINSHADEBOX]

**このページで：** [!DNL Adobe Experience Manager] （AEM） [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]の設定方法と、[!DNL Target] アクティビティでそれらを使用する方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Experience Manager] （AEM）で作成された[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;] （CF）は、[!DNL Target]のアクティビティで使用して、ヘッドレスのパーソナライゼーションと実験を支援できます。

[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]と[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]をサポートするアクティビティタイプとコンポーザーについて、および2つのフラグメントタイプについて詳しくは、[AEM エクスペリエンスフラグメントとコンテンツフラグメントの概要](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability)を参照してください。

## 要件 {#requirements}

この機能には[!DNL Adobe Experience Manager as a Cloud Service]個のお客様のアカウントが必要なので、[[!DNL AEM] as a Cloud Service](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html?lang=ja){target=_blank}を使用する必要があります。 アカウント担当者は、この機能を使用するための要件を満たしていることを確認するのに役立ちます。

統合を有効にし、認証の詳細を取得するには、[Adobe Target カスタマーケア &#x200B;](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)にお問い合わせください。

## [!DNL AEM]で[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]を設定 {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]を書き出して[!DNL Target]のアクティビティで使用するには、[!DNL AEM]でいくつかの事前手順を実行する必要があります。 次のドキュメントでは、それらについて説明します。

| タスク | ドキュメント |
|---|---|
| [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]を[!DNL Target]にエクスポートしています | [&#x200B; コンテンツフラグメントをAdobe Targetに書き出し](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html?lang=ja){target=_blank} |
| [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]のデザイン、作成、キュレーション、公開 | [[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/content-fragments.html?lang=ja){target=_blank}および[&#x200B; コンテンツフラグメントの操作](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/administering/content-fragments/content-fragments.html?lang=ja){target=_blank} |

## [!DNL Target]件のアクティビティで[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]を使用 {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

上記のタスクを実行すると、[!DNL Target]の&#x200B;**[!UICONTROL オファー]** ページに[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]が表示されます。

### 読み込み動作 {#import-behavior}

次の点は、[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]を[!DNL Target]に読み込む方法を示しています。

* [!DNL Target]は現在、10分ごとに[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]を読み込みます。 インポートされた[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]は、[!DNL Target]で10分以内に利用できるようになりますが、この時間枠は今後も短縮されるべきです。
* [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]は、[!DNL Target]にJSON オファーとして読み込まれます。 [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]の「プライマリ」バージョンは[!DNL AEM]に残ります。 [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]は、[!DNL Target]では編集できません。
* [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]は、[!DNL Adobe I/O]を使用して作成できません。 上記のように、AEMを使用して[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]を作成します。
* [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]がAEMで更新された場合は、[!DNL Target]が最新の変更を使用できるように、再度公開して[!DNL Target]に書き出す必要があります。

### Adobe Targetでのコンテンツフラグメントの表示 {#view-fragments}

オファーのリストをフィルタリングして、**[!UICONTROL HTML XF]**、**[!UICONTROL JSON XF]**、**[!UICONTROL コンテンツフラグメント]**&#x200B;で検索し、[!DNL Target]に書き出されるさまざまなオファータイプを区別できます。

![コンテンツフラグメントタイプでのフィルタリング：Target UI の HTML または JSON](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]に関する追加情報を表示するには、リスト内のコンテンツフラグメントにカーソルを合わせ、**[!UICONTROL 表示]** アイコン ![情報アイコン &#x200B;](/help/main/assets/icons/InfoOutline.svg)をクリックします。 情報には、**[!UICONTROL 名前]**、**[!UICONTROL 種類]**、**[!UICONTROL オファーID]**、**[!UICONTROL オファーパス]**&#x200B;および最後の変更が含まれます。 「**[!UICONTROL 詳細を表示]**」をクリックして、このオファーを参照するアクティビティを表示します。

### アクティビティでのコンテンツフラグメントの使用 {#consume-fragments}

[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]は、[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)のみを使用して、[!DNL Target]のアクティビティで使用できます。 *コンテンツフラグメント は[!DNL Target]でJSONとして書き出され、[VEC](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md)を使用して作成されたアクティビティでは使用できないため、**[!UICONTROL Visual Experience Composer]**（VEC）を使用して[!DNL Target] アクティビティで* 1を消費することはできません。

>[!TIP]
>
>[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]で人工知能、機械学習、レコメンデーションを使用：
>
>* [!DNL Target]のAIおよびML機能を完全に使用するには、**[!UICONTROL A/B テスト]** アクティビティの作成中に[自動配分](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)または[自動ターゲット &#x200B;](/help/main/c-activities/auto-target/auto-target-to-optimize.md)を選択します。
>
>* [!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]は、[!DNL Recommendations]のアクティビティではサポートされていません。 ただし、レコメンデーションに[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]を使用するには、**[!UICONTROL A/B テスト]** アクティビティ（**[!UICONTROL 自動配分]**&#x200B;および&#x200B;**[!UICONTROL 自動ターゲット]**&#x200B;を含む）または&#x200B;**[!UICONTROL エクスペリエンスのターゲット設定]** （XT）アクティビティを作成し、[&#x200B; オファーとしてレコメンデーションを含める](/help/main/c-recommendations/recommendations-as-an-offer.md)。

次の手順では、**[!UICONTROL フォームベースのExperience Composer]**&#x200B;のエクスペリエンスに[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]を挿入します。

1. [!DNL Target]で、[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md#form-experience-composer)でエクスペリエンスを作成または編集する際に、[!DNL AEM] コンテンツを挿入するページ上の場所を選択し、**[!UICONTROL コンテンツフラグメントを変更]**&#x200B;を選択して、**[!UICONTROL コンテンツフラグメントを変更]** リストを表示します。

   **[!UICONTROL コンテンツフラグメント]**&#x200B;のリストには、[!DNL AEM]で作成されたコンテンツが表示され、[!DNL Target]内からネイティブに利用できるようになりました。

1. 目的の[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]を選択し、**[!UICONTROL 保存]**&#x200B;をクリックします。

1. アクティビティの設定を終了します。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-content-fragments-aem.md}}
