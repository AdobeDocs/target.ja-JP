---
keywords: ターゲティング、ターゲットカテゴリ、ターゲティング条件、Audience Manager、カスタムプロファイルパラメーター、visitorプロファイル、カスタムユーザーパラメーター、ターゲティングルール
description: カテゴリー（ブラウザー、地域、ネットワーク、オペレーティングシステム、訪問者プロファイルなど）を使用してコンテンツをターゲティングする方法を説明します。
title: オーディエンス向けのカテゴリの基本を学ぶ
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
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 11%
---
# オーディエンス向けのカテゴリの基本を学ぶ {#get-started-categories}

>[!BEGINSHADEBOX]

**このページ：** オーディエンスビルダーのカテゴリで訪問者をターゲティングする方法、ルールの組み合わせ方法、オーディエンスのリストの検索および並べ替え方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target]は、複数のカテゴリ属性のいずれかをターゲットにできます。 各属性のターゲティングルール（またはグループ）を作成するには、目的の属性をオーディエンスビルダーペインにドラッグ&amp;ドロップします。

![&#x200B; オーディエンスの属性](/help/main/c-target/c-audiences/assets/attributes.png)

特定のカテゴリを選択すると、1つ以上のターゲット条件を適用できます。 例えば、**[!UICONTROL 地域]** カテゴリで、City=San Franciscoのようなルールを定義します。 ルールを作成したら、**[!UICONTROL 完了]**&#x200B;をクリックします。 ルールの概要が、ターゲットとなるレベルのターゲティングリンクの横に表示されます。

## 条件とルールを組み合わせる {#combine-rules}

ルールは、条件を追加するか、他のカテゴリにルールを追加することで調整できます。

* **カテゴリ内の複数の値：**&#x200B;複数の値を追加すると、OR条件が作成されます。 訪問者がこれらの値のいずれかと一致するだけで、ターゲット条件が満たされます。 同じパラメーターで AND 条件を設定するには、カスタムエクスプレッションターゲットを作成します。
* **カテゴリ間のルール：** カテゴリ間で作成されたルールは、AND演算子と組み合わされます。 例えば、GoogleからサイトにアクセスするサンフランシスコのFirefox ユーザーのみをターゲティングするには、**[!UICONTROL 地域]** カテゴリをサンフランシスコのユーザーをターゲティングするよう設定し、**[!UICONTROL ブラウザー]** カテゴリをFirefoxを使用するユーザーをターゲティングするよう設定し、**[!UICONTROL トラフィックソース]** カテゴリを&#x200B;**[!UICONTROL Google]**&#x200B;のユーザーをターゲティングするように設定します。 OR演算を含む複雑なターゲティングルールをカテゴリをまたいで作成するには、式ターゲットを作成します。

## ターゲットプロファイルのパラメーター {#profile-parameters}

カスタムプロファイルパラメーターと`user.` パラメーターもターゲットにできます。 オーディエンスを追加する場合は、**[!UICONTROL 訪問者プロファイル]**&#x200B;をドラッグ&amp;ドロップし、アクティビティのターゲティングに使用するパラメーターを選択します。 目的のパラメーターが表示されない場合、パラメーターはmboxによって起動されていません。

## オーディエンスのリストの検索と並べ替え {#search-sort}

検索ボックスを使用して、**[!UICONTROL オーディエンス]** リストを検索します。 検索では、オーディエンス名の任意の部分、または引用符で囲まれた特定の文字列を使用できます。

**[!UICONTROL オーディエンス]** リストは、オーディエンス名または最終変更日で並べ替えることができます。 名前または日付で並べ替えるには、列ヘッダーをクリックし、を選択してオーディエンスを昇順または降順で表示します。

## トレーニングビデオ {#training-video}

+++ オーディエンスの作成

このビデオでは、オーディエンスカテゴリの使用に関する情報を示します。

* オーディエンスの作成
* オーディエンスカテゴリの定義

>[!VIDEO](https://video.tv.adobe.com/v/3507771?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-target-rules.md}}
