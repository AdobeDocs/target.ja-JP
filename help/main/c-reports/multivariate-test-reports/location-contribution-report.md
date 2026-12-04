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
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 10%
---
# [!UICONTROL 場所の貢献度] レポート （MVT） {#location-contribution-report}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;多変量テストの&#x200B;**[!UICONTROL 場所の貢献度]** レポート（要素テーブルとオファーテーブルを含む）の読み方を説明します。

>[!ENDSHADEBOX]

**[!UICONTROL 場所の貢献度]** レポートは、多変量分析テスト （MVT） アクティビティの各要素と各オファーのパフォーマンスを示します。 レポートの上部には、指標、開始日と終了日、レポートで使用されるオーディエンスが表示されます。 これらの要素は変更できます。

レポートを表示するには、アクティビティの「**[!UICONTROL レポート]**」タブにある「**[!UICONTROL 場所の貢献度]** （![場所の貢献度アイコン &#x200B;](/help/main/assets/icons/LocationContribution.svg)）」アイコンをクリックします。 その他のビューとレポートについては、[&#x200B; レポートの表示](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)を参照してください。

## 注意点

**[!UICONTROL 場所の貢献度]** レポートを使用する際は、次の情報に注意してください。

* オーディエンスと指標のピッカーは、[!DNL Analytics]がレポートソース（A4T）として使用されている場合にのみ使用できます。
* アクティビティが&#x200B;**[!UICONTROL Analyticsをレポートソース]** （A4T）として使用するように設定されている場合でも、レポートのデータは[!DNL Target] バックエンドから取得されます。
* [!DNL Target] アカウントレベルで異なるデフォルト環境が定義されている場合でも、「実稼動環境」環境に対してレポートのデータが取得されます。

## レポートテーブル

**[!UICONTROL 場所の貢献度]** レポートには、2つのテーブルが含まれています。

### エレメントテーブル

最初のテーブルには、各要素の相対的な影響度が表示されます。 オファーを追加した要素のうち、最もコンバージョン率が高い要素を示します。

![影響度グラフと要素表を含む場所の貢献度レポート &#x200B;](/help/main/c-reports/assets/locationcontributiontop.png)

### オファーテーブル

2 つ目のテーブルには、オファーレベルのレポートが表示されます。 各要素における各オファーのコンバージョン率、上昇率、信頼性を示しています。 この表は、どのオファーが最も効果的かを判断するのに役立ちます。 2番目の列には、オファーと1つの標準化に対して選択した指標（コンバージョン率、RPV、AOV、注文、エンゲージメント指標）の値が表示されます。

![&#x200B; オファーのテーブルを含む場所の貢献度レポート &#x200B;](/help/main/c-reports/assets/locationcontributionbottom.png)

## トレーニングビデオ: MVTテストの作成

このビデオでは、[!DNL Target] 3段階のガイド付きワークフローを使用して多変量テストを作成する方法を示します。 **[!UICONTROL 場所の貢献度]** レポートは、8:45から説明されます。

>[!VIDEO](https://video.tv.adobe.com/v/29957?captions=jpn)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}
