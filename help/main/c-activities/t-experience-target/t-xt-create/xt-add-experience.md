---
keywords: エクスペリエンスの作成;エクスペリエンス作成;優先度;オーディエンス;エクスペリエンス;Visual Experience Composer
description: '[!DNL Adobe Target] [!UICONTROL Visual Experience Composer] （VEC）を使用して、[!UICONTROL Experience Targeting] （XT）アクティビティでページ上のエクスペリエンスを作成および編集する方法について説明します。'
title: '[!UICONTROL &#x200B; エクスペリエンスのターゲット設定] アクティビティでエクスペリエンスを作成するにはどうすればよいですか？'
feature: Experience Targeting
role: User
level: Intermediate
exl-id: ec3fcd93-5557-4f69-8f9c-4d00569188ad
TQID: 'https://experienceleague.adobe.com/neRp-1hK4qnksT5dJA-A3HD-ShbbpuL2bjkB4He8qPQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '900'
ht-degree: 16%
---
# [!UICONTROL &#x200B; エクスペリエンスのターゲット設定] （XT）アクティビティでのエクスペリエンスの作成 {#xt-add-experience}

>[!BEGINSHADEBOX]

**このページ：** エクスペリエンスを作成し、エクスペリエンスのターゲティング アクティビティでオーディエンスにターゲティングする方法、エクスペリエンスを整理する方法、名前の変更、編集、複製、削除の方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target]の&#x200B;**[!UICONTROL Visual Experience Composer]** （VEC）は、**[!UICONTROL Experience Targeting]** （XT）アクティビティでページ上のエクスペリエンスを編集するためのビジュアルインターフェイスを提供します。

