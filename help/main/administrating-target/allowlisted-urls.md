---
keywords: 許可リスト；リモートオファー；管理；URL パターン；検証；アクティビティ；オファー；ワイルドカード；正規表現
description: 検証動作やアカウント全体の範囲など、Adobe Targetの管理セクションで、リモートオファーの許可リストに加えるURLを表示、検索、追加、削除する方法について説明します。
title: 許可リストに加えるURL
feature: Administration & Configuration
topic: Implementation
role: Admin
level: Intermediate
solution: Target
product: Target
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
# 許可リストに加えるURL {#allowlisted-urls}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、リモート オファーの許可リストに加えるされたURL パターンを表示、検索、追加、削除する方法について説明します。

>[!ENDSHADEBOX]

許可リストに加えるURLは、リモートまたはリダイレクトのオファーを使用する場合を含め、組織が[!DNL Adobe Target] エクスペリエンスを作成および実行できる信頼できるURL パターンを定義します。 このリストは、[&#x200B; ホスト管理](/help/main/administrating-target/hosts.md)および[環境](/help/main/administrating-target/environments.md)と並行して機能しますが、許可されているリモートオファーのURL パターンと関連する検証に特に適用されます。

許可リストに加えるURLを管理するには、**[!UICONTROL 管理]**/**[!UICONTROL 許可リストに加えるURL]**&#x200B;をクリックします。

![URL リスト、検索フィールドおよびURL コントロールを許可リストに加える](../administrating-target/assets/allowlist-1.png)するURL ページを追加しました

## 許可リストに加えるしたURLを管理 {#add-url}

メインテーブルには、1つの列に許可リストに加えるされた各パターンが一覧表示されます。 サポートされるエントリには、正確なURL、ワイルドカードパス、または組織がリモートエクスペリエンスに対して受け入れるその他のパターン形式を含めることができます。

URLを追加するには：

1. 「**[!UICONTROL URLを追加]**」をクリックします。

   ![](../administrating-target/assets/allowlist-2.png)

1. ダイアログで、組織が許可する必要があるURLまたはパターンを入力します。

   ![](../administrating-target/assets/allowlist-3.png)

1. 変更を保存します。

   パターンを許可リストに加えるした後、他の[!DNL Target]規則に従って、そのURLに依存するアクティビティとオファーを作成または実行できます。

リストを検索するには、**[!UICONTROL URLを検索]** フィールドを使用してテーブルをフィルタリングします。

URLを削除するには、不要になったパターンの行を見つけ、![削除](../administrating-target/assets/do-not-localize/Smock_Delete_18_N.svg) アイコンをクリックします。

![](../administrating-target/assets/allowlist-4.png)
