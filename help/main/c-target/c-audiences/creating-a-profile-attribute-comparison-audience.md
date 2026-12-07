---
keywords: オーディエンス、傾向、profile属性、比較、比較、オーディエンスの作成、オーディエンスの作成
description: 2つのプロファイル属性を比較するオーディエンスを定義する方法を説明します。
title: オーディエンスで使用する2つのプロファイル属性を比較できますか？
feature: Audiences
role: User
level: Intermediate
exl-id: 033e90f1-5a05-4fce-a520-68826860a908
TQID: https://experienceleague.adobe.com/ri17ME4xHa-HoBjcwOg4fnG7QwIoy2r9Pa3-tB-ECJ8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '447'
ht-degree: 25%
---
# プロファイル属性比較オーディエンスの作成 {#profile-attribute-comparison-audience}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、2つのプロファイル属性の値を動的に比較するオーディエンスを定義する方法を説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target]でオーディエンスを定義して、[&#x200B; オーディエンスライブラリ &#x200B;](/help/main/c-target/c-audiences/audiences.md)または[&#x200B; アクティビティのみのオーディエンス &#x200B;](/help/main/c-target/creating-activity-only-audience.md)の2つのプロファイル属性を比較します。 次のような演算子を使用すると、2つの異なるプロファイル属性の値を動的に比較できます。

>[!NOTE]
>
>この機能は、[**[!UICONTROL 訪問者プロファイル &#x200B;]**](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md#visitor-profile) カテゴリでのみ使用できます。

## プロファイル属性の比較を使用する場合 {#when-to-use}

オーディエンスのルールの1つが&#x200B;**[!UICONTROL 訪問者プロファイル]** カテゴリを使用している場合、ルールは訪問者プロファイル属性の特定の値に基づくことも、その属性の値を別の訪問者プロファイル属性と比較することもできます。

例えば、ある家具メーカーが2つの顧客傾向スコアを[!DNL Target]にアップロードしました。

* 次の 90 日間にダイニングルーム用の家具を購入する可能性
* 次の 90 日間にリビング用の家具を購入する可能性

オーディエンスは、リビングルームの家具を購入する傾向よりも大きいダイニングルームの家具を購入する傾向として定義できます。 次に、[!DNL Target]は、特定の訪問者のダイニング ルームとリビング ルームの傾向スコアを動的に比較して、その訪問者がこのオーディエンスに適格かどうかを判断します。

詳しくは、[Targetにデータを取り込む方法](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=ja){target=_blank}を参照してください。

## プロファイル属性比較オーディエンスの作成 {#create}

オーディエンスを作成して、訪問者プロファイルの2つの属性を動的に比較し、訪問者が自分の値の相互の関連性に基づいて選定されるようにします。

1. 「**[!UICONTROL オーディエンス]**」 > 「**[!UICONTROL オーディエンスを作成]**」をクリックします。
1. オーディエンスに名前を付け、オプションの説明を追加します。
1. **[!UICONTROL 訪問者プロファイル]**&#x200B;をオーディエンスビルダーペインにドラッグ&amp;ドロップします。
1. **[!UICONTROL 訪問者プロファイル]** ドロップダウンリストから、属性を選択します。

   ![傾向スコア 1](assets/propensity_score_1.png)

1. 評価者を選択します。

   ![傾向スコア 2](assets/propensity_score_2.png)

1. **[!UICONTROL Choose Comparison Type]** ドロップダウンリストから、**[!UICONTROL Attribute]** を選択します。

   「静的値」比較タイプは、訪問者プロファイル属性を特定の値と比較します。

   ![傾向スコア 3](assets/propensity_score_3.png)

   >[!NOTE]
   >
   >デフォルトの訪問者プロファイルカテゴリ（新規訪問者や再訪問者など）では、静的値オプションのみがサポートされます。 動的比較オプションは、デフォルトカテゴリーでは使用できません。 動的比較オプションを使用できない他の例としては、「セッションの最初のページ」、「他のテストに存在しない」、「セッションの最初のページ以外」、「カテゴリー親和性」があります。

1. 初期属性と比較する追加属性を選択します。

   ![propensity_score_4 image](assets/propensity_score_4.png)

1. 「**[!UICONTROL Done]**」をクリックします。

## トレーニングビデオ {#training-video}

+++ プロファイル属性の比較

詳しくは、次のビデオと、この機能を使用できるシナリオを参照してください。

>[!VIDEO](https://video.tv.adobe.com/v/328272?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-creating-a-profile-attribute-comparison-audience.md}}
