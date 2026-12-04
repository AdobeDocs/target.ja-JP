---
keywords: コンテンツ;アセット;コンテンツの管理;オファー;アセットの管理;選択モードを入力;選択モード
description: コードと画像オファーを管理する方法については、[!DNL Adobe Target]の[!UICONTROL Offers] ライブラリを参照してください。
title: オファーの概要
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
TQID: 'https://experienceleague.adobe.com/A8ZLHW-FrWHGPJR7P-mhl2pO6SPoDc--LWpFEjtQzBY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 5%
---
# オファーの概要 {#manage-offers}

>[!BEGINSHADEBOX]

**このページ：** [!DNL Adobe Target]の&#x200B;**[!UICONTROL Offers]** ライブラリでコードと画像のオファーを管理する方法を説明します。オファーを参照、フィルター、検索し、すばやくアクションを実行します。

>[!ENDSHADEBOX]

**[!UICONTROL Offers]** ライブラリを表示するには、[!DNL Target] UIの上部にある「**[!UICONTROL Offers]**」タブをクリックします。

![オファーページ](assets/offers-page-new.png)

**[!UICONTROL Offers]** ライブラリには、[!DNL Target Standard/Premium]、[!DNL Target Classic]、[!DNL Adobe Experience Manager] （AEM）、[!DNL Adobe Mobile Services] （AMS）およびAPIを通じて設定されたオファーが含まれています。 [!DNL Target Classic] またはその他のソリューションで作成されたオファーは [!DNL Target Standard/Premium] で編集可能です。 [!DNL Adobe Target] APIまたは[!DNL Adobe Target] MCP サーバーを通じて作成されたオファーは、[!DNL Target] UIでも編集できます。

ライブラリには、スクリーンショットに番号が付けられた次の要素を含む、すべてのコードと画像オファーの概要が表示されます。

