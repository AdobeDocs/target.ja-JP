---
keywords: レポート；レポート；レポート；experience cloud ソリューション；タイムゾーン；タイムゾーン；通貨；IPの除外；収益の推定上昇率；収益の上昇率；収益の増加；きめ細かい優先順位；きめ細かい設定
description: '[!DNL Target]、[!DNL Adobe Analytics]または[!DNL Adobe Customer Journey Analytics]をレポートソースとして使用し、デフォルトのタイムゾーンと通貨形式を指定し、レポートから除外するIP アドレスを追加します。'
title: '[!DNL Target]でのレポートの設定'
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: fd83e60e-64a6-4d0e-909f-480d13bac32b
TQID: 'https://experienceleague.adobe.com/Vdi1o6bvCbgrhWUrJfCOyxqN3JkhEe3Rd9J-3NmLVyY'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 6%
---
# [!DNL Target]でのレポートの設定 {#reporting}

>[!BEGINSHADEBOX]

**このページ：** アカウント全体のレポート設定の設定方法（レポートソリューション、タイムゾーンと通貨、除外するIP アドレス、売上増加の予測、きめ細かい優先度）について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target] レポートで使用される一般的な設定を構成します。 これらの設定は、[!DNL Target] アカウント全体に適用されます。

{{permissions-update}}

**[!UICONTROL レポート]**&#x200B;設定ページにアクセスするには、**[!UICONTROL 管理]** > **[!UICONTROL レポート &#x200B;].**&#x200B;をクリックします

>[!NOTE]
>
>設定を除外するタイムゾーン、通貨、およびIP アドレスは、[!DNL Target] レポートを使用するアクティビティに適用されます。 これらの設定は、[Analytics for Target （A4T） &#x200B;](/help/main/c-integrating-target-with-mac/a4t/a4t.md)または[!DNL Customer Journey Analytics]をレポートソースとして使用するアクティビティには適用されません。

![&#x200B; レポートページ &#x200B;](/help/main/administrating-target/assets/reporting.png)

このページでは、[&#x200B; レポートソリューション &#x200B;](#solution)に加えて、次の設定を使用できます。

* **レポートのタイムゾーン：** レポートに使用するタイムゾーンを指定します。
* **レポート用の通貨：** レポートに使用する通貨を指定します。
* **レポート データから除外するIP: [!DNL Target] レポート データから除外するIP アドレスを指定し、新しい行に各IP アドレスを入力します。**&#x200B;例えば、内部企業のアドレスを除外することで、レポートデータがweb サイトでの顧客とのやり取りを反映できるようになります。
* **売上予測リフトを表示：**&#x200B;売上予測リフトは、目標の金額を入力すると表示されます。 [!DNL Target]は、すべてのユーザーが勝者エクスペリエンスを表示した場合に達成される収益上昇率を見積もることができます。 デフォルトでは、上昇予測機能は無効になっています。

  この機能を有効または無効にできるのは[!DNL Experience Cloud]人の管理者ユーザーのみです。 推定リフトが無効になっている場合、対応するフィールドはインターフェイスに表示されません。 この機能を無効にしても、この機能が有効になっているかどうかに関わらず収集されたデータに基づいて推定が行われるため、見積もりに使用されたデータを含むデータが失われることはありません。 詳しくは、[売上向上の見積もり](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md)を参照してください。

* **きめ細かい優先度を有効にする：** 0から999までの数値の優先度エントリを許可します。 設定に応じて、**[!UICONTROL 優先度]**&#x200B;のUIとオプションが異なります。従来の低、Medium、高の設定を使用することも、0 ～ 999の細かい設定を有効にすることもできます。

  優先度は、同じロケーションの同じオーディエンスに複数のアクティビティが割り当てられた場合に使用されます。 ロケーションに 2 つ以上のアクティビティが割り当てられている場合、優先度の最も高いものが表示されます。

## レポートソリューション {#solution}

結果とレポートに使用するデータを決定するオプションを設定します。

アクティビティ [!DNL Target]、[!DNL Adobe Analytics]または[!DNL Adobe Customer Journey Analytics]のレポートソースをSelectします。 レポートソースは、アクティビティの作成中に3つの部分で構成されるガイド付きワークフローで、アクティビティごとに選択することもできます。

アカウントレベルの設定では、作成およびアクティブ化できるアクティビティを決定します。

| アカウントレベルの設定 | 作成およびアクティブ化できるアクティビティ |
|---|---|
| **[!DNL Adobe Target]** | [!DNL Target] レポートを使用するアクティビティ |
| **[!DNL Adobe Analytics]** | [!DNL Analytics] （A4T） レポートを使用するアクティビティ |
| **[!DNL Adobe Customer Journey Analytics]** | [!DNL Customer Journey Analytics] レポートを使用するアクティビティ |
| アクティビティごとに&#x200B;**[!UICONTROL Select]** | 選択したレポートソースでサポートされているアクティビティ |

アカウントレベルの設定とは異なるレポートソースのアクティビティを使用するには、アクティビティごとに&#x200B;**[!UICONTROL Select]**&#x200B;に設定を変更します。

一部のアクティビティタイプには例外があります。

* **[!UICONTROL Automated Personalization]** （AP）：選択したレポートソースに関係なく、作成とアクティブ化が許可されます。 [!DNL Analytics] （[Adobe Analytics as the reporting source for Adobe Target （A4T） &#x200B;](/help/main/c-integrating-target-with-mac/a4t/a4t.md)）または[!DNL Customer Journey Analytics] （[Adobe Customer Journey Analytics as the reporting source](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)）がアクティビティに選択されている場合、AP アクティビティはサポートされません。 どちらか一方がレポートソースとして指定されている場合でも、[!DNL Target]はAP アクティビティのレポートソースとして使用されます。
* **[!UICONTROL 自動ターゲット]**：作成とアクティブ化は、アカウントレベルで選択されたレポートソースに関係なく許可されます。 アクティビティのレポートソースとして[!DNL Customer Journey Analytics]が選択されている場合、自動ターゲットアクティビティはサポートされません。 自動ターゲットアクティビティのレポートソースとして[!DNL Customer Journey Analytics]を指定すると、[!DNL Target]または[!DNL Analytics]をレポートソースとして使用できます。
* **[!UICONTROL 自動割り当て]**：これらのアクティビティは、レポートソースとして[!DNL Customer Journey Analytics]を使用できます。 [&#x200B; レポートソースとして [!DNL Customer Journey Analytics] を使用するアクティビティを作成する](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source)を参照してください。

サポートされているアクティビティのマトリックスについては、[!DNL Analytics] （A4T）の[&#x200B; サポートされているアクティビティタイプ &#x200B;](/help/main/c-integrating-target-with-mac/a4t/a4t.md#section_F487896214BF4803AF78C552EF1669AA)および[!DNL Customer Journey Analytics]の[&#x200B; サポートされているアクティビティタイプ &#x200B;](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#supported-activities)を参照してください。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-reporting.md}}
