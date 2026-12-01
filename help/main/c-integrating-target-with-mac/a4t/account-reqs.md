---
keywords: レポートソースとしてのAnalytics;a4t;A4T；要件
description: Analytics for [!DNL Target] （A4T）を使用して、Adobe [!DNL Target]でAdobe Analytics ベースのアクティビティを作成するために必要なユーザーアカウント要件を設定する方法について説明します。
title: ユーザー権限の要件
feature: Analytics for Target (A4T)
role: Admin
level: Intermediate
solution: Target,Analytics
exl-id: f56fc525-92da-4814-86c1-18b3a2765f37
TQID: 'https://experienceleague.adobe.com/SGNIoARqe3yN4WvKF4JPIp0t0JCMiSgj--zrjt-ZXJQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b87dcc30a1877e967df00cd358f7964be0956429
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 10%
---
# ユーザー権限の要件 {#a4t-permissions}

>[!BEGINSHADEBOX]

**このページ：** [!DNL Adobe Target] （A4T）で[!DNL Adobe Analytics] ベースのアクティビティを作成するためのユーザーアカウント要件について説明します。

>[!ENDSHADEBOX]

[!DNL Target]で[!DNL Analytics] ベースのアクティビティを作成するには、[!DNL Analytics] ユーザーアカウントと[!DNL Target] ユーザーアカウントの両方が必要です。 [!DNL Analytics] アクティビティが定義されているときにレポートスイートを選択するには、両方のアカウントを設定する必要があります。 次の表に、要件と、その後のセクションの概要を示します。

| 製品 | 要件 |
|---|---|
| [!DNL Adobe Experience Cloud] | [!DNL Analytics]と[!DNL Target] ユーザーアカウントはAdobe IDにリンクされており、ユーザーは[!DNL Analytics]と[!DNL Target]へのアクセス権を持つ1つ以上の[!DNL Experience Cloud] グループのメンバーです。 |
| [!DNL Adobe Analytics] | ユーザーはレポートスイートにアクセスでき、アクセスは[!DNL Web Services Access] グループに付与されます。 |
| [!DNL Adobe Target] | 追加の権限は必要ありません。 |

## Adobe Experience Cloud {#section_3931A2FAD38F4A4FA92CC77B92AF3F0D}

次のタスクは、ユーザーアカウントをリンクし、グループメンバーシップを設定します。 [!DNL Adobe Experience Cloud] [Admin Console](https://adminconsole.adobe.com)でそれらを記入してください。

### ソリューションアカウントをAdobe IDにリンクする

[!DNL Analytics]と[!DNL Target]のユーザーアカウントは、Adobe IDにリンクする必要があります。

詳しくは、[組織とアカウントリンク &#x200B;](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=ja)を参照してください。

### Experience Cloud グループのメンバーシップを設定します。

ユーザーは、[!DNL Analytics]および[!DNL Target]へのアクセス権を持つ1つ以上の[!DNL Experience Cloud] グループのメンバーである必要があります。

詳しくは、[Experience Cloud ユーザーと製品の管理](https://experienceleague.adobe.com/ja/docs/core-services/interface/administration/admin-tool-experience-cloud)を参照してください。

## Adobe Analytics {#section_8F404FDE9A634534AB0AA4CB3075582B}

特定のレポートスイートでA4Tを使用するには、ユーザーがそのレポートスイートにアクセスできる必要があり、アクセス権は[!DNL Web Services Access] グループに付与されている必要があります。 次の手順では、レポートスイートのアクセスを確認し、グループアクセスを設定します。

1. **[!UICONTROL Admin Console]**&#x200B;で、**[!DNL Analytics]**&#x200B;製品プロファイルをクリックし、**[!UICONTROL 権限]** タブをクリックします。 このタブには、プロファイルがアクセスできるレポートスイートが一覧表示されます。

1. [!DNL Target]で使用するレポートスイートが、ユーザーの製品プロファイルにリストされているレポートスイートのいずれかであることを確認します。

   次の図は、すべてのレポートスイートにアクセスできる製品プロファイルを示しています。

   ![Admin Console権限タブ &#x200B;](/help/main/c-integrating-target-with-mac/a4t/assets/permissions-tab.png)

1. **[!UICONTROL Web サービス アクセス]** グループへのアクセスを構成します。 このアクセスは、[!DNL Target]のレポートソースとして[!DNL Analytics]を使用するために必要です。

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-account-reqs.md}}
