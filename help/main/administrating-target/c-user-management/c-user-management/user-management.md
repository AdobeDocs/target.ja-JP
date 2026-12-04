---
keywords: ユーザーの追加;ユーザーの管理;ユーザー権限
description: '[!DNL Adobe Admin Console]を使用して、[!DNL Adobe Target Standard]のユーザーとその権限および権限を管理する方法について説明します。'
title: ユーザーの管理
feature: Administration & Configuration
role: Admin
level: Beginner, Intermediate
exl-id: 535c28c7-179d-4edc-b140-880b9dfe1d59
TQID: https://experienceleague.adobe.com/DdNQ81TpmyIRuPkmy4OIOq43CXwaMtm-uH2HtPjdx10
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cd7b6938-5837-4ee0-9790-5840997133d9
    internal-label: User management
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '1007'
ht-degree: 19%
---
# ユーザーの管理 {#manage-users}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;組織に適用されるユーザー管理手順の見分け方と、ユーザーの追加、ユーザーグループの作成、[!DNL Adobe Admin Console]の[!DNL Target Standard]に対する役割と権限の割り当て方法について説明します。

>[!ENDSHADEBOX]

ユーザーが追加され、その権限は[!DNL Adobe Admin Console]で管理されます。 手順は組織のライセンスによって異なります：[!DNL Target Standard]はユーザーを管理し、[!DNL Target Premium]はエンタープライズ **[!UICONTROL プロパティ]**&#x200B;と&#x200B;**[!UICONTROL 権限]**&#x200B;を管理します。

{{permissions-update}}

>[!NOTE]
>
>**[!UICONTROL プロパティ]**&#x200B;および&#x200B;**[!UICONTROL 権限]**&#x200B;機能は、[!DNL Target Premium] ソリューションの一部として利用できます。 [!DNL Target Premium] ライセンスのない [!DNL Target Standard] では利用できません。 [!DNL Target] Premiumの高度な機能について詳しくは、[Target Premium](/help/main/c-intro/intro.md#premium)を参照してください。

## 適用される指示 {#license}

組織が標準ライセンスまたはプレミアムライセンスを持っているかどうかを確認するには、[!DNL Target] UIの上部にある&#x200B;**[!UICONTROL 管理]** リンクをクリックします。

