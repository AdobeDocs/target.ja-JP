---
keywords: オーディエンス、オーディエンスルール、オーディエンスの作成、オーディエンスの作成、ターゲティングオーディエンス、レポートオーディエンス、レポートオーディエンス、セグメント、カスタムプロファイルパラメーター、オーディエンス定義、オーディエンスリスト
description: '[!DNL Adobe Target]でのオーディエンスの使用方法を説明します。'
title: オーディエンスリストはどのように使用すればよいですか？
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 7af7f101-f550-4fdc-bcd9-90e4107b0415
TQID: https://experienceleague.adobe.com/nILXQc8jdwte7CL1S0v7NDmyeh72N8yeI-gwBP2wz8g
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1022'
ht-degree: 10%
---
# オーディエンスリストの概要 {#get-started-audiences-list}

>[!BEGINSHADEBOX]

**このページ：** [!DNL Adobe Target]でのオーディエンスの仕組み、**[!UICONTROL オーディエンス]** リストの使用方法、オーディエンスの定義と使用方法について説明します。

>[!ENDSHADEBOX]

ターゲットを絞ったアクティビティでコンテンツとエクスペリエンスを見るユーザーは、[!DNL Adobe Target]のオーディエンスによって決まります。 オーディエンスは、ターゲット設定を利用できるあらゆる場所で使用されます。 アクティビティをターゲティングする場合は、次のオプションを使用できます。

