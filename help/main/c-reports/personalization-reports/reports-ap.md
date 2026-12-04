---
keywords: ターゲティング；AP レポート；自動パーソナライゼーションレポート；アクティビティレベルレポート；オファーレベルレポート；オファー詳細レポート；faq
description: Adobe TargetでAutomated Personalization概要レポートを解釈する方法について説明します。 このレポートから自動セグメントと重要属性レポートに切り替えることができます。
title: Automated Personalization概要レポートの使用方法
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ja#premium newtab=true" tooltip="Target Premium に含まれる機能を確認してください。"
feature: Reports
role: User
level: Intermediate
exl-id: 2708eba4-72d5-4e6b-b01b-d27de03463b2
TQID: 'https://experienceleague.adobe.com/Gj9Jo0NHnSxGE4BpvFbd0SudYjbkP4yrV3GFHWHNPjw'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: e60373ec2883d526376bbe8d9acf8488c5cb95fa
workflow-type: tm+mt
source-wordcount: '758'
ht-degree: 9%
---
# Automated Personalization 概要レポート {#ap-summary-reports}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、**[!UICONTROL Automated Personalization]** アクティビティの&#x200B;**[!UICONTROL アクティビティレベル]**&#x200B;および&#x200B;**[!UICONTROL オファーレベル]**&#x200B;概要レポートを表示および解釈する方法について説明します。

>[!ENDSHADEBOX]

専用サマリーレポートは、[!DNL Adobe Target]の&#x200B;**[!UICONTROL Automated Personalization]** アクティビティのユーザーが利用できます。 パーソナライゼーションアルゴリズムのパフォーマンスと、アクティビティのレベルと各オファーのレベルで、ランダムに提供されたコンテンツを比較します。

>[!NOTE]
>
>**[!UICONTROL Automated Personalization]**&#x200B;は、[!DNL Target Premium] ソリューションの一部として利用できます。 [Target Premium ライセンス &#x200B;](/help/main/c-intro/intro.md#premium)を持たない[!DNL Target Standard]には含まれていません。

## レポートの表示

レポートは、アクティビティの「**[!UICONTROL レポート]**」タブから使用できます。

1. **[!UICONTROL アクティビティ]** メニューにアクセスし、リストから目的の&#x200B;**[!UICONTROL Automated Personalization]** アクティビティを選択します。

1. **[!UICONTROL レポート]** メニューにアクセスします。

