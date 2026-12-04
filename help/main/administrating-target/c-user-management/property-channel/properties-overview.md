---
keywords: ユーザーの追加;プロジェクト;ユーザーグループ;プロパティ;ワークスペース;プロパティの管理;プロパティ;at_property;役割;権限
description: Adobe Targetにユーザーを追加する方法、ワークスペース、ユーザーグループ、プロパティを作成する方法、実装を更新する方法、役割と権限を指定する方法について説明します。
title: Enterprise 権限の設定
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ja#premium newtab=true" tooltip="Target Premium に含まれる機能を確認してください。"
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 6494fc86-d2d3-4382-9d2e-63be435ba935
TQID: https://experienceleague.adobe.com/hMnPeT5NMMeNPLRdTtgcikwXWxcEjuMtycy1RNBi0Q4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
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
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1396'
ht-degree: 22%
---
# Enterprise 権限の設定 {#configure-enterprise-permissions}

>[!BEGINSHADEBOX]

**このページで：** ユーザーの追加、ワークスペース、ユーザーグループ、およびプロパティの作成、`at_property` パラメーターを使用した実装の更新、[!DNL Target Premium]の役割と権限の指定の方法について説明します。

>[!ENDSHADEBOX]

プロパティを作成し、ユーザーの役割と権限を割り当てるには、[!DNL Adobe Admin Console for Enterprise]と[!DNL Target] UIのタスクが必要です。 次の表に、これらのタスクを実行した順序を示します。 以下の節では、各タスクについて説明します。

