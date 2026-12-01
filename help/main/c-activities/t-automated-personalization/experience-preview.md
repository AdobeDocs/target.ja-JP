---
keywords: エクスペリエンスのプレビュー;エクスペリエンスURL;URLの生成;エクスペリエンスのURLの表示
description: Adobe [!DNL Target] Automated Personalization アクティビティのエクスペリエンスのプレビューURLを使用して、アクティビティが公開される前にサイトでエクスペリエンスのコンテンツを直接表示する方法を説明します。
title: Automated Personalization アクティビティでExperience Preview URLを使用するにはどうすればよいですか？
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ja#premium newtab=true" tooltip="Target Premium に含まれる機能を確認してください。"
feature: Automated Personalization
role: User
level: Intermediate
exl-id: 9f329b8a-5f86-4cae-a3be-eed24fa0a9cd
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '774'
ht-degree: 42%
---
# エクスペリエンスのプレビュー URL で Automated Personalization アクティビティのプレビューを行う {#experience-preview}

>[!BEGINSHADEBOX]

**このページ：** アクティビティが公開される前に、**[!UICONTROL Automated Personalization]** アクティビティのエクスペリエンス プレビューURLを生成して、サイト上のエクスペリエンスを表示する方法を説明します。

>[!ENDSHADEBOX]

[!DNL Target] [!UICONTROL Automated Personalization] アクティビティに対してエクスペリエンスプレビューURLを生成し、アクティビティがプレビューおよびQA目的で公開される前に、サイトでエクスペリエンスコンテンツを直接確認できます。 エクスペリエンスプレビューURLは、特定のエクスペリエンスを強制的に表示するためにターゲティングをバイパスします。

>[!NOTE]
>
>他のタイプの[!DNL Target] アクティビティのエクスペリエンス プレビューURLを作成できます。 しかし、プロセスは少し異なります。 詳しくは、[アクティビティ QA](/help/main/c-activities/c-activity-qa/activity-qa.md#section_1C59BAA247B247BDB125D1BE8EAD4547) を参照してください。

エクスペリエンスのプレビューURLを使用して、別のQA アクティビティを作成することなく、チームメンバーとエクスペリエンスを共有したり、ブラウザーや環境全体でQA エクスペリエンスを作成したりできます。 この機能は、サイトが複雑な場合や、セキュリティポリシーによりシミュレーターでサイトを表示できない場合に特に有用です。

1. [Automated Personalization アクティビティ](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity)を作成するか、アクティビティをクリックして開きます。

   エクスペリエンスをプレビューする場合は、アクティビティのステータスがアクティブである必要はありません。

1. アクティビティの概要ページで、3つの縦のドットをクリックし、**[!UICONTROL エクスペリエンス URLを表示]**&#x200B;をクリックします。

1. URL を確認または指定します。

   * [!UICONTROL Visual Experience Composer] （VEC）を使用している場合、アクティビティに指定したデフォルト URLが自動的に入力され、アクティビティ内の各エクスペリエンスにリンクが生成されます。 必要であれば、この URL を変更して、他の URL を追加できます。
   * [!UICONTROL &#x200B; フォームベースのExperience Composer]を使用している場合、デフォルトのURLは自動的に入力されません。 以前にエクスペリエンスのプレビューURLを作成していない場合は、**新しいURLを追加**&#x200B;をクリックします。 プレビューを確認するすべての URL と、各 URL の名前を指定する必要があります。

   複数の URL を追加できます。これは、複数ページのテストまたはテンプレートテストを実行しており、複数ページでアクティビティをプレビューする場合に便利です。

   モーダルウィンドウには、サイト上のエクスペリエンスへのリンクが表示され、[!DNL Target] VEC以外のエクスペリエンスの「真のプレビュー」が表示されます。 プレビューを共有するには、メッセージに表示されたリンクを共有する必要があります。 リンクをクリックしてから、結果として得られるURLをページからコピーすると、メッセージ内のリンクからページにアクセスする際にのみページが正しく表示されるパラメーターがURLに含まれているため、機能しません。 代わりに、モーダルウィンドウのテキストをコピーして、すべてのテキストを電子メールでチームに送信します。

1. 「**[!UICONTROL すべて生成]**」をクリックし、各エクスペリエンスをクリックしてプレビューします。

   その後、エクスペリエンスに変更を加える場合は、必ずモーダルウィンドウに戻り、**リンクを更新**&#x200B;をクリックして新しいリンクを取得し、チーム用の新しいプレビューリンクを生成してください。

   >[!NOTE]
   >
   >プレビューリンクは新しいタブで開かれます。ブラウザーのポップアップブロッカーを無効にする必要があります。

1. 各エクスペリエンスの名前をクリックしてアクティビティをプレビューします。

   ページが開き、アクティビティが表示されます。

1. 「**[!UICONTROL 完了]**」をクリックして、アクティビティの概要に戻ります。

## 注意点 {#example_9F2B333BC63143FF99AE331F57E8BA4C}

**エクスペリエンスのプレビューURLを生成しています**

* エクスペリエンスのプレビューURLは、エクスペリエンス間のトラフィック分割の影響を受けません。
* オーディエンスレベルのターゲット設定は、プレビューに影響しません。
* アクティビティごとに最大 300 個のエクスペリエンス URL を自動的に生成できます。 それ以降は、URL を手動で生成する必要があります。
* エクスペリエンスの数によっては、URL を生成するのに最大 5 分かかることがあります。 ダイアログを閉じないと、生成されたURLが失われます。
* 生成したプレビューリンクは、2 ヶ月間有効です。 それ以降は、プレビュー URL を再生成する必要があります。
* エクスペリエンスを変更するたびに再生成する必要があります。

**エクスペリエンスのプレビューURLの共有**

* ターゲットのオーディエンスに属していない場合でも、エクスペリエンスをプレビューすることができます。
* [!DNL Adobe Target]へのアクセス権を持たない同僚とエクスペリエンスのプレビューURLを共有できます。

**エクスペリエンスのプレビューURLを使用したエクスペリエンスの表示**

* ページが変更されていない限り、保存されたアクティビティのプレビュー機能を使用できます。
* アクティビティがアクティブか非アクティブかを問わず、エクスペリエンスのプレビューURLを使用できます。
* [!UICONTROL &#x200B; ドラフト &#x200B;] ステータスのエクスペリエンスはプレビューできません。
* レポートは、エクスペリエンスのプレビューURLを表示しても影響を受けません。

**エクスペリエンスのプレビューURLのトラブルシューティング**

* ブラウザーのキャッシュが原因で、新しいタブにプレビューを表示できない場合、2 ～ 3 回更新してみるか、リンクをコピーして新しいブラウザー、新しいセッションまたはプライベートブラウザーモードで開きます。

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-experience-preview.md}}
