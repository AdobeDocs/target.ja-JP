---
keywords: 統合;役割;ユーザー権限;admin console
description: 既存のAdobe I/O統合に、Adobe Targetで目的の役割を持つすべてのワークスペースへのアクセス権を付与する方法について説明します。
title: ワークスペースに対する Adobe I/O 統合のアクセス権の付与と役割の割り当て
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ja#premium newtab=true" tooltip="Target Premium に含まれる機能を確認してください。"
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 62f6399f-c590-470c-ac3b-e0c84db63112
TQID: 'https://experienceleague.adobe.com/8WUCeb4ztjDdWUEtawLYeC-4FDgn1SiGarmS1hqGNgI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '397'
ht-degree: 21%
---
# ワークスペースに対する Adobe I/O 統合のアクセス権の付与と役割の割り当て {#grant-io-access}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;既存のAdobe I/O統合に組織のワークスペースへのアクセス権を付与し、[!DNL Target Premium]で役割を割り当てる方法を説明します。

>[!ENDSHADEBOX]

**[!UICONTROL エンタープライズ権限]**&#x200B;では、[!DNL Target]人のお客様が単一の組織を使用できますが、それを異なるチームまたはワークフロー用のワークスペースに分割できます。 この機能は、チーム間で最適化プログラムを効果的に拡張するのに役立ちます。

>[!NOTE]
>
>プロパティと権限の機能は [Target Premium](/help/main/c-intro/intro.md#premium) ソリューションの一部です。 [!DNL Target Premium] ライセンスのない [!DNL Target Standard] では利用できません。

## 必要なアクション {#action-needed}

すべてのワークスペースのリソース（アクティビティ、オーディエンス、オファー、レポート）に対するCRUD操作にAPIを現在使用しているお客様は、ユースケースに従って、すべてのワークスペースに対する既存のAdobe I/O統合アクセス権を、目的の役割を持つワークスペースに付与する必要があります。 これを行うには、[!DNL Adobe Admin Console]の各[!DNL Target] **[!UICONTROL 製品プロファイル]**&#x200B;を選択し、**[!UICONTROL 統合]** タブに統合を追加します。 9月のリリース以前は、すべての統合は、**[!UICONTROL 製品の役割]** ドロップダウンリストから選択したかどうかに関係なく、**[!UICONTROL 承認者]**&#x200B;のアクセス権を使用して操作されていました。 これで、目的の役割を選択できます。

>[!NOTE]
>
>このアクションが実行されない場合、2019年9月[!DNL Target] リリース以降は、組織が現在設定されている場合、アクセス制御がアクティブ化され、アクセスはデフォルトのワークスペースに制限されます。 事前に統合を設定する際に否定的な反応はないので、この変更を早く行うほど良くなります。 組織内のワークスペースの数に応じて、このプロセスは、必要な役割を持つワークスペースに既存の統合を追加するのに数回のクリックで完了します。

## アクセス権の付与と役割の割り当て {#grant-access}

1. **[Adobe Admin Console](https://adminconsole.adobe.com)**&#x200B;を開きます。

1. 「**[!UICONTROL 製品]**」タブをクリックし、目的の製品の名前を選択します。

   ![Adobe Admin Console で製品を選択](/help/main/administrating-target/c-user-management/property-channel/assets/io-choose-product.png)

1. 目的のワークスペース（製品プロファイル）を選択します。

   ![製品プロファイルを選択](/help/main/administrating-target/c-user-management/property-channel/assets/io-select-product-profile.png)

1. 「**[!UICONTROL 統合]**」タブをクリックします。

1. （条件付き）新しい統合を追加するには、**[!UICONTROL 統合を追加]**&#x200B;をクリックし、目的の統合を選択してから、**[!UICONTROL 保存]**&#x200B;をクリックします。

1. 「**[!UICONTROL 製品の役割]**」ドロップダウンリストから、そのワークスペースの目的の役割を選択します。 各役割の説明については、[用語と定義](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms)を参照してください。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-configure-adobe-io-integration.md}}
