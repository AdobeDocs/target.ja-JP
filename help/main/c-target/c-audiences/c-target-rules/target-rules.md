---
keywords: ターゲティング、ターゲットカテゴリ、ターゲティング条件、Audience Manager、カスタムプロファイルパラメーター、visitorプロファイル、カスタムユーザーパラメーター、ターゲティングルール
description: カテゴリー（ブラウザー、地域、ネットワーク、オペレーティングシステム、訪問者プロファイルなど）を使用してコンテンツをターゲティングする方法を説明します。
title: オーディエンスのカテゴリーは何ですか？
feature: Audiences
role: User
level: Beginner
exl-id: 37d6435d-4139-47c5-a871-6595e089d052
TQID: https://experienceleague.adobe.com/gdwPSImsbXfvaX2Z4bL9-hGyLwo0b0q-At0fokUfYN8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 49%
---
# オーディエンス向けのカテゴリの基本を学ぶ

[!DNL Adobe Target]を使用して、複数のカテゴリ属性のいずれかをターゲットにできます。 各属性のターゲティングルール（またはグループ）を作成するには、目的の属性をオーディエンスビルダーペインにドラッグ&amp;ドロップします。

![&#x200B; オーディエンスの属性](/help/main/c-target/c-audiences/assets/attributes.png)

特定のカテゴリが選択された場合、1 つ以上のターゲット条件を適用できます。 例えば、地域カテゴリ内では、ルールを「市区町村=San Francisco」のように定義できます。 複数の値を追加すると、OR 条件が作成されます。 訪問者がこれらの値のいずれかと一致するだけで、ターゲット条件が満たされます。 同じパラメーターで AND 条件を設定するには、カスタムエクスプレッションターゲットを作成します。

ルールを作成した後に、「**[!UICONTROL 完了]**」をクリックします。 ルールのサマリーは、ターゲットとしているレベルのターゲティングリンクの隣に表示されます。

より多くの条件を追加するか、他のカテゴリ内で条件を作成することで、ルールをさらに改良できます。 例えば、GoogleからサイトにアクセスするサンフランシスコのFirefox ユーザーのみをターゲットにすることができます。 **[!UICONTROL 地域]** カテゴリをサンフランシスコのユーザーをターゲットに、**[!UICONTROL ブラウザー]** カテゴリをFirefoxを使用するユーザーをターゲットに、また&#x200B;**[!UICONTROL トラフィックソース]** カテゴリを&#x200B;**[!UICONTROL Google]**&#x200B;のユーザーをターゲットに設定します。 カテゴリ間で作成されたルールは、AND演算子と組み合わされます。

OR演算を含む複雑なターゲティングルールをカテゴリをまたいで作成するには、式ターゲットを作成します。

カスタムプロファイルパラメーターおよび `user.` パラメーターをターゲット設定することもできます。 オーディエンスを追加する場合は、**[!UICONTROL 訪問者プロファイル]**&#x200B;をドラッグ&amp;ドロップし、アクティビティのターゲット設定に使用するパラメーターを選択します。 目的のパラメーターが表示されない場合、パラメーターはmboxによって起動されていません。

**[!UICONTROL オーディエンス]**&#x200B;リストを検索するには、検索ボックスを使用します。 オーディエンス名の一部で検索したり、特定の文字列を引用符で囲んだりすることも可能です。

**[!UICONTROL オーディエンス]** リストは、オーディエンス名または最終変更日で並べ替えることができます。 名前や日付で並べ替える場合は、列見出しをクリックし、昇順または降順でオーディエンスを表示するよう選択します。

## トレーニングビデオ：オーディエンスの作成![&#x200B; チュートリアルバッジ &#x200B;](/help/main/assets/tutorial.png)

このビデオでは、オーディエンスのカテゴリの使用について説明しています。

* オーディエンスの作成
* オーディエンスカテゴリの定義

>[!VIDEO](https://video.tv.adobe.com/v/3507771?captions=jpn)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-target-rules.md}}
