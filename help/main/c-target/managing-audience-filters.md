---
keywords: ターゲティング；オーディエンスフィルター；オーディエンス；フィルター
description: '[!DNL Adobe Target]のオーディエンスフィルターを使用して、特性を共有する訪問者のデータを表示する方法を説明します。'
title: レポート用のオーディエンスフィルター
feature: Audiences
role: User
level: Intermediate
exl-id: af8dae97-4b10-4edb-a0e6-0d8daf2f0d22
TQID: https://experienceleague.adobe.com/7h16ay64Y1IVu2CbkEJny-rnGms80q8X7G6gOM1P900
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '503'
ht-degree: 15%
---
# レポート用のオーディエンスフィルター {#audience-filters}

>[!BEGINSHADEBOX]

**このページでは、** オーディエンスフィルターを使用して、特定の訪問者グループのエクスペリエンスのパフォーマンスを比較する方法と、設定する際に従うガイドラインについて説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target]のオーディエンスフィルター（またはオーディエンス）は、特定の特徴または特徴のセットを共有する訪問者のグループです。 レポートに使用するオーディエンスを指定して、オーディエンスのパフォーマンスをトラフィック全体と比較できるようにします。 例えば、一般的なトラフィックと比較した場合、勝者が様々なトラフィックソースで異なるかどうかを示します。 オーディエンスフィルターは、多くの場合、勝者がすべてのトラフィックに当てはまるわけではないため、異なるコンテンツでターゲットを絞るべきオーディエンスを発見するのに役立ちます。

例えば、特定の検索エンジンでページを訪問した訪問者は、オーディエンスがひとりの場合があります。 その他のオーディエンスには、性別、年齢、場所、登録状況、購入履歴など、訪問者について収集できるその他の詳細が含まれます。 オーディエンスフィルターは、訪問者のトラフィックを分割し、トラフィックセグメントごとにエクスペリエンスのパフォーマンスを比較します。

## ガイドライン {#guidelines}

アクティビティ向けにオーディエンスフィルターを使用する計画を立てる場合、以下のガイドラインを考慮します。

* **訪問者は複数のオーディエンスに属することができます。** 2つのオーディエンスが設定されており（例：「新規訪問者」と「Googleからの訪問者」）、両方の基準を満たす場合、この訪問者は両方のオーディエンスでカウントおよび追跡されます。 その結果、各オーディエンスの訪問者を合計した数は、アクティビティの訪問者数と一致しません。
* **アクティビティを起動する前にオーディエンスを設定します。** オーディエンスデータは、過去にさかのぼって取得することはできません。 アクティビティが開始される前にオーディエンスフィルターが設定されておらず、アクティビティがしばらく実行された後に使用される場合、既に渡された時間のデータは収集されません。
* **最初に2 ～ 4人のオーディエンスを作成します。** トラフィックソースのような、基本情報に重点を置きます。
* **必要に応じてオーディエンス名を変更します。** データに影響を与えることなくオーディエンスの名前を変更して、アクティビティがアクティブであっても、収集される結果に対してオーディエンス名をより意味のあるものにすることができます。
* **正確な値を入力してください。** オーディエンスフィルターの値では、大文字と小文字が区別されます。 例えば、都市でフィルタリングするオーディエンスの場合、「OR」条件を使用して、「Vienna」、「vienna」、「wien」、「Wien」など、スペルや大文字のバリエーションを含めることができます。
* [!UICONTROL &#x200B; オーディエンス &#x200B;] リストから作成された&#x200B;**オーディエンスは再利用可能です。** アクティビティの一部として作成されたオーディエンスは再利用できません。

## オーディエンスの設定とレポート {#set-up-audiences}

次の表に、オーディエンスを設定およびレポートするタスクとその説明ページを示します。

| タスク | トピック |
|--- |--- |
| 適切なアクティビティまたはテストを作成する。 | [アクティビティとテスト](/help/main/c-intro/target-key-concepts.md) |
| 必要に応じて、オーディエンスを作成する。 | [オーディエンスの作成](/help/main/c-target/c-audiences/create-audience.md) |
| 必要に応じて、複数のオーディエンスを組み合わせる。 | [複数のオーディエンスの結合](/help/main/c-target/combining-multiple-audiences.md) |
| アクティビティの「目標と設定」ページでオーディエンスを適用します。 | A/B テスト、エクスペリエンスのターゲット設定、多変量テスト：[目標と設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#ab-goals-and-settings)<br>Automated Personalization: [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>推奨事項：[推奨事項アクティビティ設定](/help/main/c-recommendations/t-create-recs-activity/recs-activity-settings.md)<br> アクティビティ設定：[&#x200B; アクティビティ設定](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC) |
| オーディエンスフィルターに関する情報を含むレポートを表示します。 | [レポート設定](/help/main/c-reports/c-report-settings/report-settings.md) |

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-managing-audience-filters.md}}
