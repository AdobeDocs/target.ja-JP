---
keywords: visual experience composer;vec；デフォルト url；強化されたexperience composer;eec；混在コンテンツ；experience スナップショット；モバイルビューポート；css;css セレクター
description: Adobe [!DNL Target] Visual Experience Composer （VEC）の一般的な設定、モバイル ビューポート設定、CSS セレクターを指定して設定する方法について説明します。
title: Visual Experience Composer （VEC）の設定
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: cf6c9ece-6745-477e-81ac-a3e9a9fddb09
TQID: https://experienceleague.adobe.com/E1ck4-aG4txqaFLs3t3-8bN-BQIoY8stRASTRJfhZMY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '751'
ht-degree: 9%
---
# Visual Experience Composer （VEC）の設定 {#vec-set-up}

>[!BEGINSHADEBOX]

**このページでは、**&#x200B;一般設定、モバイルビューポート、CSS セレクターの&#x200B;**[!UICONTROL Visual Experience Composer]**&#x200B;のアカウント全体のデフォルトを設定する方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** （VEC）のアカウント全体のデフォルトを設定するには、**[!UICONTROL 管理]**&#x200B;の下にある&#x200B;**[!UICONTROL Visual Experience Composer]** タブを使用します。 これらの設定は、作成者がVECでエクスペリエンスを作成またはプレビューするたびに適用されます。

設定ページを開くには、**[!UICONTROL 管理]** > **[!UICONTROL Visual Experience Composer]**&#x200B;をクリックします。

>[!NOTE]
>
>このページの設定は、[!DNL Target] アカウント全体に適用されます。

## 一般設定 {#general-settings}

**[!UICONTROL 一般設定]** セクションで、VECを開くときに使用されるデフォルトを設定します。

