---
keywords: オーディエンス、オーディエンスルール、オーディエンスの作成、オーディエンスの作成、アクティビティのみ、activity- only、アドホック
description: Adobe [!DNL Target]で、1回限りの使用に対応するアクティビティのみのオーディエンスを作成する方法について説明します。
title: 1回だけ使用するオーディエンスを作成できますか？
feature: Audiences
role: User
level: Intermediate
exl-id: 5fe0507a-75d1-47bc-a941-8c8eeeaf3b75
TQID: https://experienceleague.adobe.com/IWQT8Lw7uXxY8znUlzOIB-92M2sdjvMj91Ut-gAvZVU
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
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '479'
ht-degree: 27%
---
# アクティビティのみのオーディエンスの作成

アクティビティの作成中に、[!DNL Adobe Target]の3段階のガイド付きワークフロー内からアクティビティのみのオーディエンスを作成します。 これらのアドホックオーディエンスは、同じアクティビティ内の他の場所で使用できますが、他のアクティビティで使用するために&#x200B;**[!UICONTROL オーディエンスライブラリ]**&#x200B;に保存されません。

アクティビティのみのオーディエンスには次のようなメリットがあります。

* アクティビティのみのオーディエンスを使用して、1回だけ使用するオーディエンスを作成できます。そのオーディエンスを&#x200B;**[!UICONTROL オーディエンスライブラリ]**&#x200B;に保存しないでください。 アクティビティのみのオーディエンスは、**[!UICONTROL オーディエンスライブラリ]**&#x200B;が今後も使用しないオーディエンスで乱雑になるのを防ぐのに役立ちます。
* アクティビティのみのオーディエンスは、**[!UICONTROL オーディエンスライブラリ]**&#x200B;に表示されません。 これらのオーディエンスはライブラリでは表示されないため、組織内の他のユーザーによる望ましくない変更から保護されます。

1. [&#x200B; アクティビティ &#x200B;](/help/main/c-activities/activities.md)の作成中、**[!UICONTROL ターゲティング]** ページで、3つの垂直省略記号をクリックし、**[!UICONTROL オーディエンスの置換]**&#x200B;をクリックします。

   ![ステップの結果](assets/edit_audience.png)

1. 「**[!UICONTROL オーディエンスを作成]**」をクリックします。

1. 「**[!UICONTROL このアクティビティのみ]**」をクリックします。

   ![&#x200B; アクティビティのみ – aud画像](assets/activity-only-aud.png)

1. わかりやすいオーディエンスの名前を入力します。
1. 必要な属性をオーディエンスビルダーにドラッグ&amp;ドロップします。

   ルールにより、サイト訪問者のサブセットにオーディエンスを制限することができます。 各ルールタイプには、独自のパラメーターがあります。 各タイプのオーディエンスルールの設定について詳しくは、[&#x200B; オーディエンスのカテゴリ &#x200B;](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#concept_E3A77E42F1644503A829B5107B20880D)を参照してください。

1. 「**[!UICONTROL Done]**」をクリックします。

## 注意点

アクティビティのみのオーディエンスを操作する際は、次の情報に注意してください。

* アクティビティのみのオーディエンスは、**[!UICONTROL Visual Experience Composer]** （VEC）または&#x200B;**[!UICONTROL フォームベース Experience Composer]**&#x200B;で作成できます。 この機能は、以前のバージョンの[!DNL Target]の絞り込みルールに置き換わります。
* 他のアクティビティで再利用するために&#x200B;**[!UICONTROL オーディエンスライブラリ]**&#x200B;に保存するアクティビティを作成するか、アクティビティのみのオーディエンスを作成できます。 オーディエンスを保存した後にオーディエンスタイプを変更することはできません。
* 既存のアクティビティの絞り込みは、アクティビティのみのオーディエンスに移行されます。
* アクティビティのみのオーディエンスのステータスは&#x200B;**[!UICONTROL 使用済み]**&#x200B;または&#x200B;**[!UICONTROL 未使用]**&#x200B;です。 未使用のアクティビティのみのオーディエンスは、アクティビティが保存されるまで表示されます。 アクティビティのみのオーディエンスを使用しないままアクティビティを保存しようとすると、未使用のアクティビティのみのオーディエンスが削除されることを示す警告メッセージが表示されます。
* オーディエンス定義の詳細は、オーディエンスを開かなくても、オーディエンスピッカーからアクセスできるポップアップカードで確認できます。
* [複数のオーディエンスを組み合わせて](/help/main/c-target/combining-multiple-audiences.md#concept_A7386F1EA4394BD2AB72399C225981E5) アクティビティのみのオーディエンスを作成できます。
* アクティビティのみのオーディエンスは、除外ルールをサポートしていません。

  除外ルールを使用するには、次の代替手段を使用できます。

  * [&#x200B; アクティビティのみのオーディエンスの代わりに、ライブラリオーディエンス &#x200B;](/help/main/c-target/c-audiences/create-audience.md)を作成して使用します。
  * [複数の](/help/main/c-target/combining-multiple-audiences.md#concept_A7386F1EA4394BD2AB72399C225981E5) （最大20）ライブラリオーディエンスをアクティビティのみのオーディエンスに組み合わせます。 オーディエンスを組み合わせる場合、組み合わせたオーディエンスがアクティビティのみのオーディエンスとして保存されている場合でも、個々のライブラリオーディエンスのルールを含める/除外することができます。

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}
