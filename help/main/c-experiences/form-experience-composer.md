---
keywords: フォームベースの experience composer; フォームベースのコンポーザー; 調整
description: Adobe [!DNL Target] フォームベースのExperience Composerを使用して、視覚的ではないエクスペリエンスを作成する方法を説明します。 VECが使用できない場合、または使用できない場合は、このコンポーザーを使用します。
title: フォームベースのExperience Composerの使用方法を教えてください。
feature: Form-based Experience Composer
role: User
level: Intermediate
exl-id: d06a271b-f058-4c83-af75-da2a29774967
TQID: 'https://experienceleague.adobe.com/X67IwQIWaOUNZECFjyXCAFsxEr3-FunVIhlRugKsWm8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c3941678-bb9e-4bea-bdba-ce89c7d01eba
    internal-label: Activity tools
subfeature_v2:
  - id: b39680ca-97f2-4fca-8fdd-bea7ed8010de
    internal-label: Form based Experience Composer
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '891'
ht-degree: 4%
---
# フォームベースの Experience Composer {#form-experience-composer}

>[!BEGINSHADEBOX]

**このページ：** [!DNL Adobe Target] **[!UICONTROL フォームベースのExperience Composer]**&#x200B;を使用して、アクティビティのエクスペリエンスとオファーを作成する方法を説明します。

>[!ENDSHADEBOX]

**[!UICONTROL フォームベースのExperience Composer]**&#x200B;は、アクティビティのエクスペリエンスとオファーを作成するための視覚的ではないインターフェイスです。 **[!UICONTROL Visual Experience Composer]** （VEC）が利用できない、または実用的ではない場合に&#x200B;**[!UICONTROL A/B テスト]**、**[!UICONTROL Experience Targeting]**、**[!UICONTROL Automated Personalization]**&#x200B;および&#x200B;**[!UICONTROL Recommendations]**&#x200B;のアクティビティに使用します。例えば、電子メール、キオスク、音声アシスタントでエクスペリエンスやオファーを配信します。

**[!UICONTROL Recommendations]** アクティビティには、エクスペリエンスが含まれていません。 基準とデザインを選択してください。 複数の基準またはデザインが選択されている場合、[!DNL Target]はエクスペリエンスを自動的に生成します。

## コンポーザーを開く

アクティビティ作成ダイアログボックスから開始して、**[!UICONTROL フォームベースのExperience Composer]**&#x200B;を開きます。

1. 「**[!UICONTROL アクティビティを作成]**」をクリックし、アクティビティタイプを選択します：**[!UICONTROL A/B テスト]**、**[!UICONTROL エクスペリエンスのターゲット設定]**、**[!UICONTROL Automated Personalization]**&#x200B;または&#x200B;**[!UICONTROL 推奨事項]**。

1. **[!UICONTROL アクティビティを作成]** ダイアログボックスで、**[!UICONTROL フォーム]**&#x200B;を選択します。

   ![](assets/form_1.png)

