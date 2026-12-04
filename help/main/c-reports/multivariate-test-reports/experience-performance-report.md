---
keywords: 多変量分析テスト、mvt、エクスペリエンスパフォーマンスレポート
description: Adobe [!DNL Target] Experience Targeting アクティビティのExperience Performance レポートを使用して、アクティビティ内の各エクスペリエンスのパフォーマンスを示す方法を説明します。
title: 多変量テストにエクスペリエンスパフォーマンスレポートを使用するにはどうすればよいですか？
feature: Reports
role: User
level: Intermediate
exl-id: 83ca691c-4392-42f5-9251-f374bf28cc4b
TQID: 'https://experienceleague.adobe.com/H9FsCRlv9l2tdooTn2KWjTRP84XR6lthSJZd59KtBbg'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '407'
ht-degree: 13%
---
# [!UICONTROL Experience Performance] レポート （MVT） {#experience-performance-report}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;多変量テストの&#x200B;**[!UICONTROL エクスペリエンスパフォーマンス]** レポート（グラフ、テーブル、エクスペリエンスフィルターを含む）の読み方を説明します。

>[!ENDSHADEBOX]

**[!UICONTROL エクスペリエンスのパフォーマンス]** レポートは、多変量テスト （MVT） アクティビティの各エクスペリエンスのパフォーマンスを示します。 登録者数、コンバージョン率、上昇率、信頼性に関する情報が含まれます。

レポートを表示するには、アクティビティの「**[!UICONTROL レポート]**」タブにある「**[!UICONTROL エクスペリエンスパフォーマンス]** （![&#x200B; エクスペリエンスパフォーマンスのアイコン &#x200B;](/help/main/assets/icons/Experience.svg)）」アイコンをクリックします。 その他のビューとレポートについては、[&#x200B; レポートの表示](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B)を参照してください。

## レポート要素

次の表に、レポートの上位から下位までの要素を示します。

| 要素 | 詳細 |
|--- |--- |
| レポートのトップへ | レポートで使用される指標、開始日と終了日、およびオーディエンスを表示します。 これらの要素は変更できます。<br> オーディエンスと指標の選択は、[!DNL Analytics]がレポートソースとして使用されている場合にのみ使用できます。 |
| 折れ線グラフ | 特定の時間間隔で、各エクスペリエンスを視覚的に比較できます。 このグラフでは、各エクスペリエンスのパフォーマンス、およびパフォーマンスへの時間帯の影響を確認できます。 |
| テーブル | 各エクスペリエンスに参加した参加者の数だけでなく、成功指標に関連するその他の情報を示します。 |
| エクスペリエンス | Selectの1つ以上のエクスペリエンスを比較します。 エクスペリエンスをクリックし、**[!UICONTROL プレビュー]**&#x200B;を選択して、ブラウザータブでエクスペリエンスを開きます。 |

## ベスト 5、ベスト 5、またはすべてのエクスペリエンス

グラフには、上位5つ、下位5つ、またはすべてのエクスペリエンスを表示できます。 最良と最悪の5つはリフトによって決まり、比較のためのコントロールを示す6番目のエクスペリエンスが含まれます。

エクスペリエンスの成果を判断する際のベストプラクティスとベストプラクティスを解説します。 すべてのエクスペリエンスを表示すると、目的の情報を抽出することが難しくなり、すべてのエクスペリエンスをグラフに表示できるわけではありません。 すべての表示は、上位 5 件または下位 5 件に含まれていない特定のエクスペリエンスを確認する場合に使用します。

>[!NOTE]
>
>多変量テストレポートでは、ベストファイブまたはワーストファイブフィルターが選択されている場合、除外されたエクスペリエンスは表示されません。

## トレーニングビデオ：MVT テストの作成![&#x200B; チュートリアルバッジ &#x200B;](/help/main/assets/tutorial.png)

このビデオでは、[!DNL Target] 3段階のガイド付きワークフローを使用して多変量テストを作成する方法を示します。 **[!UICONTROL Experience Performance]** レポートは、8:20以降について説明します。

>[!VIDEO](https://video.tv.adobe.com/v/29957?captions=jpn)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-experience-performance-report.md}}
