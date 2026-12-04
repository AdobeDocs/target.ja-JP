---
keywords: ホスト;ホスト;ホストグループ;トラブルシューティング;ベストプラクティス;ubox;リダイレクト;リダイレクト;ホワイトリスト;許可リスト;ブラックリスト;ブロックリスト
description: Adobe [!DNL Target]でweb サイトとプリプロダクション環境を整理し、管理を容易にし、レポートを分離する方法について説明します。
title: ホスト
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 31c661c0-686d-440e-ad58-864fb853b1c4
TQID: 'https://experienceleague.adobe.com/xgqNVseu3l-0JjsJuUp74zkyYDAs3klz1YllL64vHWo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 37%
---
# ホスト {#hosts}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Target]がホストを認識する方法、ホストの並べ替え、検索、削除を使用してホストを管理する方法、およびホストの一般的な問題をトラブルシューティングする方法について説明します。

>[!ENDSHADEBOX]

サイトとプリプロダクション環境を整理して、[!DNL Adobe Target]での管理と分離レポートを簡単に行うことができます。 ホスト管理の主な目的は、非アクティブなコンテンツが誤って web サイトに表示されるのを確実に防ぐことです。 ホスト管理では、レポートデータも[環境](/help/main/administrating-target/environments.md)ごとに分離されます。

ホストは、[!DNL Target] リクエストが行われる任意のドメインです。 Web サイトでは、通常、[!DNL Target] リクエストを送信する URL の `location.hostname` プロパティです。

デフォルトでは、[!DNL Target]は、[!DNL Target]要求を行い、[!DNL Target]応答を受信できるホストを制限しません。 新しいホストがリクエストを行うと、そのホストは自動的に機能します。 このプロセスにより、未知または予測できない様々なドメインに対するテストも可能になります。 この既定の動作を上書きするには、ホストまたはホストを設定して、[!DNL Target]で動作するブロックリストを制限します。

{{permissions-update}}

ホストを管理するには、**[!UICONTROL 管理]**／**[!UICONTROL ホスト]**&#x200B;をクリックします。

## ホストの認識 {#recognizing-hosts}

>[!NOTE]
>
>名前を変更しても、**[!UICONTROL 実稼動環境]**&#x200B;を削除できません。 この環境は、最終的なアクティブなアクティビティとテストが提供される場所であると仮定します。 このデフォルト環境では、非アクティブなキャンペーンの表示は許可されていません。

ホストを認識し、**[!UICONTROL ホスト]**&#x200B;リストに追加するには、次の条件を満たす必要があります。

* 少なくとも1つの[!DNL Target] リクエストがホストに存在する必要があります。
* ホスト上のページには、正確なat.js参照と[!DNL Target] リクエストまたは自動生成されたグローバル [!DNL Target] リクエストが必要です。
* [!DNL Target] リクエストを含むページは、ブラウザーで表示する必要があります。

ページを表示すると、ホストが&#x200B;**[!UICONTROL ホスト]**&#x200B;のリストに表示されます。 これにより、ホストを環境内で管理し、アクティビティとテストをプレビューして起動できます。 この説明は、個人で使用する開発サーバーも対象となります。

ホストが&#x200B;**[!UICONTROL ホスト]** リストに追加された後、ホストが認識されるようにするには、次の手順を実行します。

