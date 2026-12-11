---
keywords: リリースノート；新機能；リリース；アップデート；アップデート；リリース；機能強化；機能強化；修正；バグ修正；アップデート；現在のアップデート
description: SDK、API、JavaScript ライブラリなど、[!DNL Adobe Target] の現在のリリースに含まれている新機能、機能強化および修正について説明します。
landing-page-description: '[!DNL Adobe Target] の現在のリリースに含まれる新機能、機能強化、修正点について説明します。'
short-description: '[!DNL Target] の現在のリリースに含まれる新機能、機能強化、修正点について説明します。'
title: 現在のリリースの内容
feature: Release Notes
exl-id: 3ffead4f-113c-4153-b0b1-fc2aff710063
TQID: 'https://experienceleague.adobe.com/-Unx6cVsw3wch2LJgPtvBYPe-10rdpiJ4v9F7tMSP08'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 7e6fdc08939caf6dfa19d5d414bfa555ac56749c
workflow-type: tm+mt
source-wordcount: '1165'
ht-degree: 14%
---
# [!DNL Target] リリースノート（最新）

[!DNL Adobe Target]の最新の機能、機能強化、および修正について説明します。 このリリースノートでは、[!DNL Target] API、SDK、[!DNL Adobe Experience Platform Web SDK]、at.js、および該当する場合はその他のプラットフォームコンポーネントのアップデートについても説明します。

TGT-12345などのイシュー番号は、内部[!DNL Adobe]で使用されます。

## [!DNL Target Standard/Premium] 26.12.2 （2026年12月11日（PT））

<table>
<thead>
<tr>
<th><strong>アクティビティメニューに追加された実用的な優先度</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>新しい<strong>実施可能な優先度</strong> ページでは、決定またはアクションが必要な[!DNL Target] アカウントの状況を一元化するため、各アクティビティを個別に確認する必要がなくなります。 [!DNL Target]はアカウントのデータを毎日分析し、検出された各状況を説明するカードとして表示し、次の手順を推奨します。</p>
<ul>
<li>「<strong>要注意</strong>」タブは、決定の準備が整っているライブテスト、勝者に傾いているライブテスト、または決定的な結果を生み出す可能性が低いライブテストを識別します。</li>
<li>「<strong> テスト候補</strong>」タブには、アクティビティが使用しないトラフィックの多い場所と、アカウントがまだ使用していないパーソナライゼーション機能が表示されます。</li>
<li>「<strong> クリーンアップ </strong>」タブには、変更または使用されなくなった保存されたオーディエンスが一覧表示され、再利用または削除できます。</li>
<li>カードから、テストの診断、テストの設計、未使用のオーディエンスのレビューを[!DNL Coworker]で行うことができます。</li>
</ul>
<p>このページにアクセスするには、<strong> アクティビティ </strong> &gt; <strong>実行可能な優先度</strong>を選択します。</p>
<p>詳しくは、<a href="../c-activities/actionable-priorities.md">実施可能な優先度ページ </a>を参照してください。</p>
<p>問題リファレンス：TGT-56868</p>
</td>
</tr>
</tbody>
</table>

<!--
<table>
<thead>
<tr>
<th><strong>Recommendations added to the Experiment Status Banner</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>The Experiment Status Banner on the <strong>AI Insights</strong> tab of eligible manual A/B activities now shows the status of the activity, recommendations, and warnings to help you decide what to do next. It replaces the previous conclusiveness and estimated time banner.</p>
<ul>
<li>The status shows the statistical significance, the leading experience, and the estimated time to significance.</li>
<li>Recommendations suggest, for example, deploying the winning experience or stopping an activity that is unlikely to reach significance.</li>
<li>Warnings flag issues such as missing views or outcomes, slowed traffic, or high negative lift.</li>
</ul>
<p>The advice is informational only. [!DNL Target] does not stop an activity or deploy an experience automatically.</p>
<p>Issue reference: TOP-6063</p>
</td>
</tr>
</tbody>
</table>
-->

