---
keywords: visual experience composer オプション；experience options;experience options;edit text;edit html;edit text/html;edit background color;insert element;edit link;visual experience composer link;edit css class;css class;swap offer;offer swap image;image swap;remove item;remove item;item;hide item;hide item;rearrange;move element;move;element move;element resize;element;resize;element;expand selection;navigate;link;navigate;undo;redo；元に戻す/やり直し；カスタム イベントのオファーwebの決定決定
description: '[!DNL Adobe Target] [!UICONTROL Visual Experience Composer] （VEC）で使用できるオプションを確認します。'
title: Visual Experience Composer のオプション
feature: Visual Experience Composer (VEC)
role: User
level: Intermediate
exl-id: 50993d6c-5025-488a-8b33-9ed7c142de6e
TQID: 'https://experienceleague.adobe.com/pC9GSE2Uf3f-WCG72O6gUxVwgYY18y6frQ0VCk-jvpA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '2045'
ht-degree: 3%
---
# [!UICONTROL Visual Experience Composer]のオプション {#vec-options}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;更新された[!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** （VEC）のオプション（レール、**[!UICONTROL デザイン]** キャンバス、画像、テキストおよびHTMLの編集オプション、およびDOM パス）について説明します。

>[!ENDSHADEBOX]

更新された[!UICONTROL Visual Experience Composer] （VEC）は、[!DNL Adobe Target Standard/Premium] 25.2.1 リリースで導入されました。 このページでは、インターフェイスとオプションについて説明します。

>[!TIP]
>
>更新されたVECと従来のVECとの違いについては、[Visual Experience Composerの変更](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md)を参照してください。

>[!IMPORTANT]
>
>更新された[!UICONTROL Visual Experience Composer]には、[!DNL Chrome Web Store]で利用できる[!DNL Adobe Experience Cloud] [[!UICONTROL Visual Editing Helper]拡張機能](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md)が必要です。

アクティビティが作成または編集されると、VECが開きます。

![Visual Experience Composer（VEC）](/help/main/c-experiences/c-visual-experience-composer/assets/new-vec.png)

## VEC UIの概要

