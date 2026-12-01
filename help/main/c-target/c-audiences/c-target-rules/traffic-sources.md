---
keywords: ターゲティング;トラフィックソース;ターゲットトラフィックソース;target 検索エンジン;検索エンジン;ランディングページ;target ランディングページ;参照ランディングページ
description: Adobe [!DNL Target]で、サイトを参照する検索エンジンまたはランディングページに基づいて訪問者をターゲティングするオーディエンスを作成する方法について説明します。
title: 検索エンジンや参照サイトに基づいて訪問者をターゲティングできますか？
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 61902d29-36ea-4d9a-8650-f6f6690a545b
TQID: https://experienceleague.adobe.com/rRGb2gG1f43Y3lapuZlQMdVYx7cc-fe1IMCjLS2km5I
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: b432211b33d700e8a06c8433734f465fd80481e2
workflow-type: tm+mt
source-wordcount: '268'
ht-degree: 51%
---
# トラフィックソース

サイトを参照する検索エンジンまたはランディングページに基づいて、訪問者をターゲットとするオーディエンスを[!DNL Adobe Target]に作成します。

例えば、訪問者のブラウザー、検索エンジンまたは参照元ランディングページを基にターゲットを定めることができます。 参照ランディングページとは、訪問者が、そのセッション中に、現在のサイトに移動するためにクリックした参照元のページです （例えば、訪問者が Google 上で広告をクリックして `adobe.com` のホームページに移動した場合、参照ランディングページは `google.com` になります）。

複数のトラフィックソースを組み合わせて複雑なターゲティングルールを作成できます。

1. [!DNL Target] インターフェイスで、「**[!UICONTROL オーディエンス]**」 > 「**[!UICONTROL オーディエンスを作成]**」をクリックします。
1. &#x200B;
   1. オーディエンスに名前を付け、オプションの説明を追加します。
1. **[!UICONTROL トラフィックソース]**&#x200B;をオーディエンスビルダーペインにドラッグ&amp;ドロップします。

   ![target_traffic_source画像](assets/target_traffic_source.png)

1. 「**[!UICONTROL 選択]**」をクリックして、次のいずれかのオプションを選択します。

   * **[!UICONTROL Baiduから]**
   * **[!UICONTROL Bingから]**
   * **[!UICONTROL Googleから]**
   * **[!UICONTROL Yahoo]**&#x200B;から
   * **[!UICONTROL 参照ランディングページ：URL]**
   * **[!UICONTROL 参照ランディングページ：ドメイン]**
   * **[!UICONTROL 参照ランディングページ：クエリ]**

   選択に応じて、追加の情報（評価者や値）を提供する必要があります。

1. （オプション）オーディエンスの追加ルールを設定します。
1. 「**[!UICONTROL Done]**」をクリックします。

特定の検索エンジン、または特定のランディングページからサイトに導かれたユーザーをターゲット設定できます。

## トレーニングビデオ：オーディエンスの作成![概要バッジ &#x200B;](/help/main/assets/overview.png)

このビデオでは、オーディエンスのカテゴリの使用について説明しています。

* オーディエンスの作成
* オーディエンスカテゴリの定義

>[!VIDEO](https://video.tv.adobe.com/v/3507771?captions=jpn)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-traffic-sources.md}}
