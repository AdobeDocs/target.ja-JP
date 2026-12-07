---
keywords: オーディエンス、オーディエンスルール、オーディエンスの作成、オーディエンスの作成
description: カスタマイズしたオーディエンスを作成し、アクティビティで使用するために[!DNL Adobe Target] [!UICONTROL &#x200B; オーディエンス &#x200B;] ライブラリに保存する方法について説明します。
title: オーディエンスの構築方法を教えてください。
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 59057461-d958-4d38-9725-53aacbe1f7eb
TQID: https://experienceleague.adobe.com/-t5UqbGCl2EwCyScCq1B8X9bWxQQYWSd0e7RBoUoYQg
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '544'
ht-degree: 18%
---
# [!DNL Target]でオーディエンスを作成 {#create-audience}

>[!BEGINSHADEBOX]

**このページ：** オーディエンスルールの仕組みとオーディエンスの作成方法、または既存のオーディエンスをコピーして、**[!UICONTROL オーディエンス]** ライブラリに保存する方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target] **[!UICONTROL Audiences]** ライブラリに保存されたカスタマイズされたオーディエンスは、任意のアクティビティで再利用できます。 既存のオーディエンスをコピーして編集し、類似のオーディエンスを作成することもできます。また、複数のオーディエンスを[組み合わせ](/help/main/c-target/combining-multiple-audiences.md)できます。

## オーディエンスルールの仕組み {#audience-rules}

オーディエンスは、誰が [!DNL Target] アクティビティに含まれるか、または除外されるかを決定するルールによって定義されます。 オーディエンス定義には複数のルールを含めることができ、各ルールには複数のパラメーターを含めることができます。 複雑なオーディエンス定義では、ブール演算子ANDおよびORを使用してルールとパラメーターを組み合わせます。これにより、アクティビティの参加者としてカウントされるサイト訪問者を詳細に制御できます。

| 演算子 | 潜在的なオーディエンスメンバーは、次の場合に参加者として含まれます | 例 |
| --- | --- | --- |
| AND | 訪問者は&#x200B;*all*&#x200B;の定義済み条件を満たしています。 | OS ルールとブラウザールールを使用すると、定義されたブラウザーとOS *の両方を使用する訪問者のみがアクティビティに含まれます。* |
| OR | 訪問者は&#x200B;*any*&#x200B;の単一の定義済み条件を満たしています。 | ORによって複数のモバイルルールが接続されている場合、定義された条件の&#x200B;*any*&#x200B;を満たす訪問者がアクティビティに含まれます。 |

両方のブール演算子を混在させて複雑なルールを作成できますが、同じルールレベルの演算子は一致する必要があります。 ユーザーインターフェイスは自動的に適切な演算子を適用します。

例えば、次のルールは、[!DNL Windows] コンピューターで[!DNL Chrome] *または* [!DNL Firefox]のいずれかを使用する訪問者をターゲットにします。

![オーディエンスを作成](assets/audience_create.png)

>[!NOTE]
>
>すべての潜在的なオーディエンスメンバーを除外するルールを作成しないように注意してください。 例えば、[!DNL Chrome] *と* [!DNL Firefox]を同時に使用してページにアクセスすることはできません。

## オーディエンスの作成 {#create}

エクスペリエンスを表示するユーザーを1回定義し、**[!UICONTROL Audiences]** ライブラリの他のアクティビティでその定義を再利用するオーディエンスを作成します。

1. 上部のメニューバーで「**[!UICONTROL オーディエンス]**」をクリックします。

   ![audiences_list image](assets/audiences_list.png)

1. 「**[!UICONTROL オーディエンス]**」リストから、次のいずれかのオプションを選択します。

   * **新しいオーディエンスを作成：** 「**[!UICONTROL オーディエンスを作成]**」をクリックします。
   * **既存のオーディエンスをコピー：** オーディエンスをコピーするには、**[!UICONTROL 詳細アクション]** アイコン（![詳細アクション アイコン &#x200B;](/help/main/assets/icons/MoreSmallListVert.svg)）をクリックし、**[!UICONTROL 複製]**&#x200B;をクリックします。 コピーを編集して、類似オーディエンスを作成できます。

1. 一意でわかりやすいオーディエンス名と、オプションの説明を入力します。 オーディエンス名は次のルールに従う必要があります。

   | 規則 | 文字 |
   | --- | --- |
   | 名前はで始めることはできません | `=  +  -  !  @` |
   | 名前に次の文字シーケンスを含めることはできません | `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'` |

1. 左側の&#x200B;**[!UICONTROL 属性]** リストから目的の属性をオーディエンスビルダーペインにドラッグ&amp;ドロップします。

   ![属性をドラッグ&amp;ドロップ &#x200B;](assets/drag-attribute.png)

   各ルールタイプには、独自のパラメーターがあります。 詳しくは、「[&#x200B; オーディエンスのカテゴリ &#x200B;](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories)」を参照してください。

1. ルールパラメーターを定義します。

   例えば、次のオーディエンスは、[!DNL Macintosh] オペレーティングシステムを使用してユタ州からの訪問者をターゲットにしています。

   ![&#x200B; ユタ州/Macintosh オーディエンス &#x200B;](assets/adience-builder.png)

1. （オプション）目的の属性の追加と定義を続行します。

   別のコンテナを作成するには、**[!UICONTROL コンテナを追加]**&#x200B;をクリックするか、別の属性をオーディエンスビルダーペインにドラッグします。 次に、ドロップダウンリストで演算子（ANDまたはOR）を調整します。

1. 「**[!UICONTROL Done]**」をクリックします。

   処理遅延の数秒後に、新しく作成したオーディエンスがリストに表示されます。 オーディエンスがすぐに表示されない場合は、オーディエンスを検索するか、リストを更新します。

## トレーニングビデオ {#training-video}

+++ オーディエンスの作成

このビデオでは、オーディエンスの作成に関する情報を示します。

* オーディエンスの作成
* オーディエンスカテゴリの定義

>[!VIDEO](https://video.tv.adobe.com/v/3507771?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-create-audience.md}}