* **[!UICONTROL Audiences]** リストから再利用可能なオーディエンスをSelectします。
* [&#x200B; アクティビティ固有のオーディエンス &#x200B;](/help/main/c-target/creating-activity-only-audience.md)を作成してターゲティングします。
* [複数のオーディエンスを組み合わせて](/help/main/c-target/combining-multiple-audiences.md#combine-audiences)し、高度なオーディエンスを作成します。

[!DNL Adobe Analytics]によって収集されたオーディエンスデータは、[!DNL Target]およびその他[!DNL Adobe Experience Cloud] アプリケーションでのリアルタイムのターゲティングとパーソナライゼーションにも使用できます。 詳しくは、[Experience Cloud Audiences](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=ja)を参照してください。

[!DNL Target]には2種類のオーディエンスがあります。

* **オーディエンスのターゲティング**：異なるタイプの訪問者に異なるコンテンツを配信します。
* **レポートオーディエンス**：テスト結果を分析できるように、異なるタイプの訪問者が同じコンテンツにどのように反応するかを決定します。

[!DNL Target]では、[!DNL Target]がレポートソースである場合にのみ、レポートオーディエンスを設定できます。 [Adobe Analyticsがレポートソース &#x200B;](/help/main/c-integrating-target-with-mac/a4t/a4t.md) （A4T）の場合、レポートオーディエンスは[!DNL Analytics]内で設定する必要があります。

カスタムプロファイルパラメーターと`user.` パラメーターもターゲットにできます。 オーディエンスを作成する際に、アクティビティのターゲティングに使用する属性をオーディエンスビルダーウィンドウにドラッグします。 目的の属性が表示されない場合、その属性はmboxによって実行されていません。 他のカスタム mbox パラメーターは、**[!UICONTROL カスタムパラメーター]**&#x200B;ドロップダウンリストに表示されます。

## オーディエンスリストの使用 {#use-list}

**[!UICONTROL オーディエンス]**&#x200B;のリストにアクセスするには、上部のメニューバーの&#x200B;**[!UICONTROL オーディエンス]**&#x200B;をクリックします。

![[!UICONTROL &#x200B; オーディエンス &#x200B;] リスト &#x200B;](assets/audiences_list.png)

**[!UICONTROL オーディエンス]**&#x200B;のリストには、アクティビティで使用できるオーディエンスが含まれています。 オーディエンスの作成、編集、複製、コピー、結合に使用できます。 [!DNL Adobe Target] APIまたは[[!DNL Adobe Target] MCP サーバー](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md)で作成されたオーディエンスを含め、あらゆるオーディエンスを編集できます。 このリストには、オーディエンスが作成されたソースも表示されます。

* [!DNL Adobe Target]
* [!DNL Adobe Target] API
* [!DNL Adobe Target] MCP サーバー
* [!DNL Adobe Target Classic]
* [!DNL Experience Cloud]
* [!DNL Adobe Experience Platform]

  >[!NOTE]
  >
  >[!DNL Adobe Experience Platform] ソースは、[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=ja){target=_blank}を使用しているすべての[!DNL Target]のお客様が利用できます。 [!DNL Adobe Experience Platform]から利用可能なオーディエンスは、そのまま使用することも、既存のオーディエンスと[組み合わせることもできます](/help/main/c-target/combining-multiple-audiences.md)。
  >
  >AEP/RTCDP （[!DNL Real-time Customer Data Platform]）で[!DNL Target] **[!UICONTROL 宛先]** カードを設定するには、ユーザーが[!DNL Target]で&#x200B;**[!UICONTROL 承認者]**&#x200B;以上のステータスを持っている必要があります。
  >
  >詳しくは、[Adobe Experience Platformのオーディエンスの使用](#aep)を参照してください。

**[!UICONTROL 新規訪問者]**&#x200B;や&#x200B;**[!UICONTROL 再訪問者]**&#x200B;などの定義済みオーディエンスの名前を変更することはできません。

[!DNL Experience Cloud]または[!DNL Adobe Experience Platform]で最初に作成されたオーディエンスを操作する場合、[!DNL Experience Cloud]または[!DNL Adobe Experience Platform]で削除されたオーディエンスをアクティビティが参照している場合、[!DNL Target]はアラートを表示します。

* 警告アイコンが&#x200B;**[!UICONTROL Audience]** リストとオーディエンスピッカーの両方に表示されます。 [!DNL Target] UIのツールヒントは、[!DNL Experience Cloud]または[!DNL Adobe Experience Platform]でオーディエンスが削除されたことを示しています。
* 削除されたオーディエンスと複数のオーディエンスを組み合わせようとした場合、または削除されたオーディエンスを参照するアクティビティを保存しようとすると、警告メッセージが表示されます。

## リスト内のオーディエンスの検索 {#find}

次のオプションを使用して、**[!UICONTROL オーディエンス]** リスト内のオーディエンスを検索します。

* **フィルター：** 「**[!UICONTROL フィルター]**」ボタンを使用して、ソース：[!DNL Adobe Target]、[!DNL Adobe Target Classic]、[!DNL Experience Cloud]および[!DNL Adobe Experience Platform]でリストをフィルタリングします。

  [!UICONTROL &#x200B; オーディエンス &#x200B;] リスト ![&#128279;](assets/filters.png)の フィルターオプション

* **検索：** 「**[!UICONTROL オーディエンスを検索]**」ボックスを使用して、リストを検索します。 オーディエンス名の任意の部分を検索するか、特定の文字列を引用符で囲みます。
* **並べ替え：**&#x200B;列ヘッダーをクリックして、オーディエンス名でリストを並べ替えるか、最後に変更された日付でリストを並べ替え、昇順または降順を選択します。

## オーディエンスリストからの同僚の使用 {#coworker}

組織が[!DNL Coworker]へのアクセス権を持っている場合、**[!UICONTROL オーディエンス]**&#x200B;のリストには、[!DNL Target]で作成された各オーディエンスの横に&#x200B;**[!UICONTROL 同僚に質問]** メニューが表示されます。 このメニューは、読み込まれたオーディエンス、アクティビティのみのオーディエンス、またはアクティビティのオーディエンスピッカーには使用できません。

オーディエンスリストの![同僚メニュー](assets/audience_coworker.png){zoomable="yes"}

次のいずれかの項目を選択して、そのオーディエンスに関する質問を含む[!DNL Coworker]を開きます。

* **[!UICONTROL このオーディエンスのルールを説明]**: [!DNL Coworker]にオーディエンスのルールを平易な言葉で説明してもらいます。
* **[!UICONTROL 改善されたコピーを作成]**：選択したコピーに基づいて新しいオーディエンスを[!DNL Coworker]が作成し、修正案が表示されます。 この項目は、オーディエンスを編集および複製できる場合にのみ使用できます。
* **[!UICONTROL 重複するオーディエンスまたは重複するオーディエンスを見つける]**: [!DNL Coworker]がライブラリ内の他のオーディエンスとオーディエンスのルールを比較し、結合、保持、削除するかどうかを推奨します。
* **[!UICONTROL このオーディエンスが使用されている場所を確認する]**: [!DNL Coworker]にオーディエンスを使用するアクティビティを一覧表示し、オーディエンスへの変更が影響を与えるライブアクティビティにフラグを付けます。
* **[!UICONTROL このオーディエンスについて同僚に質問]**：オーディエンスをコンテキストとして[!DNL Coworker]を開き、独自の質問を行います。

詳しくは、「[Adobe Targetの共同作業スキル &#x200B;](/help/main/c-intro/coworker-skills.md)」を参照してください。

## オーディエンス定義の表示 {#section_11B9C4A777E14D36BA1E925021945780}

オーディエンス定義の詳細は、オーディエンスを開かずに、[!DNL Target] UIのさまざまな場所のポップアップカードで表示できます。 この機能は、[!DNL Target Standard/Premium]で作成されたオーディエンスと、[!DNL Target Classic]からインポートされたオーディエンス、またはAPIで作成されたオーディエンスに適用されます。

例えば、次のオーディエンス定義カードにアクセスするには、目的のオーディエンスの&#x200B;**[!UICONTROL 詳細を表示]** アイコンをクリックします。

![アクティビティ／オーディエンス定義](assets/audience_definition_list.png)

次のオーディエンス定義カードにアクセスするには、アクティビティの&#x200B;**[!UICONTROL 概要]** ページの&#x200B;**[!UICONTROL 詳細を表示]** アイコンをクリックします。

![アクティビティ／オーディエンス定義](assets/view-details-activity-overview.png)

オーディエンス定義カードには、オーディエンスのタイプ、ソース、属性が表示されます。 「**[!UICONTROL 詳細を表示]**」をクリックして、そのオーディエンスを参照する他のアクティビティ（該当する場合）を表示します。 アクティビティの&#x200B;**[!UICONTROL 概要]** ページで、代わりに&#x200B;**[!UICONTROL オーディエンス使用状況]**&#x200B;をクリックします。

オーディエンスの使用状況に関する情報は、オーディエンスの編集中に他のアクティビティに誤って影響を与えるのを防ぐのに役立ちます。 情報には、**[!UICONTROL ライブアクティビティ]**、**[!UICONTROL 非アクティブアクティビティ]**、**[!UICONTROL アーカイブ済みアクティビティ]**&#x200B;および&#x200B;**[!UICONTROL アクティビティの同期]**&#x200B;が含まれます。 この機能は、すべてのオーディエンス（ライブラリオーディエンスおよび[&#x200B; アクティビティ専用オーディエンス &#x200B;](/help/main/c-target/creating-activity-only-audience.md#activity-only-audience)）で使用できます。

オーディエンスが[別のオーディエンス &#x200B;](/help/main/c-target/combining-multiple-audiences.md)と結合され、結合されたオーディエンスを使用してアクティビティを作成する場合、両方のオーディエンスの使用情報には、新しく作成されたアクティビティが一覧表示されます。

<!--
The following audience definition card is for an audience imported from the Adobe Experience Cloud. In this instance, the audience was imported from Adobe Audience Manager (AAM).

![Usage tab on Audience Definition card](assets/audience_definition_mc.png)

The following details are available for these imported audience types:

| Audience Type | Details |
|--- |--- |
|Mobile audience|Marketing Name, Vendor, and Model.<br>The `matches | does not match` operator displays instead of `equals | does not equal`<br>![Imported Mobile Audience](/help/main/c-target/c-audiences/assets/imported_mobile_audience.png).|
|Visitor-behavior audience|**user.categoryAffinity:** `categoryAffinity` with `FAVORITE` parameter.<br>![Imported Category Affinity](/help/main/c-target/c-audiences/assets/imported_category_affinity.png)<br>**Monitoring:** Monitoring service equals true.<br>**No Monitoring Service:** Monitoring service equals false.<br>![Imported Monitoring](/help/main/c-target/c-audiences/assets/imported_monitoring.png)|
|Audiences using the NOT operator|**Single Rule:** Target displays the audience in the format `[All Visitor AND [NOT [rule]`. Single NOT rule displays with AND with `AllVisitor` audience.<br>![Imported Not Audience](/help/main/c-target/c-audiences/assets/imported_not_audience.png)|

Keep the following points in mind as you work with imported audiences:

* Expression target audiences are no longer supported in Target Standard/Premium. 
* Target Standard/Premium does not support some deprecated audiences or has improved operators for ease of use. Because of this, the definition of an imported audience, although working as per definition, does not mean that same is now available for creation in the Standard/Premium interface. For example, Social Audiences are visible with their rules but Target Standard/Premium does not allow social audiences to be created.
-->

## [!DNL Adobe Experience Platform] のオーディエンスの使用 {#aep}

[!DNL Adobe Experience Platform]で作成されたオーディエンスは、よりインパクトのあるパーソナライゼーションにつながる、より豊富な顧客データを提供します。 詳しくは、[からオーディエンスを使用 [!DNL Adobe Experience Platform]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#aep)を参照してください。

## トレーニングビデオ {#training-video}

+++ オーディエンスの使用

このビデオでは、オーディエンスの使用に関する情報を示します。

* 用語「オーディエンス」の説明
* 最適化のためにオーディエンスを使用する 2 つの方法の説明
* オーディエンスリストでのオーディエンスの検索
* アクティビティのオーディエンスへのターゲット設定
* アクティビティの受動的なレポート用でのオーディエンスの使用

>[!VIDEO](https://video.tv.adobe.com/v/29956?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-audiences.md}}
