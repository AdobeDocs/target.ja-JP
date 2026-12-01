---
keywords: mvt、多変量分析テスト、場所の貢献度レポート
description: 各要素と各オファーのパフォーマンスを示すAdobe [!DNL Target] [!UICONTROL Experience Targeting] アクティビティの場所の貢献度レポートの使用方法について説明します。
title: '[!UICONTROL 多変量テスト &#x200B;]のアクティビティに[!UICONTROL 場所の貢献度] レポートを使用するにはどうすればよいですか？'
feature: Reports
role: User
level: Intermediate
exl-id: 2fb7d2b3-d981-44fd-9bb2-021903605a09
TQID: 'https://experienceleague.adobe.com/oS9GtjO8wG2bcAWQWj3IWtwAgtfGHnHMYwPd-8u0zjc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 9e4196027195539cbd7ececa1ebc02f463636c4f
workflow-type: tm+mt
source-wordcount: '285'
ht-degree: 35%
---
# [!UICONTROL 場所の貢献度] レポート （MVT）

[!UICONTROL 場所の貢献度] レポートには、各要素と各オファーのパフォーマンスが表示されます。

レポートの上部には、レポートで使用されている指標、開始日、終了日、オーディエンスが表示されます。 これらの要素は変更できます。

>[!NOTE]
>
>[!UICONTROL 場所の貢献度] レポートを使用する際は、次の情報に注意してください。
>
>* オーディエンスと指標のピッカーは、[!DNL Analytics]がレポートソース（A4T）として使用されている場合にのみ使用できます。
>
>* アクティビティが[!UICONTROL Analyticsをレポートソース &#x200B;] （A4T）として使用するように設定されている場合でも、[!UICONTROL 場所の貢献度] レポートのデータが[!DNL Target] バックエンドから取得されます。
>
>* [!DNL Target] アカウントレベルで別のデフォルト環境が定義されている場合でも、[!UICONTROL 場所の貢献度] レポートのデータが「実稼動」環境に取得されます。

[!UICONTROL 場所の貢献度] レポートには、2つのテーブルが含まれています。

最初のテーブルには、各要素の相対的な影響度が表示されます。 この表は、オファーを追加した要素のうち、最もコンバージョン率が高い要素を示しています。

2 つ目のテーブルには、オファーレベルのレポートが表示されます。 このテーブルには、各要素の各オファーのコンバージョン率、上昇率および信頼性が表示されます。 この表は、どのオファーが最も効果的かを判断するのに役立ちます。 2 番目の列には、オファーで選択した指標（コンバージョン率、RPV、AOV、購入回数またはエンゲージメント指標）および基準となる指標が表示されます。

## トレーニングビデオ: MVTテストの作成

このビデオでは、[!DNL Target] 3段階のガイド付きワークフローを使用して多変量テストを作成する方法を示します。 場所の貢献度レポートについては、8:45 から説明しています。

>[!VIDEO](https://video.tv.adobe.com/v/29957?captions=jpn)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}
