---
keywords: FAQ;よくある質問;analytics for target;A4T;アクティビティの設定
description: Analytics for [!DNL Target] （A4T）を使用する際のアクティビティ設定に関する質問への回答を検索します。 A4Tは、[!DNL Target]件のアクティビティに対するAnalytics レポートを有効にします。
title: アクティビティの設定 - A4T FAQ
feature: Analytics for Target (A4T)
role: User, Admin
level: Intermediate
exl-id: 8a8cdbb9-89f6-4e4a-a53e-8f33adab4d61
TQID: 'https://experienceleague.adobe.com/y4pSMxqYoXPMyrkG7ZW9XuJP-R2iVaH2OqhcXn02Vs8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 10%
---
# アクティビティの設定 - A4T FAQ {#a4t-faq-activity-setup}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Analytics]が[!DNL Target] （A4T）のレポートソースとして使用される場合の、アクティビティの設定、レポートソース、および目標指標に関するよくある質問に対する回答を説明します。

>[!ENDSHADEBOX]

このページでは、アクティビティの設定と[!DNL Adobe Analytics]を[!DNL Adobe Target] （A4T）のレポートソースとして使用することに関するよくある質問に回答します。

## アクティビティの種類、名前、目標

+++ レポートソースとしてAnalyticsをサポートするアクティビティタイプ（A4T）

完全なリストについては、「[Adobe Target のレポートソースとしての Adobe Analytics（A4T）](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t)」の「サポートされているアクティビティのタイプ」を参照してください。

+++

+++ 別々のワークスペースにある2つのアクティビティの同じアクティビティ名

A4T レポートを使用している別々の[&#x200B; ワークスペース &#x200B;](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)の2つのアクティビティに対して、同じアクティビティ名を使用しないでください。

これは、[!DNL Target]がレポートソースである場合はサポートされますが、2つのアクティビティに同じアクティビティ名を使用することは、**[!UICONTROL Analytics for Target]**&#x200B;がレポートソースである場合はサポートされません。

+++

+++ 目標の指標に対して詳細設定にアクセスできない

レポートソース（A4T）として[!DNL Analytics]を使用するアクティビティの場合、目標指標は、アクティビティ **および**&#x200B;[!UICONTROL &#x200B;すべてのインプレッション &#x200B;]&#x200B;**の設定で**&#x200B;増分数とユーザーを維持を使用します。 これらの設定は、*変更できません*。

詳細については、[指標の定義 – A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md)の「目標の指標に対してアクセスできない詳細設定」を参照してください。

+++

## レポートソースとデータ

+++ アクティビティの作成時に、分析をレポートソースとして選択することはできません

**[!UICONTROL レポート設定]** オプションは、**[!UICONTROL 管理]**&#x200B;で変更できます。

1. [!DNL Target]で、**[!UICONTROL 管理]**&#x200B;をクリックします。

1. **[!UICONTROL レポートに使用する Experience Cloud ソリューション]**&#x200B;ドロップダウンリストで、「**[!UICONTROL アクティビティごとに選択]**」を選択します。

   ![&#x200B; アクティビティごとの選択画像](assets/select-per-activity.png)

次に、**[!UICONTROL レポート Source]** ドロップダウンリストが、**[!UICONTROL 目標と設定]**&#x200B;画面でアクティビティの作成と編集のために有効になります。

常に[!DNL Analytics]をレポートソースとして使用するには、**[!UICONTROL 管理]**&#x200B;のドロップダウンリストから&#x200B;**[!UICONTROL Adobe Analytics]**&#x200B;を選択します。

+++

+++ 作成したばかりのアクティビティにはデータが入りません

アクティビティが作成されると、[!DNL Target]は分類ファイルを[!DNL Analytics]に送信します。 [!DNL Analytics]はデータを取得および処理していますが、分類ファイルが更新されるまで、レポートにそれが表示されません。 このプロセスが完了するには24～72時間かかる場合があります。 72時間後もデータが表示されない場合は、[&#x200B; クライアントケアにお問い合わせください](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

アクティビティの開始日がわかると、アクティビティを数日前に作成し、アクティビティが保存されたときに分類を送信できます。 こうすることで、開始時にレポートにデータが表示されます。 データが[!DNL Analytics]で処理されるまでに45 ～ 90分かかることに注意してください。

+++

## 自動ターゲットと自動割り当て

+++ A4Tを使用する自動ターゲットアクティビティで、ターゲットエクスペリエンスとコントロールエクスペリエンスを切り替える訪問者

訪問者間で訪問者IDが変更されないと仮定すると、次のようになります。

アクティビティの途中でトラフィック配分の割合を調整すると、訪問者がターゲットエクスペリエンスとコントロールエクスペリエンスの間を移動する可能性があります。

アクティビティ中に割合が調整されない場合、最初にコントロールを見た訪問者は常にコントロールに送信されます。 ターゲティングされたエクスペリエンスに送られた訪問者は、常にターゲティングされたエクスペリエンスに送られます。

* マシンラーニングモデルが異なるエクスペリエンスが新しい訪問に関連すると判断した場合、訪問者は、ターゲットとするトラフィックの「バケット」に入った後、訪問から訪問まで、異なるエクスペリエンスに送信できます。
* エクスペリエンスの割り当ては、訪問者のvisitorIdの決定論的な疑似ランダムハッシュに基づいているため、訪問者はトラフィックの制御「バケット」に割り当てられた後、常に同じエクスペリエンスを見ることができます。

+++

+++ 自動配分アクティビティの最適化目標としてセグメントを含む二項式分析指標

セグメントが適用された[!DNL Analytics]指標は、**[!UICONTROL 自動配分]** アクティビティの最適化目標として使用できません。 回避策として、同じ目的を達成するカスタムイベントを定義し、最適化目標指標として使用します。

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}
