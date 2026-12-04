---
keywords: faq；よくある質問；targetの分析；a4T；分類；分類インポーター；tnt後アクション；イベントコード
description: 分類とTarget  （A4T）のAnalyticsの使用に関する質問に対する回答を検索します。
title: 分類 - A4T FAQ
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 875f6c1c-1bda-40a9-96f2-d58c00d91d20
TQID: 'https://experienceleague.adobe.com/-BIklVbPaO9QGmnjN0eQdbLFXGA7c2sR-3s6OUli8BM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 7%
---
# 分類 - A4T FAQ {#a4t-faq-classifications}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Target] （A4T）に[!DNL Analytics]の分類を使用して、`post_tnt_action`の値をアクティビティ名に一致させる方法を説明します。

>[!ENDSHADEBOX]

分類インポーター&#x200B;**[!UICONTROL を使用して分類をダウンロードすると、`post_tnt_action`値をアクティビティ名と照合できます。]**&#x200B;このページでは、TNT文字列の形式について説明します。

## 分類をダウンロード

A4T/TNT文字列の分類は、管理ツール [分類インポーター](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/c-working-with-saint.html?lang=ja)からダウンロードできます。 この変数は、書き出しリストで「TNT」と呼ばれます。 ダウンロードされたデータには、アクティビティやエクスペリエンスなどのわかりやすい名前が含まれています。

このルックアップファイルは、[!DNL Adobe]のクリックストリームデータフィードを受け取るお客様に役立ちます。 ファイルは、`post_tnt` および `post_tnt_action` 列のわかりやすい名前を提供します。

## TNT文字列形式 {#tnt-string-format}

TNT文字列の形式は、アクティビティタイプによって異なります。

| アクティビティタイプ | 形式 |
|---|---|
| 標準&#x200B;**[!UICONTROL A/B テスト]**&#x200B;および&#x200B;**[!UICONTROL エクスペリエンスのターゲット設定]** （XT） | `activityID:experienceID:targettype\|event` |
| **[!UICONTROL 自動配分]**&#x200B;および&#x200B;**[!UICONTROL 自動ターゲット]** | `activityId:experienceId:targettype:algorithmId\|event` |

`targettype`と`algorithmId`の値は、**[!UICONTROL 自動配分]**&#x200B;および&#x200B;**[!UICONTROL 自動ターゲット]** アクティビティで使用される内部識別子です。

`event`の値は次のいずれかです。

| イベント | 意味 |
|---|---|
| 0 | エクスペリエンスの入り口。 |
| 1 | エクスペリエンス訪問： |
| 2 | アクティビティのインプレッション： |
| 3-32766 | [!DNL Analytics]成功指標ID。 |
| 32767 | アクティビティのコンバージョン： |
| -1または65535 | ユーザーがアクティビティまたはエクスペリエンスから削除されます。 この状況は、訪問者がコンバージョンしたときに頻繁に発生します。 訪問者はエクスペリエンスから解放され、他のエクスペリエンスの資格を得られるようになりました。 |

## 分類ファイルの読み込み

分類ファイルは、[&#x200B; ブラウザー読み込み](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/browser-import.html?lang=ja)または[FTP読み込み](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/import-file.html?lang=ja)を使用して、UIから頻繁に読み込むことができます。 エンジニアリングサービスは、クリックストリームデータフィードとともにルックアップテーブルとしてファイルを取得するためにも使用できます。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-classifications.md}}