<table>
<thead>
<tr>
<th><strong>Recommendations フィードに追加された接続のテストとエラーメッセージのアップロード</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot of the Test Connection button and the feed details panel here -->
<p>[!DNL Target] [!DNL Recommendations]件のフィードのアップロードに関する詳細なフィードバックが提供されるようになりました。 アップロードが失敗した場合、または部分的にしか読み込まれなかった場合は、[!DNL Target] UIに問題の原因と次の手順の推奨事項が示されます。これにより、フィードの問題が推奨事項に影響を与える前に解決できます。</p>
<ul>
<li><strong>接続をテスト </strong> ボタンは、[!DNL Target]が保存される前にフィードに到達できるかどうかを確認します。</li>
<li>フィードの詳細には、最後のアップロード試行、各失敗の理由を含む部分的なインポートの失敗した項目、フィードのアップロード履歴が表示されます。</li>
<li>組織が[!DNL Coworker]へのアクセス権を持っている場合、<strong>同僚にヘルプを依頼</strong>すると、エラーの修正に役立ちます。</li>
</ul>
<p>詳細については、<a href="../c-recommendations/c-products/feed-statuses.md#upload-errors"> フィードが失敗した理由を確認する</a>を参照してください。</p>
<p>問題リファレンス：TAPER-8762</p>
</td>
</tr>
</tbody>
</table>

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL レポート] | 自動セグメントレポートのサイドパネルで&#x200B;**セグメントが重なる**<br>&#x200B;自動セグメントレポートのサイドパネルのセグメントの詳細が重なり、読みづらくなる問題を修正しました。 | TGT-56780 |

## [!DNL Target Standard/Premium] 26.12.1 （2026年12月3日）

<table>
<thead>
<tr>
<th><strong>オーディエンスおよびオファーライブラリに追加された同僚メニュー</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>組織が[!DNL Coworker]へのアクセス権を持っている場合、<strong> オーディエンス </strong> ライブラリの各オーディエンスと<strong> オファー</strong> ライブラリの各コードオファーには、<strong>同僚に質問</strong> メニューが表示されるようになりました。 選択したオーディエンスまたはオファーに関するプロンプトを表示して[!DNL Coworker]を開く質問を選択するか、最後の項目を選択して、オーディエンスまたはオファーとのチャットをコンテキストとして開始します。</p>
<ul>
<li>[!DNL Target]で作成されたオーディエンスの場合、メニューを使用すると、オーディエンスのルールの説明、改善されたコピーの作成、重複するオーディエンスまたは重複するオーディエンスの検索、オーディエンスが使用されている場所の確認が可能になります。 詳しくは、「<a href="../c-target/c-audiences/audiences.md#coworker"> オーディエンスリストから共同作業者を使用する</a>」を参照してください。</li>
<li>コードオファーの場合、メニューを使用すると、オファーのエラーのチェック、A/B テストのバリエーションの作成、オーディエンスのオファーのパーソナライズ、オファーを別のワークスペースにコピーする、オファーが使用される場所の確認を行うことができます。 詳しくは、「<a href="../c-experiences/c-manage-content/assets-working.md#coworker"> コードオファーライブラリから共同作業者を使用する</a>」を参照してください。</li>
</ul>
<img src="../r-release-notes/assets/offer-coworker.gif">
<p>問題リファレンス：TGT-56798</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.11.1 （2026年11月12日）

<table>
<thead>
<tr>
<th><strong>アクティビティ リストに追加された同僚のエントリポイント</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Coworker entry points in the Activities list here, for example <p><img src="assets/do-not-localize/coworker-entry-points.gif"></p> -->
<p>組織が[!DNL Coworker]へのアクセス権を持っている場合、<strong> アクティビティ </strong> リストには、各アクティビティに「<strong> ライブテストを確認</strong>」ボタンと「<strong>同僚に質問</strong>」メニューが含まれるようになりました。 これらのツールを使用すると、[!DNL Coworker]がライブ アクティビティをレビューしたり、特定のアクティビティに関する質問に回答したりできます。</p>
<p>詳しくは、<a href="../c-activities/activities.md#coworker"> アクティビティ リスト </a>を参照してください。</p>
<p>問題リファレンス：TGT-56536</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.10.2 （2026年10月15日（PT））

