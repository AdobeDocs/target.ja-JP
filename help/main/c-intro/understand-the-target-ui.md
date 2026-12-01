---
keywords: target ユーザーインターフェイス；ユーザーインターフェイス；ui；お知らせ；イベント；通知
description: ユーザーインターフェイスを理解し、[!DNL Target]を最大限に活用するための詳細な情報へのリンクを見つけましょう。
title: '[!DNL Target] UIの使用方法を教えてください。'
feature: Overview
role: User
level: Beginner
exl-id: ce4c72b2-b635-406b-9830-650816445a64
TQID: 'https://experienceleague.adobe.com/oO4N94r8-ZP3Et-P0b-31zl3apkEhqlJLJUUOQmFGAg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 9cae5f17730b26a3c4f080bb63bbd4a25e4624e0
workflow-type: tm+mt
source-wordcount: '1443'
ht-degree: 24%
---
# [!DNL Target] UI について

ユーザーインターフェイスは、[!DNL Adobe Target] を最大限に活用できるよう、論理的かつユーザーにわかりやすい形式で配置されています。 次の概要は、[!DNL Target]について理解するのに役立ち、より詳細な情報と手順ごとの説明を示すリンクを提供します。

{{updated-ui}}

## [!DNL Target] UI ヘッダー

[!DNL Target] UIの上部にあるヘッダーには、ソリューションのさまざまな機能を操作するのに役立つタブとオプションが含まれています。 組織と[!DNL Adobe Experience Cloud]個のソリューションを切り替えたり、Beta プログラムに参加している場合はフィードバックを提供したり、AI アシスタントにアクセスしたり、ヘルプや通知を受け取ったり、[!DNL Adobe]個のプロファイルを管理したり、[!DNL Target]からログアウトしたりすることもできます。

![Target ヘッダー](/help/main/c-intro/assets/target-header.png)

左側のタブでは、[!DNL Target]のさまざまな機能にアクセスできます。これについては後で説明します。 タブについて説明する前に、右側のオプションについて説明します。

### [!UICONTROL 組織]

*組織*&#x200B;とは、管理者がグループおよびユーザーを設定し、[!DNL Adobe Experience Cloud] でのシングルサインオンを制御するために使用するエンティティです。 組織は、すべての [!DNL Experience Cloud] 製品およびソリューションをまたいだログイン会社のように機能します。 ほとんどの場合、組織は、会社名です。 ただし、会社は多数の組織を持つことができます。

会社に複数の組織がある場合は、[!UICONTROL 組織] ドロップダウンリストから目的の組織を選択します。

![組織ドロップダウンリスト](/help/main/c-intro/assets/organizations.png)

### [!UICONTROL Beta フィードバック &#x200B;]

