---
keywords: 概要およびリファレンス
description: Adobe Targetで訪問者プロファイルの有効期限が切れるタイミングと、プロファイルの有効期間を延長する方法について説明します。
title: 訪問者プロファイルの有効期間
feature: Audiences
role: Admin
level: Beginner
exl-id: 70cb5e3b-ed6d-450d-8c6e-f1bfe8d26e54
TQID: https://experienceleague.adobe.com/yMfacKgQthOmpfhFiuO-jGGPWZh5VrliOSi0TQ-uis0
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: fcc3eaa6fcd6182dba6efeb475fff9b44375b3fd
workflow-type: tm+mt
source-wordcount: '150'
ht-degree: 35%
---
# 訪問者プロファイルの有効期間 {#visitor-profile-lifetime}

>[!BEGINSHADEBOX]

**このページで：**&#x200B;訪問者プロファイルの有効期限が[!DNL Adobe Target]になるタイミングと、プロファイルの有効期間を延長する方法について説明します。

>[!ENDSHADEBOX]

デフォルトでは、[!DNL Adobe Target]の訪問者プロファイルは、その訪問者の非アクティブ状態が14日後に期限切れになります。 プロファイルの有効期間は、追加費用なしで90日まで延長できます。 この機能を拡張するには、[&#x200B; クライアントケアまたはAdobe コンサルタントにお問い合わせください](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C)。

プロファイルの有効期間を延長するには、新しい[!DNL Platform Web SDK] ファイルまたはat.js ファイルをダウンロードする必要はありません。

既存のプロファイルの有効期限はリセットされません：

* 以前の訪問者が 15 日間再訪しなかった場合は、プロファイルが期限切れになります。
* 以前の訪問者が元の 2 週間のプロファイルの有効期限が切れる前に再訪した場合は、プロファイルの有効期間が延長後のものにリセットされます。
* 新しい訪問者プロファイルには、延長後のプロファイル有効期間が適用されます。