1. （条件付き） [!DNL Target Premium]のお客様の場合、「**[!UICONTROL Workspaceを選択]**」ドロップダウンリストから「[&#x200B; ワークスペース &#x200B;](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)」を選択します。

   **[!UICONTROL Workspaceを選択]** オプションは[[!DNL Target Premium]](/help/main/c-intro/intro.md#premium)機能であり、[!DNL Target Standard] ライセンスで表示されない可能性があります。

1. プロパティを選択します。

1. 「**[!UICONTROL 作成]**」をクリックします。

   コンポーザーが開きます。 この画面は&#x200B;**[!UICONTROL Recommendations]** アクティビティとは異なります。このアクティビティの種類にはエクスペリエンスがないからです。

## アクティビティの設定

各アクティビティには、名前、少なくとも1つの場所、およびそれに該当するオーディエンスが必要です。

1. **[!UICONTROL 名前変更]** アイコン （![名前変更アイコン &#x200B;](/help/main/assets/icons/MoreSmallListVert.svg)）をクリックし、**[!UICONTROL 名前変更]**&#x200B;をクリックし、アクティビティの名前を入力してから、**[!UICONTROL 保存]**&#x200B;をクリックします。

   {{activity-name-rules}}

1. **[!UICONTROL 場所を選択]** ドロップダウンから、使用可能な場所のリストから場所を選択します。

   リストされていない場所も入力できます。例えば、mboxがまだページ上で作成または表示されていない場合などです。 場所の名前を慎重に入力します。スペルや大文字とmbox呼び出しが異なる場合、アクティビティは配信されません。 手動で入力した場所は、そのアクティビティの場所のリストに保存されるので、**[!UICONTROL 場所を選択]** ドロップダウンリストから再度選択できます。

   >[!NOTE]
   >
   >手動で入力した場所は、アクティビティのコンテキストでのみ保存されます。 コンテンツ配信呼び出しが行われたときに作成されます。 その後、他のアクティビティ、オーディエンス、その他の場所のドロップダウンリストで使用できるようになります。

   ![](assets/form_2.png)

1. 「**[!UICONTROL オーディエンスの絞り込みを追加]**」をクリックし、1つ以上の「[&#x200B; オーディエンス &#x200B;](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522)」を選択してから、「**[!UICONTROL 完了]**」をクリックします。

   **[!UICONTROL フォームベースのExperience Composer]**&#x200B;では、すべてのオーディエンス機能が改良に置き換えられました。 既存のアクティビティの絞り込みが[&#x200B; アクティビティのみのオーディエンス &#x200B;](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483)に移行されました。

## 場所へのコンテンツの追加 {#add-content}

「**[!UICONTROL コンテンツ]**」セクションの詳細メニュー（![詳細メニューアイコン &#x200B;](/help/main/assets/icons/MoreSmallList.svg)）から、場所で配信するコンテンツのタイプを選択し、そのコンテンツを指定します。 使用可能なオプションは、アクティビティタイプによって異なります。

![](assets/form_3.png)

### 既存のコンテンツを選択

これらのオプションを使用して、[!DNL Target]に既に存在するコンテンツを配信します。

* **[!UICONTROL HTML オファーの変更]**：既存のHTML オファーを選択します。
* **[!UICONTROL JSON オファーの変更]**：既存のJSON オファーを選択します。
* **[!UICONTROL 画像オファーを変更]**: [!DNL Target] コンテンツライブラリに保存されている画像を選択します。 画像へのリンク（クリックスルー、宛先、ランディングページなど）を追加するには：

  1. 「**[!UICONTROL 画像オファーの変更]**」をクリックします。
  1. 画像を選択し、**[!UICONTROL リンクを編集]**&#x200B;をクリックします。
  1. URLを入力するか、サイトのページを選択し、**[!UICONTROL 更新]**&#x200B;をクリックします。

* **[!UICONTROL エクスペリエンスフラグメントの変更]**: エクスペリエンスフラグメントを選択します。 [&#x200B; エクスペリエンスフラグメント &#x200B;](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)を参照してください。
* **[!UICONTROL コンテンツフラグメントの変更]**: コンテンツフラグメントを選択します。 [&#x200B; コンテンツフラグメント &#x200B;](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md)を参照してください。
* **[!UICONTROL リダイレクトオファーの変更]**：既存のリダイレクトオファーを選択します。 [&#x200B; リダイレクトオファーの作成](/help/main/c-experiences/c-manage-content/offer-redirect.md)を参照してください。
* **[!UICONTROL リモートオファーの変更]**：既存のリモートオファーを選択します。 [&#x200B; リモートオファーの作成](/help/main/c-experiences/c-manage-content/about-remote-offers.md)を参照してください。

### 新しいコンテンツを作成

これらのオプションを使用して、場所の新しいコードオファーを作成します。

**HTML オファーを作成：**

1. **[!UICONTROL コンテンツ]** セクションの詳細メニュー（![詳細メニューアイコン &#x200B;](/help/main/assets/icons/MoreSmallList.svg)）から、「**[!UICONTROL HTML オファーを作成]**」をクリックします。
1. オファー名を入力します。
1. HTML コードを&#x200B;**[!UICONTROL コード]** ボックスに入力するか、貼り付けます。
1. 「**[!UICONTROL Save]**」をクリックします。

**JSON オファーを作成：**

1. **[!UICONTROL コンテンツ]** セクションの詳細メニュー（![詳細メニューアイコン &#x200B;](/help/main/assets/icons/MoreSmallList.svg)）から、**[!UICONTROL JSON オファーの作成]**&#x200B;をクリックします。

1. オファー名を入力します。

1. **[!UICONTROL コード]** ボックスにJSON コードを入力または貼り付けます。

1. 「**[!UICONTROL Save]**」をクリックします。

### レコメンデーションまたはオファー決定の追加

* **[!UICONTROL Recommendation]**&#x200B;を追加：**[!UICONTROL Recommendations]**&#x200B;のアクティビティで使用できます。 ページタイプを選択し、インターフェイスの手順に従います。 選択した基準カードには、これらの基準を編集するための直接リンクも含まれています。 [Recommendations アクティビティの作成](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)を参照してください。
* **[!UICONTROL オファー決定を追加]**: 3段階のガイド付きワークフローの&#x200B;**[!UICONTROL ターゲティング]** ページで、手動の&#x200B;**[!UICONTROL A/B テスト]**&#x200B;および&#x200B;**[!UICONTROL エクスペリエンス ターゲティング]** （XT）アクティビティでのみ使用できます。 [!DNL Adobe Journey Optimizer]で作成されたオファーをアクティビティに追加して、最適な動的オファーとエクスペリエンスをオファー決定機能で提供します。 [&#x200B; オファー決定の使用](/help/main/c-integrating-target-with-mac/ajo/offer-decision.md)を参照してください。

## アクティビティを完了

コンテンツを定義したら、必要に応じて場所を追加し、アクティビティワークフローを続行します。

1. （オプション、**[!UICONTROL A/B テスト]**、**[!UICONTROL Automated Personalization]**、**[!UICONTROL エクスペリエンスのターゲット設定]** アクティビティの場合）その他の場所にコンテンツを配信するには、**[!UICONTROL 場所を追加]**&#x200B;をクリックし、場所とコンテンツを設定します。

1. 「**[!UICONTROL 次へ]**」をクリックし、アクティビティタイプの残りの手順を完了します。

   * [A/B テストの作成](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * [エクスペリエンスのターゲット設定アクティビティの作成](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * [レコメンデーションアクティビティの作成](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)

## トレーニングビデオ：フォームベースのコンポーザー![&#x200B; チュートリアルバッジ &#x200B;](/help/main/assets/tutorial.png)

このビデオでは、次のトピックについて説明します。

* **[!UICONTROL フォームベースのExperience Composer]**&#x200B;でアクティビティを作成します。
* **[!UICONTROL Visual Experience Composer]**&#x200B;の代わりに&#x200B;**[!UICONTROL フォームベースのExperience Composer]**&#x200B;を使用するタイミングについて説明します。
* 絞り込みを使用して場所をターゲットにします。

>[!VIDEO](https://video.tv.adobe.com/v/3507881?captions=jpn)

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-form-experience-composer.md}}