1. **[!UICONTROL 管理]**／**[!UICONTROL ホスト]**&#x200B;をクリックします。

   ![&#x200B; ホストメニュー](assets/hosts.png)

1. ホストがリストにない場合は、ブラウザーを更新します。

   デフォルトでは、新しく認識されたホストは&#x200B;**[!UICONTROL 本番]**&#x200B;環境に配置されます。 この&#x200B;**[!UICONTROL 本番]**&#x200B;環境は最も安全な環境です。なぜなら、本番環境に属するホストからは、非アクティブなアクティビティを表示できないからです。

1. 必要に応じて、**[!UICONTROL Move]** アイコン （![move アイコン &#x200B;](/help/main/assets/icons/MoveTo.svg)）をクリックして、ホストを&#x200B;**[!UICONTROL 開発]**、**[!UICONTROL ステージング]**、またはその他の環境に移動します。

1. **[!UICONTROL ホスト]**&#x200B;リストを並べ替えるには、任意の列ヘッダー（**[!UICONTROL 名前]**、**[!UICONTROL 環境]**、**[!UICONTROL 最終リクエスト]**）をクリックして、昇順または降順で並べ替えます。

1. **[!UICONTROL ホスト]**&#x200B;リストを検索するには、「**[!UICONTROL ホストを検索]**」ボックスに検索語を入力します。

1. **[!UICONTROL ホスト]**&#x200B;リストで「**[!UICONTROL 削除]**」アイコン（![削除アイコン](/help/main/assets/icons/DeleteOutline.svg)）をクリックします。

1. 「**[!UICONTROL 削除]**」をクリックして削除を確定します。

   >[!NOTE]
   >
   >削除されたホストで、[!DNL Target] リクエストを含むページが他のユーザーによって参照された場合、そのホストは再びリストに表示されます。

## 許可リストを作成 {#allowlist}

&lbrace;[!DNL Target] リクエストを[!DNL Target]に送信する権限を持つホスト （ドメイン）を指定します。 この場合、許可リストにないホストがリクエストを生成すると、許可されていない旨を記した承認エラーレスポンスが送信されます。

デフォルトでは、[!DNL Target] リクエストを含むホストは、**[!UICONTROL 本番]**&#x200B;環境の [!DNL Target] に登録され、アクティブで承認済みのすべてのキャンペーンへのアクセス権を持ちます。 このアプローチが望ましくない場合は、[!DNL Target] リクエストを行い、[!DNL Target]件のコンテンツを受け取る資格のある特定のホストを記録するために、{}許可リストに加えるを使用します。 すべてのホストは&#x200B;**[!UICONTROL ホスト]** リストに引き続き表示され、環境はこれらのホストをグループ化し、ホストがアクティブなアクティビティと非アクティブなアクティビティを表示できるかどうかなど、各ホストに異なるレベルを割り当てることができます。

>[!IMPORTANT]
>
>**セキュリティのベストプラクティス：** [!DNL Target]のUbox機能を使用する場合、この許可リストに加えるは、[&#x200B; リダイレクター](https://experienceleague.adobe.com/docs/target-dev/developer/implement-email/working-with-redirectors.html?lang=ja){target=_blank}が移動できるドメインのリストも制御します。 uboxが実装の一部である場合にリダイレクトが必要なドメインを追加します。 許可リストが未指定のままになっている場合、[!DNL Adobe]はリダイレクト URLを検証できず、潜在的な悪意のあるリダイレクトから保護できません。
>
>許可リストは、環境よりも優先されます。 ホストリストにホストが許可されているホストのみが表示されるように、「ホストを許可リストに加える」機能を使用する前にすべてのホストを消去します。 その後、ホストを目的の環境に移動できます。

許可リストを作成するには、次の手順を実行します。

1. **[!UICONTROL ホスト]**&#x200B;リストから、「**[!UICONTROL ホストを認証]**」をクリックします。

   ![&#x200B; ホストメニュー](assets/host_create.png)

1. 「**[!UICONTROL コンテンツ配信用に認証済みホストを有効にする]**」切替スイッチを有効に切り替えます。

1. 「**[!UICONTROL ホストが含まれる]**」ボックスに目的のホストを追加します。

   複数のホストをリストすることもできます。この場合、1 行に 1 つのホストが表示されます。

   ![&#x200B; ホストメニュー](assets/host_create_2.png)

1. [!DNL Target] リクエストを[!DNL Target]に送信できないホスト （ドメイン）のブロックリストを作成するには、**[!UICONTROL ホストが]**&#x200B;を含まないボックスに目的のホストを追加します。

   複数のホストをリストすることもできます。この場合、1 行に 1 つのホストが表示されます。

1. 「**[!UICONTROL 保存]**」をクリックします。

許可されていないホストで [!DNL Target] リクエストが行われた場合、`/* no display - unauthorized mbox host */` というレスポンスが返されます。

`mboxHost`がAPI呼び出しで渡されると、渡された環境の変換が記録されます。 環境が渡されない場合、この呼び出しでのホストは、デフォルトの&#x200B;**[!UICONTROL 本番]**&#x200B;になります。

>[!NOTE]
>
>**[!UICONTROL 認証済みホスト]**&#x200B;リストは、[!DNL Target] ホストとデフォルトのリダイレクトホストの両方に使用されます。 [!DNL Adobe Target] JavaScript SDK （at.js） *および*&#x200B;を使用するために承認されたすべての既存のドメインを追加し、uboxのデフォルトのリダイレクト URLで使用するすべてのドメインを追加します。 今後、同様のドメインが新しく出てきた場合は、そのドメインを許可リストに追加してください。


## ホストのトラブルシューティング {#troubleshooting-hosts}

ホストで問題が発生した場合は、次のトラブルシューティングのヒントをお試しください。

* **アカウントのリストにホストが表示されません。**

  * ブラウザーで&#x200B;**[!UICONTROL ホスト]** ページを更新します。
  * at.js の参照を含め、[!DNL Target] リクエストが正しいことを確認します。
  * そのホストでいずれかの [!DNL Target] リクエストを参照します。 ホスト上の[!DNL Target] リクエストがブラウザーでレンダリングされなかった可能性があります。

* **ランダムまたは不明なドメインがホスト リストに表示されます。**

  [!DNL Target]へのリクエストがドメインから行われた場合、つまりドメインがat.jsを呼び出した場合、ドメインがリストに表示されます。 例えば、あるweb ページを別のサーバーにコピーすると、そのドメインがリストに表示されます。 スパイダーエンジン、言語翻訳サイト、ローカルディスクドライブからのドメインも表示される場合があります。 リストされたドメインがチームが使用するドメインでない場合は、**[!UICONTROL 削除]**&#x200B;をクリックして削除します。

* **リクエスト [!DNL Target]は`/* no display - unauthorized mbox host */`を返します。**

  この応答は、リクエストが許可されていないホストで行われたことを意味します。 [許可リストの作成](#allowlist)を参照してください。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-hosts.md}}
