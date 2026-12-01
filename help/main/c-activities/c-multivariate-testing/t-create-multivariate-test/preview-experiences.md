---
keywords: 多変量；mvt；プレビュー；エクスペリエンス
description: '[!UICONTROL Visual Experience Composer] （VEC）を使用して、[!DNL Adobe Target]の[!UICONTROL 多変量テスト &#x200B;] （MVT）アクティビティで各エクスペリエンスをプレビューする方法について説明します。'
title: '[!UICONTROL 多変量テスト &#x200B;] （MVT）のエクスペリエンスをプレビューするにはどうすればよいですか？'
feature: Multivariate Tests
role: User
level: Intermediate
exl-id: 33c3ef24-eb58-437b-bae5-fdca25317c25
TQID: 'https://experienceleague.adobe.com/IswPThtgoGod4lcCbHWbsSp6-cTzhI6hi0CvTZ1al9A'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: b934e7cf-c07f-5a64-924b-3c9da8413e3d
    internal-label: Multivariate Tests
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '280'
ht-degree: 6%
---
# [!UICONTROL 多変量テストのエクスペリエンスをプレビュー] {#preview-mvt-experiences}

>[!BEGINSHADEBOX]

**このページ：** **[!UICONTROL Visual Experience Composer]**&#x200B;で&#x200B;**[!UICONTROL 多変量テスト]**&#x200B;の各エクスペリエンスをプレビューする方法と、エクスペリエンスを除外または含める方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target]の&#x200B;**[!UICONTROL 多変量テスト]** （MVT）は、ページ上の複数のエクスペリエンスを比較するので、各エクスペリエンスでページをプレビューすると便利です。 プレビューには、各エクスペリエンスのオファーの組み合わせが表示されます。これにより、テストが公開される前にエクスペリエンスを除外するかどうかを決定できます。

1. **[!UICONTROL Visual Experience Composer]** （VEC）で、**[!UICONTROL プレビュー]**&#x200B;をクリックし、**[!UICONTROL エクスペリエンスを表示]** アイコン（![&#x200B; エクスペリエンスを表示アイコン &#x200B;](/help/main/assets/icons/WebPages.svg)）をクリックして、左側のフレームにすべてのエクスペリエンスのリストを表示します。

   ![画像オファーメニューの変更](../assets/multivariate-5.png)

1. リスト内の特定のエクスペリエンスをクリックして、そのエクスペリエンスを表示します。

1. （オプション）エクスペリエンスを除外または含めるには、**[!UICONTROL コンテンツを管理]** アイコン（![&#x200B; コンテンツを管理アイコン &#x200B;](/help/main/assets/icons/Experience.svg)）をクリックして、**[!UICONTROL コンテンツを管理]** ダイアログボックスを表示します。

1. 矛盾するバリエーションを表示するエクスペリエンスや、デザイン的にバランスのとれていないエクスペリエンスなどを除外します。 次のいずれかの操作を行います。

   * 1つのエクスペリエンスを除外するには、エクスペリエンスの横にある&#x200B;**[!UICONTROL その他のアクション]** アイコン （![その他のアクション アイコン &#x200B;](/help/main/assets/icons/MoreSmallList.svg)）をクリックし、**[!UICONTROL 除外]**&#x200B;をクリックします。
   * 複数のエクスペリエンスを除外するには、エクスペリエンスのチェックボックスを選択し、**[!UICONTROL 除外]**&#x200B;をクリックします。
   * 除外された複数のエクスペリエンスを含めるには、エクスペリエンスのチェックボックスを選択し、**[!UICONTROL 含める]**&#x200B;をクリックします。

>[!NOTE]
>
>多変量テストを作成する場合、分析にオフラインレポートを使用する必要があるという警告を確認した場合、テストから10%以上のエクスペリエンスを除外できます。

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-multivariate-testing-t-create-multivariate-test-preview-experiences.md}}
