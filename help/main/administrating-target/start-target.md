---
keywords: 管理;承認者の役割;承認者
description: Adobe Experience Cloudへの電子メールによる招待を受け取った後、Adobe Target管理者が実行する最初のタスクを実行します。
title: 管理者の最初の手順
feature: Administration & Configuration
role: Admin
level: Beginner
exl-id: b60236da-20ae-4bab-b261-6a33d2f70e23
TQID: 'https://experienceleague.adobe.com/GfadY-knTwzXCB-n1AZ9u3PtoAyJokn1OXu3elRhgXk'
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 5%
---
# 管理者の最初の手順 {#start-target}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;で、[!DNL Target]管理者が[!DNL Adobe Experience Cloud]への招待を受け取った後に最初に完了するタスクを学習します。

>[!ENDSHADEBOX]

最初のタスクは、招待を受け取り、招待を承認して[!DNL Target] アカウントをリンクし、**[!UICONTROL 承認者]**&#x200B;の役割を割り当てることです。 これらのタスクの後、[&#x200B; ユーザーの管理](/help/main/administrating-target/c-user-management/c-user-management/user-management.md)の説明に従って、[!DNL Target Standard]または[!DNL Target Premium]のユーザーを設定します。

アカウントのデフォルトを設定する準備ができたら、[Targetの管理の基本を学ぶ](/help/main/administrating-target/administrating-target.md)を参照してください。 UIで&#x200B;**[!UICONTROL 管理]**&#x200B;を見つける方法については、[UI](/help/main/c-intro/understand-the-target-ui.md)の理解を参照してください。 [!DNL Target] 

## [!DNL Target] に招待される {#get-invited}

[!DNL Adobe Admin Console]のシステム管理者は、管理者を招待して[!DNL Target]のユーザーとして追加する必要があります。 システム管理者は、1つ以上の役割に特化した製品プロファイル（ユーザーのグループ）にこれらを追加する必要があります。 両方のタスクは[Adobe Admin Console](https://adminconsole.adobe.com)で実行されます。

ステップバイステップのガイダンスについては、[Adobe Enterprise ドキュメントのユーザーと製品プロファイルの管理方法](https://helpx.adobe.com/jp/enterprise/using/users.html)を参照してください。

システム管理者がこれらの手順を完了すると、招待メールが送信されます。

## 招待の受諾 {#accept-invitation}

[!DNL Adobe Experience Cloud]への招待が届いた後、招待に同意してログインし、**[!UICONTROL エンドユーザー使用許諾契約]** （EULA）に同意します。

招待を承認し、[!DNL Target]を[!DNL Experience Cloud] アカウントにリンクするには、次の手順を実行します。

1. [!DNL Adobe Experience Cloud] への招待を受諾します。
1. プロンプトが表示されたら、まだ存在しない場合はAdobe IDを作成するか、既存のAdobe IDでログインします。
1. **[!UICONTROL 利用条件]**&#x200B;に同意します。
1. これまでに完了した手順の概要を確認し、**[!UICONTROL Experience Cloudに進む]**&#x200B;をクリックします。
1. [!DNL Adobe Experience Cloud]にログインし、**[!UICONTROL アカウントをリンク]**&#x200B;をクリックします。

   >[!NOTE]
   >
   >アカウントがリンクされていない場合、[!DNL Target]にアクセスできません。

   すべての&#x200B;**[!UICONTROL Experience Cloud]**&#x200B;製品がリンクページに表示されます。 「**[!UICONTROL ターゲットをリンク]**」をクリックし、[!DNL Target] ユーザー名とパスワードを入力します。
1. 「**[!UICONTROL Experience Cloudに進む]**」をクリックします。

   この時点では、リンクする権限を持つ製品プロファイルがまだ存在しない可能性があります。 システム管理者は[!DNL Adobe Admin Console]内のユーザーを割り当てることができます。
1. オプションで、[!DNL Adobe Experience Cloud]を紹介するビデオをご覧ください。
1. 権限を更新して製品を開くには、[!DNL Adobe Experience Cloud]からログアウトし、再度ログインします。

次のタスクは[承認者の役割を割り当てることです](#assign-approver)。

## 承認者の役割の割り当て {#assign-approver}

招待を受け入れてログインしたら、[!DNL Target]が[!DNL Experience Cloud] アカウントに表示されていることを確認し、[!DNL Target]に&#x200B;**[!UICONTROL 承認者]**&#x200B;の役割を割り当てます。

ガイダンスは、組織のライセンスによって異なります。

* [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905) ライセンスについては、[役割と権限の指定方法](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions)を参照してください。
* [Target Premium](/help/main/c-intro/intro.md#premium) ライセンスについては、[手順6：役割と権限の指定](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#specify-roles)を参照してください。



{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-start-target.md}}
