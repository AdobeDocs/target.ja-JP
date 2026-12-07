---
keywords: トラブルシューティング、よくある質問、FAQ、FAQ、ターゲット、オーディエンス
description: Adobe [!DNL Target]のアクティビティで使用されるエクスペリエンスのターゲティングとオーディエンスに関するよくある質問（FAQ）を表示します。
title: ターゲットとオーディエンスに関する質問と回答はどこにありますか？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f829bd4a-852a-4eb1-85d1-89e74c14b37e
TQID: https://experienceleague.adobe.com/WI8A9wqYpjiCCUABg5cBxJ92WwFLYN7qM-0DeYkrxOk
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1019'
ht-degree: 20%
---
# ターゲットとオーディエンスに関する FAQ {#targets-audiences-faq}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Target]でのエクスペリエンスのターゲティングとオーディエンスに関するよくある質問に対する回答を示しています。

>[!ENDSHADEBOX]

エクスペリエンスのターゲティングとオーディエンス、およびそれらをターゲットするために使用される値の評価方法について、次の質問がよく寄せられます。[!DNL Target]

## URLと値の評価 {#evaluate}

+++ [!DNL Target]はターゲティングでURLをどのように評価しますか？

[!DNL Target]は、アクティビティの作成中にオーディエンス URL ターゲティングが使用されているか、オーディエンスの作成中にURL ターゲティングが使用されているかによって、URLの評価が異なります。

次のURLを検討します。

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

**オーディエンス URL ターゲティング**