1. **左ナビゲーションパネル**: **[!UICONTROL コードオファー]**&#x200B;と&#x200B;**[!UICONTROL 画像オファー]**&#x200B;の表示を切り替えます。
1. **[!UICONTROL フォルダーを表示] / [!UICONTROL &#x200B; フォルダーを非表示]** アイコン （![&#x200B; フィルターを表示/フィルターを非表示アイコン &#x200B;](/help/main/assets/icons/RailLeft.svg)）：オファーフォルダー構造の表示を切り替えます。 詳しくは、[&#x200B; オファーフォルダーの作成](/help/main/c-experiences/c-manage-content/create-content-folder.md)を参照してください。
1. **[!UICONTROL フィルターを表示]** アイコン （![&#x200B; フィルターを表示](/help/main/assets/icons/Filter.svg)）: **[!UICONTROL 種類]**、**[!UICONTROL Source]**&#x200B;および&#x200B;**[!UICONTROL AEM種類]**&#x200B;のフィルターのオファー。 詳しくは、[&#x200B; オファーライブラリのフィルター](#filters)を参照してください。
1. **検索フィールド**: **[!UICONTROL 検索フィールド]**&#x200B;でオファーをすばやく見つけるか、ライブラリに表示されるオファーの数を減らします。 検索の対象は、**[!UICONTROL オファー名]**、**[!UICONTROL AEM パス]**、**[!UICONTROL AEM タグ]**&#x200B;です。 検索オプションはセッション永続的です。
1. **[!UICONTROL フォルダーを作成]**: コードオファー、画像オファーおよびその他のフォルダーを保持するフォルダーを作成し、サブフォルダー構造を構築します。 詳しくは、[&#x200B; オファーフォルダーの作成](/help/main/c-experiences/c-manage-content/create-content-folder.md)を参照してください。
1. **[!UICONTROL オファーを作成]**: オファーを作成します。 各オファータイプについて詳しくは、次を参照してください。

   * HTML オファー
   * [JSON オファー](/help/main/c-experiences/c-manage-content/create-json-offer.md)
   * [リダイレクトオファー](/help/main/c-experiences/c-manage-content/offer-redirect.md)
   * [リモートオファー](/help/main/c-experiences/c-manage-content/about-remote-offers.md)

1. **一括操作チェックボックス** （![一括操作アイコン &#x200B;](/help/main/assets/icons/Rectangle.svg)）：すべてのオファーまたは特定のオファーを選択して、一括操作を実行します。 使用可能なアクションは、権限とオファーステータスによって異なります。 詳しくは、[&#x200B; クイックアクションの実行](#quick-actions)を参照してください。
1. **[!UICONTROL 名前]**：各オファーの名前。 表ヘッダーをクリックして、リストをアルファベット順に昇順または降順で並べ替えます。 次の2つのアイコンが各名前の横に表示されます。

   * **[!UICONTROL クイック情報]** アイコン （![&#x200B; クイック情報アイコン &#x200B;](/help/main/assets/icons/InfoOutline.svg)）は、オファーに関する詳細情報をポップアップカードに表示します。
   * **[!UICONTROL 詳細アクション]** アイコン （![詳細アクション アイコン &#x200B;](/help/main/assets/icons/MoreSmallList.svg)）は、権限とオファーステータスに応じて、**[!UICONTROL 編集]**、**[!UICONTROL コピー]**、**[!UICONTROL 削除]**&#x200B;および&#x200B;**[!UICONTROL 移動]**&#x200B;のクイックアクションのメニューを開きます。

   詳しくは、[&#x200B; クイックアクションの実行](#quick-actions)を参照してください。

1. **[!UICONTROL タイプ]**: オファータイプ：**[!UICONTROL HTML オファー]**、[[!UICONTROL &#x200B; リダイレクトオファー]](/help/main/c-experiences/c-manage-content/offer-redirect.md)、[[!UICONTROL &#x200B; リモートオファー]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)および[[!UICONTROL JSON オファー]](/help/main/c-experiences/c-manage-content/create-json-offer.md)。
1. **[!UICONTROL Source]**: オファーが作成された場所：[!DNL Adobe Target]、[!DNL Adobe Target Classic]または[!DNL Adobe Experience Manager]。
1. **[!UICONTROL 最終更新日]**: オファーの最終変更日時、およびオファーを作成したユーザー。 表ヘッダーをクリックして、リストを日付ごとに昇順または降順で並べ替えます。

## オファーライブラリのフィルタリング {#filters}

**[!UICONTROL フィルターを表示]** アイコン（オファーページの![&#x200B; フィルターを表示](/help/main/assets/icons/Filter.svg)）は、次のカテゴリでオファーをフィルタリングします。

* **[!UICONTROL 種類]**: **[!UICONTROL HTML オファー]**、[[!UICONTROL &#x200B; リダイレクト オファー]](/help/main/c-experiences/c-manage-content/offer-redirect.md)、[[!UICONTROL &#x200B; リモートオファー]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)および[[!UICONTROL JSON オファー]](/help/main/c-experiences/c-manage-content/create-json-offer.md)。
* **[!UICONTROL Source]**: [!DNL Adobe Target]、[!DNL Adobe Target Classic]、[!DNL Adobe Experience Manager]。
* **AEM Type**: [&#x200B; コンテンツフラグメント &#x200B;](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md)と[&#x200B; エクスペリエンスフラグメント &#x200B;](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)。 フラグメントタイプについて詳しくは、[AEM エクスペリエンスフラグメントとコンテンツフラグメントの概要](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)を参照してください。

フィルターはセッション永続的です。

## クイックアクションの実行 {#quick-actions}

クイックアクションは、各オファーの横にあるアイコンから使用できます。

### クイック情報 {#section_6B059DD121434E6292CAB393507D010E}

オファー名の横にある&#x200B;**[!UICONTROL クイック情報]** アイコン （![&#x200B; クイック情報アイコン &#x200B;](/help/main/assets/icons/InfoOutline.svg)）は、オファーを開かずに、オファーの定義をポップアップカードに表示します。 カードには次の情報が表示され、使用可能なオプションはオファータイプ（**[!UICONTROL HTML Offer]**、[[!UICONTROL JSON Offer]](/help/main/c-experiences/c-manage-content/create-json-offer.md)、[[!UICONTROL Redirect Offer]](/help/main/c-experiences/c-manage-content/offer-redirect.md)または[[!UICONTROL Remote Offer]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)）によって異なります。

* **[!UICONTROL Name]**
* **[!UICONTROL オファーID]**
* **[!UICONTROL タイプ]**
* **[!UICONTROL 最終変更日]**

カードの&#x200B;**[!UICONTROL 詳細を表示]** リンクには、コードオファーの属性と、それを参照する&#x200B;**[!UICONTROL ライブアクティビティ]**&#x200B;と&#x200B;**[!UICONTROL 非アクティブアクティビティ]**&#x200B;を含むアクティビティが表示されます。 この情報は、オファーの編集時に他のアクティビティに影響を与えるのを防ぐのに役立ちます。 画像オファーには適用されません。

### その他のアクション

**[!UICONTROL コードオファー]**&#x200B;と&#x200B;**[!UICONTROL 画像オファー]**&#x200B;で使用できるアクションは、わずかに異なります。

#### [!UICONTROL &#x200B; コードオファー] オプション

オファー名の横にある&#x200B;**[!UICONTROL その他のアクション]** アイコン （![その他のアクション アイコン &#x200B;](/help/main/assets/icons/MoreSmallList.svg)）は、クイックアクションのメニューを開きます。 権限とオファーステータスに応じて、次のアクションを使用できます。

* **[!UICONTROL Edit]**
* **[!UICONTROL コピー]**
* **[!UICONTROL Delete]**
* **[!UICONTROL 移動]**: 1つ以上のアイテムをフォルダーに移動するには、アイテムの横にある&#x200B;**[!UICONTROL 移動]**&#x200B;をクリックし、フォルダーをクリックしてから&#x200B;**[!UICONTROL 移動]**&#x200B;をクリックします。

権限によって、表示されるオプションが決まります。 例えば、**[!UICONTROL Observer]**&#x200B;権限を持つユーザーには、**[!UICONTROL Copy]** オプションを使用する権限がありません。

オファーとフォルダーで使用できるタスクについて詳しくは、[&#x200B; ライブラリ内のコンテンツの操作](/help/main/c-experiences/c-manage-content/assets-working.md)を参照してください。

#### [!UICONTROL 画像オファー] オプション

**[!UICONTROL 画像オファー]** タブで、画像オファーまたはフォルダーにカーソルを合わせて、タスクのアイコンをクリックします。 以下のオプションがあります。

* **[!UICONTROL Select]**
* **[!UICONTROL ダウンロード]**
* **[!UICONTROL プロパティを表示]**
* **[!UICONTROL その他のアクション]**
* **[!UICONTROL Edit]**
* **[!UICONTROL 注釈]**
* **[!UICONTROL コピー]**

オファーとフォルダーで使用できるタスクについて詳しくは、[&#x200B; ライブラリ内のコンテンツの操作](/help/main/c-experiences/c-manage-content/assets-working.md)を参照してください。

>[!NOTE]
>
>画像オファーは、[&#x200B; エンタープライズユーザー権限](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) モデルの一部ではありません。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-manage-content.md}}
