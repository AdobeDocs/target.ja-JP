---
keywords: FAQ;よくある質問;analytics for target;A4T;プロビジョニング;プロビジョニング;adobe Experience Cloud
description: '[!DNL Target] アクティビティのAnalytics レポートを有効にする[!DNL Target] （A4T）のAnalyticsのプロビジョニングに関してよく寄せられる質問に対する回答を検索します。'
title: 初期プロビジョニング - A4T FAQ
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate
exl-id: 4b098444-3e5b-45e3-b635-1857c2c8d183
TQID: 'https://experienceleague.adobe.com/O2NhhiytLUaXarno3zH4DHi4EechHxUCMr8QifbEltw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '410'
ht-degree: 9%
---
# 初期プロビジョニング - A4T FAQ {#a4t-faq-initial-provisioning}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;複数ページのA4T アクティビティを設定する方法、A4Tが有効になっていることを確認する方法、プロビジョニングの問題を解決する方法について説明します。

>[!ENDSHADEBOX]

このページでは、[!DNL Adobe Target] （A4T）のレポートソースとして[!DNL Adobe Analytics]をプロビジョニングすることに関するよくある質問に回答します。

+++ 複数ページのA4T アクティビティの設定

基本的なマルチページ A4T ユースケースは、次のように実装されています。

* アクティビティのランディング URLまたはページに[!DNL Target]と[!DNL Analytics]の両方のJavaScript ライブラリを実装します。 両方のソリューションを実装すると、各訪問者の[!DNL Target] データと[!DNL Analytics] データが結合されます。 このデータは、有効期限が切れるまで[!DNL Analytics]に残り、デフォルトの有効期限は90日に設定されています。

* [!DNL Analytics]指標のみを追跡するサイトの残りのページでは、[!DNL Analytics]を実装します。 これらのページに[!DNL Target]を実装する必要はありません。 これらのページでキャプチャされた[!DNL Analytics]指標は、ランディングページから訪問者に添付された[!DNL Target]情報に基づいて、訪問者が最初に適格とした[!DNL Target] アクティビティに自動的にステッチされます。

+++

+++ Target アカウント {#section_4437D284448F4313BF953D4B6EDBACA6}でA4Tが有効になっているかどうかを確認してください

[!DNL Analytics] アクティビティを定義するときにレポートスイートを選択する前に、[!DNL Analytics] ユーザーアカウントと[!DNL Target] ユーザーアカウントの両方が必要です。 ユーザーアカウントは、[A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#a4t-permissions)の権限の説明に従って設定する必要があります。

ユーザーが、[!DNL Analytics]および[!DNL Target]へのアクセス権を持ち、すべてのレポートスイートにアクセスできる1つ以上の[!DNL Experience Cloud] グループのメンバーである場合、[!DNL Analytics]を使用するA/B テストを作成するオプションは、**[!UICONTROL アクティビティを作成]**&#x200B;の下に表示されます。

プロビジョニングの問題が発生した場合は、A4T が正しくプロビジョニングされているかどうかをチェックします。

+++

+++ レポートスイートが読み込まれない、Analytics オプションまたはA4T レポートがない、またはTarget レポートが空である

次の問題の根本原因は同じです。

* レポートスイートが読み込まれません。
* [!DNL Analytics] オプションが[!DNL Target]に表示されません。
* A4T レポートが[!DNL Analytics]に表示されません。
* [!DNL Target]のレポートは空です。

これらの問題のいずれかが発生した場合は、次の点を確認してください。

* [!DNL Analytics]と[!DNL Target]のアカウントが[!DNL Experience Cloud]でリンクされていることを確認してください。
* 一部のお客様は、同じ[!DNL Experience Cloud]会社で複数の[!DNL Analytics]会社ログインを使用しています。 複数のログインがある場合は、最後にログインした[!DNL Analytics]社が、統合の[!DNL Target] アカウントに関連付けられている会社であることを確認します。
* [!DNL Experience Cloud]にログインしてから数時間後、[!DNL Analytics] セッションが期限切れになる場合があります。 一度ログアウトしてから再度ログインして、もう一度試してみます。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}
