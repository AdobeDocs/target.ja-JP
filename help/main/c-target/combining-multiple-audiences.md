---
keywords: オーディエンス、オーディエンスルール、結合、オーディエンス、exclusion、除外の追加、exclude、結合オーディエンス、アドホックオーディエンス、アドホックオーディエンス
description: 複数のオーディエンス（Adobe Experience Cloud オーディエンスと[!DNL Target]人のオーディエンスを含む）を組み合わせて、特定のオーディエンスを作成する方法を説明します。
title: 複数のオーディエンスを組み合わせて新しいオーディエンスを作成できますか？
feature: Audiences
role: User
level: Intermediate
exl-id: 1d9bff9c-f63b-4e15-9809-71b046158b71
TQID: https://experienceleague.adobe.com/Y46Mlx-YgD1-N5U9tC4stYJeS0SfOpTJ87TAhTrSPQc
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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '927'
ht-degree: 11%
---
# 複数のオーディエンスの結合 {#combine-audiences}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;複数のオーディエンスを即座に組み合わせてアドホックオーディエンスを作成する方法と、アクティビティで組み合わせを開始する場所について説明します。

>[!ENDSHADEBOX]

複数のオーディエンス（[!DNL Adobe Experience Cloud]、[!DNL Adobe Experience Platform]および[!DNL Target]のオーディエンスを含む）を即座に組み合わせて、高度なオーディエンスを作成します。 除外ルールを作成し、オーディエンスをルールから除外することもできます。