![一般設定セクション &#x200B;](/help/main/administrating-target/assets/general-settings.png)

以下の設定を使用できます。

* **既定のURL:**&#x200B;新しいアクティビティ用にエクスペリエンスが設定されるたびに&#x200B;**[!UICONTROL Visual Experience Composer]**&#x200B;が開く、ホームページなどの既定のページ。 デフォルトのURLが設定されていない場合、作成時に各アクティビティにURLを入力する必要があります。
* **Enhanced Experience Composerを有効にする：** iFrameを使いこなしているサイトや、コンテンツが混在しているサイトでの編集が可能です。 一部のサイトは、拡張バージョンと互換性がない場合があります。 元の&#x200B;**[!UICONTROL Visual Experience Composer]**&#x200B;に戻すには、このオプションの選択を解除します。 サイトでのアクティビティの配信はこの選択の影響を受けません。 **[!UICONTROL Enhanced Experience Composer]**&#x200B;は、[!DNL Safari]ではサポートされていません。 詳しくは、[Visual Experience Composer のトラブルシューティング](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md)を参照してください。 **[!UICONTROL Enhanced Experience Composer]**&#x200B;は、アクティビティレベルでも有効にできます。 [&#x200B; アクティビティレベルで拡張Experience Composerを有効にする方法について説明します](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md)。
* **混在コンテンツの読み込み：** **[!UICONTROL 拡張Experience Composer]** （EEC）でweb サイトを開く際に混在コンテンツを有効にします。 このオプションを有効にすると、[!DNL Target] プロキシサーバーを介して静的リソースを読み込むオーバーヘッドを回避できます。 このオプションは、例えば次のような場合に役立ちます。
  * サイトのコンテンツセキュリティポリシー（CSP）ヘッダーを使用すると、EECが有効になっている場合に、プロキシサーバーなしで混在コンテンツを読み込むことができます。
  * JavaScriptや画像などのプロキシ経由での読み込みに時間がかかるため、HTTP web サイトではEECでの読み込み時間が増加します。
* **アクティビティ フロー図でエクスペリエンス スナップショットを生成：** アクティビティ ワークフロー図でエクスペリエンスのサムネールを生成します。 スナップショットを無効にすると、一部のユーザーでパフォーマンスが向上する場合があります。

## モバイルビューポート設定 {#mobile-viewport-configuration}

>[!NOTE]
>
>**[!UICONTROL Mobile Viewport Configuration]**&#x200B;の設定は[Target Premium](/help/main/c-intro/intro.md#premium)機能です。

エクスペリエンスをプレビューする際に使用するデバイスを追加します。 各デバイスにはオーディエンスが関連付けられています。

![&#x200B; モバイルビューポート設定セクション &#x200B;](/help/main/administrating-target/assets/mobile-viewport-configuration.png)

モバイルビューポートを追加するには、次の手順を実行します。

1. 「**[!UICONTROL Add]**」をクリックします。
1. モバイルビューポートのわかりやすい名前を指定し、幅と高さを指定して、目的のオペレーティングシステムを選択します。
1. 「**[!UICONTROL Save]**」をクリックします。

プレビューとオーディエンスの詳細については、[&#x200B; レスポンシブエクスペリエンスにモバイルビューポートを使用する方法](/help/main/c-experiences/c-visual-experience-composer/mobile-viewports.md)を参照してください。

## CSS セレクター {#css}

[!DNL Target]で CSS セレクターを生成する方法を指定します。

![CSS セレクターセクション &#x200B;](/help/main/administrating-target/assets/css-selectors.png)

これらのオプションは、[!DNL Target]がサイトの構造を理解し、コンテンツ配信に適したCSS セレクターを生成するのに役立ちます。 デフォルトで、[!DNL Target]はページ上の要素 ID に基づいてセレクターを生成します。 サイトで使用するIDが少ない場合、または同じページでIDが重複する場合は、クラスを使用することをお勧めします。

次のいずれかのオプションまたは両方を選択できます。

* **エレメント IDを使用：**&#x200B;複数のエレメントに同じIDを使用する場合、またはページ読み込み時にエレメント IDが変更される可能性がある場合は、このオプションの選択を解除します。
* **要素クラスを使用：** デフォルトでは、[!DNL Target]は要素IDのみを使用します。 ただし、ページが[!DNL Adobe Experience Manager]で構築されたページなど、要素を識別するためにクラスを使用するように設計されている場合は、**[!UICONTROL 要素クラスを使用]**&#x200B;も選択します。 セレクターの精度は、通常、IDを使用する場合は最も高く、クラスを使用する場合は低く、どちらのオプションも選択しない場合は最も低くなります。 VECのページをテストして、セレクターが正しいことを確認します。

  設定は、アクティビティごとに&#x200B;**[!UICONTROL 設定]**&#x200B;歯車アイコンをクリックし、**[!UICONTROL CSS セレクター]**&#x200B;を選択することで上書きできます。これは、同じアカウントのサイトが異なる設定になっている場合に便利です。 アクティビティごとのオーバーライドは、**[!UICONTROL Automated Personalization]**&#x200B;または&#x200B;**[!UICONTROL Multivariate Testing]** アクティビティでは使用できません。 セレクターの動作とトラブルシューティングについては、[Visual Experience Composerで使用される要素セレクター](/help/main/c-experiences/c-visual-experience-composer/vec-selectors.md)を参照してください。

## トレーニングビデオ {#training-video}

+++ アカウントの環境設定（7:33）

[!DNL Target] **[!UICONTROL 管理]** メニューUI （旧称&#x200B;**[!UICONTROL セットアップ]**）は、パフォーマンスの向上、新機能のリリース時に必要なメンテナンス時間の短縮、製品全体でのユーザーエクスペリエンスの向上を目的として再設計されました。 次のビデオの情報は一般的に正しいですが、オプションは少し異なる場所にある場合があります。 更新されたビデオは間もなく投稿される予定です。

このビデオでは、[!DNL Target Standard]で使用可能なアカウント設定について説明します。

>[!VIDEO](https://video.tv.adobe.com/v/3507626?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-visual-experience-composer-set-up.md}}
