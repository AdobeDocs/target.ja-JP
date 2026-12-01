---
keywords: データの相違;analytics;差異;相違;A4T;analytics for target;レポートソースとしての analytics;食い違い;不整合
description: Analytics for [!DNL Target] （A4T）を使用していない場合に、Adobe [!DNL Target]とAnalytics間で予想されるデータの差異について説明します。これにより、データの差異を完全に排除できます。
title: Adobe TargetとAdobe Analytics間で予想されるデータの相違
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 9e63f309-8ec1-4ed5-a1f9-6c3098a7b8f6
TQID: 'https://experienceleague.adobe.com/ElzOVANCbFvKaQX5D9-gyhWTjAA1rRU1BZZj-tkpdQg'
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 2f3d902f07135a6cbb9692b234b230ad6ddaafe9
workflow-type: tm+mt
source-wordcount: '722'
ht-degree: 26%
---
# [!DNL Target]と[!DNL Analytics]の間の予想されるデータの差異 {#expected-data-variances}

>[!BEGINSHADEBOX]

**このページ：** [!DNL Analytics]が使用され、レポートソース （A4T）として使用されていない場合、[!DNL Adobe Target]から[!DNL Adobe Analytics]の間に予想されるデータの分散について説明します。

>[!ENDSHADEBOX]

Analyticsが&#x200B;*not*&#x200B;をレポートソースとして使用している場合、[!DNL Target]と[!DNL Analytics]の間のデータ分散が予想されます。 A4T はデータの相違を大幅に削減します.

## A4T を利用する場合に予期されるデータの相違 {#expected-using-a4t}

A4Tでは、[!DNL Analytics]と[!DNL Target]の両方のアクティビティレポートで[!DNL Analytics] データのみを使用するため、[!DNL Target]のアクティビティレポートでソリューション間の相違はほとんどありません。 ただし、一部の状況では、お客様は[!DNL Target] データをA4T統合の範囲外の[!DNL Analytics] データと比較するため、この節で説明する分散の問題が発生します。

A4Tでは、[!DNL Target] ヒット （ページの上部）が発生する可能性がありますが、[!DNL Analytics] ヒット （ページの下部）は発生しません。 例えば、訪問者はページを読み込みますが、[!DNL Analytics]呼び出しがトリガーされる前にブラウザーを閉じます。 このような場合、A4Tは[!DNL Target] ヒットをデータから除外します。 実際の[!DNL Analytics]呼び出しがない場合、[!DNL Target] ヒット （再びページの先頭）を[!DNL Analytics] ヒットとしてカウントすると、[!DNL Analytics] （訪問者のインフレーションなど）のデータセットと不整合が生じます。

リダイレクトテストが[!DNL Target]で50/50 （または25/25/25など）のトラフィックを分割するように設定されている場合、ユーザーの動作が均等に分割されない可能性があります。 不均等な分割とは、あるグループのユーザーが、ランディングページで[!DNL Analytics]呼び出しを他のグループよりも頻繁に実行できなかったことを意味します。 1つのグループに対する[!DNL Analytics]呼び出しを実行できなかったため、そのユーザーの[!DNL Target] ヒットが除外され、不均一性が生じました。

アドビでは、今後も、Adobe Experience Platform 上の A4T に対するアドビチームの作業として、この問題に取り組んでいきます。 アドビチームは、様々な時間にページ上で発生するこれらの様々なイベントに対処する方法の選定を進めています。

## A4Tを使用しない場合の想定されるデータ分散 {#expected-not-using-a4t}

[!DNL Analytics]がレポートソースとして使用されていない場合、予想される分散は、2つのシステムのカウント方法によって異なります。

| 分散 | 意味 |
|---|---|
| 15-20% | 標準（類似のデータセットを含む）。 |
| 35-50% | 異なるカウントのシステムで可能です。 |
| 上位 | 場合によっては、相違がさらに大きくなることもあります。 |

実際のデータは著しく変化する可能性がありますが、通常、傾向には一貫性があります。 相違と傾向に一貫性がある限り、データは依然として価値があり、有用です。 相違と傾向に一貫性がない場合は、セットアップが正しく行われていない可能性を示しています。 この場合は、アカウント担当者にお問い合わせください。

[!DNL Analytics] では訪問とトランザクションに基づいてシステムを使用しますが、[!DNL Target] では訪問者ベースの指標を使用します。 訪問者がページを開くと、[!DNL Analytics] では1 回の訪問としてカウントされますが、[!DNL Target] ではアクティビティに設定されている条件を満たすまでは訪問がカウントされません。

[!DNL Target]のレポートには、アクティビティの定義時に選択したコンバージョン mboxに基づいたパフォーマンスが表示されます。 ただし、この変換mbox データは、[!DNL Analytics] タグ付け実装で定義されている独自の変換変数を持つ[!DNL Analytics]には送信されません。 同じデータが期待される場合（例えば、retailerの注文確認ページにコンバージョン mboxと[!DNL Analytics]購入イベントの両方が含まれる場合）、これらのタグの配置によりデータが異なる場合があります。 一般に、2つの製品のレポートの傾向は似ています。

予期されるデータの相違は、技術的な相違とビジネス上の相違の両方が原因となって発生する可能性があります。

### 技術的な違いの例 {#section_C3B50ED2E2F9416FAC91437CF1A87369}

以下では、技術的な相違に基づいたデータの相違が発生する可能性があります。

* [!DNL Target]人の訪問者はCookieとJavaScriptを許可する必要があります。
* 1st パーティと3rd パーティのCookieは、それぞれ異なる方法で処理されます。 その結果、これらのcookie タイプのデータが一致しません。
* ページ上のタグの相対的な場所と、ページが完全に読み込まれる前にページを終了した訪問者によって引き起こされる「漏洩」です。
* タイムゾーンに関する考慮事項：
* どのデバイスをカウントできるかの違い。

### ビジネスバリエーションの例 {#section_2E1EB5E15BB64A1A80E4CDB1A5062AEE}

以下では、ビジネス上の相違に基づいたデータの相違が発生する可能性があります。

* 訪問者指標と訪問者指標の違い。
* アクティビティのターゲティングでは、一部の訪問者が除外されます。
* 複数ページにひとつのmboxを構築し、それぞれのページの訪問者を数えます。
* アクティビティの優先順位では、ページ上の訪問者を含めたり、他の訪問者を除外したりできます。
* 一度コンバージョンした訪問者は、アクティビティに再び入ったときに再びカウントできます。
* [!DNL Analytics]はすべての訪問と訪問者に対するすべてのコンバージョンをカウントしますが、[!DNL Target]は、アクティビティに含まれる訪問と訪問者に対してのみコンバージョンをカウントします。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-understanding-expected-data-variances.md}}
