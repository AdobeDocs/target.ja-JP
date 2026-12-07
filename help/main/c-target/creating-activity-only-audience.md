---
keywords: オーディエンス、オーディエンスルール、オーディエンスの作成、オーディエンスの作成、アクティビティのみ、activity- only、アドホック
description: Adobe Targetで、1つのアクティビティでのみ使用されるアクティビティのみのオーディエンスを作成する方法について説明します。
title: アクティビティのみのオーディエンスの作成
feature: Audiences
role: User
level: Intermediate
exl-id: 5fe0507a-75d1-47bc-a941-8c8eeeaf3b75
TQID: https://experienceleague.adobe.com/IWQT8Lw7uXxY8znUlzOIB-92M2sdjvMj91Ut-gAvZVU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '499'
ht-degree: 15%
---
# アクティビティのみのオーディエンスの作成 {#activity-only-audience}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、1つのアクティビティでのみ使用されるオーディエンスを作成する方法と、アクティビティのみのオーディエンスを操作する際に考慮すべき点について説明します。

>[!ENDSHADEBOX]

アクティビティのみのオーディエンスは、アクティビティの作成中に[!DNL Adobe Target]の3段階のガイド付きワークフローで作成されます。 これらのアドホックオーディエンスは、同じアクティビティ内で再利用できますが、**[!UICONTROL オーディエンスライブラリ]**&#x200B;には保存されないので、他のアクティビティでは使用できません。

アクティビティのみのオーディエンスには次のようなメリットがあります。

* オーディエンスが1回だけ必要な場合に役立ちます。 **[!UICONTROL Audiences Library]**&#x200B;は、二度と使用されないオーディエンスで乱雑になっています。
* これらは&#x200B;**[!UICONTROL オーディエンスライブラリ]**&#x200B;には表示されないため、組織内の他のユーザーによる望ましくない変更から保護されます。

## アクティビティのみのオーディエンスの作成 {#create}

オーディエンスが1つのアクティビティでのみ必要な場合は、アクティビティのみのオーディエンスを作成します。これにより、**[!UICONTROL オーディエンスライブラリ]**&#x200B;に保存されず、組織内の他のユーザーが変更できないようにします。

1. [&#x200B; アクティビティ &#x200B;](/help/main/c-activities/activities.md)の作成中、**[!UICONTROL ターゲティング]** ページで、オーディエンスを選択し、右側のペインメニューから「**[!UICONTROL オーディエンスを置換]**」をクリックします。

   ![「オーディエンスを置換」オプション](assets/edit_audience.png)

1. 「**[!UICONTROL オーディエンスを作成]**」をクリックします。

1. 「**[!UICONTROL このアクティビティのみ]**」をクリックします。

   ![このアクティビティのみオプション &#x200B;](assets/activity-only-aud.png)

1. わかりやすいオーディエンスの名前を入力します。

1. 必要な属性をオーディエンスビルダーにドラッグ&amp;ドロップします。

   ルールを使用すると、サイト訪問者のサブセットにオーディエンスを制限できます。 各ルールタイプには、独自のパラメーターがあります。 詳しくは、「[&#x200B; オーディエンスのカテゴリ &#x200B;](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories)」を参照してください。

1. 「**[!UICONTROL Done]**」をクリックします。

## 注意点 {#considerations}

アクティビティのみのオーディエンスを使用する場合は、次の情報を考慮してください。

### アクティビティ限定オーディエンスの作成場所 {#where-created}

* アクティビティのみのオーディエンスは、**[!UICONTROL Visual Experience Composer]** （VEC）または&#x200B;**[!UICONTROL フォームベースのExperience Composer]**&#x200B;で作成できます。 この機能は、以前のバージョンの[!DNL Target]の絞り込みルールに置き換わります。
* 既存のアクティビティの絞り込みは、アクティビティのみのオーディエンスに移行されます。
* オーディエンスのタイプ（ライブラリまたはアクティビティのみ）は、オーディエンスの保存後に変更できません。

### ステータスと可視性 {#status}

* アクティビティのみのオーディエンスのステータスは&#x200B;**[!UICONTROL 使用済み]**&#x200B;または&#x200B;**[!UICONTROL 未使用]**&#x200B;です。 未使用のアクティビティのみのオーディエンスは、アクティビティが保存されるまで表示されます。 アクティビティの保存時にオーディエンスが未使用のままになっている場合、未使用のアクティビティのみのオーディエンスが削除されることを警告メッセージに示します。
* オーディエンス定義の詳細は、オーディエンスピッカーからアクセスできるポップアップカードで、オーディエンスを開かずに表示できます。

### オーディエンスを結合してルールを除外 {#combine-exclude}

* 複数のオーディエンスを[組み合わせ](/help/main/c-target/combining-multiple-audiences.md#combine-audiences)して、アクティビティのみのオーディエンスを作成できます。
* アクティビティのみのオーディエンスは、除外ルールをサポートしていません。 次の代替案では、除外ルールを使用できます。

  * [&#x200B; アクティビティのみのオーディエンスの代わりに、ライブラリオーディエンス &#x200B;](/help/main/c-target/c-audiences/create-audience.md)を作成して使用します。
  * [複数の](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) （最大20）ライブラリオーディエンスをアクティビティのみのオーディエンスに組み合わせます。 オーディエンスを組み合わせる場合、組み合わせたオーディエンスがアクティビティのみのオーディエンスとして保存されている場合でも、個々のライブラリオーディエンスのルールを含める/除外することができます。

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}