>[!NOTE]
>
>[!DNL Adobe Experience Platform] ソースは、[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=ja){target=_blank}を使用しているすべての[!DNL Target]のお客様が利用できます。 [!DNL Adobe Experience Platform]から利用可能なオーディエンスは、そのまま使用することも、このページで説明しているように、既存のオーディエンスと組み合わせることもできます。
>
>詳しくは、[Adobe Experience Platformのオーディエンスの使用](/help/main/c-target/c-audiences/audiences.md#aep)を参照してください。

例えば、「新規訪問者」オーディエンスと「Chrome ユーザー」オーディエンスを組み合わせて、Chrome ブラウザーを使用して新規訪問者をターゲティングすることができます。 3つ目のオーディエンスを作成して&#x200B;**[!UICONTROL Audiences]** ライブラリに保存する代わりに、アクティビティの作成中または既存のアクティビティの編集中に、2つのオーディエンスを組み合わせることができます。

別の例として、すべてのロイヤルティ顧客は、ロイヤルティステータスの特定の[!DNL Audience Manager] オーディエンスを含め、現在のセッション中にロイヤルティプログラムにサインアップしたユーザーで構成される[!DNL Target] オーディエンスと組み合わせることで、ターゲットにすることができます。 これら2つのオーディエンスを組み合わせることは、3つ目の永続的なオーディエンスを作成するよりも簡単です。

AND演算子およびOR演算子を使用すると、最大20個のオーディエンスを組み合わせることができます。 組み合わせたオーディエンスは、[!DNL Target] UIの様々な場所で作成および使用できます。

## オーディエンスの組み合わせ {#combine}

**[!UICONTROL オーディエンスを追加]** ページのオーディエンスを組み合わせて、**[!UICONTROL オーディエンス]** ライブラリに保存されていないアドホックオーディエンスを作成します。 このページを開く場所については、[&#x200B; オーディエンスの追加ページを開く](#open-add-audience)を参照してください。

1. **[!UICONTROL オーディエンスを追加]** ページで、右上隅の&#x200B;**[!UICONTROL 複数のオーディエンスを組み合わせる]**&#x200B;をクリックします。

   ![ステップの結果](assets/combine_multiple_audiences2.png)

1. 結合する&#x200B;**[!UICONTROL オーディエンス]**&#x200B;をドラッグ&amp;ドロップします。

   ![ステップの結果](assets/combine_multiple_audiences1.png)

1. 結合されたオーディエンスにわかりやすい名前を指定し、**[!UICONTROL 完了]**&#x200B;をクリックします。

### セクションへのオーディエンスの追加 {#add-to-section}

ドラッグ&amp;ドロップ操作を使用して、既存のセクション内のオーディエンスをレベル 2のビルディングブロックとして追加できます。

例えば、前の例の組み合わせオーディエンスにSafari ユーザーを含めるには、次の例のように、「Safari ブラウザー」オーディエンスを検索して右側の「Firefox ブラウザー」ボックスにドラッグします。

![combine_multiple_audiences3画像](assets/combine_multiple_audiences3.png)

2つのブラウザタイプのオーディエンス間の演算子は「AND」です。 **[!UICONTROL And]** ドロップダウンリストを選択し、「OR」に変更して、FirefoxまたはSafariを使用して、新規訪問者の新しい結合オーディエンスを作成します。 すべての潜在的なオーディエンスメンバーを除外するルールを作成しないように注意してください。 例えば、Firefox と Safari を同時に使用してページに訪問することはできません。

>[!NOTE]
>
>演算子（ANDまたはOR）は、オーディエンスを結合した場合と同じままにする必要があります。 演算子は混在させることはできません。

### ルールに除外を追加する {#add-exclusion}

除外をルールに追加するには、**[!UICONTROL 除外]**&#x200B;をクリックします。

![combine_multiple_audiences3a image](assets/combine_multiple_audiences3a.png)

オーディエンスをドラッグ&amp;ドロップします。 例えば、新規訪問者から米国の訪問者を除外するには、「市場：米国」オーディエンスをボックスにドラッグします。

この結合オーディエンスには、SafariまたはFirefoxを使用してサイトにアクセスしたすべての新規訪問者（サンフランシスコの訪問者を除く）が含まれます。

### ルールからオーディエンスを除外 {#exclude-audience}

ルールからオーディエンスを除外するには、**[!UICONTROL 除外]** > **[!UICONTROL このオーディエンスを除外]**&#x200B;をクリックします。

例えば、統合されたオーディエンスには、Firefoxを使用している訪問者を除く、サイトへの新規訪問者をすべて含めることができます。 Firefoxを利用している訪問者を除外することは、複数のブラウザー（Safari、Chrome、Internet Explorer）を明示的に含みながらFirefoxを含まない複合的なオーディエンスを作成するよりも簡単かつ迅速です。

## 「[!UICONTROL &#x200B; オーディエンスを追加]」ページを開きます {#open-add-audience}

アクティビティ内の複数の場所から&#x200B;**[!UICONTROL オーディエンスを追加]** ページが開きます。 開封後、[&#x200B; オーディエンスを結合](#combine)で続行します。

### アクティビティの作成中 {#open-creating}

3段階のガイド付きワークフロー中に、アクティビティの&#x200B;**[!UICONTROL ターゲティング]** ページでアドホック結合オーディエンスを作成できます。

1. [&#x200B; アクティビティ &#x200B;](/help/main/c-activities/activities.md)の作成中、**[!UICONTROL ターゲティング]** ページで、3つの垂直省略記号をクリックし、**[!UICONTROL オーディエンスの置換]**&#x200B;をクリックします。

   ![ステップの結果](assets/edit_audience.png)

### 指標のターゲティングに使用します {#open-metric}

指標のターゲティングで使用するアクティビティの&#x200B;**[!UICONTROL 目標と設定]** ページで、アドホック結合オーディエンスを作成できます。 次の手順では、組み合わせたオーディエンスを使用して、コンバージョンに基づいたターゲティングを作成します。

1. [&#x200B; アクティビティ &#x200B;](/help/main/c-activities/activities.md)の編集または作成中に、**[!UICONTROL 目標と設定]** ページで、成功指標として&#x200B;**[!UICONTROL コンバージョン]**&#x200B;を選択し、アクションとして&#x200B;**[!UICONTROL Mboxを表示]**&#x200B;を選択します。

1. 目的の mbox を「**[!UICONTROL mbox を検索]**」フィールドで選択します。

   ![combine_multiple_audiences4画像](assets/combine_multiple_audiences4.png)

1. 歯車アイコンをクリックしてから、「**[!UICONTROL オーディエンスのターゲット設定を追加]**」をクリックします。

1. 「**[!UICONTROL オーディエンスを追加/ターゲティング条件]**」リンクをクリックして、**[!UICONTROL オーディエンスを追加]** ダイアログボックスを表示します。

   ![combine_multiple_audiences5の画像](assets/combine_multiple_audiences5.png)

### レポートで使用する {#open-reporting}

レポートで使用するアクティビティの&#x200B;**[!UICONTROL 目標と設定]** ページで、アドホック結合オーディエンスを作成できます。

1. [&#x200B; アクティビティ &#x200B;](/help/main/c-activities/activities.md)の編集または作成中に、**[!UICONTROL 目標と設定]** ページで、**[!UICONTROL オーディエンスを追加]** アイコンをクリックして、**[!UICONTROL オーディエンスを追加]** ページを表示します。

   ![combine_multiple_audiences6画像](assets/combine_multiple_audiences6.png)

### アクティビティの編集中 {#open-editing}

既存のアクティビティの編集中に、アドホック結合オーディエンスを作成できます。

1. 次のいずれかの方法で、編集用のアクティビティを開きます。

   * **[!UICONTROL アクティビティ]**&#x200B;ページで、目的のアクティビティの上にカーソルを移動し、**[!UICONTROL 編集]**&#x200B;アイコンをクリックします。
   * 目的のアクティビティをクリックして開き、「**[!UICONTROL アクティビティを編集]**」をクリックします。

1. **[!UICONTROL Configure]** > **[!UICONTROL Audiences]** > **[!UICONTROL Multiple Audiences]**&#x200B;をクリックします。

   ![設定／オーディエンス／複数のオーディエンス](assets/combine_multiple_audiences7.png)

1. アクティビティの現在のオーディエンスの横にあるその他のオプションアイコン（3つの垂直省略記号）をクリックし、「**[!UICONTROL オーディエンスを変更]**」をクリックします。

   ![オーディエンスを変更](assets/combine_multiple_audiences8.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-combining-multiple-audiences.md}}
