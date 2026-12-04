---
keywords: 売上高上昇;売上高;売上高上昇の予測;上昇率の計算;予測値
description: テスト中も傾向が続く場合は、すべての訪問者が勝者エクスペリエンスを確認した場合に達成できる可能性のある上昇率を推定します。
title: 売上高上昇の予測
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: a3c5e20e-f5d5-4b6f-b169-59d5916584ab
TQID: 'https://experienceleague.adobe.com/eWWLgz5vRvlFKz5k52nASWHGRx4uzbxbPqcWD8sSzBE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '510'
ht-degree: 11%
---
# 売上高上昇の予測 {#estimating-lift}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;すべての訪問者に勝者エクスペリエンスが表示される場合と、見積もりが表示されない場合に、[!DNL Target]が収益リフトをどのように見積もるかを説明します。

>[!ENDSHADEBOX]

>[!NOTE]
>
>現時点では、**[!UICONTROL エクスペリエンスのターゲット設定]** （XT）アクティビティの推定上昇率は利用できません。

[!DNL Adobe Target]は、すべての訪問者が勝者エクスペリエンスを見て、テスト中と同じようにトレンドが続いた場合に達成される収益向上を見積もることができます。 見積もりは、勝者エクスペリエンスによって達成された上昇率と、アクティビティの期間中の訪問者の合計数に基づいています。

>[!IMPORTANT]
>
>上昇予測はあくまで予測です。 正確さは、現在のトレンドが継続した場合の売上高の見積もりを含む、多くの要因に左右されます。 この値は過去の実績に基づいており、財務上の指針として使用すべきではありません。 将来の結果は変わる可能性があります。

デフォルトでは、上昇予測機能はオフになっています。 アカウントの環境設定で有効または無効にできるのは[!DNL Experience Cloud]人の管理者ユーザーだけです。 詳しくは、[&#x200B; レポートの設定](/help/main/administrating-target/reporting.md)を参照してください。 この機能が無効になっている場合、対応するフィールドはインターフェイスに表示されません。 この機能を無効にしてもデータが収集されるため、見積もりに使用されるデータを含むデータが失われることはありません。

## 見積もりの計算方法

売上増加の予測は、次の式を使用して、**[!UICONTROL プライマリ目標]**&#x200B;指標の訪問あたりの売上高（RPV）に基づいています。

`(<winning experience RPV> - <control experience RPV>) * <total number of visitors in the activity>`

縮小されたフォームが小数点以下桁の1桁しか持たない場合、結果は縮小され、最大で小数点以下桁に丸められます。 例：160万ドル、6万ドル、9億ドル、850万ドル、205万ドル

次の例をご覧ください。

* 勝者エクスペリエンスは0.59 ドルのリフトを示し、コントロールエクスペリエンスは0.15 ドルのリフトを示し、1訪問者あたり0.44 ドルの差になります。 全ての訪問者が勝者エクスペリエンスを目の当たりにし、現在のトレンドを継続すれば、75,000人の訪問者の売上は33,000 ドル増加します。
* 勝者エクスペリエンスは、コントロールエクスペリエンスに対して0.17 ドルのリフトを示し、テストには192,000人の訪問者がいました。 現在のトレンドが継続すると、予測される売上は32,640 ドル増加します。

訪問者の100%が勝者エクスペリエンスを閲覧した場合の推定収益は、[!DNL Target] レポートの上部に表示されます。

## 目標の推定値

アクティビティの目標を設定する場合、**[!UICONTROL 見積もり値]** フィールドは、目標に金銭的な値を提供します。 この値を使用すると、[!DNL Target]は売上予測の上昇率を計算できます。 このフィールドはオプションですが、収益以外の指標の増分収益は計算できません。 データタイプは通貨で、ユーザーが目標を達成するために実行されたアクションを示した後、フィールドは段階的に表示されます。

収益フィールドの推定上昇率は、次の状況で「 – 」を示します。

* 合理的な見積もりを計算するのに十分な訪問者がいません。
* 指標の設定ページで、指標の推定値が提供されていません。
* 最も効果的なエクスペリエンスはコントロールです。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}