* [ターゲットを絞ったエクスペリエンスの構築](#create-experiences)
* [エクスペリエンスの並べ替え](#reorder-experiences)
* [エクスペリエンスの名前を変更、編集、複製、または削除](#manage-experiences)

## ターゲットを絞ったエクスペリエンスの構築 {#create-experiences}

[ エクスペリエンスのターゲット設定&#x200B;]&#x200B;**アクティビティ (/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md)を作成すると、3つの部分からなるガイド付きワークフロー（**&#x200B;[!UICONTROL &#x200B; エクスペリエンス &#x200B;]&#x200B;**）の手順1では、デフォルトの**&#x200B;[!UICONTROL &#x200B; エクスペリエンス A &#x200B;]&#x200B;**と**&#x200B;[!UICONTROL &#x200B;すべての訪問者&#x200B;]&#x200B;**オーディエンスが表示されます。**

![すべての訪問者オーディエンス](/help/main/c-activities/t-experience-target/t-xt-create/assets/all-visitors-new.png)

1. 変更する要素を選択し、必要な変更を加えます。 変更はすべて&#x200B;**[!UICONTROL エクスペリエンス A]**&#x200B;に適用されます。

   ページ上の要素にカーソルを合わせると、その要素がハイライト表示されます。 強調表示された要素は、Experience Composer を使用して変更できます。 エクスペリエンスを変更するために要素で実行可能なアクションのリストについては、[Visual Experience Composer のオプション](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)を参照してください。

   >[!NOTE]
   >
   >デフォルトでは、バナーの回転など JavaScript を含む要素については、VEC で変更できません。 JavaScriptを無効にして、VECを使用してこれらの要素を変更できます。

1. 追加のエクスペリエンスを作成するには、**[!UICONTROL 追加]** （![追加ボタン &#x200B;](/help/main/assets/icons/Add.svg)）をクリックします。

   「**[!UICONTROL オーディエンスを追加]**」ダイアログボックスが表示されます。 エクスペリエンスをオーディエンスにターゲットするには、エクスペリエンスを追加する前にオーディエンスを選択します。

   +++ オーディエンスの詳細

   オーディエンスライブラリには、[!DNL Target] の一部として事前にビルドされた一般的なオーディエンスを含め、以前に定義したオーディエンスが含まれています。 ライブラリからオーディエンスを選択するか、[新しいオーディエンスを作成](/help/main/c-target/c-audiences/create-audience.md)します。

   既存のオーディエンスを選択するだけでなく、複数のオーディエンスを組み合わせて、新しいオーディエンスを作成するのではなく、オンデマンドで組み合わせたオーディエンスを作成できます。 詳しくは、[複数のオーディエンスの結合](/help/main/c-target/combining-multiple-audiences.md)を参照してください。

   オーディエンスを作成する際に、場所を選択し、その場所のパラメーターを指定できます。 **[!UICONTROL カスタム]** （**[!UICONTROL オーディエンスを作成]** > **[!UICONTROL カスタム]**）で、場所を選択し、目的のパラメーターを指定します。

   オーディエンスリストを開くと、オーディエンスは自動的にバックグラウンドで読み込まれ、読み込まれたオーディエンスは10分以上前の状態になります。

   +++

1. エクスペリエンスでターゲットとする1つ以上のオーディエンスを選択し、「**[!UICONTROL オーディエンスを割り当て]**」をクリックします。

   **[!UICONTROL エクスペリエンス B]**&#x200B;が前の図に表示され、このエクスペリエンスは適切なオーディエンスを対象としています。

1. 手順1で説明したように、このエクスペリエンスに対して変更する要素を選択し、必要な変更を加えます。

1. 必要に応じて、前述の手順を繰り返して、追加のターゲット設定されたエクスペリエンスを作成します。

1. エクスペリエンスのデザインが完了したら、**[!UICONTROL 次へ]**&#x200B;をクリックします。

   アクティビティ図が表示されます。

   ![XT ターゲティングの図](/help/main/c-activities/t-experience-target/t-xt-create/assets/xt_diagram-refresh.png)

>[!NOTE]
>
>メインページ以外のソースから画像を配信できます（`akamai.net`でホストされ、`adobe.com`で配信された画像など）。 他の場所でホストされている画像は、フロー図に表示されているページのサムネールには表示されません。

## エクスペリエンスの並べ替え {#reorder-experiences}

**[!UICONTROL エクスペリエンスのターゲット設定]** アクティビティの作成または編集中に、オーディエンスとエクスペリエンスのペアをドラッグ&amp;ドロップして、目的の順序で並べ替えることができます。 訪問者は、上位のエクスペリエンスから順番に条件を満たしているかどうかが評価されます。 **[!UICONTROL エクスペリエンスのターゲット設定]**&#x200B;は、注文が重要であると仮定します。 訪問者が最初のオーディエンスとエクスペリエンスのペアに該当した場合、最初のエクスペリエンスが配信されます。

ペアを並べ替えるには、並べ替えアイコン（![並べ替えアイコン &#x200B;](/help/main/assets/icons/Reorder.svg)）をクリックして、右側に&#x200B;**[!UICONTROL エクスペリエンス]**&#x200B;列を表示し、必要に応じてエクスペリエンスを並べ替えます。

+++ 例：相互排他的でないオーディエンス

**[!UICONTROL エクスペリエンスのターゲット設定]** アクティビティの作成中に、注文が重要であることに気づいていなかったとします。 後でテストを行うと、エクスペリエンス BまたはCの対象とすべきと思われる訪問者が、エクスペリエンス Aの対象であることがわかります。この状況は、オーディエンスが相互に排他的ではなく、適切な順序ではないことが原因である可能性があります（例えば、エクスペリエンス A =米国、エクスペリエンス B = サンフランシスコ、エクスペリエンス C = カリフォルニアなど）。

このシナリオでは、米国のすべてのユーザーが、サンフランシスコまたはカリフォルニア州の他の場所にいる場合でも、エクスペリエンス Aの対象となります。 オーディエンスとエクスペリエンスのペアを、アクティビティ全体を再作成することなく、最も制限の厳しい順から最も制限の少ない順（サンフランシスコ/カリフォルニア/米国）に並べ替えることができます。

+++

**[!UICONTROL すべての訪問者]**&#x200B;のオーディエンスがある場合は、そのオーディエンスが図の最初のオーディエンスでないことを確認してください。 「**[!UICONTROL すべての訪問者]**」をターゲットにしたエクスペリエンスは、**[!UICONTROL エクスペリエンスのターゲット設定]** アクティビティの最後のエクスペリエンスとして使用して、他のエクスペリエンスに入っていない訪問者を「キャッチ」することができます。

## エクスペリエンスの名前を変更、編集、複製、または削除 {#manage-experiences}

**[!UICONTROL エクスペリエンスのターゲット設定]** アクティビティの図でエクスペリエンスをクリックすると、右側に&#x200B;**[!UICONTROL エクスペリエンス]**&#x200B;列が表示されます。

![名前の変更および編集オプション](/help/main/c-activities/t-experience-target/t-xt-create/assets/experience_edit-refresh.png)

必要に応じて、次のオプションから選択します。

* **[!UICONTROL 名前を変更]**: **[!UICONTROL 名前]** フィールドに目的の名前を入力します。
* **[!UICONTROL 編集]**：編集アイコン（![編集アイコン &#x200B;](/help/main/assets/icons/Edit.svg)）をクリックし、必要な変更を加えます。
* **[!UICONTROL 重複]**: **[!UICONTROL エクスペリエンスのターゲット設定]** アクティビティ内のエクスペリエンスをコピーして、エクスペリエンス全体を再作成しなくても、エクスペリエンスにマイナーな変更を加えることができます。 **[!UICONTROL 複製]** アイコン （![複製アイコン &#x200B;](/help/main/assets/icons/Duplicate.svg)）をクリックし、必要に応じてエクスペリエンスを編集します。
* **[!UICONTROL 削除]**: **[!UICONTROL 削除]** アイコン （![削除アイコン &#x200B;](/help/main/assets/icons/Delete.svg)）をクリックし、削除を確認します。

## トレーニングビデオ：Visual Experience Composerの使用

このビデオでは、**[!UICONTROL エクスペリエンスのターゲット設定]** （VEC）オプションの使用に関する情報を説明します。

* ページのコンテンツの変更
* ページのレイアウトの変更

>[!VIDEO](https://video.tv.adobe.com/v/17399)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-experience-target-t-xt-create-xt-add-experience.md}}
