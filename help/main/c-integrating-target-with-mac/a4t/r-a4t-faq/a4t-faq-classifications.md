---
keywords: faq；よくある質問；targetの分析；a4T；分類；分類インポーター；tnt後アクション；イベントコード
description: 分類とTarget  （A4T）のAnalyticsの使用に関する質問に対する回答を検索します。
title: A4Tでの分類に関する情報はどこで入手できますか？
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '336'
ht-degree: 25%
---
# 分類 - A4T FAQ

このトピックには、分類に関してよく寄せられる質問に対する回答と、[!DNL Analytics]を[!DNL Target] （A4T）のレポートソースとして使用する回答が含まれています。

## [!UICONTROL 分類インポーター]を使用して分類をダウンロードした後、tnt アクション後の値をアクティビティ名と一致させるにはどうすればよいですか？ {#section_6045DAC488B248418F430E663C38D001}

+++回答
管理ツールの[分類インポーター](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/c-working-with-saint.html?lang=ja)から A4T／TNT 文字列用の分類をダウンロードできます。 この変数は、書き出しリストで「TNT」と呼ばれます。 ダウンロードしたデータには、アクティビティ、エクスペリエンスなどのわかりやすい名前が含まれています。

このルックアップファイルは、[!DNL Adobe]のクリックストリームデータフィードを受け取るお客様に役立ちます。 ファイルは、`post_tnt` および `post_tnt_action` 列のわかりやすい名前を提供します。

標準の[!UICONTROL A/B テスト &#x200B;]および[!UICONTROL &#x200B; エクスペリエンスのターゲット設定] （XT）アクティビティの場合、TNT文字列の形式は次のとおりです。

```
activityID:experienceID:targettype|event
```

[!UICONTROL 自動配分]および[!UICONTROL 自動ターゲット &#x200B;] アクティビティの場合、TNT文字列の形式は次のとおりです。

```
activityId:experienceId:targettype:algorithmId|event
```

* `targettype` = `targettype`および`algorithmId`は、[!UICONTROL 自動配分]および[!UICONTROL 自動ターゲット &#x200B;] アクティビティで使用される内部識別子です。
* event = 0 は、エクスペリエンスの開始を表します。
* event = 1 は、エクスペリエンスの訪問を表します。
* event = 2 は、アクティビティのインプレッションを表します。
* イベント = 3-32766は、分析成功指標IDを表します。
* event = 32767 は、アクティビティのコンバージョンを表します。
* イベント -1または65535は、ユーザーがアクティビティまたはエクスペリエンスから削除されたことを表します。 この状況は、訪問者がコンバージョンしたときに頻繁に発生します。 訪問者はエクスペリエンスから解放され、他のエクスペリエンスの資格を得られるようになりました。

分類ファイルは、[&#x200B; ブラウザー読み込み](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/browser-import.html?lang=ja)または[FTP読み込み](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/import-file.html?lang=ja)を使用して、UIから頻繁に読み込むことができます。 また、エンジニアリングサービスと連携して、クリックストリームデータフィードと同時にルックアップテーブルとしてファイルを取得できます。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-classifications.md}}
