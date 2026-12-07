---
keywords: 訪問者プロファイル;Target 訪問者プロファイル
description: '[!DNL Adobe Target]でオーディエンスを作成して、新規訪問者や再訪問者、カテゴリー親和性など、特定のプロファイルパラメーターを満たす訪問者をターゲットにする方法を説明します。'
title: 訪問者プロファイル
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: aca45b80-660d-4b8e-a0d7-84627b8fd77b
TQID: https://experienceleague.adobe.com/lGNJLzHHa7aBUY3ZzJUU-9I8aPNsZgye1zmnN2mGHc4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '285'
ht-degree: 16%
---
# 訪問者プロファイル {#visitor-profile}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;特定のプロファイル パラメーターを満たす訪問者をターゲットとするオーディエンスを作成する方法を説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target]のオーディエンスビルダーの[!UICONTROL 訪問者プロファイル &#x200B;] カテゴリは、新規訪問者や再訪問者、カテゴリ親和性など、特定のプロファイルパラメーターを満たす訪問者をターゲットにします。 訪問者プロファイルのパラメーターは mbox（プロファイル）を介して渡されます。

1. [!DNL Target] インターフェイスで、「**[!UICONTROL オーディエンス]**」 > 「**[!UICONTROL オーディエンスを作成]**」をクリックします。

1. オーディエンスに名前を付け、オプションの説明を追加します。

1. **[!UICONTROL 訪問者プロファイル]**&#x200B;をオーディエンスビルダーペインにドラッグ&amp;ドロップします。

   オーディエンスビルダーの![訪問者プロファイルカテゴリ &#x200B;](assets/target_visitor_profile.png)

1. 「**[!UICONTROL Select]**」をクリックし、次のいずれかのオプションを選択します。 新規またはリピーターをターゲットにすることも、すべてのユーザーを含めることもできます。

   * **[!UICONTROL 新しい訪問者]**
   * **[!UICONTROL 再訪問者]**
   * **[!UICONTROL その他のテスト中]**
   * **[!UICONTROL 他のテストにはありません]**
   * **[!UICONTROL セッションの最初のページ]**
   * **[!UICONTROL セッションの最初のページではありません]**
   * **[!UICONTROL カテゴリーの親和性]**

   訪問者プロファイルは、新しい `mboxPC` によって mbox 呼び出しごとにローカルエッジのメモリ内に作成されます。 非アクティブ状態が30分間続くと、プロファイルは[!DNL Target] データベースに保存され、他のエッジからアクセスできるようになります。

   サイト訪問者がセッション中にログインして`3rdpartyId`を取得すると、`3rdPartyId`に関連付けられたすべての以前に読み込まれたプロファイル属性がすぐに使用できるようになります。

   カスタムプロファイルパラメーターと`user.` パラメーターもターゲットにできます。 アクティビティのターゲティングに使用するパラメーターを選択します。 目的のパラメーターが表示されない場合、パラメーターはmboxによって起動されていません。

   オーディエンスビルダーの![訪問者プロファイルカテゴリ &#x200B;](assets/target_visitor_profile_2.png)

1. （オプション）オーディエンスの追加ルールを設定します。
1. 「**[!UICONTROL Done]**」をクリックします。

## トレーニングビデオ {#training-video}

+++ オーディエンスの作成

このビデオでは、オーディエンスカテゴリの使用に関する情報を示します。

* オーディエンスの作成
* オーディエンスカテゴリの定義

>[!VIDEO](https://video.tv.adobe.com/v/3507771?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-visitor-profile.md}}