>[!NOTE]
>
>プロパティと権限の機能は [Target Premium](/help/main/c-intro/intro.md#premium) ソリューションの一部です。 [!DNL Target Premium] ライセンスのない [!DNL Target Standard] では利用できません。

| タスク | で実行 |
|---|---|
| [手順1: ユーザーの追加（オプション） &#x200B;](#add-users) | [!DNL Adobe Admin Console for Enterprise] |
| [手順2: ワークスペース （製品プロファイル）の作成](#create-workspace) | [!DNL Adobe Admin Console for Enterprise] |
| [手順3: ユーザーグループの作成（オプション） &#x200B;](#create-user-groups) | [!DNL Adobe Admin Console for Enterprise] |
| [手順4: プロパティの作成](#create-properties) | [!DNL Target] UI |
| [手順5: `at_property` パラメーター](#update-implementation)を含めるように実装を更新します | [!DNL Target] UI、at.js関数、または[!DNL Adobe Experience Platform]のタグ |
| [手順6：役割と権限の指定](#specify-roles) | [!DNL Adobe Admin Console for Enterprise] |

## Admin Console へのアクセス {#access-console}

[!DNL Adobe Admin Console for Enterprise]で実行されるタスクには、コンソールへのアクセスが必要です：

1. 次のいずれかの方法を使用します。
   * [!DNL Adobe Target]で、**[!UICONTROL 管理]** > **[!UICONTROL プロパティ]** > **[!UICONTROL プロパティをワークスペースに割り当て]**&#x200B;をクリックします。
   * [https://adminconsole.adobe.com/enterprise](https://adminconsole.adobe.com/enterprise/)に移動し、まだログインしていない場合は、Adobe IDでログインします。
1. [!DNL Admin Console for Enterprise]へのアクセス権が複数の組織に存在する場合は、上部のナビゲーションバーの右隅にあるユーザーアバターをクリックし、目的の組織を選択します。

## 手順1：ユーザーの追加（オプション） {#add-users}

新しい&#x200B;**[!UICONTROL プロパティ]**&#x200B;機能を使用する場合、すべてのユーザー管理を[!DNL Adobe Admin Console for Enterprise]で実行する必要があります。 [!DNL Target]の既存のユーザーはすべて[!DNL Target]から[!DNL Admin Console for Enterprise]に移行されます。

1. [Admin Console](#access-console)で、ページの上部にある「**[!UICONTROL ユーザー]**」タブをクリックし、「**[!UICONTROL ユーザーを追加]**」をクリックして、新しいユーザーを作成するか、既存のユーザーを編集します。
1. 「[Experience Cloudのユーザーとグループの管理](https://helpx.adobe.com/jp/enterprise/help/users.html)」の手順に従います。

## 手順2：ワークスペースの作成（製品プロファイル） {#create-workspace}

ワークスペース（製品プロファイル）を使用すると、組織は特定のユーザーセットを特定のプロパティセットに割り当てることができます。 多くの点で、ワークスペースは [!DNL Analytics] のレポートスイートに似ています。

組織は、エンタープライズ権限機能の利用を開始できます。これには、[!DNL Admin Console]内に新しいワークスペースを作成し、これらのワークスペースに[!DNL Target]個のプロパティを割り当て、ユーザーを「デフォルトのWorkspace」設定からこれらの新しいアクセス制限ワークスペースに移動します。 顧客はこれらのワークスペースを使用して、地域、事業部門、サイトセクション、その他の選択した方法ごとに、異なるチームのアクセスを分離できます。 ユーザーは複数のワークスペースに属すことができ、各ワークスペースで異なる役割を持つこともできます。

1. [!DNL Admin Console]で、**[!UICONTROL 製品]**&#x200B;をクリックし、目的の製品の名前を選択します。

   ![ワークスペース](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. 目的のワークスペース（製品プロファイル）を作成します。

   * **デフォルトアクセス：**&#x200B;既存のすべてのアクティビティは、「デフォルトアクセス」と呼ばれる単一のプロジェクトに結合されます。 これは、顧客には影響しません。 すべてのユーザーの役割および機能は、この変更より前とまったく同じように残ります。

     [!DNL Adobe Experience Manager]（AEM）、[!DNL Adobe Mobile Services] および [!DNL Target Classic] を使用して作成されたすべてのアクティビティも、「デフォルトアクセス」ワークスペースの一部です。 現在、プロジェクトを「デフォルトアクセス」から別のプロジェクトに移動することはできません。

   * **新しいワークスペース （製品プロファイル）:**&#x200B;新しい権限機能の利用を開始するには、[!DNL Admin Console for Enterprise]内に新しいワークスペースを作成し、[!DNL Target] プロパティをワークスペースに割り当てます。

1. [製品設定の作成と管理](https://helpx.adobe.com/jp/enterprise/help/manage-products-and-configurations.html)の手順に従います。

>[!NOTE]
>
>ワークスペースの設定について詳しくは、この記事の最後にあるトレーニングビデオを参照してください。

### ワークスペース IDの取得 {#workspace-id}

[Target API](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html?lang=ja){target=_blank}のエンタープライズ権限を活用するには、ワークスペース IDを渡す必要があります。

1. [Adobe Admin Console](https://adminconsole.adobe.com)で、「**[!UICONTROL 製品]**」タブをクリックし、左側のメニューの製品をクリックしてPLC （ワークスペース）リストを表示します。
1. 目的のPLC （ワークスペース）をクリックし、次に示すように、URLに「プロファイル」 IDを配置します。

   ![ワークスペース ID](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-id-newest.png)

## 手順3：ユーザーグループの作成（オプション） {#create-user-groups}

開発者、アナリスト、マーケター、経営陣などのユーザーグループを作成し、複数のAdobe製品およびワークスペースに権限を割り当てることができます。 新しいチームメンバーの割り当てAdobeの各製品に適切な権限をすべて割り当てることは、チームメンバーを特定のユーザーグループに追加するのと同じくらい簡単です。

1. Admin Consoleで、ページの上部にある「**[!UICONTROL ユーザー]**」タブ/「**[!UICONTROL ユーザーグループ]**」をクリックして、新しいユーザーグループを作成するか、既存のグループを編集します。
1. [製品構成のユーザーとグループの管理](https://helpx.adobe.com/jp/enterprise/help/manage-products-and-configurations.html)の手順に従います。

## 手順4：プロパティの作成 {#create-properties}

プロパティは、任意の呼び出し（[!DNL Target]呼び出し、API呼び出しなど）を含むパラメーターとして特定の名前と値のペアを[!DNL Target]に追加することで有効になります。 プロパティは特定のチャネル（Web、モバイル、電子メール、API/その他）に属します。

1. [!DNL Target]で、**[!UICONTROL 管理]** > **[!UICONTROL プロパティ]**&#x200B;をクリックして、**[!UICONTROL プロパティ]**&#x200B;のリストを表示します。
1. 「**プロパティを作成**」をクリックし、次のフィールドに入力します。

   * **プロパティ名（必須）:** プロパティのわかりやすい名前を指定します。
   * **説明：**（オプション）プロパティの説明を指定します。
   * **チャネル：** Web、モバイル、アプリ、電子メールまたはその他／API（例えばセットトップボックスや PlayStation コンソール）から、プロパティ用の目的のチャネルを選択します。

1. 「**[!UICONTROL コピー]**」をクリックして、コードをクリップボードにコピーします。 コードは[で使用されています。手順5: at_property パラメーター](#update-implementation)を含めるように実装を更新します。
1. 終了したら「**[!UICONTROL Save]**」をクリックします。

>[!NOTE]
>
>プロパティの作成について詳しくは、この記事の最後にあるトレーニングビデオを参照してください。

## 手順5:at_property パラメーターを含めるように実装を更新する {#update-implementation}

[!DNL Target] ユーザー権限機能を使用するには、[!DNL Target]にヒットしているすべての呼び出しに`at_property` パラメーターを追加する必要があります（[!DNL Target]呼び出し、API呼び出しなど）。

`at_property` パラメーターコードを取得するには：

1. [手順4: プロパティの作成](#create-properties)でクリップボードにコピーした実装コードを使用します。 そのコードが利用できない場合は、もう一度取得します。

   1. [!DNL Target]で、**[!UICONTROL 管理]** > **[!UICONTROL プロパティ]**&#x200B;をクリックして、**[!UICONTROL プロパティ]**&#x200B;のリストを表示します。
   1. 表示するプロパティの&#x200B;**[!UICONTROL 最終更新日]**&#x200B;列にマウスポインターを置き、**[!UICONTROL コード]** アイコン （![&#x200B; コードアイコン &#x200B;](/help/main/assets/icons/Code.svg)）をクリックします。

      ![プロパティホバーコード](/help/main/administrating-target/c-user-management/property-channel/assets/code_property_new.png)

   1. 強調表示された実装コードを右クリックして、クリップボードにコピーします。

1. 前の手順で取得した実装コードを使用して、[!DNL Target]実装を更新します。 [!DNL Target]実装を更新するには、いくつかの方法があります。 例えば、Web ページには次の方法を使用できます。

   * **[!DNL Adobe Experience Platform]:**&#x200B;内のタグの「カスタムパラメーター」を介して詳細については、[Mbox パラメーターの追加](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/target/overview.html?lang=ja#add-mbox-params)を参照してください。
   * **targetPageParamsAll （）関数を使用：** at.js参照の上の`<head>` タグに次のコードを配置します。

     ```javascript
     <script>
      function targetPageParamsAll() {
       return {
        "at_property": "5f8bd98b-1456-a84c-2a96-11s9b8e2b112"
       };
      }
     </script>
     ```

     at.jsでこれを行う方法について詳しくは、[targetPageParamsAll](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparamsall.html?lang=en){target=_blank}を参照してください。

## 手順6：役割と権限の指定 {#specify-roles}

1. Admin Consoleで、**[!UICONTROL Products]**&#x200B;をクリックし、目的の商品の名前を選択します。

   ![ワークスペース](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. 目的のプロファイルの名前（例：デフォルトのWorkspace）をクリックします。

   ![デフォルトのワークスペース](/help/main/administrating-target/c-user-management/c-user-management/assets/default-workspace-new.png)

1. 「**[!UICONTROL ユーザー]**」をクリックします。 「**[!UICONTROL ユーザー]**」タブには、そのワークスペース内のすべてのユーザーが表示されます。

   ![設定ユーザー](/help/main/administrating-target/c-user-management/c-user-management/assets/configuration_users-new-publisher.png)

1. **[!UICONTROL 製品の役割]**&#x200B;列の各ユーザーのドロップダウンリストを使用して、目的の権限の役割（承認者、編集者、オブザーバー、または発行者）を選択します。 各役割の説明については、[用語と定義](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms)を参照してください。

詳しくは、[Admin Consoleでの製品の権限と役割の管理](https://helpx.adobe.com/jp/enterprise/help/manage-permissions-and-roles.html)を参照してください。

## トレーニングビデオ {#training-videos}

以下のビデオは、この記事で説明した概念についてさらに詳しく説明しています。

>[!NOTE]
>
>[!DNL Target] **[!UICONTROL 管理]** メニューUI （旧称&#x200B;**[!UICONTROL セットアップ]**）は、パフォーマンスの向上、新機能のリリース時に必要なメンテナンス時間の短縮、製品全体でのユーザーエクスペリエンスの向上を目的として再設計されました。 次のビデオの情報は一般的に正しいですが、オプションは少し異なる場所にある場合があります。 更新されたビデオは間もなく投稿される予定です。

+++ Adobe Target ワークスペースの設定方法（6:55）

次の動画では、ワークスペースの作成方法を説明します。

* Adobe Target のインターフェイスから Adobe Admin Console にアクセスします（3 つの方法）
* Adobe Admin Consoleでワークスペースを設定します。
  * ユーザーをワークスペースに追加します
  * プロパティをワークスペースに追加します
* デフォルトのワークスペースの概要を説明します

>[!VIDEO](https://video.tv.adobe.com/v/3421733?captions=jpn)

+++

+++ Adobe Targetでプロパティを作成する方法（3:05）

このビデオでは、次のトピックについて説明します。

* [!DNL Adobe Target] インターフェイス内でプロパティを作成する方法
* プロパティ実装に含めるプロパティトークンの生成方法
* 3つの実装方法：
  * Web
  * モバイルアプリ
  * 電子メール、セットトップボックス、またはAPI呼び出し

>[!VIDEO](https://video.tv.adobe.com/v/18990/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-properties-overview.md}}
