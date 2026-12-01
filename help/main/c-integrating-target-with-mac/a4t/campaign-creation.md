---
keywords: a4t;A4T;Target のレポートソースとしての Analytics
description: Adobe Analyticsをレポートソース （A4T）として使用するAdobe [!DNL Target]でアクティビティを設定する方法について説明します。
title: Analytics をレポートソースとして使用するアクティビティの作成
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 6a09764a-8bf1-4f69-b871-fb23136f933e
TQID: 'https://experienceleague.adobe.com/7fdf22c0HzpPYQbKgGjHEy23oJQsjQTJpfqy93mG1kI'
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
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 9%
---
# Analytics をレポートソースとして使用するアクティビティの作成 {#create-a4t-activity}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Analytics]をレポートソース （A4T）として使用する[!DNL Adobe Target]でアクティビティを作成する方法を説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target]のアクティビティでは、[!DNL Adobe Analytics]をレポートソース （A4T）として使用できます。 このようなアクティビティの作成は、通常の[!DNL Target] アクティビティの設定と似ていますが、いくつかの重要な違いがあります。 例えば、アクティビティの作成中はレポート用のセグメントを選択できません。レポートの表示時に[!DNL Analytics]で使用可能なすべてのセグメントを適用できるからです。

## 始める前に {#before-you-begin}

[!DNL Analytics]をレポートソースとして使用するアクティビティを設定する前に、訪問者あたりの売上高（RPV）の向上やショッピングカートのクリック数の増加など、アクティビティの目標を設定します。 アクティビティの最終的な成功指標を選択します。 [!DNL Analytics]では、いつでも他の指標を選択できますが、テストが影響を与えると予想される特定の指標を引き続き指定する必要があります。

## 注意点 {#a4t-activity-considerations}

次の点は、A4T アクティビティと通常のアクティビティとの違いを示しています。

### アクティビティ名

* [!DNL Analytics]がレポートソースとして使用されている場合、アクティビティ名に「%」文字を含めることはできません。
* A4T レポートを使用している別々の[&#x200B; ワークスペース &#x200B;](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)の2つのアクティビティでは、同じアクティビティ名を使用しないでください。

### アクティビティの目標 {#activity-goal}

各アクティビティには、目標としての成功指標が必要です。 目標は、成功を示すコンバージョン活動です。 ベストプラクティスとして、特定の方法で改善する目標がなければテストを実行しないでください。 目標を設定しても、テスト結果を評価する際に別の指標を使用することは妨げられません。 しかし、目標は、アクティビティで改善すべき1つのことを思い出させるものです。

カスタム [!DNL Target] ベースの指標は、[!DNL Analytics] データのみに依存するのではなく、[!DNL Analytics]に送信できます。 例えば、通常は[!DNL Analytics]が追跡しないページをクリックすると、監視できます。 このカスタム指標は、[!DNL Target] サーバーから自動的に[!DNL Analytics]に送信され、[!DNL Analytics]の指標セレクターに「[!DNL Target] コンバージョン」指標として表示されます。 [!DNL Analytics]指標が使用されている場合、[!DNL Target] コンバージョン指標は空です。

### 目標の後の訪問者

訪問者は目標に到達した後もアクティビティに残ります。 訪問者は引き続きアクティビティコンテンツを表示しますが、新しいアクティビティエントリとしてカウントされません。

### レポート用オーディエンス

[!DNL Analytics]がレポートソースとして設定された後にアクティビティが設定された場合、レポート用のオーディエンスを設定するオプションはありません。 [!DNL Analytics] セグメントは、[!DNL Target] アクティビティ レポートで利用できます。

## アクティビティの作成 {#create-activity}

次の手順では、[!DNL Analytics] データに基づいてレポートを作成するアクティビティを作成します。 A4Tの命名ルールについては、[考慮事項](#a4t-activity-considerations)を参照してください。

1. 「**[!UICONTROL アクティビティを作成]**」をクリックします。

1. アクティビティのタイプを選択して、アクティビティの設定を開始します。

   **[!UICONTROL 自動配分]**&#x200B;または&#x200B;**[!UICONTROL 自動ターゲット]** アクティビティを作成するには、[自動配分と自動ターゲット アクティビティのA4T サポート &#x200B;](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md)を参照してください。

1. アクティビティ作成フローの&#x200B;**[!UICONTROL 設定]** ステップで、**[!UICONTROL Adobe Analytics]**&#x200B;を選択し、会社を指定します。
   ![](assets/campaign_creation_1.png)

1. レポートスイートを選択します。

   [!DNL Analytics]で使用可能なすべてのレポートスイートを選択できます。 レポートスイートでは、収集されたデータの利用場所を定義します。 仮想レポートスイートは、レポートスイートリストには含まれません。

   +++ レポートスイートの選択のトラブルシューティング

   **アカウントは正しく設定されていますが、使用できるレポートスイートはありません。** [!DNL Analytics]会社を確認してください。 [!DNL Adobe Experience Cloud] アカウントが複数の[!DNL Analytics]企業に関連付けられている場合は、[!DNL Target]からログアウトし、適切な企業の[!DNL Analytics]にログインします。 次に[!DNL Target]に戻り、レポートスイートが読み込まれます。

   **想定されるレポートスイートが表示されません。** [!DNL Target]に接続するようにプロビジョニングされたレポートスイートのみが選択できます。 最初にログアウトして[!DNL Adobe Experience Cloud]に再度ログインしてから、もう一度やり直してください。 リストに1つ以上のレポートスイートが見つからない場合は、[&#x200B; カスタマーケアにお問い合わせください](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

   +++

1. トラッキングサーバーを指定します。 [Analytics トラッキングサーバーの使用](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server)を参照してください。

1. エクスペリエンスの定義。

1. アクティビティの目標を指定します。 [!DNL Analytics]指標セレクターで使用できる[!DNL Analytics]指標はすべて選択できます。 詳しくは、[&#x200B; アクティビティ目標](#activity-goal)を参照してください。

1. 「**[!UICONTROL 保存]**」をクリックします。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}