次の節では、[!UICONTROL A/B テスト &#x200B;] アクティビティ用に更新されたVECのオプションについて説明します。 使用可能なオプションは、アクティビティタイプによって異なります。

### [!UICONTROL &#x200B; エクスペリエンス &#x200B;] パネル

VECの左側にある[!UICONTROL &#x200B; エクスペリエンス &#x200B;] パネルは、アクティビティのエクスペリエンスを管理します。このパネルでは、アクティビティの表示、作成、名前の変更および削除を行います。

![&#x200B; エクスペリエンス パネル &#x200B;](/help/main/c-experiences/c-visual-experience-composer/assets/experiences-panel.png)

[!UICONTROL &#x200B; エクスペリエンス &#x200B;] パネルでは、次のオプションを使用できます。

* **エクスペリエンスを表示**: エクスペリエンスをクリックして、[!UICONTROL &#x200B; デザイン &#x200B;] キャンバスに表示します。
* **エクスペリエンスを追加**:「**[!UICONTROL 追加]**」アイコン（![追加アイコン &#x200B;](/help/main/assets/icons/Add.svg)）をクリックしてエクスペリエンスを作成し、必要に応じて設定します。
* **エクスペリエンスの名前を変更**: **[!UICONTROL 名前を変更]** アイコン （![名前を変更アイコン &#x200B;](/help/main/assets/icons/Rename.svg)）をクリックして、[!UICONTROL 名前を変更] ダイアログボックスを表示します。 新しい名前を指定し、**[!UICONTROL 保存]**&#x200B;をクリックします。
* **エクスペリエンスの複製、削除、またはリダイレクト**:「**[!UICONTROL その他のアクション]**」アイコン（![その他のアクションのアイコン &#x200B;](/help/main/assets/icons/MoreSmall.svg)）をクリックし、**[!UICONTROL 複製]**、**[!UICONTROL 削除]**、または&#x200B;**[!UICONTROL URLにリダイレクト]**&#x200B;を選択します。

### アクティビティ設定/設定 {#settings}

[!UICONTROL &#x200B; デザイン &#x200B;] キャンバスの上部にある「[!UICONTROL 設定]」アイコン（![設定アイコン &#x200B;](/help/main/assets/icons/Setting.svg)）をクリックして、アクティビティプロパティメニューを表示します。

![&#x200B; アクティビティ設定オプション &#x200B;](/help/main/c-experiences/c-visual-experience-composer/assets/configure-options.png)

以下のオプションがあります。

* **[!UICONTROL プロパティ]**: アクティビティにプロパティを割り当てるか、アクティビティからプロパティを削除します。 [!UICONTROL &#x200B; プロパティ &#x200B;]は[[!DNL Target Premium]](/help/main/c-intro/intro.md#premium)機能です。 詳しくは、[Enterprise ユーザー権限](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)を参照してください。
* **[!UICONTROL ページ配信]**：サイトの類似ページで同じエクスペリエンスを配信します。 このオプションは、テンプレートまたは類似の要素を共有するページに適しており、類似の構造化されたページ要素またはドメイン全体でバリエーションをテストできます。 詳しくは、[類似ページに同じエクスペリエンスを含める](/help/main/c-experiences/c-visual-experience-composer/temtest.md)を参照してください。
* **[!UICONTROL サイト環境設定]**: サイト環境設定を構成して、[!DNL Target]がCSS セレクターを生成する方法を指定します。 詳しくは、[Visual Experience Composer](/help/main/administrating-target/visual-experience-composer-set-up.md)の&#x200B;_CSS セレクター_&#x200B;を参照してください。
* **追加ページを追加**: アクティビティにページを追加して、複数ページのアクティビティを作成します。ストーリーは複数のページにわたって語られ、各ページに固有のデザインが表示されます。 詳しくは、[&#x200B; マルチページアクティビティ &#x200B;](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md)を参照してください。
* **単一のオーディエンス**: アクティビティに単一のオーディエンスを使用します。
* **複数のオーディエンス**: アクティビティに複数のオーディエンスを割り当てます。 オーディエンスを追加アイコン（![追加アイコン &#x200B;](/help/main/assets/icons/Add.svg)）をクリックし、リストから1つ以上のオーディエンスを選択します。 オーディエンスは、[!UICONTROL &#x200B; オーディエンスを追加] ダイアログボックスから[組み合わせ](/help/main/c-target/combining-multiple-audiences.md)または[作成](/help/main/c-target/c-audiences/create-audience.md)することもできます。

### [!UICONTROL &#x200B; デザイン &#x200B;]/[!UICONTROL 参照] モード

[!UICONTROL &#x200B; デザイン &#x200B;] キャンバスの上部にある[!UICONTROL &#x200B; デザイン &#x200B;]/[!UICONTROL 参照] トグルを使用して、デザインモードと参照モードを切り替えます。

![&#x200B; デザインと参照の切り替え](/help/main/c-experiences/c-visual-experience-composer/assets/design-browse-mode.png)

[!UICONTROL 参照] モードでサイトを移動し、更新するビューまたはページを選択します。 [!UICONTROL &#x200B; デザイン &#x200B;] モードでは、変更が追加または編集されます。

### [!UICONTROL 取り消し]/[!UICONTROL やり直し]

変更を取り消すには、[!UICONTROL 取り消し] アイコン（![取り消しアイコン &#x200B;](/help/main/assets/icons/Undo.svg)）をクリックします。

VEC![&#128279;](/help/main/c-experiences/c-visual-experience-composer/assets/undo.png)の取り消しアイコン

アクションをやり直すには、[!UICONTROL 取り消し]/[!UICONTROL やり直し] ボタングループを展開し、[!UICONTROL やり直し]を選択します。

### [!UICONTROL &#x200B; コンポーネント &#x200B;] パネル {#components}

[!UICONTROL &#x200B; コンポーネント &#x200B;] パネルは、web ページにコンポーネントを挿入します。 挿入したコンポーネントは必要に応じて編集できます。

![&#x200B; コンポーネントパネル &#x200B;](/help/main/c-experiences/c-visual-experience-composer/assets/components-panel.png)

>[!NOTE]
>
>[!UICONTROL &#x200B; コンポーネント &#x200B;] パネルではなく、[!UICONTROL 変更] パネルがこの領域に表示されたら、「**[!UICONTROL コンポーネントを表示]**」アイコン（![&#x200B; コンポーネントを表示アイコン &#x200B;](/help/main/assets/icons/Add.svg)）をクリックします。 [!UICONTROL &#x200B; コンポーネントを表示] アイコンと[!UICONTROL 変更を表示] アイコン （![変更を表示](/help/main/assets/icons/History.svg)）は、適切なオプションを表示するための切り替えスイッチとして機能します。
>
>[!UICONTROL &#x200B; コンポーネント &#x200B;] パネルを折りたたんで[!UICONTROL &#x200B; デザイン &#x200B;] キャンバスを拡大するには、パネルが開いている間に「[!UICONTROL &#x200B; コンポーネントを表示]」アイコン（![&#x200B; コンポーネントを表示アイコン &#x200B;](/help/main/assets/icons/Add.svg)）をクリックします。

エクスペリエンスに新しいコンポーネントを追加するには：

1. 追加するコンポーネントをクリックしてハイライト表示します。

   使用可能なコンポーネントは、ロジックコンテナにグループ化されます。

   * [!UICONTROL 基本]
     * [!UICONTROL &#x200B; ディバイダー]
     * [!UICONTROL HTML]
     * [!UICONTROL Image]
   * [!UICONTROL テキスト]
     * [!UICONTROL 見出し]
     * [!UICONTROL 文章]
     * [!UICONTROL &#x200B; リンク &#x200B;]
   * [!UICONTROL 動的]
     * [[!UICONTROL 推奨事項]](/help/main/c-recommendations/recommendations-as-an-offer.md)
     * [[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)
     * [[!UICONTROL HTML オファー]](/help/main/c-experiences/c-manage-content/manage-content.md)

1. [!UICONTROL &#x200B; デザイン &#x200B;] キャンバスの既存のページ要素の上にコンポーネントをドラッグします。
1. 選択したエレメントを置き換えるか、コンポーネントをその前後に挿入するかを選択します。

### [!UICONTROL 変更] パネル

[!UICONTROL 変更] レールを開くには、[!UICONTROL &#x200B; コンポーネント &#x200B;] レールの[!UICONTROL 変更を表示] アイコン （![変更を表示](/help/main/assets/icons/History.svg)）をクリックします。

![変更パネル &#x200B;](/help/main/c-experiences/c-visual-experience-composer/assets/modifications-panel.png)

>[!NOTE]
>
>[!UICONTROL &#x200B; コンポーネントを表示] アイコン （![&#x200B; コンポーネントを表示アイコン &#x200B;](/help/main/assets/icons/Add.svg)）と[!UICONTROL 変更を表示] アイコン （![変更を表示パネル &#x200B;](/help/main/assets/icons/History.svg)）は、適切なオプションを表示するための切り替えスイッチとして機能します。
>
>[!UICONTROL 変更] パネルを折りたたんで[!UICONTROL &#x200B; デザイン &#x200B;] キャンバスを拡大するには、パネルが開いている間に[!UICONTROL 変更を表示] アイコンをクリックします。

[!UICONTROL 変更] レールには、[!UICONTROL Visual Experience Composer] （VEC）でページに加えられたすべての変更が表示され、CSS セレクター、Mbox、カスタム コードなどの追加の変更が可能です。

レールヘッダーの&#x200B;**[!UICONTROL 詳細オプション]** アイコン（![詳細アクション アイコン &#x200B;](/help/main/assets/icons/MoreSmall.svg)）をクリックして、変更を追加するか、すべての変更を削除するか、無効なすべての変更を削除します。 「[!UICONTROL 選択]」をクリックして一括操作を実行します：[!UICONTROL すべてのページに適用]または[!UICONTROL 削除]。

変更内容の横にある&#x200B;**[!UICONTROL 詳細オプション]** アイコン （![詳細アクション アイコン &#x200B;](/help/main/assets/icons/MoreSmall.svg)）をクリックして、その情報を表示したり、削除したり、他のビューに適用したりします。

### [!UICONTROL &#x200B; デザイン &#x200B;] キャンバス

[!UICONTROL &#x200B; デザイン &#x200B;] キャンバスでは、画面サイズに合わせたビューポート、[!UICONTROL &#x200B; デスクトップ &#x200B;]、[!UICONTROL &#x200B; タブレット &#x200B;]、[!UICONTROL &#x200B; モバイルランドスケープ &#x200B;]および[!UICONTROL &#x200B; モバイルポートレート &#x200B;]を含むビューポートを選択できます。 デフォルトでは、キャンバスは、[管理](/help/main/administrating-target/visual-experience-composer-set-up.md) セクションで定義されているビューポートとともに、ページを画面に合わせます。

![&#x200B; ビューポートオプション &#x200B;](/help/main/c-experiences/c-visual-experience-composer/assets/viewports.png)

ズームアイコンをクリックしてズームイン （![&#x200B; ズームインアイコン &#x200B;](/help/main/assets/icons/ZoomIn.svg)）またはズームアウト （![&#x200B; ズームアウトアイコン &#x200B;](/help/main/assets/icons/ZoomOut.svg)）します。

[!UICONTROL &#x200B; デザイン &#x200B;] キャンバスでページ要素をクリックすると、その要素タイプで使用可能なオプションを含むメニューが開き、ページ構造をナビゲートするためのページの下部にDOM パスが表示されます。

VECは、作業を高速化するために、アクションをメニューオプションにグループ化します。

![VEC オプションメニュー](/help/main/c-experiences/c-visual-experience-composer/assets/vec-options.png)

>[!NOTE]
>
>使用可能なオプションは、アクティビティタイプと、作成または編集される要素によって異なります。 [!UICONTROL A/B テスト &#x200B;] アクティビティでの画像とオファーの編集について詳しくは、[ デザイン ] キャンバスを使用した要素の編集(#design)を参照してください。

### [!UICONTROL &#x200B; プロパティ &#x200B;] パネル

[!UICONTROL &#x200B; プロパティ &#x200B;] パネルは、選択した要素がHTML要素であるか、レコメンデーションやオファーなど[!DNL Target]に固有のオブジェクトであるかを問わず、その要素のプロパティを編集します。

![&#x200B; プロパティ パネル &#x200B;](/help/main/c-experiences/c-visual-experience-composer/assets/properties-panel.png)

パネルの上部にあるアイコンで、HTML コードを編集したり、エレメントを削除、複製、非表示にしたりできます。 結果の変更は、[!UICONTROL 変更] パネルに表示されます。

[!UICONTROL &#x200B; デザイン &#x200B;] キャンバスを拡大するには、[!UICONTROL &#x200B; プロパティ &#x200B;]のパネルを、パネルの右側にある[!UICONTROL &#x200B; プロパティの表示/非表示] アイコン（![&#x200B; プロパティアイコン &#x200B;](/help/main/assets/icons/Propertie.svg)）で折りたたみます。 アイコンをもう一度クリックして、パネルを表示します。

## [!UICONTROL &#x200B; デザイン &#x200B;] キャンバスを使用した要素の編集 {#design}

[!UICONTROL &#x200B; コンポーネント &#x200B;]、[!UICONTROL 変更]、[!UICONTROL &#x200B; プロパティ &#x200B;] レールと共に、[!UICONTROL &#x200B; デザイン &#x200B;] キャンバスは、アクティビティのエクスペリエンスを作成するためのツールを提供します。 次の節では、画像とテキストを編集する方法について説明します。

画像とテキストは、[!UICONTROL A/B テスト &#x200B;] アクティビティでVECの次の部分を共有します。

* **[!UICONTROL コンポーネント &#x200B;] フレーム**：左側のフレームのコンポーネントを選択して、[[!UICONTROL &#x200B; コンポーネント &#x200B;] パネル &#x200B;](#components) セクションにリストされている要素を挿入します。
* **枠の上部にあるアイコン**: HTMLを編集（![HTML icon](/help/main/assets/icons/Code.svg)を挿入）、エレメントを複製（![重複アイコン &#x200B;](/help/main/assets/icons/Duplicate.svg)）、削除（![&#x200B; アイコンを削除](/help/main/assets/icons/Delete.svg)）するか、非表示（![&#x200B; アイコンを非表示](/help/main/assets/icons/VisibilityOff.svg)）します。 HTMLの編集について詳しくは、[HTMLの編集](#html)を参照してください。
* **[!UICONTROL プロパティ &#x200B;] ペイン**：右側のペインで、要素のプロパティをさらに設定します。

### 画像オプション

[!UICONTROL A/B テスト &#x200B;] アクティビティで画像を選択すると、VECは次の図のようになります。

画像が選択された![VEC](/help/main/c-experiences/c-visual-experience-composer/assets/vec-image.png)

画像の上部にあるメニューでは、次の操作を行います。

* リンク（![&#x200B; リンクを挿入アイコン &#x200B;](/help/main/assets/icons/Link.svg)）を挿入します。
* 画像を変更します（![画像を選択アイコン &#x200B;](/help/main/assets/icons/Images.svg)）。
* パーソナライゼーションを追加（![Personalizationを追加アイコン &#x200B;](/help/main/assets/icons/PersonalizationField.svg)）。
* 画像を削除します（![削除アイコン &#x200B;](/help/main/assets/icons/Delete.svg)）。

右側のフレームのオプションでは、次の操作を行います。

* CSS クラスを編集します。
* 画像のプロパティ（ソース、タイトル、代替テキスト）を設定します。
* リンク URLを編集します。
* 画像のサイズ（高さと幅）を設定します。 「[!UICONTROL 詳細オプションを表示]」をクリックして、最小および最大サイズ、幅、高さ、オーバーフローおよびオブジェクトのフィットを設定します。
* ページ上の画像の位置（絶対、固定、相対、静的またはスティッキー）を設定します。
* マージンとパディングを含め、エレメントの間隔を設定します。
* エレメントの効果（不透明度）を設定します。 「[!UICONTROL 詳細オプションを表示]」をクリックして、画像のセピア、グレースケール、コントラスト、明るさとぼかしの値を設定します。 画像は反転または回転することもできます。
* 画像のインラインスタイルを設定します。

### テキストオプション

[!UICONTROL A/B テスト &#x200B;] アクティビティでテキストを選択すると、VECは次の図のようになります。

テキストが選択された![VEC](/help/main/c-experiences/c-visual-experience-composer/assets/vec-text.png)

[!UICONTROL 変更を表示] アイコン（![変更を表示アイコン &#x200B;](/help/main/assets/icons/History.svg)）をクリックして、エクスペリエンスに変更を表示します。

テキスト要素の上部にあるメニューでは、次の操作を行います。

* テキストのプロパティ（見出しレベル、段落、ブロック引用符またはモノスペース）を設定します。
* テキストの色を選択します（![&#x200B; テキストの色アイコン &#x200B;](/help/main/assets/icons/TextColor.svg)）。
* テキストの属性（太字、斜体、下線または取り消し線）を設定します（![&#x200B; テキスト属性を選択アイコン &#x200B;](/help/main/assets/icons/Text.svg)）。
* テキストの整列（左、中央、右または右揃え）（![&#x200B; テキスト整列アイコン &#x200B;](/help/main/assets/icons/TextAlignCenter.svg)）を設定します。
* リンク（![&#x200B; リンクを挿入アイコン &#x200B;](/help/main/assets/icons/Link.svg)）を挿入します。
* コンテンツをHTML オファー、[&#x200B; エクスペリエンスフラグメント &#x200B;](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)または[Recommendation](/help/main/c-recommendations/recommendations-as-an-offer.md)に置き換えます。
* HTMLを編集します（![HTMLを挿入アイコン &#x200B;](/help/main/assets/icons/Code.svg)）。
* パーソナライゼーションを追加（![Personalizationを追加アイコン &#x200B;](/help/main/assets/icons/PersonalizationField.svg)）。
* テキストを削除します（![&#x200B; アイコンを削除](/help/main/assets/icons/Delete.svg)）。

右側のフレームのオプションでは、次の操作を行います。

* CSS クラスを編集します。
* テキストの背景色と画像を設定します。
* テキストのタイポグラフィを設定します（見出しスタイル、フォントサイズ、フォントの太さ、行の高さ、整列、テキストカラー、テキストスタイル：太字、斜体、下線または取り消し線）。
* 箇条書き、自動番号、A、B、Cなどのリストを設定します。
* 境界線の色を選択します。
* テキストボックスのサイズ（高さと幅）を設定します。 「[!UICONTROL 詳細オプションを表示]」をクリックして、最小および最大サイズ、幅、高さ、オーバーフローおよびオブジェクトのフィットを設定します。
* ページ上のテキストボックスの位置（絶対、固定、相対、静的またはスティッキー）を設定し、上、右、下、左からのピクセル数を設定します。
* マージンとパディングを含め、エレメントの間隔を設定します。
* エレメントの効果（不透明度）を設定します。 「[!UICONTROL 詳細オプションを表示]」をクリックして、セピア、グレースケール、コントラスト、明るさとぼかしの値を設定します。 テキストは反転または回転することもできます。
* インラインスタイルを設定します。

## HTMLを編集 {#html}

HTML エディターは、HTML コードとカスタム JavaScriptの両方を処理し、編集および挿入できます。

[!UICONTROL A/B]および[!UICONTROL &#x200B; エクスペリエンスのターゲット設定] アクティビティでは、フォント、フォントスタイル、テキストの配置、その他の標準オプションなど、テキストとHTMLのリッチテキスト書式設定が提供されます。 HTMLが変更されると、コードビューとリッチエディティングビューの両方が使用できるようになります。

次の HTML5 タグをネストできます。

| タグ | ネスト可能なタグ |
| --- | --- |
| `<a>` | `<h1-h6>`、`<p>`、`<ul>`、`<ol>`、`<menu>`、`<div>`、`<figure>`、`<figcaption>` |
| `<ins>` | `<h1-h6>`、`<p>`、`<ul>`、`<ol>`、`<menu>` |
| `<del>` | `<ul>`、`<ol>`、`<menu>`、`<h1-h6>`、`<p>` |
| `<label>` | `<p>` |

## DOM パスを使用したエレメントの移動 {#dom-path}

ページ上の要素をクリックすると、VEC オプションメニューが開き、ページの下部に対応するDOM パスが表示されます。

![DOM パス](/help/main/c-experiences/c-visual-experience-composer/assets/dom-path-refresh.png)

DOM パスが表示されない場合は、[!UICONTROL DOMを表示] アイコン（![DOMを表示アイコン &#x200B;](/help/main/assets/icons/LayersBringToFront.svg)）をクリックします。

DOM パスには、選択した要素のタイプ、ID、およびクラスが表示されます。 パスを上または下に移動すると、必要な親、兄弟、または子要素が選択されます。

DOM パス機能は、[クリックの追跡](/help/main/c-activities/r-success-metrics/click-tracking.md)を設定するときにも使用できます。

## 更新された UI に関する詳細情報

* [[!DNL Target Standard/Premium] 25.2.1 （2025年2月17日）リリースノート &#x200B;](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2): [!UICONTROL &#x200B; アクティビティ &#x200B;]、[!UICONTROL Recommendations]および[!UICONTROL Visual Experience Composer] （VEC）の[!DNL Target]の主要なUI変更の概要。
* [[!DNL Target Standard/Premium] 25.1.1 （2025年1月9日）リリースノート &#x200B;](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): [!UICONTROL &#x200B; オファーライブラリ &#x200B;]の[!DNL Target]の主要なUI変更の概要。
* [UI [!DNL Target] について](/help/main/c-intro/understand-the-target-ui.md)：詳しい情報と手順ごとの説明へのリンクを含む、[!DNL Target]に慣れるための簡単な概要です。
* [[!UICONTROL Visual Experience Composer]の変更](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md):VECのレガシーバージョンと更新されたバージョンの違い。
* [[!DNL Target] UIの更新に関するFAQ](/help/main/c-intro/updated-ui-faq.md)：新しい[!DNL Target] UIと[!UICONTROL Visual Experience Composer] （VEC）に関する一般的な質問（ナビゲーションの変更、機能の場所、一時的なUI バージョンの廃止など）に対する回答トグル。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-viztarget-options.md}}