（条件付き）公式の[!DNL Target] Beta プログラムに参加している場合は、[!UICONTROL Beta フィードバック &#x200B;] アイコンが表示される場合があります。

![Betaのフィードバックアイコン &#x200B;](/help/main/c-intro/assets/beta-feedback.png)

フィードバックの説明を入力し、該当するファイルまたはスクリーンショット、および必要に応じて追加の詳細を含め、**[!UICONTROL 送信]**&#x200B;をクリックします。

### [!DNL Coworker]

（条件付き）組織から[!DNL Coworker]を使用する権限が付与されている場合は、[!DNL Coworker] アイコンをクリックします。

詳しくは、「[Adobe Targetの共同作業スキル &#x200B;](/help/main/c-intro/coworker-skills.md)」を参照してください。

### ヘルプ

[!UICONTROL &#x200B; ヘルプ &#x200B;] アイコン （![&#x200B; ヘルプアイコン &#x200B;](/help/main/assets/icons/HelpOutline.svg)）をクリックすると、[!DNL Target]をより効果的に使用するために、情報、ビデオ、ブログなどにアクセスできます。 サポートチケットの作成、サポート電話番号の検索、Twitterでの質問、または[!DNL Target]に関するフィードバックの提供を行って、[!DNL Target] チームがどのように作業しているかを知らせることができます。

![ヘルプ](/help/main/c-intro/assets/help.png)

### リクエスト、通知、通知 {#notifications-announcements}

[!UICONTROL &#x200B; リクエスト &#x200B;]、[!UICONTROL 通知]および[!UICONTROL お知らせ] パネルを使用すると、すべての[!DNL Adobe Target]に関する最新情報を入手できます。 プロアクティブな通知により、[!DNL Adobe Experience Cloud]個のソリューションと[!DNL Target]個のイベントのステータスを常に把握できます。 プロアクティブ通知では、停止イベントおよびメンテナンスイベントを警告します。

ヘッダーの[!UICONTROL 通知] アイコン （![通知アイコン &#x200B;](/help/main/assets/icons/Bell.svg)）をクリックして、通知を表示します。

パネルには、[!UICONTROL &#x200B; リクエスト &#x200B;]、[!UICONTROL 通知]、[!UICONTROL 通知]のタブが含まれています。

![&#x200B; 通知 &#x200B;](assets/notifications.png)

以下の節では、各タブに関する情報と、通知と通知の設定方法について説明します。

#### [!UICONTROL &#x200B; リクエスト &#x200B;]

[!UICONTROL &#x200B; リクエスト &#x200B;] パネルで、[!DNL Adobe]製品とソリューション、同僚のユーザーとの共同作業、その他の関連する更新情報に関する重要な情報を受け取ります。

誰かがオブジェクトを承認またはオブジェクトへのアクセスを許可するリクエストを送信すると、そのリクエストは[!UICONTROL &#x200B; リクエスト &#x200B;] パネルに表示されます。

#### 通知 {#notifications}

[!DNL Target]件のイベント通知には、次のものが含まれます。

* **アクティビティ**：手動で、または開始日または終了日に達したことにより、アクティビティが承認または無効化されたときの、すべてのアクティビティタイプに関する通知。 通知には、アクティビティの名前と、アクティビティの概要ページへのリンクが含まれます。

  通知は設定可能で、デフォルトでは、[!DNL Target Premium] アカウントのアクティビティのワークスペースの製品管理者、発行者、承認者が受信します。 [!DNL Target Standard] アカウントの場合、すべてのパブリッシャーと承認者が通知を受信します。

  通知は、次のサンプルのようにフォーマットされています。

  * `Activity {target.activity.name} has been activated`

  * `Activity {target.activity.name} has been deactivated`

* **プロファイルスクリプト**: プロファイルスクリプトが手動または[!DNL Target]によってアクティブ化または非アクティブ化されたときの通知。

  通知は設定可能で、デフォルトでは、[!DNL Target Premium] アカウントと[!DNL Target Standard] アカウントの両方の製品管理者と承認者が受信します。

  通知は、次のサンプルのようにフォーマットされています。

  * `Profile Script {target.profileScript.name} has been activated`
  * `Profile Script {target.profileScript.name} has been deactivated`

* **おすすめフィード**: [!DNL Recommendations] フィードが手動または[!DNL Target]によってアクティブ化または非アクティブ化されたときの通知。 [!DNL Recommendations] フィードが失敗した場合も、通知が送信されます。

  通知は設定可能で、デフォルトでは、[!DNL Target Premium] アカウントの製品管理者と承認者が受信します。 [!DNL Recommendations]は[!DNL Target Premium]機能であり、[!DNL Target Standard]では使用できません。

  通知は、次のサンプルのようにフォーマットされています。

  * `Feed  {target.feed.name} has been activated`
  * `Feed {target.feed.name} has been deactivated`
  * `Feed {target.feed.name} has failed`
  * `Feed {target.feed.name} has failed to import from source`

個々の通知を読み取り済みとしてマークするには、目的の通知の上にカーソルを置き、[!UICONTROL 読み取り済みとしてマーク &#x200B;] （![読み取りアイコンとしてマーク &#x200B;](/help/main/assets/icons/CheckmarkCircle.svg)）アイコンをクリックします。 パネルの下部にある「[!UICONTROL 既読としてマーク &#x200B;]」または「[!UICONTROL すべてを表示]」をクリックすると、すべての通知を既読としてマークしたり、すべての通知を表示したりできます。

[!UICONTROL 一時停止] （![一時停止アイコン &#x200B;](/help/main/assets/icons/Clock.svg)）アイコンをクリックして、通知にカーソルを合わせると、再度通知するようにリマインダーを設定することもできます。 その後、通知を受け取るタイミングを5分、15分、1時間、または明日から選択できます。

#### 発表

プロアクティブ通知では、停止イベントおよびメンテナンスイベントを警告します。

詳しくは、[Adobe Status](https://status.adobe.com/ja) ページを参照してください。

### 通知と通知の設定

通知設定を編集するには：

1. [!UICONTROL 環境設定を編集] （![環境設定を編集アイコン &#x200B;](/help/main/assets/icons/Setting.svg)）アイコンをクリックし、左側のパネルの&#x200B;**[!UICONTROL 通知]**&#x200B;をクリックします。
1. **[!UICONTROL Target]**&#x200B;で、通知する方法を選択します。

   * [!UICONTROL &#x200B; アプリ内]
   * [!UICONTROL Email]
   * [!DNL Slack]

1. 優先度の高いカテゴリを選択します。

   >[!NOTE]
   >
   >[!DNL Target]に適用される通知カテゴリは、「[!UICONTROL 新しいリリース &#x200B;]」と「[!UICONTROL &#x200B; コンテンツの更新]」のみです。 その他のカテゴリは、他の[!DNL Adobe] ソリューションに適用されます。

1. ブラウザーにアラートを表示する通知を選択します。

   これらのアラートは、ブラウザーの右上隅に数秒間表示されます。 優先度の高いカテゴリ、すべてのカテゴリを表示するか、すべての通知ポップアップを非表示にするかを選択できます。 また、通知を閉じるまで通知を表示したままにするか、通知期間を設定できるかを設定することもできます。

1. 通知メールの受信頻度を選択します。

   * [!UICONTROL 電子メールを送信しない]
   * [!UICONTROL &#x200B; インスタント通知]
   * [!UICONTROL 毎日ダイジェスト &#x200B;]
   * [!UICONTROL 毎週ダイジェスト &#x200B;]

1. ワークスペースのSlack通知を設定します。

### アプリスイッチャー

アプリ切り替えボタンをクリックすると、自分がアクセス権を持っている [!DNL Adobe Experience Cloud] ソリューションにすばやくアクセスできます。

![アプリ切り替えツール](/help/main/c-intro/assets/apps.png)

### プロファイル

[!DNL Adobe Experience Cloud] の環境設定を編集したり、[!DNL Target] からサインアウトしたりするには、プロファイルのアバターをクリックします。 また、[!DNL Adobe] プロファイルにアクセスや編集することもできます。

![プロファイルアバター](/help/main/c-intro/assets/change-language.png)

次に、[!DNL Target] ヘッダーの左側にあるタブについて説明します。

## アクティビティ

[!DNL Target]を開いたときの既定のビューは、**[!UICONTROL アクティビティ]** リストです。 このページからアクティビティを作成し、既存のアクティビティを管理できます。

[!DNL Target]で使用可能なアクティビティタイプについて詳しくは、[&#x200B; アクティビティ &#x200B;](/help/main/c-activities/activities.md)を参照し、[!UICONTROL &#x200B; アクティビティ &#x200B;] リストのユーザーインターフェイスについて詳しく確認してください。

## オーディエンス

「**[!UICONTROL オーディエンス]**」タブをクリックして、[!UICONTROL &#x200B; オーディエンス &#x200B;] リストを表示し、オーディエンスを作成して既存のオーディエンスを管理できます。

オーディエンスは、ターゲットを絞ったアクティビティを表示する、類似のアクティビティ参加者のグループです。 オーディエンスとは、新規訪問者、再訪問者、中西部からの再訪問者など、同じ特徴を持つ人々のグループのことです。 [!UICONTROL &#x200B; オーディエンス &#x200B;]機能を使用すると、特定のオーディエンスに対して異なるコンテンツやエクスペリエンスをターゲットにすることができ、適切なメッセージを適切なオーディエンスにタイミングよく表示して、デジタルマーケティングを最適化できます。 訪問者がターゲットオーディエンスに当てはまる場合は、[!DNL Target] により、アクティビティ作成時に定義された条件に基づいて、そのユーザーに表示するエクスペリエンスが決定されます。

[!DNL Target]のオーディエンスタイプについて詳しくは、[&#x200B; オーディエンスの作成](/help/main/c-target/c-audiences/create-audience.md)を参照し、[!UICONTROL &#x200B; オーディエンス &#x200B;] リストのユーザーインターフェイスについて詳しく説明します。

## オファー

「**[!UICONTROL オファー]**」タブをクリックして、[!UICONTROL &#x200B; オファー] リストを表示し、エクスペリエンスやオファーを作成したり、既存のエクスペリエンスやオファーを管理したりできます。

エクスペリエンスは、オファー、画像、テキスト、ボタン、ビデオ、ページ上のこれらの様々な要素の組み合わせ、Web ページ全体、購入ファネルやその他のページの論理的シーケンスを形成するページのセットである可能性があります。 また、音声アシスタント応答、カスタマーサービスのスクリプト、自動販売機のパーソナライズされたフレーバーであることもあります。 [!DNL Target] アクティビティのエクスペリエンスをテストまたはパーソナライズします。

[!DNL Target]のオファータイプについて詳しくは、[&#x200B; オファー](/help/main/c-experiences/c-manage-content/manage-content.md)を参照し、[!UICONTROL &#x200B; オファー] リストのユーザーインターフェイスについて詳しく確認してください。

## レコメンデーション

「**[!UICONTROL Recommendations]**」タブをクリックして、[!DNL Target Recommendations]にアクセスします。

>[!NOTE]
>
>[!UICONTROL Recommendations]のアクティビティは、[!DNL Target Premium] ソリューションの一部として利用できます。 [!UICONTROL Recommendations]のアクティビティは、[!DNL Target Premium] ライセンスを持たない[!DNL Target Standard]では利用できません。 詳細情報は、*ターゲットの紹介*&#x200B;の [Target Premium](/help/main/c-intro/intro.md#premium) を参照してください。

[!UICONTROL Recommendations] のアクティビティは、以前のユーザーアクティビティまたはその他のアルゴリズムを基にして、顧客が興味を持つ可能性のある製品またはコンテンツを自動的に表示します。 レコメンデーションを使うと、顧客が知らなかったであろう関連商品を紹介するのに役立ちます。

[!DNL Target]の[!UICONTROL Recommendations]について詳しくは、[Recommendations](/help/main/c-recommendations/recommendations.md)を参照し、[!UICONTROL Recommendations] ユーザーインターフェイスについて詳しく説明します。

## 管理

「**[!UICONTROL 管理]**」タブをクリックして、[!UICONTROL 管理] ページにアクセスします。

[!UICONTROL 管理] ページでは、[!UICONTROL Visual Experience Composer] （VEC）、レポート、[!DNL Scene7]設定、実装、ホスト、環境、応答トークン、ユーザー、推奨事項の設定設定など、[!DNL Target]を管理できます。

詳細およびユーザーインターフェイスについては、[Target の管理の概要](/help/main/administrating-target/administrating-target.md)を参照してください。

## Visual Experience Composer（VEC）

[!DNL Target] UIに加えて、VEC UIについても理解しておく必要があります。 詳しくは、[[!DNL Visual Experience Composer] options](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)を参照してください。

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-understand-the-target-ui.md}}