1. （オプション）「**[!UICONTROL ダウンロード]**」（![&#x200B; ダウンロードアイコン &#x200B;](/help/main/assets/icons/Download.svg)）アイコンをクリックして、サマリービュー（コントロールとターゲットトラフィックの比較など）をダウンロードし、利用可能なすべての成功指標で分類します。

**[!UICONTROL Automated Personalization]** では次のレポートを利用できます。

| レポート | 詳細 |
|--- |--- |
| **[!UICONTROL アクティビティレベル]** | [&#x200B; アクティビティレベルのレポート &#x200B;](#section_6F72FC5C790B4492B3DCECBFFA971337)を参照してください。 |
| **[!UICONTROL オファーレベル]** | [&#x200B; オファーレベルレポート &#x200B;](#section_CAA6409879E349C6906E2BE8156D87A1)を参照してください。 |
| **[!UICONTROL 自動セグメント]** | [Personalization インサイトレポート &#x200B;](#personalization-insights-reports)を参照してください。 |
| **[!UICONTROL 重要な属性]** | [Personalization インサイトレポート &#x200B;](#personalization-insights-reports)を参照してください。 |

レポートを開くアイコンは、次の図で強調表示されています。

ビューアイコンがハイライト表示されたAutomated Personalization アクティビティの![&#x200B; レポートツールバー](/help/main/c-reports/assets/summary-report-ap.png)

## アクティビティレベルレポート {#section_6F72FC5C790B4492B3DCECBFFA971337}

**[!UICONTROL アクティビティレベル]** レポートは、**[!UICONTROL Automated Personalization]** アルゴリズムの集計パフォーマンスと、ランダムに提供されたコンテンツ（コントロール）の集計パフォーマンスを比較します。

上昇率、信頼性、トレンド、期間などを含む、A/B テストの結果を解釈する標準ルールは、依然として適用されます。 結果の解釈について詳しくは、[A/Bn テストでの統計計算](/help/main/c-reports/statistical-methodology/statistical-calculations.md)を参照してください。

## オファーレベルレポート {#section_CAA6409879E349C6906E2BE8156D87A1}

ランダム フォレスト エクスペリエンスの&#x200B;**[!UICONTROL オファーのレベル]** レポートは、アルゴリズムによって適用された各オファーのパフォーマンスと、同じランダムに提供されたオファー（コントロール）を比較します。 このため、このビューでは、オファーを比較しないでください。

エクスペリエンスアルゴリズム（ランダムフォレストまたはコントロール）をクリックして、**[!UICONTROL オファーレベル]** レポートを表示します。 次のアイコンは、アルゴリズムモデルの状態を示しています。

| アイコン | 意味 |
|--- |--- |
| 時計 | アルゴリズムモデルはまだ構築中です。 |
| チェックマーク | 基本アルゴリズムが確立されました。 |

オファーは[&#x200B; レポートグループ &#x200B;](/help/main/c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md)内に表示でき、これらのレポートグループは折りたたんで展開できます。 テーブルの&#x200B;**[!UICONTROL コントロール]**&#x200B;または&#x200B;**[!UICONTROL ターゲット]**&#x200B;をクリックして、オファーではなくレポートグループによってロールアップされた情報を表示します。

## パーソナライゼーションインサイトレポート {#personalization-insights-reports}

**[!UICONTROL 自動セグメント]**&#x200B;と&#x200B;**[!UICONTROL 重要な属性]** アイコンは、2つの&#x200B;**[!UICONTROL Personalization インサイト]** レポートを開きます。 **[!UICONTROL 自動セグメント]** レポートは、[!DNL Target]のパーソナライゼーションモデルで定義された自動セグメントが、アクティビティ内のオファーとエクスペリエンスにどのように反応したかを示します。 **[!UICONTROL 重要な属性]** レポートには、モデルに影響を与えた上位の属性とその相対的な重要度が表示されます。 詳細については、[自動セグメント レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md)および[重要な属性レポート &#x200B;](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md)を参照してください。

## アクティビティレベルとオファーレベルのデータの違い

各レポートでは異なる要素がカウントされるため、2つのレポートのデータは異なります。

### アクティビティレベルレポート

**[!UICONTROL アクティビティレベル]** レポートに記録される訪問回数は、コントロールエクスペリエンス（またはエクスペリエンス）への訪問回数と「ターゲット設定された」トラフィックの訪問回数の比較です。 ターゲットトラフィックには、探索トラフィックとパーソナライズされたトラフィックの組み合わせが含まれます。

### オファーレベルレポート

**[!UICONTROL オファーレベル]** レポートに記録されたインプレッション数は、各オファーのインプレッション数です。 したがって、複数の場所を持つアクティビティでは、すべてのレポートグループの&#x200B;**[!UICONTROL オファーレベル]** レポートに記録された合計訪問数は、**[!UICONTROL アクティビティレベル]** レポートの制御またはターゲットトラフィックに記録された訪問数に、アクティビティの合計訪問数を掛けた数になります。

デフォルトコンテンツが使用可能なオプションであった場所で発生したデフォルトコンテンツのインプレッションは、「デフォルトコンテンツ」オファーグループに記録されます。 レポートグループに割り当てられていないオファーのインプレッションは、「グループ化されていない」オファーグループに記録されます。

>[!NOTE]
>
>**[!UICONTROL オファーレベル]** レポートに記録されたインプレッション数は、**[!UICONTROL アクティビティレベル]** レポートに記録された訪問数の正確な整数倍ではない可能性があります。 これは、インターネット経由のレポートデータトラフィックのキャプチャで発生する軽微な不一致が原因です（一般的な不一致の割合は5%未満です）。 また、アクティビティがアクティブ化された後にアクティビティで使用可能な場所の数が変更された場合、インプレッションの数も正確な倍数ではありません。

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-reports-ap.md}}
