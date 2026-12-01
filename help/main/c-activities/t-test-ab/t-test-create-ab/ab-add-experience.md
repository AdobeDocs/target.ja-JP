---
keywords: ターゲティング;エクスペリエンス;エクスペリエンスの追加;エクスペリエンス追加
description: '[!UICONTROL Visual Experience Composer] （VEC）を使用して、アクティビティにエクスペリエンスを追加します。'
title: A/B アクティビティにエクスペリエンスを追加するにはどうすればよいですか？
feature: A/B Tests
role: User
level: Beginner, Intermediate
exl-id: c0f1b5a7-07b0-46c2-97f3-95dcc0fcbe3d
TQID: 'https://experienceleague.adobe.com/7qEiUXkfMbPmtB2eMio0LztOYM3naHxG-WRQZOyMmlU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ab2570eb-4844-49aa-8334-e91a345525e5
    internal-label: A/B Tests
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '472'
ht-degree: 25%
---
# エクスペリエンスの追加 {#ab-add-experience}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、A/B アクティビティでエクスペリエンスを追加およびデザインする方法と、名前の変更、リダイレクト、複製、または削除する方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** （VEC）は、ページ上のエクスペリエンスを追加および編集するための視覚的なインターフェイスを提供します。 エクスペリエンスについて詳しくは、[エクスペリエンス](/help/main/c-experiences/experiences.md)を参照してください。

## エクスペリエンスの追加とデザイン {#add-experience}

エクスペリエンスを追加し、そのエクスペリエンスのページを変更するには：

1. VECの&#x200B;**[!UICONTROL エクスペリエンス]** ページで、**[!UICONTROL エクスペリエンス]** ペインの上部にある&#x200B;**[!UICONTROL 追加]** アイコン （![追加アイコン &#x200B;](/help/main/assets/icons/Add.svg)）をクリックします。

   新しいアクティビティを作成すると、VECは左側にエクスペリエンス Aとエクスペリエンス Bの2つのタブを表示します。エクスペリエンス Aはコントロール エクスペリエンスです。 テストには複数のエクスペリエンスを追加できます。

1. 変更する要素を選択し、必要な変更を加えます。

   ページ上の要素にカーソルを合わせると、その要素がハイライト表示されます。 強調表示された要素は、Experience Composer を使用して変更できます。 [!DNL Target Classic] （旧称[!DNL Test&Target]）を使用してページ上で[!DNL Target] リクエストを作成した場合、その[!DNL Target] リクエストはリクエスト名を示す要素として表示され、他の要素と同様に変更できます。

   エクスペリエンスを変更するために表示されるページの要素で実行可能なアクションのリストについては、[Visual Experience Composer のオプション](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)を参照してください。

1. エクスペリエンスのデザインが完了したら、**[!UICONTROL 次へ]**&#x200B;をクリックします。

>[!NOTE]
>
>メインページ以外のソースから画像を提供する場合（例えば、`akamai.net` 上でホストされている画像を `example.com` で提供する場合）、フロー図内のページのサムネールには画像が表示されません。

## エクスペリエンス名の変更 {#rename-experience}

エクスペリエンスに新しい名前を付けるには：

1. エクスペリエンスの横にある「**[!UICONTROL エクスペリエンス名を変更]**」アイコン（![&#x200B; アイコン名を変更](/help/main/assets/icons/Rename.svg)）をクリックします。

1. 新しい名前を指定し、**[!UICONTROL 保存]**&#x200B;をクリックします。

エクスペリエンスに名前を付けたり、名前を変更したりする場合、次の文字は使用できません。

| 文字 | 説明 |
|--- |--- |
| `/` | フォワードスラッシュ |
| `?` | 疑問符 |
| `#` | 番号記号 |
| `:` | コロン |
| `=` | イコール |
| `+` | プラス |
| `-` | マイナス |
| `@` | アットマーク |

## エクスペリエンスをURLにリダイレクトする {#redirect-to-url}

エクスペリエンスの訪問者を別のURLに送信するには、[URLへのリダイレクト &#x200B;](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md)も参照してください。

1. **[!UICONTROL エクスペリエンス]** ペインで、エクスペリエンスの横にある&#x200B;**[!UICONTROL 詳細]** アイコン （![詳細アイコン &#x200B;](/help/main/assets/icons/MoreSmall.svg)）をクリックし、**[!UICONTROL URLにリダイレクト]**&#x200B;をクリックします。

1. エクスペリエンスをリダイレクトするURLを指定します。

1. （条件付き）現在のクエリパラメーターを含める&#x200B;**[!UICONTROL チェックボックスを選択します。]**

1. 「**[!UICONTROL Save]**」をクリックします。

## エクスペリエンスの複製 {#duplicate-experience}

A/B テストでエクスペリエンスをコピーして、エクスペリエンスを再作成することなく、エクスペリエンスに微調整を加えることができます。 **[!UICONTROL エクスペリエンス]** ペインで、エクスペリエンスの横にある&#x200B;**[!UICONTROL 詳細]** アイコン （![詳細アイコン &#x200B;](/help/main/assets/icons/MoreSmall.svg)）をクリックし、**[!UICONTROL 複製]**&#x200B;をクリックします。

## エクスペリエンスを削除する {#delete-experience}

**[!UICONTROL エクスペリエンス]** ペインで、エクスペリエンスの横にある&#x200B;**[!UICONTROL 詳細]** アイコン （![詳細アイコン &#x200B;](/help/main/assets/icons/MoreSmall.svg)）をクリックし、**[!UICONTROL 削除]**&#x200B;をクリックしてから、**[!UICONTROL 削除]**&#x200B;をクリックしてアクションを確認します。

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-t-test-create-ab-ab-add-experience.md}}