| ライセンス | [!DNL Target] UIのタブ | 手順 |
|---|---|---|
| [!DNL Target Standard] | **[!UICONTROL ユーザー]** タブが表示されます（**[!UICONTROL 管理]** > **[!UICONTROL ユーザー]**）。 **[!UICONTROL プロパティ]** タブが表示されません（**[!UICONTROL 管理]** > **[!UICONTROL プロパティ]**）。 | このページの次のセクションの手順に従って、ユーザーを追加し、[!DNL Adobe Admin Console]で権限を割り当てます。 |
| [!DNL Target Premium] | **[!UICONTROL プロパティ]** タブが表示されます（**[!UICONTROL 管理]** > **[!UICONTROL プロパティ]**）。 **[!UICONTROL ユーザー]** タブが表示されません（**[!UICONTROL 管理]** > **[!UICONTROL ユーザー]**）。 | [&#x200B; エンタープライズユーザー権限](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)および[&#x200B; エンタープライズ権限](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md)の手順に従って、ユーザーを追加し、[!DNL Adobe Admin Console]で権限を割り当てます。 |

次の図は、[!DNL Target Premium] アカウントの&#x200B;**[!UICONTROL 管理]** ページを示しています。

![「管理」タブ](/help/main/administrating-target/assets/premium.png)

## [!DNL Target Standard]のユーザー {#standard-users}

[!DNL Target Standard] アカウントのユーザーと権限は、[!DNL Adobe Admin Console]で管理されます。 [!DNL Target] UIには現在のユーザーが一覧表示されますが、ユーザーはAdmin Consoleで追加および管理されます。

ユーザーと権限の管理について詳しくは、[製品とプロファイルの管理](https://helpx.adobe.com/jp/enterprise/using/manage-products-and-profiles.html)を参照してください。

[!DNL Adobe Target]を使い始める際には、ID （末尾はAdobe.com）が[!DNL Adobe Experience Cloud] アカウントに事前入力されます。 これらのIDは、[!DNL Adobe] チームのメンバー向けであり、新しいアカウントと[!DNL Adobe Target]の使用を支援できます。 サポートを受けるには、通常の方法でAdobe チームにお問い合わせください。

デフォルトでは、すべての[!DNL Target] ユーザーは&#x200B;**[!UICONTROL Observer]**&#x200B;権限で始まります。

管理者ユーザーは、**[!UICONTROL ユーザー]** リストで特定されます。 アクセスレベルを変更するには、システム管理者ユーザーのいずれかに連絡してください。

## [!DNL Target]でのユーザー情報の表示 {#view-users}

[!DNL Target] UIには、ワークスペースごとの役割と電子メールアドレスを含む現在のユーザーが一覧表示されます。 **[!UICONTROL ユーザー]** ページを表示するには、**[!UICONTROL 管理]** > **[!UICONTROL ユーザー]**&#x200B;をクリックします。

>[!NOTE]
>
>既存のユーザーを管理したり、新しいユーザーを追加したりするには、次の節で説明するように、**[!UICONTROL Adobe Admin Console]**&#x200B;を使用します。

## [!DNL Adobe Admin Console] へのアクセス {#access}

ユーザーを管理するタスクは[!DNL Adobe Admin Console]で実行されます。 コンソールにアクセスするには：

1. 次のいずれかの方法を使用します。
   * [!DNL Target]内から、**[!UICONTROL 管理]** > **[!UICONTROL ユーザー]** > **[!UICONTROL ユーザー管理]**&#x200B;をクリックします。
   * [https://adminconsole.adobe.com/enterprise/](https://adminconsole.adobe.com/enterprise/)に移動し、まだログインしていない場合は、Adobe IDでログインします。
1. [!DNL Admin Console for Enterprise]へのアクセス権が複数の組織に存在する場合は、上部のナビゲーションバーの右隅にあるユーザーアバターをクリックし、目的の組織を選択します。

## ユーザーの追加 {#add-users}

ユーザー管理操作は、すべて [!DNL Adobe Admin Console for Enterprise] で実行する必要があります。 [!DNL Target]の既存のユーザーはすべて[!DNL Target]から[!DNL Admin Console for Enterprise]に移行されます。

1. [Admin Console](#access)で、**[!UICONTROL Users]** > **[!UICONTROL Users]**&#x200B;をクリックして、新規ユーザーを作成するか、既存のユーザーを編集します。
1. 「[Experience Cloudのユーザーとグループの管理](https://helpx.adobe.com/jp/enterprise/help/users.html)」の手順に従います。

## ユーザーグループの作成 {#user-groups}

開発者、アナリスト、マーケター、エグゼクティブなどのユーザーグループを作成し、複数の[!DNL Adobe]製品とワークスペースに権限を割り当てることができます。 新しいチームメンバーに異なる[!DNL Adobe]製品に対するすべての適切な権限を割り当てることは、チームメンバーを特定のユーザーグループに追加するのと同じくらい簡単です。

1. [Admin Console](#access)で、**[!UICONTROL ユーザー]**/**[!UICONTROL ユーザーグループ]**&#x200B;をクリックして、新しいユーザーグループを作成するか、既存のグループを編集します。
1. 「[Experience Cloudのユーザーとグループの管理](https://helpx.adobe.com/jp/enterprise/help/users.html)」の手順に従います。

## 役割および権限の指定 {#roles-permissions}

システム管理者のみ、[!DNL Target] のユーザーの役割を指定できます。 例えば、**[!UICONTROL Standard]**&#x200B;の承認者ユーザーは、[!DNL Experience Cloud]の管理者権限を持たずに、オブザーバーを承認者に変更することはできません。

システム管理者ユーザーはシステムにユーザーを追加する必要があります。 ユーザーは自動的には追加されません。 ユーザーのアカウントを登録する前に、[!DNL Experience Cloud] から招待メールを送信して、メールアドレスを確認する必要があります。

>[!NOTE]
>
>[!DNL Target]のアクティビティを表示するには、少なくとも&#x200B;**[!UICONTROL Observer]**&#x200B;の役割を持つワークスペースにユーザーを直接割り当てる必要があります。 ユーザーグループだけでは課題に対処できません。 通常、デフォルトのワークスペースへのアクセス権をユーザーに付与することをお勧めします。

1. [Admin Console](#access)で、**[!UICONTROL 製品]**&#x200B;をクリックし、目的の製品の名前を選択します。
1. 目的のワークスペース（デフォルトのワークスペースなど）をクリックします。

   「**[!UICONTROL ユーザー]**」タブには、そのワークスペース内のすべてのユーザーが表示されます。

1. **[!UICONTROL Product Role]**&#x200B;列の各ユーザーのドロップダウンリストを使用して、目的の権限ロール（**[!UICONTROL 承認者]**、**[!UICONTROL 編集者]**、**[!UICONTROL オブザーバー]**、または&#x200B;**[!UICONTROL 発行者]**）をSelectします。

   | 役割 | 説明 |
   |---|---|
   | **[!UICONTROL 承認者]** | アクティビティの作成、編集、アクティブ化、停止ができます。 |
   | **[!UICONTROL 編集者]** | アクティビティの作成および編集（アクティブでない場合に限る）はできますが、アクティビティの開始を承認することはできません。 |
   | **[!UICONTROL オブザーバー]** | アクティビティを表示できますが、作成または編集はできません。 |
   | **[!UICONTROL 発行者]** | **[!UICONTROL Observer]**&#x200B;の役割と同様です（アクティビティを表示できますが、作成または編集することはできません）。 ただし、**[!UICONTROL 発行者]**&#x200B;の役割には、アクティビティをアクティブ化するための追加の権限があります。 |

詳しくは、[Admin Consoleでの製品の権限と役割の管理](https://helpx.adobe.com/jp/enterprise/help/manage-permissions-and-roles.html)を参照してください。

## ユーザー管理のトラブルシューティング {#troubleshoot-user-management}

この節では、[!DNL Target]でユーザーを管理する際に発生する可能性がある問題とその原因について説明します。

* **招待されたユーザーがユーザーリストに表示されません。**

  [!DNL Target]に招待されたユーザーは、ユーザーが[!DNL Adobe Experience Cloud] アカウントでログインしてから[!DNL Target Standard]または[!DNL Target Premium]にログインするまで、**[!UICONTROL ユーザー]** リスト （**[!UICONTROL 管理]** > **[!UICONTROL ユーザー]**）に表示されません。

## トレーニングビデオ {#training-video}

+++ Adobe Target ワークスペースの設定方法

次のトピックについて説明します。

* Adobe Target インターフェイスから Adobe Admin Console へのアクセス（3 つの方法）
* Adobe Admin Consoleでワークスペースを設定します。
  * ユーザーをワークスペースに追加します
  * プロパティをワークスペースに追加します
* デフォルトのワークスペースの概要を説明します

[!DNL Target] **[!UICONTROL 管理]** メニューUI （旧称&#x200B;**[!UICONTROL セットアップ]**）は、パフォーマンスの向上、新機能のリリース時に必要なメンテナンス時間の短縮、製品全体でのユーザーエクスペリエンスの向上を目的として再設計されました。 次のビデオの情報は一般的に正しいですが、オプションは少し異なる場所にある場合があります。 更新されたビデオは間もなく投稿される予定です。

>[!VIDEO](https://video.tv.adobe.com/v/3421733?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-c-user-management-user-management.md}}
