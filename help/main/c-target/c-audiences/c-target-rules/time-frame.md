---
keywords: time frame、start date、終了日、開始日/終了日、時間枠、ターゲットスケジュール、週間の分割、日分割、分割
description: 開始日と終了日を使用して、特定の時間枠でサイトにアクセスするユーザーをターゲットにする方法を説明します。
title: 特定の時間にサイトにアクセスした訪問者をターゲットにできますか？
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 814d545d-baee-4f8b-a2ed-ed68fceaeb7f
TQID: https://experienceleague.adobe.com/EilEXJtLuzmytW8OmhGbhOTfsVxx4WuTKfT6zgmFYdc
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
source-wordcount: '520'
ht-degree: 9%
---
# [!UICONTROL 時間枠] {#time-frame}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;特定の時間枠でサイトにアクセスする訪問者をターゲットにする方法と、週と日の分割で繰り返しパターンを設定する方法について説明します。

>[!ENDSHADEBOX]

オーディエンスビルダーの[!UICONTROL 時間枠] カテゴリは、特定の時間枠でサイトを訪問したターゲットユーザーに[!DNL Adobe Target]の開始日と終了日と時刻を追加します。 週と日の分割オプションは、オーディエンスのターゲティング用に繰り返しパターンを作成します。

## 時間枠のオーディエンスの作成 {#create}

オーディエンスを作成し、特定の期間、または特定の曜日や時間帯にのみコンテンツを表示します。

1. [!DNL Target] インターフェイスで、「**[!UICONTROL オーディエンス]**」 > 「**[!UICONTROL オーディエンスを作成]**」をクリックします。

1. オーディエンスに名前を付け、オプションの説明を追加します。

1. **[!UICONTROL 時間枠]**&#x200B;をオーディエンスビルダーペインにドラッグ&amp;ドロップします。

   ![target_timeframe_dialog image](assets/target_timeframe_dialog.png)

1. オーディエンスの&#x200B;**[!UICONTROL 開始]**&#x200B;と&#x200B;**[!UICONTROL 終了]**&#x200B;の日時を指定します。

   アクティビティのスケジュールに従ってターゲティングを開始するには、開始日を空のままにします。 終了日を空のままにして、アクティビティの終了日時までターゲティングを続行します。

   開始日と終了日の両方を空にすることもできます。 この機能により、アクティビティレベルで開始日と終了日を制御しながら、複数のアクティビティで同じオーディエンスを使用できます（オーディエンスのコピーを作成する必要はありません）。

   >[!NOTE]
   >
   >次の点に留意してください。
   >
   >* 開始日と終了日のタイムゾーンはGMT +/- NN:NNとして表示されます。ここで、NN:NNはGMTからのオフセットであり、訪問者のタイムゾーンではなくアカウントレベルのタイムゾーンを反映します。 例えば、カリフォルニア州のタイムゾーンはGMT -08:00と表示されます。
   >
   >* [!DNL Target]時間のオーディエンスは、夏時間（DST）の変更を考慮しません。 DSTの変更を考慮して、オーディエンスを手動で再保存する必要があります。

1. （条件付き）曜日や時間などの繰り返しパターンを設定するには、**[!UICONTROL 頻度を設定]**&#x200B;をクリックします。

   ![週と日付の分割](assets/week_and_day_parting.png)

   例えば、**[!UICONTROL 頻度]** オプションを使用して、コールセンターにスタッフが配置されている日と時間帯にのみ、訪問者に「今すぐチャット」オプションを表示できます。

   1 つ以上の曜日を選択して、開始および終了時間を設定します。 「**[!UICONTROL 頻度を追加]**」をクリックして、追加のパターンを指定します。

   >[!NOTE]
   >
   >**[!UICONTROL 週と日分割]**&#x200B;のタイムゾーンはGMT +/- NN:NNとして表示されます。ここで、NN:NNはGMTからのオフセットであり、訪問者のタイムゾーンではなくアカウントレベルのタイムゾーンを反映します。 例えば、カリフォルニア州の太平洋夏時間のタイムゾーンは、GMT -07:00と表示されます。

1. （オプション）オーディエンスの追加ルールを設定します。

   手順5を各ルールに対して繰り返すことができます。

1. 「**[!UICONTROL Done]**」をクリックします。

## 例 {#example}

[を組み合わせたアドホックオーディエンス機能](/help/main/c-target/combining-multiple-audiences.md#combine-audiences)を使用すると、ブラックフライデーまでの3日間、およびブラックフライデー以降の他のコンテンツで、特定のコンテンツを使用して低消費者をターゲットにすることができます。

## トレーニングビデオ {#training-video}

+++ オーディエンスの作成

このビデオでは、オーディエンスカテゴリの使用に関する情報を示します。

* オーディエンスの作成
* オーディエンスカテゴリの定義

>[!VIDEO](https://video.tv.adobe.com/v/3507771?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-time-frame.md}}
