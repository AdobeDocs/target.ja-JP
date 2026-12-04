---
keywords: 環境；トラブルシューティング；ベストプラクティス；ubox；リダイレクト；リダイレクト；ホワイトリスト；ブラックリスト；ヘルプブロックリストに加える
description: Adobe [!DNL Target]の環境を使用してサイトとプリプロダクション環境を整理し、管理とレポートの分離を容易にする方法について説明します。
title: 環境
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 820a116a-15f9-4ba0-94f3-8e35aa0f90da
TQID: 'https://experienceleague.adobe.com/ve3zhtylLWwRv890FaptsA9shmINkioM6-Yrq-nmmm0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '712'
ht-degree: 10%
---
# 環境 {#environments}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;環境の追加、名前変更、削除、レポート用のデフォルト環境の設定、環境によるRecommendations コレクションと除外のフィルタリング方法について説明します。

>[!ENDSHADEBOX]

サイトとプリプロダクション環境を整理し、管理とレポートの分離を容易にします。

ホストは、管理を容易にするために環境にバンドルされます。 例えば、数十のホストを2～3つの環境にグループ化できます。 プリセット環境は、**[!UICONTROL 実稼動]**、**[!UICONTROL ステージング]**、**[!UICONTROL 開発]**&#x200B;です。 新しい環境を追加したり、既存の環境の名前を変更したりできます。

1つの環境（デフォルトの環境）には、事前に&#x200B;**[!UICONTROL 実稼動環境]**&#x200B;という名前が付けられています。 このデフォルト環境は、名前を変更しても削除できません。 [!DNL Target]は、最終版の承認済みアクティビティとテストが提供される場所であることを前提としています。

新しいweb サイトまたはドメインから[!DNL Target]要求を受信すると、そのドメインは常に&#x200B;**[!UICONTROL 実稼動]**&#x200B;環境に表示されます。 **[!UICONTROL 実稼動]**&#x200B;環境の設定を変更できないため、不明または新しいサイトには、アクティブで準備が整っているコンテンツのみが表示されることが保証されます。 ホスト管理は、アクティビティがアクティブ化される前に、テスト、ステージング、開発環境における新しいアクティビティとコンテンツの品質を保証します。

{{permissions-update}}

環境を管理するには、**[!UICONTROL 管理]** > **[!UICONTROL 環境]**&#x200B;をクリックします。

## 環境の管理 {#manage-environments}

>[!NOTE]
>
>**[!UICONTROL 実稼動]**&#x200B;環境は削除できませんが、名前を変更できます。

プリセット **[!UICONTROL 実稼動]**、**[!UICONTROL ステージング]**、**[!UICONTROL 開発]**&#x200B;環境を超える新しい環境グループのホストにより、管理と分離レポートが容易になります。 また、環境が不要になった場合は、名前を変更したり削除したりすることもできます。

環境を追加するには：

1. **[!UICONTROL 環境]** リストから、**[!UICONTROL 環境を追加]**&#x200B;をクリックします。

   ![](assets/env_create_1.png)

1. 環境を説明する名前を指定します。

1. 目的の環境のアクティビティモード（「**[!UICONTROL アクティブなアクティビティ]**」または「**[!UICONTROL アクティブおよび非アクティブなアクティビティ]**」）を指定します。

   **[!UICONTROL アクティブなアクティビティと非アクティブなアクティビティ]**&#x200B;を指定すると、この環境のホストにも非アクティブなアクティビティが表示されます。

   ![](assets/env_create_2.png)

1. 「**[!UICONTROL Save]**」をクリックします。

1. 作成した&#x200B;**[!UICONTROL 環境]**&#x200B;を管理するには、**[!UICONTROL 編集]** アイコンをクリックします。

   ![](assets/env_create_3.png)

1. 不要になった環境を削除するには、**[!UICONTROL 削除]** アイコンをクリックします。

1. 「**[!UICONTROL 削除]**」をクリックして削除を確定します。

## レポート用のデフォルト環境の設定 {#default-environment}

すべてのアクティビティレポートのデフォルトとして1つの環境を選択できます。 **[!UICONTROL 実稼動]**&#x200B;がデフォルトの場合、すべての不明なホストが自動的にそこに追加され、それらのホストからのレポートデータがデフォルトのレポートビューに含まれます。 代わりに「クリーン」な環境を作成すると、コアサイトとドメインのみが含まれます。

レポート用のデフォルト環境を設定するには、**[!UICONTROL 環境]** リストで、スターのアイコンをクリックします。

![](assets/env_create_4.png)

>[!NOTE]
>
>[!DNL Recommendations] ユーザーは、ホストのホストグループを切り替える場合、行動データベースおよび製品データベースを再構築する必要があります。
>
>[&#x200B; デフォルト環境が [!DNL Adobe Experience Platform]  データストリーム &#x200B;](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=en#target){target=_blank}で指定されている場合、この設定は[!DNL Target]の設定を上書きします。

## [!BADGE Premium]{type=Positive url="/help/main/c-intro/intro.md#premium newtab=true" tooltip="Target Premium に含まれる機能を確認してください。"}の推奨事項：環境（ホストグループ）別にコレクションと除外をフィルタリング {#recs-environment}

{{premium-note}}

Recommendations コレクションおよび除外事項の内容は、選択した環境（ホストグループ）に対してプレビューできます。 環境を使用すると、様々な用途でカタログ内の使用可能な項目（例：**[!UICONTROL 開発]**&#x200B;および&#x200B;**[!UICONTROL 実稼動]**&#x200B;環境、異なるブランド、異なる地域）を分離できます。

デフォルトでは、カタログ検索、コレクションおよび除外のプレビュー結果は、デフォルトのホストグループに基づいています。 別のホストグループを選択して、**[!UICONTROL 環境]** フィルターを使用して結果をプレビューできます。 選択した環境を変更したら、**[!UICONTROL 検索]**&#x200B;をクリックして、返された結果を更新します。

デフォルトでは、新しく追加された項目は、項目の作成または更新時に環境IDが指定されていない限り、すべてのホストグループで使用できます。

>[!NOTE]
>
>配信される推奨事項は、リクエストで指定されたホストグループまたは環境IDによって異なります。

製品が表示されない場合は、正しいホストグループが使用されていることを確認します。 例えば、レコメンデーションがステージング環境を使用するように設定され、ホストグループがステージングに設定されている場合、製品を表示するためにステージング環境でコレクションを再作成する必要がある場合があります。 各環境でどの商品が利用できるかを確認するには、各環境でカタログ検索を利用します。

**[!UICONTROL 環境]** フィルターは、[!DNL Target] UIの次の場所から使用できます。

* カタログ検索（**[!UICONTROL おすすめ]** > **[!UICONTROL カタログ検索]**）
* コレクションを作成ダイアログボックス （**[!UICONTROL Recommendations]** > **[!UICONTROL Collections]** > **[!UICONTROL Create New]**）
* コレクションを更新ダイアログボックス （**[!UICONTROL Recommendations]** > **[!UICONTROL Collections]** > **[!UICONTROL Edit]**）
* 除外を作成ダイアログボックス （**[!UICONTROL Recommendations]** > **[!UICONTROL Exclusions]** > **[!UICONTROL 新規作成]**）
* 除外を更新ダイアログボックス （**[!UICONTROL Recommendations]** > **[!UICONTROL Exclusions]** > **[!UICONTROL Edit]**）

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-environments.md}}