<table>
<thead>
<tr>
<th><strong>Adobe TargetにSafari サポートが追加されました</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Safari overlay in the VEC here, for example <p><img src="assets/do-not-localize/safari-support.gif"></p> -->
<p>[!DNL Target] は、[!DNL Safari] ブラウザーでサポートされるようになりました。 Visual Experience Composerと[!DNL Enhanced Experience Composer]は、[!DNL Safari]ではサポートされていません。 その結果、[!DNL VEC]にオーバーレイが表示され、エディターを使用するには[!DNL Chrome]に切り替える必要があることをユーザーに通知できるようになりました。</p>
<p>詳しくは、<a href="../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements"> ブラウザーの要件</a>を参照してください。</p>
<p>問題リファレンス：TGT-55853</p>
</td>
</tr>
</tbody>
</table>

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL アクティビティ] | **アクティビティの概要に表示される目標設定が正しくありません**<br> アクティビティの&#x200B;**[!UICONTROL 概要]** ページに表示される目標設定が正しくない問題を修正しました。 例えば、`https://`がページ URLに追加され、実際の目標設定が正しいにもかかわらず、**[!UICONTROL URL contains]**&#x200B;条件が表示されませんでした。 | TGT-56326 |
| [!UICONTROL レコメンデーション] | **ライブアクティビティでプロモーションが更新された後に表示されるレコメンデーションのバックアップ**<br> ライブ [!DNL Recommendations] アクティビティでプロモーションを編集すると、定義に何も変更がないにもかかわらず、[!DNL Target]が新しいプロモーションとレコメンデーションユニットを作成する問題を修正しました。 | TGT-56369 |
| [!UICONTROL レポート] | **レポートのプリセットが2週間後に削除されました**<br> アクティビティ用にユーザーが保存したレポートのプリセットが、約2週間後に自動的に削除される問題を修正しました。 | TGT-56374 |

## [!DNL Target Standard/Premium] 26.10.1 （2026年10月13日（PT））

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL &#x200B; ターゲットの分析] | **A4T レポートが「エラーが発生しました」というエラーで失敗する**<br>&#x200B;新しく追加されたレポートスイートを使用する[!DNL A4T]のアクティビティで、結果ではなく[!DNL Target] レポートに「エラーが発生しました」というエラーが表示される問題を修正しました。 Analytics **で**&#x200B;表示をクリックすると、[!DNL Analytics for Target]分類情報が欠落している「互換性のないレポートスイート」メッセージも表示されました。 | TGT-56389 |
| [!UICONTROL Visual Experience Composer] （VEC） | **Mboxを介して配信された[!DNL Experience Fragments]のオファー名の代わりにRaw HTMLが表示される**<br> Mboxを介して[!DNL Experience Fragment]が配信された場合に、**[!UICONTROL 変更]** パネルがオファー名の代わりにRaw HTML/コードを表示する問題を修正しました。 | TGT-56241 |

## 知っておく必要がある時間的制約のある更新 {#time-sensitive}

>[!IMPORTANT]
>
>[!DNL Adobe Target]およびお客様の実装に関連する時間制限のある更新については、[!DNL Adobe]が[!UICONTROL Experience League]を通じて詳細なリリースノートとドキュメントを提供します。 自社の導入に関連して、次の重要なハイライトを確認しましょう。

### [!DNL Target] UI バージョン トグルの非推奨化

詳しくは、[[!DNL Target] UIの更新に関するFAQ](/help/main/c-intro/updated-ui-faq.md)を参照してください。

## その他のリソース

| リソース | 詳細 |
|---|---|
| [リリースノート：Adobe Target Platform Experience Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=ja) | Platform Web SDK の各バージョンの変更点に関する詳細です。 |
| [at.js のバージョンの詳細](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html?lang=ja){target=_blank} | [!DNL Adobe Target] at. js JavaScript ライブラリの各バージョンの変更点についての詳細です。 |
| [ドキュメントの変更点](/help/main/r-release-notes/doc-change.md) | このリリースノートに含まれていない、このガイドのアップデートに関する詳細情報。 |
| 以前のリリースの[&#x200B; リリースノート &#x200B;](/help/main/r-release-notes/release-notes-for-previous-releases.md) | Target StandardおよびTarget Premiumの以前のリリースの新機能と機能強化について説明します。 |
| [Adobe Experience Cloud リリースノート &#x200B;](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=ja){target=_blank} | Adobe Experience Cloud ソリューションの最新のリリースノート。 |

## プレリリース情報 {#section_5D588F0415A2435B851A4D0113ACA3A0}

次のリソースでは、次の[!DNL Target] リリースで何がリリースされるかを確認できます。

| リソース | 詳細 |
|---|---|
| [Adobe 優先製品のアップデート](https://www.adobe.com/jp/subscription/priority-product-update.html){target=_blank} | [!DNL Target] およびその他の [!DNL Adobe Experience Cloud] ソリューションに対する今後の製品の機能強化に関する事前通知を受信します。 |
| [Target リリースノート - プレリリース](/help/main/r-release-notes/target-release-notes.md){target=_blank} | プレリリース情報を含む、今月の[!DNL Target] リリースに関する情報。 |
