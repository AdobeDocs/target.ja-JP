---
keywords: mbox;mbox3rdPartyId;プロファイル同期;PCID
description: メンバーシップ ID や組織のロイヤルティプログラムなど、組織の訪問者 ID である mbox3rdPartyId の使用方法を説明します。
title: mbox3rdPartyId にリアルタイムプロファイル同期を使用する方法
feature: Audiences
role: Developer
level: Intermediate, Experienced
exl-id: ed409225-fa35-49da-87d1-1770221f2ae0
TQID: https://experienceleague.adobe.com/72tenrUdLD52p36hO1O70-zhr1Cg0jTVLfKXUR7iNhU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '781'
ht-degree: 31%
---
# mbox3rdPartyId のリアルタイムプロファイル同期 {#real-time-profile-syncing}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Target]が`mbox3rdPartyId`でログインした訪問者のプロファイルをどのように結合するか、顧客IDを[!DNL Target]に送信する方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target]の`mbox3rdPartyId`は、会社のロイヤルティプログラムのメンバーシップ IDなど、会社の訪問者IDです。

訪問者が会社のサイトにログインすると、通常、会社はアカウント、ロイヤルティカード、メンバーシップ番号、または訪問者の該当するその他の識別子に関連付けられたIDを作成します。

訪問者が [!DNL Target] が有効なページにアクセスすると、その訪問者に [!DNL Target] PCID が割り当てられます。 その後、訪問者がログインし、実装が`mbox3rdPartyId`を[!DNL Target]に渡した場合、[!DNL Target]はその訪問者の`mbox3rdPartyId`を[!DNL Target]のPCIDに接続します。

## プロファイルの結合方法 {#how-merged}

次のルールは、訪問者のPCIDと`mbox3rdPartyId`が接続されている場合に適用されます。

* アップデートは5～10分ごとにプロファイルストアと同期されます。
* 訪問者のセッションが終了すると、結合データは`mbox3rdPartyId`に関連付けられている以前のデータに置き換わり、その訪問者のアクションの完全な記録が作成されます。
* 両方のIDに同じ属性が存在する場合、`mbox3rdPartyId`に保存されている属性は、PCIDから属性を上書きします。 例えば、PCIDにcategory=hatsがあり、`mbox3rdPartyId`にcategory=skisがある、または訪問者がログインする前にエクスペリエンス Aを見たが、エクスペリエンス Bは`mbox3rdPartyId`に保存されます。
* ログイン前に訪問者がいたアクティビティまたはエクスペリエンスとは異なるアクティビティまたはエクスペリエンスが `mbox3rdPartyId` に格納されている場合、その訪問者はログイン後に `mbox3rdPartyId` のアクティビティとエクスペリエンスに移動します。

| PCID（ログインなし） | mbox3rdPartyId（ログインしている） | 結合されて mbox3rdPartyId に保存 |
|---|---|---|
| category=hats | category=skis | category=skis |
|   | store=94103 | store=94103 |
| アクティビティ 1、エクスペリエンス A | アクティビティ 1、エクスペリエンス B | アクティビティ 1、エクスペリエンス B |
| アクティビティ 1 |  | アクティビティ 1 |

訪問者がログアウトしても、結合されたプロファイルは維持されます。

## その他のIDに関する制限 {#limitations}

認証済み（ログイン）ユーザーと未認証ユーザーを区別するには、mbox3rdPartyIDの代わりに[!DNL Adobe Experience Cloud Identity Service] （ECID）を使用します。 ユーザーと mbox3rdPartyID を関連付けたら、ログアウト後も、そのユーザーとの関連付けは維持されます。

[!DNL Adobe Analytics]目標は、[!DNL Adobe Experience Cloud] ID （ECID）が変更された場合（例えば、訪問者がデバイスを変更した場合）には追跡されません。[!DNL Target] プロファイルはmbox3rdPartyIdに基づいて結合され、アクティビティ情報が残っている場合があります。 同じECIDで識別された訪問者（同じデバイスでページにアクセスする訪問者）の場合、[!DNL Analytics for Target] （A4T）は期待どおりに動作する必要があります。

## 注意点 {#considerations}

### 複数のmboxを含むページ {#several-mboxes}

ページに複数のmboxが含まれ、一部のmboxのみが使用されている場合、[!DNL Target]には、各訪問者リクエストに対する個別の訪問者プロファイル/コンテキストがありません。 `3rdPartyID`&#x200B;`3rdPartyID` コンテキストは、PCID コンテキストよりも優先されます。 1つのmboxが`3rdPartyId`を渡すだけで、そのコンテキストがPCIDよりも優先されます。

例えば、訪問者がログインする前にページにアクセスし、エクスペリエンスを閲覧したとします。 グローバル mbox は `3rdPartyID` を使用しません。 ログイン後、訪問者には子 mbox を持つ 3 つのエクスペリエンス（一部は `3rdPartyID` を使用）のいずれかが表示されます。 訪問者は、サイトの様々なページを訪問してから、戻るボタンを使用してログイン前にアクセスしたメインページに戻り、様々なエクスペリエンスを表示します。 このシナリオでは、グローバル mbox は `3rdPartyID` を渡しませんが、1 つ以上の子 mbox から渡されています。 `3rdPartyID` が PCID よりも優先されています。

### 顧客IDを[!DNL Target]に送信 {#send-customer-ids}

訪問者の顧客IDは、次の2つのアプローチを使用して[!DNL Target]に送信できます。

| | `mbox3rdPartyId`/`thirdPartyId` | `setCustomerId`/`customerIds` |
| --- | --- | --- |
| **パラメーター名** | `mbox3rdPartyId`は、`targetPageParams`または`targetPageParamsAll`を使用する場合のパラメーター名です。 `thirdPartyId`は、配信API ペイロードで直接設定されたパラメーター名です。 | `setCustomerId`は、ページでVisitorAPI.jsが使用可能な場合に、クライアントサイド（ブラウザー）実装で使用できる関数です。 `customerIds`は、通常サーバーサイドまたはIOT （モノのインターネット）実装で、Delivery API ペイロードで直接設定される場合に使用されるパラメーター名です。 |
| **IDの数** | このパラメーターで送信できる値は1つだけです。 | 複数のIDをリストとして送信できます。 [!DNL Target]は、TnT IDごとに1つの顧客IDのみをサポートしているため、既知のエイリアス（顧客属性UIで設定されたエイリアス）を使用して、リスト内の最初のIDを使用します。 |
| **使用するタイミング** | [!DNL Target]が唯一の[!DNL Adobe Experience Cloud] ソリューションであり、顧客属性が使用されていない場合。 | それ以外のすべての場合は、`setCustomerId`/`customerIds`を使用して顧客IDを送信します。 |

>[!IMPORTANT]
>
>1人の訪問者に対して両方のアプローチを同じ意味で使用すると、未認証プロファイルと認証済み[!DNL Target] プロファイルの誤ったプロファイル結合が発生する可能性があります。
>
>Adobeでは、`mbox3rdPartyId`/`thirdPartyId`と`setCustomerID`/`customerIds`の両方を同時に使用することはお勧めしません。
>
>両方のアプローチを同じ意味で使用する必要がある場合は、`setCustomerID`/`customerIds`によって使用されるリストの最初のIDが`thirdPartyId`/`mbox3rdPartyId`によって使用されるものであり、その逆もまた同様であることを確認してください。

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-3rd-party-id.md}}
