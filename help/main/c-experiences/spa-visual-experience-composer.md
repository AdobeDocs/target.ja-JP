---
keywords: spa vec; react; angular; react.js; spa visual experience composer; spa experience composer オプション; シングルページアプリケーション; シングルページアプリ; spa; モバイルエクスペリエンスオプション; target ビュー
description: Adobe [!DNL Target]のSPA VECを使用してテストを作成し、継続的な開発の依存関係を持たずにSPA上のコンテンツを個人用にパーソナライズする方法を説明します。
title: SPA Visual Experience Composerの基本を学ぶ
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: fd3dcfaa-e5c6-45a1-8229-9c206562e5b0
TQID: 'https://experienceleague.adobe.com/SilMhoqEp7o5GvyO2vzBt83e8EmiULUvo14Y-E-PcJA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1379069678c1705b3268c68de6c1999878eebd78
workflow-type: tm+mt
source-wordcount: '1030'
ht-degree: 15%
---
# SPA Visual Experience Composerの基本を学ぶ {#spa-vec}

>[!BEGINSHADEBOX]

**このページ：** [!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** （VEC）を使用して、A/B テストおよびエクスペリエンスのターゲット設定アクティビティを単一ページ アプリケーションで作成する方法を説明します。

>[!ENDSHADEBOX]

**[!UICONTROL Visual Experience Composer]** （VEC）は、マーケターが[!DNL Adobe Target]のグローバル mboxを通じて、従来のマルチページアプリケーションでアクティビティを作成し、エクスペリエンスをパーソナライズするための実用的な方法を提供します。 このアプローチは、ページの読み込み時または後続のサーバーコールを通じてオファーを取得することに依存しており、次の図に示すように、遅延が発生します。 シングルページアプリケーション（SPA）の場合、この遅延はユーザーエクスペリエンスとアプリケーションのパフォーマンスを低下させます。

![従来のライフサイクルと SPA のライフサイクルの比較](/help/main/c-experiences/assets/trad-vs-spa.png)

SPA向けVECは、マーケターが継続的な開発に依存することなく、SPAでテストを作成し、コンテンツをパーソナライズすることを可能にします。 ReactやAngularなどの一般的なフレームワークで[A/B テスト &#x200B;](/help/main/c-activities/t-test-ab/test-ab.md)および[&#x200B; エクスペリエンスのターゲット設定](/help/main/c-activities/t-experience-target/experience-target.md) （XT）アクティビティを作成するために使用できます。

## ビューとシングルページアプリケーション {#spa-views}

SPA用VECは、SPA エクスペリエンスを構成するビジュアル要素の論理グループである「ビュー」という概念に依存しています。 SPAは、ユーザーのインタラクションに基づいて、URLではなくビューを通じて移行すると見なされます。 ビューは、サイト全体またはサイト内の視覚要素のグループを表すことができます。

次の表に、Reactで実装された仮想e コマースサイトのビューの例を示します。 リンクをクリックすると、新しいブラウザータブでデモサイトが開きます。

<table>
<thead><tr><th>ページ</th><th>ビューの内容</th><th>ビュー名</th><th>例</th></tr></thead>
<tbody>
<tr><td>ホームサイト</td><td>イースターの販売と最新の製品を宣伝するヒーロー画像を含むホームサイト全体。</td><td><code>home</code></td><td><img src="/help/main/c-experiences/assets/home.png" alt="ホームページのスクリーンショット" width="600"></td></tr>
<tr><td>製品サイト</td><td>製品ページ全体、またはビューとしてグループ化されたそのページに表示される4つの製品。</td><td><code>products</code></td><td><img src="/help/main/c-experiences/assets/product-site.png" alt="製品サイトのスクリーンショット" width="600"><img src="/help/main/c-experiences/assets/product-site-2.png" alt="4つの製品がグループ化された製品サイトのスクリーンショット" width="600"></td></tr>
<tr><td><strong>さらに読み込む</strong>をクリックした後の製品サイト</td><td>2行目の製品のみです。 URLは変更されません。</td><td><code>PRODUCTS-PAGE-2</code></td><td><img src="/help/main/c-experiences/assets/product-site-3.png" alt="製品の2行目が表示された製品サイトのスクリーンショット" width="600"></td></tr>
<tr><td>チェックアウト</td><td>配達オプション（通常の配達または速達便）。</td><td><code>View Delivery Preferences</code></td><td><img src="/help/main/c-experiences/assets/checkout.png" alt="チェックアウトのスクリーンショット" width="600"></td></tr>
<tr><td><strong>通常の配信</strong>を選択したチェックアウト</td><td>選択に応じてコンテンツをパーソナライズするために、配信の環境設定ごとに1つのビューを設定します。</td><td><code>Normal Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-normal.png" alt="「通常の配信」が選択されたチェックアウトのスクリーンショット" width="600"></td></tr>
<tr><td><strong>Express Delivery</strong>を選択したチェックアウト</td><td>選択に応じてコンテンツをパーソナライズするために、配信の環境設定ごとに1つのビューを設定します。</td><td><code>Express Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-express.png" alt="Express Deliveryを選択したチェックアウトのスクリーンショット" width="600"></td></tr>
</tbody>
</table>

これらのビューを使用すると、マーケターはA/B テストを実行して、**[!UICONTROL Express Delivery]**&#x200B;を選択したときにボタンの色を青から赤に変更すると、両方の配信オプションでボタンを青に保つのに比べて、コンバージョンが増加するかどうかを確認できます。

## SPA VECの設定と使用 {#spa-vec-workflow}

SPAでVECを使用するには、1回限りの開発者セットアップを行い、続いてマーケターによるアクティビティの作成が必要です。 次のページでは、開発者の設定と高度なシナリオについて説明し、次のセクションではアクティビティの作成方法について説明します。

* [SPA VEC](/help/main/c-experiences/spa-implement-views.md)のビューを実装：at.js 2.xをインストールし、各ビューに`triggerView()`を呼び出します。
* [SPA VEC](/help/main/c-experiences/spa-advanced-topics.md)の高度なトピック：最新のプロファイルデータを含むビューを取得し、Analytics for Target （A4T）を使用してページ配信設定を設定します。

## VECでのアクティビティの作成 {#create-spa-activities}

`adobe.target.triggerView()`がパラメーターとして渡されたビュー名を持つSPAに実装されている場合（[SPA VEC](/help/main/c-experiences/spa-implement-views.md)のビューの実装を参照）、VECはこれらのビューを検出し、ユーザーはA/BまたはXT アクティビティのアクションと変更を作成できます。

>[!NOTE]
>
>SPAのVECは、通常のweb ページで使用されるものと同じです。 `triggerView()`を実装するSPAを開くと、追加の機能を利用できます。

[変更](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) パネルとアクションに対する2つの改善により、VECはSPAを操作できるようになりました。

* **変更パネル：** **[!UICONTROL 変更]** パネルは、ビュー用に作成されたアクションをキャプチャし、そのビューの下にあるビューのすべてのアクションをグループ化します。
* **アクション：** アクションをクリックすると、アクションが適用されるサイトの要素が強調表示されます。 ビューの下に作成された各アクションにはメニューがあり、**[!UICONTROL 詳細]** （**...**）で開きます オプションが表示されているボタン。

![変更パネル](/help/main/c-experiences/assets/modifications.png)

| オプション | 説明 |
| --- | --- |
| 情報 | アクションの詳細を表示します。 |
| 編集 | アクションのプロパティを直接編集します。 |
| その他のビューに適用 | アクションを、**[!UICONTROL 変更]** パネルに存在する1つ以上のビュー、またはVECで参照され、移動された1つ以上のビューに適用します。 アクションは、**[!UICONTROL 変更]** パネルに存在する必要はありません。<br>**注意**：この操作の後、VECのビュー（**[!UICONTROL 参照]**）に移動して、アクションが有効かどうかを確認します。 アクションをビューに適用できない場合にエラーが表示されます。 |
| 修正を削除 | アクションを削除します。 |

>[!NOTE]
>
>ページがVECに読み込まれる前、またはページの読み込みに失敗した場合でも、多くのアクションを実行できます。 サイトの読み込み前に編集できないアクションは、インターフェイスで無効になります。

より高度なシナリオについては、[SPA VEC](/help/main/c-experiences/spa-advanced-topics.md)の高度なトピックを参照してください。

## サポートされているアクティビティ

| アクティビティのタイプ | 対応? |
| --- | --- |
| [A/B テスト](/help/main/c-activities/t-test-ab/test-ab.md) | ○ |
| A/B テストおよびエクスペリエンスのターゲット設定（XT）アクティビティにおける[オファーとしてのレコメンデーション](/help/main/c-recommendations/recommendations-as-an-offer.md)<br> | ○ |
| [自動配分](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | ○ |
| [エクスペリエンスのターゲット設定](/help/main/c-activities/t-experience-target/experience-target.md) | ○ |
| [多変量分析テスト](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | × |
| [自動ターゲット](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | × |
| [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | × |
| [レコメンデーション](/help/main/c-recommendations/recommendations.md) | × |

SPA VECは自動ターゲットをサポートしていませんが、at.js 2.xがインストールされ、`triggerView()`が実装されているサイトでは、自動ターゲット A/B アクティビティを引き続き実行できます。

## サポートされる統合

| 統合 | 対応? |
| --- | --- |
| [Analytics for Target（A4T）](/help/main/c-integrating-target-with-mac/a4t/a4t.md) | ○ |
| [Experience Cloud Audiences](/help/main/c-integrating-target-with-mac/mmp.md) | ○ |
| [顧客属性](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html?lang=ja){target=_blank} | ○ |
| [AEM エクスペリエンスフラグメント](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) | ○ |

## サポートされる機能 {#supported-features}

| 機能 | 対応? |
| --- | --- |
| [ワークスペースとプロパティ](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) | ○ |
| [QA リンク](/help/main/c-activities/c-activity-qa/activity-qa.md) | ○ |
| [フォームベースの Experience Composer](/help/main/c-experiences/form-experience-composer.md) | × |
| [カスタムコード](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) | ○ |
| [VEC オプション](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md) | すべて |
| [クリックの追跡](/help/main/c-activities/r-success-metrics/click-tracking.md) | ○ |
| [複数アクティビティ配信](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md) | ○ |

## トレーニングビデオ：Adobe Target での SPA VEC の使用

>[!VIDEO](https://video.tv.adobe.com/v/35062?captions=jpn)

詳しくは、[Adobe TargetでのVisual Experience Composer for Single Page Application （SPA VEC）の使用](https://helpx.adobe.com/jp/target/kt/using/visual-experience-composer-for-single-page-applications-feature-video-use.html)を参照してください。

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-visual-experience-composer.md}}
