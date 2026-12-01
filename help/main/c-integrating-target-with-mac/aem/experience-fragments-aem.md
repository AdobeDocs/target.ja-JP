---
keywords: エクスペリエンス;json;AEM, Adobe Experience Manager;Adobe Target へのエクスポート;エクスペリエンスフラグメント;フラグメント;XF
description: '[!DNL Adobe Target]のアクティビティで[!DNL Adobe Experience Manager] [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を使用する方法について説明します。'
title: AEM [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 400d0cde-e435-4cac-9bf0-64a6cad98995
TQID: https://experienceleague.adobe.com/-W1ELJx0ajes6BPEVIiS8q6ebmRLTTgIrxvGMUEWEaM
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
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '1188'
ht-degree: 15%
---
# AEM [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;] {#aem-experience-fragments}

>[!BEGINSHADEBOX]

**このページで：** [!DNL Adobe Experience Manager] （AEM） [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を設定する方法と、[!DNL Target]のアクティビティでそれらを使用する方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Experience Manager] （AEM）で作成された[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;] （XF）は、[!DNL Target]のアクティビティで使用して、最適化とパーソナライゼーションを支援できます。

[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]と[!UICONTROL &#x200B; コンテンツフラグメント &#x200B;]をサポートするアクティビティタイプとコンポーザーについて、および2つのフラグメントタイプについて詳しくは、[AEM エクスペリエンスフラグメントとコンテンツフラグメントの概要](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability)を参照してください。

## 要件 {#requirements}

この機能を利用するには、[!DNL Adobe Experience Manager] （AEM）のお客様のアカウントが必要です。 [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]機能は[!DNL Target]内でプロビジョニングする必要があり、[!DNL AEM] as a Cloud Serviceまたは[!DNL AEM] 6.5 （以降）を使用する必要があります。 アカウント担当者は、この機能を使用するために次の要件を満たしていることを確認するのに役立ちます。

| 製品 | 要件 |
|---|---|
| [!DNL Adobe Experience Manager] | [!DNL Adobe Experience Manager] as a Cloud Serviceまたは[!DNL Adobe Experience Manager] 6.5 |
| [!DNL Adobe Target] | [!DNL Adobe Target Standard] または [!DNL Adobe Target Premium] アカウント |

統合を有効にし、認証の詳細を取得するには、[Adobe Target カスタマーケア &#x200B;](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)にお問い合わせください。

## [!DNL AEM]で[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を設定 {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

[!DNL Target]で[!DNL AEM] [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を使用するには、次の手順を実行する必要があります。

### 手順 1：[!DNL AEM] と [!DNL Target] を統合する

統合については、次のドキュメントを参照してください。

| バージョン | ドキュメント |
|---|---|
| [!DNL AEM] as a Cloud Service | [Adobe Targetとの統合](https://experienceleague.adobe.com/ja/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target){target=_blank} |
| Adobe Developer | [Adobe I/Oを使用したAdobe Targetとの統合](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/integration-target-ims-adobe-io.html?lang=ja){target=_blank} |
| [!DNL AEM] 6.5 | [Adobe AnalyticsおよびAdobe Targetへのオプトイン &#x200B;](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/opt-in.html?lang=ja){target=_blank} |

### 手順 2：エクスペリエンスフラグメントを作成する

[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]は[!DNL AEM]に作成されました。 詳しくは、次のドキュメントを参照してください。

| バージョン | ドキュメント |
|---|---|
| [!DNL AEM] as a Cloud Service | [[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments.html?lang=ja){target=_blank} |
| [!DNL AEM] 6.5 | [[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/authoring/experience-fragments.html?lang=ja){target=_blank} |

### 手順3: [!DNL AEM]を設定して[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を[!DNL Target]と共有する

次の手順では、組織内の誰かが[!DNL Adobe Target]設定を作成したことを前提としています。

1. [!DNL AEM]内から、目的の[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]またはその含まれるフォルダーを選択し、**[!UICONTROL プロパティ]**&#x200B;をクリックします。

1. 「**[!UICONTROL Cloud Services]**」タブをクリックし、「**[!UICONTROL Cloud Service Configuration]**」ドロップダウンリストから「**[!UICONTROL Adobe Target]**」を選択します。

1. 「**[!UICONTROL 保存して閉じる]**」をクリックします。

### 手順4: [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を公開し、[!DNL Target]に書き出す

詳細な手順は、[!DNL AEM] バージョンによって異なります。

| バージョン | ドキュメント |
|---|---|
| [!DNL AEM] as a Cloud Service | [ エクスペリエンスフラグメント [[!UICONTROL をAdobe Target]](https://experienceleague.adobe.com/ja/docs/experience-manager-cloud-service/content/sites/integrations/experience-fragments-target?lang=en){target=_blank}に書き出しています] |
| [!DNL AEM] 6.5 | [&#x200B; エクスペリエンスフラグメントをTargetに書き出し](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/experience-fragments-target.html?lang=ja){target=_blank} |

## [!DNL Target]件のアクティビティで[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を使用 {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

上記のタスクを実行すると、[!DNL Target]の&#x200B;**[!UICONTROL オファー]** ページに[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]が表示されます。

### 読み込み動作 {#import-behavior}

次の点は、[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を[!DNL Target]に読み込む方法を示しています。

* [!DNL Target]は現在、10分ごとに[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を読み込みます。 インポートされた[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]は[!DNL Target]内に10分以内に利用できるようになりますが、この時間枠は今後短くなります。
* [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]は、[!DNL Target]にHTMLまたはJSON オファーとして読み込まれます。 [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]の「プライマリ」バージョンは[!DNL AEM]に残ります。 [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]は、[!DNL Target]では編集できません。
* [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]は、[!DNL Adobe Developer]を使用して作成できません。 上記のように、AEMを使用して[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を作成します。
* [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]がAEMで更新された場合は、[!DNL Target]が最新の変更を使用できるように、再度公開して[!DNL Target]に書き出す必要があります。

### Targetでのエクスペリエンスフラグメントの表示 {#view-fragments}

オファーのリストは、**[!UICONTROL HTML XF]**&#x200B;および&#x200B;**[!UICONTROL JSON XF]**&#x200B;によってフィルタリングおよび検索され、[!DNL Target]に書き出される[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]の種類を区別できます。

![エクスペリエンスフラグメントタイプでのフィルタリング：Target UI の HTML または JSON](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]に関する追加情報を表示するには、リスト内のエクスペリエンスフラグメントにカーソルを合わせ、**[!UICONTROL 表示]** アイコン ![情報アイコン &#x200B;](/help/main/assets/icons/InfoOutline.svg)をクリックします。 情報には、**[!UICONTROL 名前]**、**[!UICONTROL 種類]**、**[!UICONTROL オファーID]**、**[!UICONTROL オファーパス]**&#x200B;および最後の変更が含まれます。 「**[!UICONTROL 詳細を表示]**」をクリックして、このオファーを参照するアクティビティを表示します。

![エクスペリエンスフラグメント情報ポップアップ](/help/main/c-integrating-target-with-mac/aem/assets/xf-info-popup.png)

### アクティビティでのエクスペリエンスフラグメントの使用 {#consume-fragments}

[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]は、[Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) （VEC）と[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)を使用して、[!DNL Target]のアクティビティで使用できます。

>[!TIP]
>
>[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]で人工知能、機械学習、レコメンデーションを使用：
>
>* [!DNL Target]のAIおよびML機能を完全に使用するには、アクティビティの作成中に[自動配分](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)または[自動ターゲット &#x200B;](/help/main/c-activities/auto-target/auto-target-to-optimize.md)を選択します。
>
>* [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]は、[!DNL Recommendations] アクティビティではサポートされていません。 ただし、レコメンデーションに[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を使用するには、**[!UICONTROL A/B テスト]** アクティビティ（**[!UICONTROL 自動配分]**&#x200B;および&#x200B;**[!UICONTROL 自動ターゲット]**&#x200B;を含む）または&#x200B;**[!UICONTROL エクスペリエンスターゲティング]** （XT）アクティビティを作成し、[&#x200B; オファーとしてレコメンデーションを含める](/help/main/c-recommendations/recommendations-as-an-offer.md)。

#### VECを使用したエクスペリエンスフラグメントの使用 {#consume-vec}

1. [!DNL Target]で、[Visual Experience Composer](/help/main/c-experiences/experiences.md#experiences-overview)でエクスペリエンスを作成または編集する際に、[!DNL AEM] コンテンツを挿入するページ上の場所をクリックし、**[!UICONTROL コンテンツの置換]** > **[!UICONTROL エクスペリエンスフラグメント]**&#x200B;をクリックして、**[!UICONTROL エクスペリエンスフラグメント]** ダイアログボックスを表示します。

   **[!UICONTROL エクスペリエンスフラグメント]** ダイアログボックスには、[!DNL AEM]で作成されたコンテンツが表示され、[!DNL Target]内からネイティブに利用できるようになりました。

   >[!NOTE]
   >
   >**[!UICONTROL コンテンツを置換]** オプションは、画像には使用できません。 このオプションを画像で使用するには、目的の画像を含むコンテナ要素をクリックします。

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

1. 必要な[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を選択し、**[!UICONTROL 追加]**&#x200B;をクリックします。

1. アクティビティの設定を終了します。 設定は、アクティビティタイプによって異なります。

   | アクティビティタイプ | ドキュメント |
   |---|---|
   | **[!UICONTROL A/B テスト]** | [A/B テストの作成](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
   | **[!UICONTROL 自動配分]** | [自動配分](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
   | **[!UICONTROL 自動ターゲット]** | [自動ターゲット](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
   | **[!UICONTROL Automated Personalization]**（AP） | [Automated Personalization アクティビティの作成](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) |
   | **[!UICONTROL エクスペリエンスのターゲット設定]**（XT） | [エクスペリエンスのターゲット設定アクティビティの作成](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity) |
   | **[!UICONTROL A/B テスト]**&#x200B;または&#x200B;**[!UICONTROL XT]** アクティビティの&#x200B;**Recommendations** | [&#x200B; オファーとしてのレコメンデーション &#x200B;](/help/main/c-recommendations/recommendations-as-an-offer.md) |

>[!NOTE]
>
>[!DNL Target]でJSONとして書き出された[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]は、VECを使用して作成されたアクティビティでは使用できません。 VEC ベースのアクティビティでは、HTML [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]のみがサポートされます。 JSON [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を使用するには、[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md)を使用して作成されたアクティビティでそれらを使用します。

#### フォームベースのExperience Composerを使用したエクスペリエンスフラグメントの使用 {#consume-fbec}

1. [!DNL Target]で、[&#x200B; フォームベースのExperience Composer](/help/main/c-experiences/form-experience-composer.md#form-experience-composer)でエクスペリエンスを作成または編集する際に、[!DNL AEM] コンテンツを挿入するページ上の場所を選択し、**[!UICONTROL 詳細]** アイコン（![詳細アイコン &#x200B;](/help/main/assets/icons/MoreSmall.svg)）をクリックし、**[!UICONTROL エクスペリエンスフラグメント]**&#x200B;を変更を選択して、**[!UICONTROL エクスペリエンスフラグメントを変更]** ダイアログボックスを表示します。

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

   **[!UICONTROL エクスペリエンスフラグメント]** ダイアログボックスには、[!DNL AEM]で作成されたコンテンツが表示され、[!DNL Target]内からネイティブに利用できるようになりました。

1. 必要な[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を選択し、**[!UICONTROL 追加]**&#x200B;をクリックします。

1. アクティビティの設定を終了します。

## [!DNL Target]に書き出された[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]からclientlibsと無関係なHTMLを削除する {#remove-clientlibs}

[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]のオファーを[!DNL Target]と共にAEMによって配信されたページで使用する場合、ターゲットページには必要なクライアントライブラリが既に含まれています。 オファーに含まれる不要なHTML要素も必要ありません。

HTML ページ全体で[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]がラップされ、問題が発生することがあります。 [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]がHTMLの小さな部分であり、HTML、HEAD、BODYなどを含むHTMLの完全なページでないことを確認します。

詳しくは、[AEM 6.5: [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]からTarget](https://www.linkedin.com/pulse/aem-65-removing-clientlibs-from-experience-fragments-exported-haser/){target=_blank}に書き出されたクライアントライブラリの削除を参照してください。

## トレーニングビデオ：[!DNL Adobe Target]でのAEM [!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]の使用 {#training-video}

次のビデオでは、[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]を設定して使用する方法を示します。

>[!VIDEO](https://video.tv.adobe.com/v/38085?captions=jpn)

>[!NOTE]
>
>4:54で説明されている[!DNL AEM]のディープリンク機能が削除されました。

詳しくは、[Adobe Targetでの[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]の使用](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/personalization/experience-fragment-target-offer-feature-video-use.html?lang=ja)を参照してください。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-experience-fragments-aem.md}}
