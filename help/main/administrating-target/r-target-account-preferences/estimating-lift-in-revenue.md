---
keywords: 売上高上昇;売上高;売上高上昇の予測;上昇率の計算;予測値
description: すべての訪問者が勝者エクスペリエンスを見た場合、テスト中もトレンドが続いた場合に、達成できる可能性のある上昇率を推定します。
title: 売上向上の見積もり？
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
source-git-commit: 3c19f1871b617d86c6ba2ce7842db3aa6e03edab
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 84%
---
# 売上高上昇の予測

[!DNL Adobe Target]を使用して、すべてのユーザーが勝者エクスペリエンスを表示した場合に達成する収益向上を見積もります。

>[!NOTE]
>
>現時点では、[!UICONTROL &#x200B; エクスペリエンスのターゲット設定] （XT）アクティビティの推定上昇率は利用できません。

デフォルトでは、上昇予測機能はオフになっています。 この機能は、アカウントの環境設定で有効にすることができます。 この機能の有効化と無効化は、Experience Cloud の管理者ユーザーだけがおこなえます。 上昇予測機能が無効になっている場合、対応するフィールドはインターフェイスに表示されません。 この機能を無効にしても、独自の予測に使用したデータをはじめ、データを失うことはありません。 予測は、この機能が有効であるかどうかにかかわらず、収集したデータに基づいて計算されます。

>[!IMPORTANT]
>
>上昇予測はあくまで予測です。 正確さは、現在のトレンドが継続した場合の売上高の見積もりを含む、多くの要因に左右されます。 これらの値は、過去の実績に基づいて予測されます。財務上のアドバイスとして使用しないでください。 将来の結果は変わる可能性があります。

この予測は、アクティビティの期間中の勝者エクスペリエンスおよび合計訪問者数によって達成される上昇の量を計算し、テスト中と同じようにトレンドが継続したとして、すべての訪問者が勝者エクスペリエンスを表示した場合に達成される上昇を表示します。

売上高の上昇予測は、主な目標の指標から取得される訪問あたりの売上高（RPV）を基に算出されます。

推定リフトは、次の式を使用して計算されます。（&lt;winning experience RPV> - &lt;control experience RPV&lt;） &#42;&lt; アクティビティの合計訪問者数>

算出された数字は、短縮形の表記で小数点の前が 1 桁だけの場合、最大で小数第 1 位に丸められます。 例：$1.6M、$60K、$900、$8.5K、$205K

例えば、勝者エクスペリエンスが $0.59 の上昇額でコントロールエクスペリエンスが $0.15 の上昇額である場合、予測は訪問者一人あたり $0.44 と計算されます。 訪問者が 75,000 人いると、すべての訪問者が勝者エクスペリエンスを閲覧して、現在のトレンドが継続すると仮定して、売上高の上昇は $33,000 という結果になります。

同じように、勝者エクスペリエンスとコントロールエクスペリエンスの上昇の差が $0.17 で、テスト期間中の訪問者数が 192,000 人の場合、現在のトレンドが継続すると仮定して、$32,640 の売上高上昇が予測できます。

以下の状況では、売上高の予測上昇フィールドが「---」で表示されます。

* 適切な予測の計算に十分な訪問者数がなかった場合
* 指標の設定ページに指標の予測値が提供されていなかった場合
* 最良のパフォーマンスのエクスペリエンスがコントロールである場合

アクティビティの目標を設定する際、予測値（Estimated Value）フィールドで目標の値が提供されます。 この値を使用することで、Target は売上の推定上昇率を計算できます。 このフィールドはオプションですが、このオプションがないと売上高以外の指標に関する売上の増分は計算できません。 データタイプは通貨です。 このフィールドは、ユーザーが目標を満たすためにとるアクションを指定した後、順次表示されます。

100％の訪問者に勝者エクスペリエンスが表示された場合の予測売上高が、Target のレポートの最上部に表示されます。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}