アクティビティの作成中にオーディエンス URL ターゲティングを適用するには、**[!UICONTROL エクスペリエンス]** ページ（3段階のガイド付きワークフローの1つ）で、**[!UICONTROL 設定]** アイコン（![設定アイコン &#x200B;](/help/main/assets/icons/Setting.svg)）をクリックし、**[!UICONTROL ページ配信]**&#x200B;をクリックしてから、目的のURLを指定します。

![&#x200B; ページ配信URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

オーディエンス URL ターゲティングでは、URLが完全に一致する必要があります。 URLが一致する場合、[!DNL Target]はそれ以上のロジックを考慮しません。 上記のURLでは、アクティビティが`www.example.com`に対して実行されるように設定されている場合、オーディエンス URL ターゲティングはクエリに依存しないため、URLは次のURLと一致します。

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

URLでのオーディエンスターゲティング以外にも、クエリに含めることができる特定の値を指定することもできます。

**[!UICONTROL テンプレートルール]**&#x200B;を介して追加されたオーディエンス URL ターゲティングとURL ターゲティングは、URL ターゲティングとして評価されます（以下のURL ターゲティングを参照）。

**URL ターゲティング**

URL ターゲティングを適用するには、オーディエンスを作成する際に、**[!UICONTROL サイトページ]**&#x200B;をドラッグして&#x200B;**[!UICONTROL オーディエンスを作成]** ペインにドロップし、**[!UICONTROL サイトページ]**&#x200B;をクリックし、最初のドロップダウンリスト（**[!UICONTROL 現在ページ]**、**[!UICONTROL 前ページ]**&#x200B;または&#x200B;**[!UICONTROL ランディングページ]**）からオプションを選択し、2番目のドロップダウンリストから&#x200B;**[!UICONTROL URL]**&#x200B;を選択して、目的URLを指定指定を指定します。

![&#x200B; サイトページ >現在のページ > URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

URL ターゲティングは、URLを評価する一連のルールに変換します。

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* ドメイン = `example.com`
* パス = `path1/path2/path3`
* クエリ = `queryStringParam1=test123&queryStringParam2=test7`

+++

+++ 複雑なURL文字列を作成する場合、[!DNL Target]はURL全体を評価しますか？

同じパラメーター名がURL文字列で複数回使用される場合、HTTPは最初のパラメーター名を考慮し、同じ名前を持つ後続のパラメーターを無視します。

例えば、次のURL文字列で指定します。

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

`Category` パラメーターの最初のインスタンスが評価され、2番目の`Category` パラメーターは無視されます。

以下に示すように、1つのカテゴリに複数の値を関連付けることがベストプラクティスです。

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

+++

+++ [!DNL Target]は、数値を表す文字列をどのように比較しますか？

数値（浮動小数点数もサポートされます）を表す文字列は、数値と比較されます。 等号式の左と右の部分を数値に解析できる場合、2つの部分は文字列ではなく数値として比較されます。

次に例を示します。

| 値 | ターゲティング条件 | 結果 |
| --- | --- | --- |
| 1.0 | equals1 | true |
| 1 | equalSignoreCase1.0 | true |
| 1.230 | equals1 | true |
| 1.500 | equals1.5 | true |
| 1.200 | が2より小さい | true |
| 2 | が3.0より大きい | false |
| 045 | equals45 | true |

科学表記法で記述された数値は、常に文字列として比較されます。 例えば、「4e-2」は「4e-2」のみになります。 *not*&#x200B;は「0.04」に等しくありません。

+++

## オーディエンスとプロファイル {#audiences-profiles}

+++ オーディエンスを構築する際に、[!DNL Target] ライブラリの下にある事前定義済みのオーディエンスが他のカテゴリに見つかるのはなぜですか？

ターゲットライブラリカテゴリの事前設計されたオーディエンスは、従来のオーディエンスで、他のカテゴリに存在します。 例として、従来のターゲットライブラリ／新しい訪問者のオーディエンスは、同等の訪問者プロファイル／新しい訪問者に更新されています。

ベストプラクティスは、パフォーマンスが向上した新しいオーディエンスを使用することです。 一部の顧客は、従来の事前定義済みのオーディエンスを使用しているため、[!DNL Target] インターフェイスから削除されていない可能性があります。

+++

+++ [!DNL Target]、Adobe Audience Manager （AAM）およびコアサービスのAudience Libraryで、同じオーディエンスの名前が異なるのはなぜですか？

[!DNL Target]のオーディエンス名は一意です。 ただし、[!DNL AAM]と[!DNL Audience Library]では、同じ名前を複数のオーディエンスに使用できます（それらのオーディエンスが異なるフォルダーにある場合）。 [!DNL Target]が[!DNL AAM]または[!DNL Audience Library]のオーディエンスに対応するオーディエンス名を検出すると、[!DNL Target]はその名前に「#&lt;number>」を追加します。

例えば、「PC Users」（[!DNL AAM]）と「PC Users #1」（[!DNL Target]）のオーディエンスが表示される場合があります。

+++

+++ オーディエンスの名前を変更できないのはなぜですか？

「新規訪問者」や「再訪問者」など、一部の[!DNL Target]人のオーディエンスが事前に定義されています。 これらの事前定義されたオーディエンスは、ユーザーが名前を変更することはできません。

+++

+++ [!DNL Target] ユーザーインターフェイスにすべてのプロファイル パラメーターが表示されないのはなぜですか？

[!DNL Target] には、mbox 呼び出しごとに 50 個の独自のプロファイル属性という制限があります。 50を超えるプロファイル属性を[!DNL Target]に渡す必要がある場合は、**[!UICONTROL Profile Update]** API メソッドを使用して渡します。 詳しくは、[&#x200B; プロファイルの更新](https://developers.adobetarget.com/api/#authentication-tokens)を参照してください。

+++

+++ APIを介して作成されたオーディエンスに対して行われた変更が[!DNL Target] UIに反映されないのはなぜですか？

オファーとプロファイルスクリプトとは異なり、[!DNL Target Standard]を介して作成されたオーディエンスに対してAPIによって行われた変更は、現在、[!DNL Target] UIに同期されません。

+++

## エクスペリエンスとトラフィック {#experiences-traffic}

+++ トラフィックはオーディエンス間でどのように分割されますか。

デフォルトでは、トラフィックはエクスペリエンス間で等しく分割されます。 ただし、各エクスペリエンスに対して目標の割合を指定できます。 この場合、乱数が生成され、その乱数を使用して、表示するエクスペリエンスが選択されます。 計算結果のパーセンテージは指定されたターゲットと正確には一致しないかもしれませんが、トラフィックが多いほど、エクスペリエンスがターゲット目標に近い形で分配されることを意味します。

+++

+++ ユーザーが、複数のオーディエンスを対象とする複数のエクスペリエンスを含んだアクティビティの資格を満たす場合、どのエクスペリエンスが表示されますか。

ユーザーは、アクティビティの&#x200B;**[!UICONTROL ターゲット]** ページに表示される最初のエクスペリエンス/オーディエンスに適格です。

例えば、エクスペリエンス/オーディエンスがWindowsをエクスペリエンス A、iOSをエクスペリエンス B、カリフォルニア州をエクスペリエンス Cとしてリストしているとします。 Windows デバイスを使用しているカリフォルニア州のユーザーは、Experience A （Windows オーディエンス）とExperience C （カリフォルニア州オーディエンス）の両方の対象となります。 このユーザーは、**[!UICONTROL ターゲット]** ページのエクスペリエンス Cの上のリストに表示されるので、エクスペリエンス Aと表示されます。

+++

+++ 訪問者が見るべきではないAP アクティビティのエクスペリエンスを見ているのはなぜですか？

Automated Personalizationアクティビティは、セッションごとに評価されます。 特定のエクスペリエンスに適格なアクティブなセッションがあり、その後に新しいオファーが追加された場合、ユーザーは新しいコンテンツと、以前に表示したオファーを確認できます。 以前にそれらのエクスペリエンスに適格であったユーザーは、セッション期間中は引き続きそのエクスペリエンスを表示します。 これをページ訪問ごとに評価するには、エクスペリエンスのターゲット設定（XT）アクティビティタイプに変更します。

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}
