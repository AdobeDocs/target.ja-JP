---
keywords: ちらつき，事前非表示，事前非表示，パーソナライゼーション，実装，ちらつき防止，VEC,visual experience composer
description: コンテンツの事前非表示で、アカウントレベルの設定、軽量ページライブラリ、アクティビティごとの制御を使用して、アクティブなAdobe Target パーソナライゼーションが変更されるリージョンのみを非表示にすることで、ちらつきを軽減する方法を説明します。
title: パーソナライズされた体験を実現するためのコンテンツの事前非表示
feature: Administration & Configuration
role: Admin
level: Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 97bd22453250c6025600854059d3d948781c4c63
workflow-type: tm+mt
source-wordcount: '594'
ht-degree: 1%
---
# パーソナライズされた体験を実現するためのコンテンツの事前非表示

訪問者がページを読み込むと、デフォルトのコンテンツが簡単に表示され、次に[!DNL Adobe Target]からパーソナライズされたコンテンツに置き換えられます。 この表示スイッチは&#x200B;**フリッカー**&#x200B;と呼ばれることが多く、パーソナライゼーションプログラムの一般的なエクスペリエンスの問題です。

コンテンツを事前に非表示にすることで、ページの読み込み中にアクティビティがパーソナライズするページの一部のみを非表示にすることで、ちらつきを管理できます。これにより、顧客のちらつきの軽減と空き画面の時間の削減を実現できます。

ここでは、アカウントのデフォルトからページの実装、アクティビティごとの選択まで、コンテンツの事前非表示がどのように機能するかをご紹介します。

1. アカウントのコンテンツの事前非表示を有効にして、グローバルデフォルトを設定します。 デフォルトではオフになっています。 [詳細情報](#content-pre-hiding-enable-account)

1. パーソナライゼーションアクティビティを実行するすべてのページの`<head>`にコンテンツ事前非表示ライブラリを追加します。

1. [!DNL Target]は、ライブ [!UICONTROL Visual Experience Composer]および[!UICONTROL 拡張Experience Composer] アクティビティからルールセットを構築します。 ルールセットには、配信が変更される可能性のあるセレクターと地域が一覧表示されます。

   [!UICONTROL &#x200B; フォームベースのコンポーザー] アクティビティ、カスタムコード、リダイレクトエクスペリエンスはサポートされていません。

1. ライブラリは、Adobe CDNからルールセットを取得し、パーソナライズされたコンテンツの読み込み中にのみ一致する要素を事前に非表示にします。

1. **[!UICONTROL 目標と設定]**&#x200B;では、個々のアクティビティに対して&#x200B;**[!UICONTROL コンテンツの事前非表示]**&#x200B;を無効にできますが、これはアカウントレベルで有効になっている場合に限られます。 [詳細情報](#content-pre-hiding-activity)

## インスタンスのコンテンツの事前非表示を有効にする {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>インスタンスのコンテンツ事前非表示を有効にするには、**管理者**&#x200B;である必要があります。

コンテンツの事前非表示は、有効にするまでインスタンスに対してオフになっています。 **[!UICONTROL 管理]** > **[!UICONTROL 実装]**&#x200B;を使用して、機能を有効にし、デフォルトを設定し、実装チームのダウンロードにアクセスします。

1. [!DNL Target]で、**[!UICONTROL 管理]** > **[!UICONTROL 実装]**&#x200B;をクリックします。

1. **[!UICONTROL コンテンツの事前非表示]** メニューから、「コンテンツの事前非表示」オプションを有効にします。

   ![](assets/content-pre-hiding-1.png)

1. 必要に応じて、**[!UICONTROL 事前非表示タイムアウト]**&#x200B;を秒単位で更新します。

1. 「**[!UICONTROL Save]**」をクリックします。 これにより、ちらつき管理設定がインスタンスに適用されます。

1. 有効になったら、**[!UICONTROL ダウンロード]**&#x200B;をクリックし、ページ `<head>`にファイルを追加して、[!DNL at.js]または[!DNL Web SDK]の前に読み込みます。 実装の手順について詳しくは、「[SDKのコンテンツの事前非表示](https://experienceleague.adobe.com/ja/docs/target-dev/developer/client-side/prehide-sdk)」を参照してください。

   ![](assets/content-pre-hiding-2.png)

これで、保存されたコンテンツの事前非表示とタイムアウト設定を、オプトインするアクティビティのデフォルトとして使用できるようになりました。

## アクティビティのコンテンツの事前非表示を有効にする {#content-pre-hiding-activity}

インスタンスの事前非表示を有効にして、各アクティビティで&#x200B;**[!UICONTROL 目標と設定]**&#x200B;で使用するかどうかを選択します。 事前非表示を有効にしたアクティビティは、公開時にターゲットとなる動作に含まれます。

次に、[!DNL Target]は、[!UICONTROL Visual Experience Composer] （VEC）で作成されたライブアクティビティから軽量ルールセットを作成し、配信が変更できるセレクターと領域を説明します。

アクティビティを作成または編集する場合：

1. 事前非表示オプションを有効にするアクティビティにアクセスします。

1. **[!UICONTROL アクティビティの編集]** ドロップダウンにアクセスし、**[!UICONTROL 目標と設定の編集]**&#x200B;を選択します。

   ![](assets/content-pre-hiding-3.png)

1. **[!UICONTROL コンテンツの事前非表示]** メニューから、「**[!UICONTROL コンテンツの事前非表示を有効にする]**」オプションを切り替えて、このアクティビティを事前非表示に設定または非表示にすることができます。

   ![](assets/content-pre-hiding-4.png)

1. 完了したら、**[!UICONTROL 保存して閉じる]**&#x200B;をクリックします。

アクティビティの公開時または非アクティブ化が完了すると、ルールセットが更新され、事前非表示が維持され、ローンチごとにページコードが編集されることなく、実際に配信されるものと一致します。

訪問者側では、ライブラリはページが読み込まれるたびにAdobe CDNからルールセットを取得し、パーソナライズされたコンテンツの準備が整うまで、必要な場合にのみ一致する要素を事前に非表示にします。

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}
