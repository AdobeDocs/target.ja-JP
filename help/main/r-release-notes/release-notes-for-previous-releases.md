---
keywords: リリースノート、プレリリースノート、今後の機能強化、今後の修正、今後の機能、今後のリリース
description: Adobe Target の以前のリリースに含まれる機能、拡張機能、修正のリストを表示します。
title: 以前のリリースにはどのような機能が含まれていますか。
feature: Release Notes
exl-id: e4d261a1-d3aa-46ea-b1ce-efa76a90dc71
TQID: 'https://experienceleague.adobe.com/cjheajZKokzwCNspfQckh6PHh5ecetdj7vZrrq9IqXw'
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
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: e9001ce2-5245-4a8e-8601-dd958009072f
    internal-label: Web experience
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 32d9f9b0ebb37f558bce5ea327eba5c7388cfd20
workflow-type: tm+mt
source-wordcount: '6542'
ht-degree: 4%
---
# 以前のリリースのリリースノート

[!DNL Target Standard/Premium]、[!DNL Target] プラットフォームおよび [!DNL Target] JavaScript ライブラリ（at.js）のリリースノートなど、以前の [!DNL Adobe Target] リリースのリリースノートです。

リリースノートは、リリースの月と年ごとに降順で表示されます。

[!BADGE 新規]{type=Positive}は、新しい機能または機能強化を示します。 TGT-12345などのイシュー番号は、内部[!DNL Adobe]で使用されます。

>[!NOTE]
>
>今月の Target リリース（プラットフォームおよび Target Standard/Premium）について詳しくは、[Target のリリースノート（最新）](/help/main/r-release-notes/release-notes.md) を参照してください。

## リリースノート - 2026

## [!DNL Target Standard/Premium] 26.9.8 （2026年9月30日）

### 機能

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong> サンプルサイズ計算</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>サンプルサイズ計算ツールは、必要なトラフィックやテスト時間、エクスペリエンス数、検出できる最小効果などを推定することで、テストを開始する前にテストを計画するのに役立ちます。 アクティビティメニューから使用でき、入力を使用して、テストに必要なリソースとランタイムを判断するのに役立ちます。</p>
<p>サンプルサイズ計算機能は現在、ベータ版の機能として利用できます。</p>
<p>詳しくは、<a href="../c-activities/sample-size-calculator.md">詳細ドキュメント</a>を参照してください。</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>AI インサイト </strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>AI インサイトは、AIが生成した実験の学習と、手動トラフィック割り当てによるA/B テストアクティビティの最適化機会を提供します。 実験が統計的有意性に達すると、インサイトはそのパフォーマンスに貢献した可能性が高い勝者エクスペリエンスの属性を強調表示します。 推奨される機会には、新しい体験のアイデア、仮説、実装ガイダンスなどが含まれ、コンバージョン率の向上に役立ちます。</p>
<p>AI インサイト機能は現在、ベータ機能として利用できます。</p>
<p>詳しくは、<a href="../c-activities/ai-insights.md">詳細ドキュメント</a>を参照してください。</p>
</td>
</tr>
</tbody>
</table>

### 改善点

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL 管理] | **ユーザーにAI権限を付与できません**<br>&#x200B;製品管理者およびシステム管理者のアクセス権を持つユーザーは、他のユーザーにAI権限を付与できませんでした。 AI権限を有効にしようとすると、組織でAIが有効になっている場合でも`Unauthorized` エラーが発生しました。 | TGT-56261 |

## [!DNL Target Standard/Premium] 26.9.7 （2026年9月28日）


| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL レコメンデーション] | Visual Experience Composerの&#x200B;**「無効なユーザー入力」エラー**<br> Visual Experience ComposerでRecommendations アクティビティを編集すると、アクティビティを保存して閉じようとしたときに「無効なユーザー入力」エラーが表示される。 |  |


## [!DNL Target Standard/Premium] 26.9.6 （2026年9月24日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL Visual Experience Composer] （VEC） | **Visual Experience Composerを介してSSO認証ページにアクセスする際の無限のリダイレクトループ**<br> Visual Experience Composerに読み込まれたページ URLがSSO/ログインリダイレクトフローを通過すると、Visual Experience Composerは無限のリダイレクトループに入り、意図したページに到達しませんでした。 | TGT-56233 |

## [!DNL Target Standard/Premium] 26.9.5 （2026年9月21日（PT））

### 機能

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong> コンテンツの事前非表示</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>コンテンツを事前に非表示にすることで、Adobe Targetのパーソナライゼーションで変更されるセクションのみを非表示にし、コンテンツの読み込み中によりスムーズなエクスペリエンスを提供できます。 これにより、ページ全体を非表示にすることなく、新しいアクティビティを開始する際の実装作業を最小限に抑えることができます。</p>
<p>以前は制限付き可用性でリリースされていましたが、この機能はすべての環境で使用できるようになりました（一般提供）。</p>
<p>詳しくは、<a href="../administrating-target/content-pre-hiding.md">詳細ドキュメント</a>を参照してください。</p>
</td>
</tr>
</tbody>
</table>

### 改善点

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL &#x200B; ターゲットの分析] | **A4T レポートリンクが[!DNL Target] UIで生成されませんでした**<br> [!DNL A4T] アクティビティの場合、基礎となるレポートデータが[!DNL Target] UIと[!DNL Adobe Analytics] UIの両方に表示されていたにもかかわらず、**[!UICONTROL レポート]** セクションでレポートリンクが生成されませんでした。 | TGT-56247 |

## [!DNL Target Standard/Premium] 26.9.4 （2026年9月17日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL Visual Experience Composer] （VEC） | **[!UICONTROL 最も上のページ要素の[!DNL Experience Fragments]に対して] インサートコントロールにアクセスできません**<br> Visual Experience Composerで、ページの最も上の要素を選択すると、ページが上にスクロールされ、**[!UICONTROL インサートビアー]** コントロールが選択できない表示可能ビューポートの上にレンダリングされました。 | TGT-55829 |

## [!DNL Target Standard/Premium] 26.9.3 （2026年9月16日（PT））

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL レポート] | **一部の[!DNL A4T Auto-Target] レポートで[!UICONTROL 上昇率]と[!UICONTROL 信頼性]の値が見つかりません**<br>&#x200B;訪問コンバージョン率を最大化&#x200B;**の最適化目標を使用する[!DNL A4T Auto-Target]のアクティビティについて、デフォルトの**&#x200B;[!UICONTROL &#x200B; マイプライマリ指標&#x200B;]&#x200B;**レポート指標が正しく解決されず、**&#x200B;[!UICONTROL &#x200B;上昇率&#x200B;]&#x200B;**と**&#x200B;[!UICONTROL &#x200B;信頼性&#x200B;]&#x200B;**が空白になっています。** | TGT-56137 |
| [!UICONTROL &#x200B; ターゲットの分析] | **[!UICONTROL レポート Source] フィールドは、[!DNL Analytics] アクセスのないライブアクティビティに対して読み取り専用になりました**<br>&#x200B;以前は、ライブアクティビティの所有者が[!DNL Adobe Analytics]にアクセスできなかった場合、**[!UICONTROL レポート Source]** フィールドとその関連フィールドは編集可能なままでした。 | TGT-56089 |

## [!DNL Target Standard/Premium] 26.9.2 （2026年9月8日）


| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL レコメンデーション] | **[!DNL New]ユーザーインターフェイスがフィード URLを正しくエンコードしていません**<br>&#x200B;新しい[!DNL Target] インターフェイスでURLからレコメンデーションフィードを作成する際、フィード URLが正しくエンコードされていないため、不明なエラーが発生してフィードの作成に失敗しました。 | TGT-56084 |
| [!UICONTROL レポート] | **自動セグメントレポートで、属性値が常に表示されない**<br>&#x200B;自動セグメントレポートでは、[!DNL Automated Personalization]および[!DNL Auto-Target] アクティビティの属性値と範囲が一貫して表示されない。 一部の自動セグメントでは、関連付けられた値や範囲ではなく、属性名のみが表示されていました。 | TGT-55855 |

## [!DNL Target Standard/Premium] 26.9.1 （2026年9月1日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL オーディエンス] | **アクティビティ専用のオーディエンスを含むアクティビティのコピーに失敗する**<br> A/B アクティビティでアクティビティ専用（ローカル範囲）のオーディエンスルールとカスタムコードの変更が使用されている場合、コピーをコピーして保存すると、「無効なオーディエンス ID」エラーが発生して失敗します。 | TGT-55785 |

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>[!DNL Adobe Target] MCP server — Recommendations tools （Public Beta） </strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>[!DNL Adobe Target] MCP サーバーはレコメンデーションツールを公開し、基準、コレクション、デザイン、プロモーション、および除外のリスト、検査、作成、更新を行い、AI アシスタントから製品カタログを直接検索できるようになりました。</p>
<p>この機能を利用するには、<strong>Target Premium</strong>を持つRecommendations対応テナントが必要です。このテナントはプレミアム以外のアカウントでは利用できません。</p>
<p>詳しくは、<a href="../c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md">MCP サーバーツールのリファレンス </a>を参照してください。</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.8.5 （2026年8月18日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| レコメンデーション | 除外とコレクションに対する&#x200B;**Null値フィルター**<br>&#x200B;除外ルールとコレクションフィルターを[!DNL Recommendations]で定義する際に、**値が存在する**&#x200B;および&#x200B;**値が存在しない**&#x200B;演算子を使用できるようになりました。 | TGT-55790 |
| [!UICONTROL Visual Experience Composer] （VEC） | **アクティビティを保存した後、VEC エディターに指標エレメントが表示されない**<br> アクティビティ レポートで指標が引き続き正しく追跡されていても、[!UICONTROL Visual Experience Composer]でアクティビティの目標と指標を編集したときに、以前に設定したクリック指標が表示されない問題を修正しました。 | TGT-55826 |
| [!UICONTROL Visual Experience Composer] （VEC） | VECの&#x200B;**断続的な「変更なし」メッセージ**<br> アクティブなExperience Targeting アクティビティの既存の変更に対して、**[!UICONTROL 変更]** パネルが断続的に「変更なし」と表示される問題を修正しました。 | TGT-55842 |

## [!DNL Target Standard/Premium] 26.8.3 （2026年8月13日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ、オファー、オーディエンス | **API/MCPで作成されたアクティビティ、オファー、オーディエンスに対して有効な**<br>&#x200B;管理APIと[!DNL Target]MCPを介して作成されたアクティビティ、オファー、オーディエンスを[!DNL Target]UIで編集できるようになりました。 [!DNL Adobe Target]APIで作成されたアクティビティをUIで編集すると、UIで変更されたものとして扱われます。 [!UICONTROL &#x200B; コピー]や[!UICONTROL 削除]など、以前に制限されていたアクションが、自分の権限とアクティビティステータスに応じて使用できるようになります。 | TGT-55116 |

## [!DNL Target Standard/Premium] 26.8.2 （2026年8月11日（PT））

| 面グラフ | 変更 | 問題 |
|---|---|---|
| オーディエンス | **アクティビティ専用オーディエンスを使用して、アクティビティでカスタムコードの変更をコピーして保存できない**<br> カスタムコードの変更を追加した後、アクティビティ専用オーディエンスを使用したアクティビティをコピーすると、「無効なオーディエンス ID」エラーで保存できない問題を修正しました。 | TGT-55785 |
| ローカリゼーション | **アクティビティ URLのマルチバイト文字が破損しています**<br> アクティビティ URLのマルチバイト文字が[!UICONTROL Visual Experience Composer]および&#x200B;**[!UICONTROL 衝突]** タブで破損しているように見える問題を修正しました。 | TGT-55708 |
| ローカリゼーション | 削除されたデザインを開くときに&#x200B;**ローカライズされないエラーメッセージ**<br>&#x200B;別のユーザーによって削除されたデザインを開こうとしたときに、**[!UICONTROL 要求されたリソースが見つからなかった]** エラーメッセージがローカライズされない問題を修正しました。 | TGT-50902 |

## [!DNL Target Standard/Premium] 26.8.1 （2026年8月4日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL Visual Experience Composer] （VEC） | **エクスペリエンスオーディエンス  パネルのアイコンが切り捨てられました**<br> アクティビティの作成中に、**[!UICONTROL 追加]**&#x200B;および展開/折りたたみアイコンが&#x200B;**[!UICONTROL エクスペリエンスオーディエンス]** パネルで非表示または切り捨てられる問題を修正しました。 | TGT-55372 |

## [!DNL Target Standard/Premium] 26.7.5 （2026年7月30日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | [!DNL A/B Test (Manual)] アクティビティ **<br>[!DNL A/B Test (Manual)]アクティビティの** ベイズ統計が、Welchのt テストの代替としてベイズ統計をサポートするようになりました。 [!UICONTROL 目標と設定]の統計的手法を選択します。ベイズ活動のレポートには、[!UICONTROL &#x200B; ビートコントロールの可能性]などの確率ベースの決定指標と、周波数論的な信頼区間の代わりに信頼性の高い区間が表示されます。 |  |
| アクティビティ | [!DNL Auto-Allocate]のアクティビティ **<br>[!DNL Auto-Allocate]の**[!DNL Customer Journey Analytics]&#x200B;件のレポートで、[!DNL Target]と[!DNL Adobe Analytics] （A4T）に加えて、[!DNL Customer Journey Analytics]をレポートソースとして使用できるようになりました。 |  |
| [!UICONTROL Visual Experience Composer] （VEC） | **アクティビティでHTML オファーを選択または変更できない**<br>&#x200B;特定のHTMLまたはエクスペリエンスフラグメントオファーをアクティビティに追加すると[!UICONTROL Visual Experience Composer]がクラッシュし、オファーの選択または変更が妨げられる問題を修正しました。 | TGT-55732 |

## [!DNL Target Standard/Premium] 26.7.4 （2026年7月23日（PT））

| 面グラフ | 変更 | 問題 |
|---|---|---|
| レポート | 特定のモバイルオーディエンスでは&#x200B;**コンバージョン率グラフを使用できません**<br>&#x200B;特定のモバイルオーディエンスでは[!UICONTROL &#x200B; コンバージョン率] グラフがレンダリングされない問題を修正しました。 | TGT-55611 |
| レポート | **「表示されたmbox」のコンバージョン目標がドロップダウンから選択すると機能しない**<br> 「表示されたmbox」のコンバージョン目標の[!UICONTROL 目標と設定]でドロップダウンからmboxを選択すると、mbox名が誤って保存され、コンバージョンが記録されない問題を修正しました。 | TGT-55588 |
| オーディエンス | オーディエンスライブラリページの&#x200B;**レイアウトの問題**<br> サイドナビゲーションが折りたたまれている間に[!UICONTROL &#x200B; オーディエンスライブラリ &#x200B;] ページでフィルターが有効にされていた際に発生していたレイアウトの問題を修正しました。 | TGT-55502 |
| [!UICONTROL Visual Experience Composer] （VEC） | **モバイルバージョンが正しく読み込まれない**<br>&#x200B;更新する方法が[!UICONTROL Visual Experience Composer]で提供されない問題を修正し、モバイルビューが正しく読み込まれませんでした。 | TGT-54408 |
| [!UICONTROL Visual Experience Composer] （VEC） | **変更アクションの編集または削除が機能しない**<br>&#x200B;編集または削除が[!UICONTROL 編集エクスペリエンス &#x200B;] ビューから機能しない問題を修正しました。 | TGT-55250 |
| [!UICONTROL Visual Experience Composer] （VEC） | アクティビティの読み込み後に&#x200B;**参照モードが応答しなくなった**<br>&#x200B;修正を含むエクスペリエンスで[!UICONTROL 参照] モードが応答しなくなった問題を修正し、さらにナビゲーションとオーサリングを妨げました。 | TGT-55306 |
| [!UICONTROL Visual Experience Composer] （VEC） | **Salesforce LWC （Shadow DOM）**<br>&#x200B;内で要素を選択できない問題を修正しました。[!UICONTROL Visual Experience Composer]がShadow DOMを使用してSalesforce Lightning Web コンポーネント内にネストされた要素を選択できず、「セレクターが見つかりません」エラーが発生する問題を修正しました。 | TGT-54956 |
| [!UICONTROL Visual Experience Composer] （VEC） | **重複するオファーが[!UICONTROL Visual Experience Composerに表示される]**<br>変更とオファーがアクティビティのオーサリング UIで断続的に重複して表示される問題を修正しました。 | TGT-55685 |
| 管理 | **コンテンツ生成アシスタントの名前を[!UICONTROL &#x200B; コンテンツの生成]**<br> コンテンツ生成機能の名前を[!UICONTROL &#x200B; コンテンツの生成]に[!DNL Target]UI サーフェス間で変更しました。 | TGT-55689 |
| レコメンデーション | プロファイル属性を使用した&#x200B;**人気ベースのレコメンデーション**<br>[!DNL Target]&#x200B;では、国、優先言語、メンバーシップレベルなどの訪問者プロファイル属性ごとに、人気レコメンデーション、最も閲覧された販売者および上位セラーをグループ化できるようになりました。 （TAPER-7614） |  |
| レコメンデーション | **Recommendations コレクションが[!UICONTROL &#x200B; コレクション &#x200B;]とアクティビティ設定**<br>&#x200B;の間で一致しない問題を修正しました。[!UICONTROL Recommendations] コレクションで、アクティビティ設定から表示した際に、[!UICONTROL Recommendations] > [!UICONTROL &#x200B; コレクション &#x200B;] ビューと比較して、追加の非適格エンティティが返される問題を修正しました。 | TGT-55554 |

## [!DNL Target Standard/Premium] 26.7.2 （2026年7月16日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | **アクティビティの概要 ページ**<br>&#x200B;の目標情報が正しくありません。[!DNL Automated Personalization] アクティビティの[!UICONTROL &#x200B; アクティビティの概要] ページで、最適化目標ではなく追加の目標が表示される問題を修正しました。 | TGT-55553 |
| アクティビティ | **ページ間を[!UICONTROL 参照] モードで移動する際に画面が応答しない**<br> ページ間を[!UICONTROL 参照] モードで移動する際に画面が応答しない問題を修正しました。 | TGT-55565 |
| ホームページ | [!UICONTROL &#x200B; トップパフォーマー]および[!UICONTROL 保存]**<br>の&#x200B;**UIの変更トップパフォーマーのUIを更新し、エクスペリエンスを保存しました。 | TGT-54975 |
| オーディエンス | **プロファイルスクリプトを作成 ダイアログの ローカライズされていない文字列**<br> プロファイルスクリプトを作成[!UICONTROL &#x200B; ダイアログの文字列がローカライズされていない問題を修正しました。] | TGT-51527 |

## [!DNL Target Standard/Premium] 26.7.1 （2026年7月9日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | **アクティビティ 、[!UICONTROL &#x200B; オーディエンス &#x200B;]、[!UICONTROL &#x200B; オファー] ページ**<br>&#x200B;のソース表示に一貫性がない問題を修正しました。[!UICONTROL &#x200B; アクティビティ &#x200B;]、[!UICONTROL &#x200B; オーディエンス &#x200B;]、[!UICONTROL &#x200B; オファー] ページでソースが一貫して表示されない問題を修正しました。 | TGT-55247 |
| アクティビティ | **UIを使用して編集すると、アクティビティソースが変更される**<br> UIを使用してアクティビティを編集すると、元のアクティビティソースが変更される問題を修正しました。 | TGT-55248 |
| オーディエンス | **オーディエンスを編集する際のデフォルトのワークスペースが正しくありません**<br> オーディエンスを編集した後にデフォルトのワークスペースが正しくない問題を修正しました。 | TGT-55510 |
| レポート | **5月のCSV レポートのダウンロードに失敗しました**<br> 5月のCSV レポートのダウンロードに失敗した問題を修正しました。 | TGT-55524 |

## [!DNL Target Standard/Premium] 26.6.8 （2026年6月24日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | **APIおよびMCP用のSource フィルターがリソースを作成しました**<br> アクティビティ、オーディエンス、およびオファーのリストページで[!UICONTROL Adobe Target API]または[!UICONTROL Adobe Target MCP]によるフィルタリングが機能しない問題を修正しました。 | TGT-55236 |
| アクティビティ | **アクティビティソースフィルターの値**<br>&#x200B;新しく作成されたオーディエンスが[!UICONTROL Adobe Target API]または[!UICONTROL Adobe Target MCP] ソースフィルターに表示されない問題を修正しました。 | TGT-55237 |
| ローカリゼーション | [!UICONTROL Create JSON Offer] モーダルの&#x200B;**ローカライズされていない文字列**<br> アクティビティの作成中に、[!UICONTROL Name]と[!UICONTROL Workspace]を含む[!UICONTROL Create JSON Offer] モーダルの文字列がローカライズされない問題を修正しました。 | TGT-50084 |
| ローカリゼーション | [!UICONTROL Recommendations] アクティビティの&#x200B;**ローカライズされていないトーストメッセージ**<br> フォームベースの[!UICONTROL Recommendations] アクティビティでレコメンデーションを追加する際にローカライズされていないトーストメッセージが表示される問題を修正しました。 | TGT-50463 |
| ローカリゼーション | [!UICONTROL &#x200B; コレクション &#x200B;]および[!UICONTROL 除外] ダイアログの&#x200B;**ローカライズされていない文字列**<br> コレクション および[!UICONTROL 除外] ダイアログの[!UICONTROL Recommendations]で「項目ペイロード」文字列がローカライズされていない問題を修正しました。 | TGT-51542 |
| ローカリゼーション | 「[!UICONTROL Audiences]」タブの&#x200B;**ローカライズされていない「承認者」文字列**<br> Audience Library ページの[!UICONTROL Workspace]列で「承認者」文字列がローカライズされていない問題を修正しました。 | TGT-51751 |

## [!DNL Target Standard/Premium] 26.6.5 （2026年6月17日（PT））

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | **アクティビティがソースで削除されたオーディエンスを使用する際のエラー**<br> アクティビティがソースで削除された1つ以上のオーディエンスを使用していることを示すエラーが表示される問題を修正しました。 | TGT-55272 |
| [!UICONTROL Analytics for Target]（A4T） | **A4T レポートが表示されない**<br> Analytics for Target （A4T） レポートが表示されない問題を修正しました。 | TGT-55432 |

## [!DNL Target Standard/Premium] 26.6.4 （2026年6月16日（PT））

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | 更新された[!DNL Target] UIの&#x200B;**[!UICONTROL 保存と閉じる]**<br>&#x200B;更新された[!DNL Target] UIの&#x200B;**[!UICONTROL 保存と閉じる]** オプションを復元しました。 | TGT-55152 |
| アクティビティ | 更新された[!DNL Target] UIの&#x200B;**QA URL**<br>&#x200B;更新された[!DNL Target] UIでQA URLが正しく機能しない問題を修正しました。 （[TGT-55110](https://jira.corp.adobe.com/browse/TGT-55110)） |  |
| ローカリゼーション | アクティビティ概要グラフ レポートの&#x200B;**ローカライズされていないパーセント形式**<br> アクティビティ概要&#x200B;**ページの「**&#x200B;[!UICONTROL &#x200B; レポート &#x200B;]&#x200B;**」タブの「**&#x200B;[!UICONTROL &#x200B; グラフ表示&#x200B;]&#x200B;**」で、パーセント形式がグラフにローカライズされていない問題を修正しました。** | TGT-50100 |
| ローカリゼーション | アクティビティ URLの&#x200B;**日本語の文字**<br> アクティビティ URLの日本語の文字が&#x200B;**[!UICONTROL アクティビティの概要]** ページとアクティビティの保存後にアクティビティリストで破損して表示される問題を修正しました。 | TGT-53459 |
| ローカリゼーション | **デフォルトのアクティビティ名にタイムスタンプがローカライズされない**<br> アクティビティの作成中にデフォルトのアクティビティ名を保持すると、タイムスタンプがアクティビティタイトルにローカライズされない問題を修正しました。 | TGT-53273 |
| [!UICONTROL レコメンデーション] | フィード作成後のURL内の&#x200B;**マルチバイト文字**<br> フィード作成後にURL内でマルチバイト文字が破損して表示される問題を修正しました。 | TGT-54793 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.6.3 （2026年6月11日（PT））

| 面グラフ | 変更 | 問題 |
|---|---|---|
| ローカリゼーション | アクティビティ作成中に、オーディエンスカレンダーモーダルで週の最初の日が&#x200B;**ローカライズされない問題を修正しました**<br> アクティビティ作成中に、週の最初の日が&#x200B;**[!UICONTROL 作成]**、**[!UICONTROL 編集]**、**[!UICONTROL オーディエンスを複製]** モーダルでカレンダーにローカライズされない問題を修正しました。 | TGT-50510 |
| ローカリゼーション | アクティビティ概要レポートの&#x200B;**ローカライズされていないパーセント形式**<br> パーセント形式が、**[!UICONTROL アクティビティ概要]** ページの「**[!UICONTROL レポート]**」タブのテーブルにローカライズされていない問題を修正しました。 | TGT-50094 |
| ローカリゼーション | **条件の作成 ダイアログでローカライズされていない番号形式**<br>&#x200B;番号形式が&#x200B;**[!UICONTROL Recommendations]**&#x200B;の&#x200B;**[!UICONTROL 条件の作成]** ダイアログでローカライズされていない問題を修正しました。 | TGT-52250 |

## [!DNL Target Standard/Premium] 26.6.1 （2026年6月4日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | **アクティビティ概要[!UICONTROL のアクティビティ URLが不完全です]**<br> アクティビティ概要[!UICONTROL がアクティビティの完全なURLを表示しない問題を修正しました。] | TGT-54029 |
| アクティビティ | アクティビティレポートの&#x200B;**ローカライズされていない日付形式**<br>&#x200B;日付の形式が、**[!UICONTROL プリセット日付範囲]** ドロップダウンリストから&#x200B;**過去X日間** オプションを選択した際に&#x200B;**[!UICONTROL レポート]** タブでローカライズされなかった問題を修正しました。 | TGT-51637 |
| アクティビティ | **特定のGB18030文字を含むフォームベースのアクティビティを[!UICONTROL 場所]**<br>に保存できない&#x200B;**[!UICONTROL &#x200B;場所&#x200B;]**&#x200B;フィールドに特定のGB18030文字が含まれている場合に、フォームベースのアクティビティを保存できない問題を修正しました。 | TGT-46980 |
| [!UICONTROL オーディエンス] | 簡体字中国語と繁体字中国語のオーディエンスフローを作成の&#x200B;**ローカライズされていないカレンダー**<br>&#x200B;作成中に、**[!UICONTROL 時間枠]**&#x200B;属性の&#x200B;**[!UICONTROL 開始]**&#x200B;および&#x200B;**[!UICONTROL 終了]** フィールドのカレンダーが、簡体字中国語（CHS）および繁体字中国語（CHT）ロケールでローカライズされない問題を修正しました。 | TGT-50619 |
| [!UICONTROL Visual Experience Composer] （VEC） | 更新されたActivity Builderの&#x200B;**ローカライズされていないツールヒント**<br>&#x200B;更新された[!UICONTROL Visual Experience Composer]のActivity Builderで&#x200B;**[!UICONTROL 調整]**&#x200B;および&#x200B;**[!UICONTROL コンテンツ]**&#x200B;情報ツールヒントがローカライズされなかった問題を修正しました。 | TGT-53721 |
| [!UICONTROL Visual Experience Composer] （VEC） | **Experience Audiences[!UICONTROL の[!UICONTROL すべての訪問者]がローカライズされていません]**<br>左側のレールの&#x200B;**[!UICONTROL &#x200B; Experience Audiences &#x200B;]**&#x200B;の&#x200B;**[!UICONTROL &#x200B;すべての訪問者&#x200B;]**&#x200B;文字列が[!UICONTROL Visual Experience Composer]でローカライズされていない問題を修正しました。 | TGT-50086 |
| [!UICONTROL レポート] | **プリセットを作成 ウィンドウの ローカライズされていない日付形式**<br> プリセットを作成&#x200B;**[!UICONTROL ウィンドウの**&#x200B;[!UICONTROL &#x200B;日付範囲&#x200B;]&#x200B;**フィールドの日付形式がローカライズされていない問題を修正しました。]** | TGT-49239 |
| ローカリゼーション | **GB18030文字が複数の領域に表示される**<br>&#x200B;一部のPrivate Use Area文字が、**[!UICONTROL Audience]** UI、**[!UICONTROL 管理]**、**[!UICONTROL プロパティ]**、モバイルビューポート設定、およびトースト通知で誤って文字として表示される問題を修正しました。 | TGT-49622、TGT-49623、TGT-49624、およびTGT-49625 |

## [!DNL Target Standard/Premium] 26.5.2 （2026年5月14日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| 管理 | 許可されたURLの&#x200B;**正規表現の検証**<br>&#x200B;適切な検証を行わずに、**[!UICONTROL 許可されたURL]** フィールドに無効な正規表現を入力できる問題を修正しました。 | TGT-55095 |
| オーディエンス | [!UICONTROL &#x200B; オーディエンスを編集] ダイアログ **<br>の **&#x200B; ボタンが、**&#x200B;[!UICONTROL オーディエンスを編集]** ダイアログ内のボタンが正しくレンダリングされなくなっていた問題を修正しました。 | TGT-54638 |

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>[!DNL Adobe Target] MCP サーバー（パブリック Beta） </strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>[!DNL Adobe Target] 現在では、MCP （Model Context Protocol）サーバーが提供されており、MCP互換のアプリケーション内で実験、パーソナライゼーション、レポート作成の操作を直接表示できます。 この統合により、マーケティング部門と技術部門のペルソナは、A/B テストの検査、パフォーマンスレポートの分析、オーディエンスとオファーの調査を行うことができます。これらはすべて、複数のUI画面を移動したり、REST APIに対してクエリを記述したりするのではなく、自然言語のプロンプトを使用します。 [!DNL Adobe Target]この機能は現在、<strong>Claude Web</strong>、<strong>Claude Desktop</strong>、<strong>Claude Code</strong>、<strong>Cursor</strong>、および<strong>ChatGPT</strong>で利用できます。</p>
<p>この機能は、パブリック Betaのすべてのユーザーが利用できます。</p>
<p>詳細については、[[!DNL Adobe Target] MCP server] （../c-integrating-target-with-mac/mcp/target-mcp.md）を参照してください。</p>
</td>
</tr>
</tbody>
</table>

## [!DNL Target Standard/Premium] 26.5.3 （2026年5月21日（PT））

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL 新機能] ページ | **新しい[!UICONTROL 新機能] ページ**<br>&#x200B;製品から離れることなく、最新の機能、機能強化、更新を発見できるように、[!DNL Adobe Target] UIに新しい&#x200B;**[!UICONTROL 新機能]** ページを追加しました。 | TGT-55137 |
| アクティビティ | **Automated Personalization アクティビティでターゲティングを編集する際に選択したエクスペリエンスが間違っている**<br> Automated Personalization （AP）アクティビティで&#x200B;**[!UICONTROL ターゲティング]** ステップを編集する際に、間違ったエクスペリエンスを選択できる問題を修正しました。 | TGT-55176 |
| アクティビティ | **スケジュールされたアクティビティを閉じる前の日付**<br> スケジュールされたアクティビティを閉じるために前の日付を選択できない問題を修正しました。 | TGT-55163 |

<!--
* **Blank page or CORS errors with Enhanced Experience Composer.** Fixed an issue where the [!UICONTROL Visual Experience Composer] could fail to load when Enhanced Experience Composer (EEC) was enabled. (TGT-54576)

|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.5.1 （2026年5月7日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | **[!UICONTROL グラフビュー]がテーブルとダウンロードと同期していません**<br>&#x200B;一部の日付範囲の&#x200B;**[!UICONTROL グラフビュー]**&#x200B;で、アクティビティレポートに欠落またはゼロの指標が表示される問題を修正しました。**[!UICONTROL テーブルビュー]**&#x200B;とダウンロードしたレポートに正しい値が表示されたにもかかわらず。 | TGT-54998 |
| [!UICONTROL オーディエンス] | **オーディエンス使用リストが完全にレンダリングされない**<br> オーディエンスの詳細の&#x200B;**[!UICONTROL 使用]** セクションで、そのオーディエンスに追加のアクティビティが関連付けられている場合でも、マッピングされたアクティビティのサブセットのみが表示される問題を修正しました。 | TGT-55094 |
| [!UICONTROL 管理] | **最後のオクテット IPの難読化に関する確認**<br>&#x200B;管理者&#x200B;**>**&#x200B;[!UICONTROL &#x200B;実装&#x200B;]&#x200B;**の**&#x200B;[!UICONTROL &#x200B;訪問者のIP アドレスを難読化&#x200B;]&#x200B;**から**&#x200B;[!UICONTROL &#x200B;最後のオクテット &#x200B;]&#x200B;**に変更すると、確認ダイアログで[!DNL Target]が訪問者のIP アドレスの最後のオクテットを非表示にすることが説明されるようになりました。** | TGT-44821 |
| [!UICONTROL Visual Experience Composer] （VEC） | **Enhanced Experience Composer （EEC）を使用した空白または不完全なページ**<br>**[!UICONTROL Enhanced Experience Composer]**&#x200B;が有効になっている場合、[!UICONTROL Visual Experience Composer]がエディターでサイトを読み込めない問題を修正しました。 | TGT-54576 |

## [!DNL Target Standard/Premium] 26.4.4 （2026年4月28日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | **レポート内のオーディエンスフィルターに関するエラー**<br>&#x200B;目標と設定&#x200B;**[!UICONTROL 内のオーディエンスフィルターを変更すると、[!DNL Target] ユーザーインターフェイスの「レポート」セクションでエラーが発生する問題を修正しました。]** | TGT-55006 |
| アクティビティ | **アクティビティを優先度で並べ替え**<br> アクティビティ リストの優先度で並べ替えを追加しました。**[!UICONTROL 優先度]**&#x200B;列ヘッダーを使用し、昇順と降順は他の並べ替え可能な列と一致しています。 | TGT-54948 |
| アクティビティ | **保存後に追加のアクティビティプロパティが保持されない**<br>&#x200B;特定の&#x200B;**[!UICONTROL プロパティ]**&#x200B;の選択がアクティビティの保存および再開後も保持されない問題を修正しました。 | TGT-53889 |
| ローカリゼーション | [!UICONTROL &#x200B; ページ配信] ルール演算子&#x200B;**<br>日本語UIのページ配信ルール演算子ラベルの読み取り不可能または破損した文字列を修正しました。** | TGT-53097 |
| API | **レポート [!DNL GraphQL] APIの`segmentId`**<br>のサポートにより、`segmentId`がレポート [!DNL GraphQL] APIに追加されました。 | TGT-55021 |
| [!UICONTROL Visual Experience Composer] （VEC） | **エディターで間違ったエクスペリエンスに表示される変更**<br>&#x200B;削除または他の変更が、[!UICONTROL Visual Experience Composer]でエクスペリエンスを切り替えた後、間違ったエクスペリエンスに表示される問題を修正しました。 | TGT-54955 |
| [!UICONTROL Visual Experience Composer] （VEC） | 挿入HTMLを削除する際に&#x200B;**変更が削除されました**<br>&#x200B;追加された&#x200B;**[!UICONTROL 挿入前]**&#x200B;または&#x200B;**[!UICONTROL 挿入後]**&#x200B;の&#x200B;**[!UICONTROL HTML]** ブロックを削除すると、CSS セレクターを持たないリンクされた変更も削除される問題を修正しました。 | TGT-54530 |

## [!DNL Target Standard/Premium] 26.4.3 （2026年4月9日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | 一部のアクティビティに&#x200B;**場所がありません**<br>&#x200B;一部のアクティビティに&#x200B;**[!UICONTROL 場所]**&#x200B;が見つからない問題を修正しました。 | TGT-54951 |
| アクティビティ | **レポート指標の列の順序**<br>&#x200B;更新された[!DNL Target] インターフェイスを使用すると、選択の全項目をクリアして指標を順番に再追加することなく、レポート指標を並べ替えることができます。 以前は、ユーザーはすべての指標の選択を解除し、目的の順序で再度選択する必要がありました。これは、多くの指標が有効になっている場合や、列の配置を調整して水平スクロールを制限する場合に時間がかかりました。 | TGT-53044 |

<!--
|Area|Change|Issue|
|---|---|---|
|[!UICONTROL Visual Experience Composer] (VEC)|**Click tracking for Experience B**<br>Fixed an issue where click tracking was not saved for **[!UICONTROL Experience B]** in the [!UICONTROL Visual Experience Composer].|TGT-54843|
-->

## [!DNL Target Standard/Premium] 26.4.2 （2026年4月7日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | **追加のビューに適用するとカスタムコードが保持される**<br>&#x200B;同じ&#x200B;**[!UICONTROL アクティビティ]**&#x200B;で、別の&#x200B;**[!UICONTROL ビュー]**&#x200B;のカスタムコードを追加または保存する際に、1つの&#x200B;**[!UICONTROL ビュー]**&#x200B;に適用されたカスタムコードが削除される問題を修正しました。 | TGT-53933 |

## [!DNL Target Standard/Premium] 26.4.1 （2026年4月2日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | **アクティビティ ビューに表示されるオーディエンス属性**<br>&#x200B;同じオーディエンスを&#x200B;**[!UICONTROL オーディエンス]** セクションから開いたときに表示された&#x200B;**[!UICONTROL アクティビティ]**&#x200B;から表示されるオーディエンスルールの詳細に、特定の属性が表示されない問題を修正しました。 | TGT-54742 |
| アクティビティ | **アクティビティ リスト ページでCSVを書き出し**<br>**[!UICONTROL CSVを書き出し]** アクションを追加しました。これにより、日常的な書き出しにAPIのみに依存することなく、フィルターの適用時を含め、ユーザーインターフェイスからアクティビティ リストを書き出すことができます。 | TGT-51466 |
| アクティビティ | **セレクターが見つからない場合にフラグが付けられたエクスペリエンスの変更**<br> エクスペリエンスの変更で、セレクターの有無チェックが実行されるようになりました。ページにセレクターが見つからない場合、変更は無効としてフラグが付けられます。 | TGT-54815 |
| アクティビティ | **[!UICONTROL 自動パーソナライゼーション &#x200B;] アクティビティ**<br> ユーザーが自動パーソナライゼーションアクティビティを確実に作成、編集、管理できないインターフェイスとアクティビティの読み込みの問題を修正しました。これにより、キャンペーンの設定がブロックされ、パーソナライゼーションのユースケースが遅れます。 | TGT-54421 |
| オーディエンス | アクティビティからオーディエンスを作成する際に&#x200B;**オーディエンス名と説明が表示される**<br> アクティビティフローからオーディエンスを作成または編集する際に、オーディエンス **[!UICONTROL 名前]**&#x200B;および&#x200B;**[!UICONTROL 説明]** フィールドが明確に表示されない問題を修正しました。また、**[!UICONTROL オーディエンス]**&#x200B;の下にオーディエンスを直接作成する場合と比較しました。 | TGT-54837 |
| インサイト | **[!UICONTROL ライブアクティビティ &#x200B;]がインサイトをカウント**<br> インサイトダッシュボードの&#x200B;**[!UICONTROL ライブアクティビティ]**&#x200B;指標が、**[!UICONTROL すべてのアクティビティ]**&#x200B;でライブとして表示されたアクティビティの数よりも多い合計を報告する可能性がある問題を修正しました。 | TGT-54788 |
| レコメンデーション | **グローバル除外[!UICONTROL の長いID リスト &#x200B;]**<br>古い除外リストと比較して、更新されたインターフェイスで&#x200B;**[!UICONTROL &#x200B; グローバル除外&#x200B;]**&#x200B;の長いID リストを貼り付けたり入力したりすると、不完全な除外リストが発生する問題を修正しました。 | TGT-54422 |
| [!UICONTROL Visual Experience Composer] （VEC） | **Visual Experience Composerの[!UICONTROL Enhanced Experience Composer （EEC） ステータスインジケーター]**<br>EEC インジケーターは、Enhanced Experience Composerが有効かどうかを示します。 表示が修正され、インタラクティブではないステータス表示としてのみ機能するため、インタラクティブなトグルに似なくなりました。 | TGT-54828 |
| [!UICONTROL Visual Experience Composer] （VEC） | **Visual Experience Composerの[!UICONTROL 折りたたみ可能な左側のパネル &#x200B;]**<br> アクティビティを編集用に開いている間に、左側のパネルを折りたたむことができるようになりました。 これにより、小さなディスプレイを含め、複数のオーディエンスとページを含むアクティビティの&#x200B;**[!UICONTROL &#x200B; コンポーネント &#x200B;]**&#x200B;と&#x200B;**[!UICONTROL &#x200B; プロパティ &#x200B;]**&#x200B;へのアクセスが改善されます。 | TGT-54269 |

## [!DNL Target Standard/Premium] 26.3.7 （2026年3月26日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| オーディエンス | オーディエンスインターフェイス **オーディエンスソースラベルの精度**<br> Adobe Experience PlatformのAdobe Target v2宛先から来たオーディエンスが、**Adobe Experience Platform**&#x200B;ではなく&#x200B;**Adobe Experience Cloud**&#x200B;でソースとして表示される問題を修正しました。 このアップデートにより、オーディエンスをフィルタリングおよびレビューする際のソースラベルの一貫性が向上します。 | TGT-54802 |

## [!DNL Target Standard/Premium] 26.3.6 （2026年3月23日（PT））

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL Visual Experience Composer] （VEC） | **新しいVisual Experience Composer UIでの認証後に断続的にグレー表示される問題**<br>&#x200B;新しいVisual Experience Composerにログインした後、ユーザーが断続的にグレー表示される問題を修正し、これ以上の編集を妨げました。 このアップデートにより、認証後の読み込み信頼性が向上します。 | TGT-54626 |

## [!DNL Target Standard/Premium] 26.3.4 （2026年3月19日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL Visual Experience Composer] （VEC） | **Visual Experience Composer web エディターで表示されるデザイン/参照モードの選択**<br>&#x200B;この修正により、デザイン、参照、プレビューの各モードの切り替えが正しく機能したが、インターフェイスにアクティブモードが明確に表示されない問題が解決されました。 選択したモードがハイライト表示され、どのモードになっているかがわかります。 | TGT-54790 |
| [!UICONTROL Visual Experience Composer] （VEC） | **Visual Experience Composer （Chrome）のプライベート ネットワーク URL**<br> Chromeは、ローカル ネットワーク アクセスが許可されていない限り、プライベート ネットワーク上のページをブロックできます。 **[!UICONTROL Visual Experience Composer]**&#x200B;は、Experience Cloudで使用するフレーミングの権限をリクエストするようになりました。これにより、Chromeはサイレントで失敗する代わりに許可プロンプトを表示できます。 アクセスを許可すると、内部URLは、お使いの環境でサポートされているときにVECに読み込まれる可能性があります。 | TGT-54346 |

## [!DNL Target Standard/Premium] 26.3.2 （2026年3月10日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | **エクスペリエンス内のダイレクトオファーの変更が保存されない**<br>&#x200B;この修正により、アクティビティエクスペリエンス内のダイレクトオファーに対して行われた変更が保存されない問題が解決されます。 以前は、ユーザーがダイレクトオファーを開いて変更し、保存すると、変更内容は最初に反映されたように見えましたが、オファーを再度開いたときに失われていました。 この修正により、ダイレクトオファーへの変更が適切に保存され、オファーが再度開かれたときに保持されるようになります。 | TGT-54653 |
| 実装 | **実装画面のちらつき管理設定を追加**<br>&#x200B;新しいトグルが[!UICONTROL 実装]画面に追加され、ちらつき管理設定の有効化を制御できるようになりました。 この切り替えにより、管理者は実装画面から直接ちらつき管理を設定できます。 | TGT-52247 |
| 概要 | **オーディエンスとエクスペリエンスのフルネームを概要ページに表示**<br>&#x200B;この機能強化により、[!UICONTROL 概要] ページが更新され、オーディエンスとエクスペリエンスのフルネームが表示されます。 以前は、長い名前は切り捨てられ、完全に表示されていなかったため、ユーザーはトリプルクリックしてすべてのテキストを選択し、完全な名前を表示する必要がありました。 このアップデートにより、完全なオーディエンス名とエクスペリエンス名が表示されるようになり、ユーザーがアクティビティ設定を識別およびレビューしやすくなります。 | TGT-53323 |
| [!UICONTROL Visual Experience Composer] （VEC） | **VECの変更がShadow DOM （Salesforce Lightning Web コンポーネント）を使用しているサイトに反映されない**<br>&#x200B;この修正では、Adobe Targetで行った変更（CTAのカラー変更など）が、Lightning Web コンポーネント（LWC）を使用しているSalesforce ベースのサイトのライブサイトに保存または反映されない問題に対処します。 CMSでは、Target アクティビティからの更新を受け付けていませんでした。この問題は、A/B テストやその他のアクティビティタイプで一貫して発生しました。 | TGT-54059 |

### [!DNL Target Standard/Premium] 26.3.1 （2026年3月3日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | **追加のビューに適用するとカスタムコードが失われる**<br>&#x200B;この修正では、追加のビューにカスタムコードを追加して適用する際に、1つのビューに適用されたカスタムコードが失われる問題を解決します。 以前は、ユーザーがアクティビティ内の複数のビューにカスタムコードを適用すると、以前に適用されたカスタムコードは消えていました。 この修正により、追加のビューに変更を適用する際に、すべてのビューでカスタムコードが適切に保持されるようになります。 | TGT-54230 |
| 条件 | **プロファイルパラメーター「In Between」ルールが条件に保存されない**<br>&#x200B;この修正により、プロファイルパラメーターに&#x200B;**In Between**&#x200B;演算子を使用する条件ルールが正しく保存されなかった問題が解決されます。 以前、ユーザーが&#x200B;**In Between**&#x200B;演算子を使用してルールを設定し、範囲値を入力した場合、条件は正常に保存されたように見えましたが、条件を再度開いたり編集したりすると、ルールが消えます。 この修正により、**In Between**&#x200B;規則が正しく保存され、条件が再度開かれたときに保持されるようになります。 | TGT-54498 |
| インサイト | **すべてのアクティビティの後にインサイトページの位置を変更**<br> ナビゲーションの&#x200B;**すべてのアクティビティ** ページの後に&#x200B;**インサイトページ**&#x200B;の位置が更新されました。 すべてのアクティビティ ページが、Target アプリケーションのデフォルトページになりました。 | TGT-54672 |
| ナビゲーション | **左側のナビゲーションを折りたたみ可能にする**<br>&#x200B;左側のナビゲーションをすべてのタブに対して折りたたんで展開できるようになりました。 折りたたむと、ツールヒントと共にアイコンが表示されます。 展開すると、アイコンとテキストの両方が表示されます。 この機能強化により、ナビゲーションオプションへの迅速なアクセスを維持しながら、必要に応じてより多くの画面スペースが確保されます。 | TGT-54608 |
| [!UICONTROL Visual Experience Composer] （VEC） | **バックエンドがnullを返す場合のデフォルトのexperienceEditorTypeから「visual」への変更**<br>&#x200B;この修正により、一部のシナリオで`experienceEditorType`値がnullとして返され、エディタータイプが正しく初期化されなかったUIで意図しない動作が発生する問題が解決されました。 | TGT-54690 |

### [!DNL Target Standard/Premium] 26.2.2 （2026年2月16日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| [!UICONTROL Visual Experience Composer] （VEC） | **アクティビティに画像を追加できません – 不明なエラー**<br> ユーザーがアクティビティで画像を追加または置換しようとしたときに「不明なエラー」が発生した問題を解決します。 この問題は、Scene7 URLの同期と認証エラーに関連していました。 この修正により、Visual Experience Composerで画像を正しく追加および置き換えることができるようになりました。 | TGT-54137 |

### [!DNL Target Standard/Premium] 26.2.1 （2026年2月8日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| プロパティ | **削除後にプロパティトークンが自動的に再追加されない**<br>&#x200B;この修正では、ユーザーが選択を解除したプロパティトークンが、アクティビティの編集時に自動的に再追加される問題に対処します。 以前、ユーザーが自動検出されたプロパティを削除し、ステップ間を移動すると、システムはアラートやプロンプトを表示せずに削除されたプロパティを再導入し、予期しないプロパティでアクティビティが有効になりました。 このアップデートにより、プロパティトークンが削除されると、その後のすべての編集とナビゲーション中に削除されたままになります。 | TGT-54040 |

### [!DNL Target Standard/Premium] 26.1.2 （2026年1月30日）

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Adobe Target Insights Dashboard</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Adobe Targetには新しいインサイトダッシュボードが追加され、テストやパーソナライゼーションのためにAdobe Targetをどのように使用しているのか、その全体像を把握できるようになりました。 ダッシュボードには、ライブアクティビティ、ライブアクティビティと変更アクティビティ、完了アクティビティ、公開アクティビティ、A/B テストアクティビティなどの主要指標が表示されます。 時間範囲セレクターを使用して、2025年の振り返りを含む、さまざまな期間のトレンドを調査します。 このダッシュボードは、導入とアクティビティを継続的に追跡する方法として、引き続き利用できます。</p>
<p><a href="/help/main/c-activities/insights-dashboard.md">Adobe Target インサイトダッシュボード </a>を参照してください</p>
</td>
</tr>
</tbody>
</table>

| 面グラフ | 変更 | 問題 |
|---|---|---|
| 管理 | **URL管理機能を許可リストに加える**<br>&#x200B;許可されたリモート オファーのURL パターンを管理するための新しい「許可リストに加えるURL」管理機能が[!UICONTROL 管理] セクションに追加されました。 この機能には、許可リストに加えるされたURLを表に表示する機能、URLを検索してフィルタリングする機能、モーダルダイアログを使用して新しいURLを追加する機能、確認を行ってURLを削除する機能が含まれています。 この機能により、顧客はリモートオファーに使用できるURLを制御できるようになり、セキュリティとコンプライアンスが向上します。 | TGT-54486 |
| インサイト | **GraphQLのcreatedAtおよびmodifiedAtによるフィルタリングのサポート**<br> GraphQL APIに、`createdAt`および`modifiedAt`日付フィールドによるフィルタリングアクティビティのサポートが追加されました。 この機能強化により、Target UIでの正確なフィルタリングが可能になり、クライアントサイドのデータ処理が削減され、フィルタリングされたアクティビティデータを取得するための複数のAPI呼び出しが不要になります。 | TGT-54499 |


### [!DNL Target Standard/Premium] 26.1.1 （2026年1月18日）

| 面グラフ | 変更 | 問題 |
|---|---|---|
| アクティビティ | **アクティビティをコピーできません – 無効なユーザー入力**<br> アクティビティのコピー時に、ユーザーに役に立たない「無効なユーザー入力」エラーが表示される問題を修正しました。 以前は、アクティビティが複製されると、そのワークスペース固有のプロパティの割り当てが保持されず、ABActivityではデフォルト以外のワークスペースに属するプロパティが少なくとも1つ必要なため、バックエンドが保存リクエストを拒否していました。 この不一致により、UIで一般的なエラーが発生し、ユーザーにガイダンスが与えられませんでした。 この修正により、コピー操作中にワークスペースの割り当てが正しく保持され、ユーザーは変更なしでコピーされたアクティビティを保存でき、誤解を招く検証エラーを防ぐことができます。 | TGT-54282 |
| アクティビティ | **Web エディターのオファーでワークスペース列を有効にする**<br>&#x200B;この更新プログラムは、Web エディター内の他のワークスペースに表示される[!UICONTROL &#x200B; デフォルト Workspace]のオファーに起因するお客様の混乱を解決します。 このビヘイビアーは設計どおりに機能していますが、[!UICONTROL &#x200B; デフォルトのWorkspace]のオファーは、すべてのワークスペースで意図的に表示されます。お客様は、特に「承認者」などのデフォルト以外のワークスペースでアクティビティを作成する場合、UIがワークスペースの出所を明確にしていないと報告しました。 わかりやすくするために、Web エディターのオファーリストで[!UICONTROL Workspace]列が有効になり、ユーザーは各オファーがどのワークスペースに属しているかを簡単に識別できるようになり、表示される追加オファーの誤解釈を防ぐことができます。 | TGT-54138 |
| アクティビティ | 新しいタブでtarget=&quot;_blank&quot; リンクを開く&#x200B;**新しいタブでリンクを開く**<br>&#x200B;この修正では、[!UICONTROL 参照] モードでクリックすると、~target=&quot;_blank&quot;~のリンクを含む作成されたweb サイトが新しいブラウザータブで開き、エディター内のプレビューエクスペリエンスが中断される問題を解決します。 この動作は、アンカー要素が変換され、そのターゲットがエディター内でのナビゲーションを維持するために上書きされた従来のUIとは異なり、作成されたページのネイティブリンク属性が拡張機能の挿入されたJavaScriptによってインターセプトされなかったために発生しました。 このアップデートにより、~target=&quot;_blank&quot;~を使用するリンクがWeb エディター内で適切に処理されるようになり、オーサリング中に外部タブが開かなくなります。 | TGT-54134 |
| アクティビティ | **プロパティの選択解除に関する警告**<br>&#x200B;このアップデートでは、アクティビティエディターで自動検出されたプロパティの選択を解除したときに、ユーザーに明確に通知する視覚的な警告が導入されました。 以前は、自動検出されたプロパティを削除しても、そのプロパティが完全に削除されることを示すものはありませんでした。そのため、c0はターゲティング設定が誤って失われる可能性があります。 この修正により、従来のUIの動作と一致する警告アイコンが追加され、プロパティの選択を解除するとアクティビティから削除されることをユーザーに通知できます。 | TGT-54121 |
| アクティビティ | **[!UICONTROL ワークスペース &#x200B;]のドロップダウンは、[!UICONTROL &#x200B; ユーザー] セクション**<br>&#x200B;で20に制限されています。この修正により、ユーザーがもっと多くのアクセス権を持っていた場合でも、[!UICONTROL 管理] > [!UICONTROL &#x200B; ユーザー] セクションの[!UICONTROL &#x200B; ワークスペース &#x200B;] ドロップダウンが20個しか表示されないという問題が解決されます。 `licenseGroups`の基礎となるGraphQL呼び出しも20件に制限され、ユーザーが組織内のより多くのワークスペースにアクセスできたにもかかわらず、UIに不完全なリストが表示されました。 この更新により、このハード制限が削除され、使用可能なワークスペースの完全なセットが返され、正しく表示されるようになりました。 | TGT-53820 |
| アクティビティ | **オファーモーダルでワークスペース列が表示されない問題を修正しました**<br> オファーモーダルで更新されたUIにワークスペース列が表示されない問題を修正しました。 これは、[!UICONTROL &#x200B; デフォルトのWorkspace]からのオファーが、選択したワークスペースからのオファーと一緒に表示され、その出所が示されないため、お客様に混乱をもたらしました。 ワークスペース列が有効になり、顧客は各オファーがどのワークスペースに属しているかを明確に識別できます。 | TGT-52320 |
| プロパティ | **アクティビティの編集では、既に削除されている場合は自動検出プロパティを追加しないでください**<br>&#x200B;この修正では、アクティビティを編集すると、ユーザーが以前に削除した自動検出プロパティが自動的に再表示される問題に対処します。 編集のためにアクティビティを再開すると、削除されたプロパティがシステムによって誤って復元され、[!UICONTROL &#x200B; プロパティリスト &#x200B;]で動作が不安定になり、混乱が生じます。 このアップデートにより、自動検出されたプロパティが削除されると、その後のすべての編集中に削除され、ユーザーが明示的に追加しない限り再び表示されなくなります。 | TGT-54182 |
| プロパティ | **既に削除されている場合は、自動検出されたプロパティを追加しないでください**<br>&#x200B;この修正により、ユーザーがアクティビティから自動検出されたプロパティを手動で削除すると、アクティビティエディター内のその後のナビゲーション中にシステムが再導入されなくなります。 以前は、ユーザーが自動検出されたプロパティの選択を解除し、[!UICONTROL &#x200B; ターゲティング &#x200B;] ステップに移動してから[!UICONTROL &#x200B; エクスペリエンス &#x200B;]に戻った場合、エディターは、アクティビティエディターの状態スライスに保存されている自動検出リストに基づいて、削除されたプロパティを再入力していました。 更新されたロジックは、自動検出されたプロパティを~ActivityState~ スライスの現在のプロパティと比較し、ユーザーが既に削除した自動検出されたプロパティを再追加しないようにしました。 これにより、ステップをまたいで一貫性のある行動を実現し、ユーザーの意図を尊重できます。 | TGT-54181 |
| プロパティ | **自動検出されたテキストをプロパティリストに追加**<br>&#x200B;この機能強化により、[!UICONTROL &#x200B; プロパティリスト &#x200B;]が更新され、システムによって自動的に検出されたプロパティに明確なラベルが付けられます。 自動検出されたプロパティがユーザーに表示される[!UICONTROL &#x200B; プロパティ リスト &#x200B;]にも存在する場合、~ActivityEditorSlice~状態に保存されている値を使用して、その名前の横に「（自動検出）」テキストが表示されるようになりました。 これは、従来のUIの動作を反映し、ユーザーが手動で選択したプロパティと自動的に識別されたプロパティを簡単に区別するのに役立ちます。 | TGT-54120 |
| プロパティ | **自動検出された[!UICONTROL &#x200B; プロパティ &#x200B;]を状態**<br>&#x200B;に追加するこの更新により、~ActivityEditorSlice.ExperienceEditor~状態で、Web エディターからアクティビティ [!UICONTROL &#x200B; エクスペリエンス &#x200B;] タブに渡されたすべての自動検出されたプロパティ IDの最新リストが常に維持されます。 ユーザーが「[!UICONTROL &#x200B; エクスペリエンス &#x200B;]」タブに移動するたびに、状態は新しく検出されたプロパティで更新され、重複を防ぎながら、正確な追跡と信頼性の高い下流の動作が保証されます。 | TGT-54119 |
| レコメンデーション | **[!UICONTROL 環境] ドロップダウンには100件の結果のみが表示されます**<br>&#x200B;この修正では、環境が100を超える顧客が[!UICONTROL Recommendations]内の[!UICONTROL 環境] ドロップダウンの最初の100件のエントリのみを表示できるという制限に対処します。 基になるGraphQL クエリ （~getEnvironmentsV2~）は、ハードコードされたページサイズ 100でページ分割されたため、追加のページが使用可能な場合でも、UIに部分的なリストのみが表示されます。 環境が100を超えているお客様の場合、この問題により、オプションが欠落し、選択エクスペリエンスが不完全になりました。 このアップデートでは、すべての環境が返されて表示されるように制限が増え、環境数に関係なく完全に表示されます。 | TGT-53903 |
| レポート | **レポート の矢印が拡張可能な列を明確に示さない問題を修正しました**<br>&#x200B;更新されたUIで追加の列を拡張できることをレポートテーブルが明確に示さない問題を修正しました。 列ヘッダーの近くにある[!UICONTROL &#x200B; レポート &#x200B;]矢印に消えるツールチップが追加され、より多くの列が使用可能であることを顧客が理解しやすくなりました。 | TGT-53479 |
| 件数 | **ビューに適用された変更を削除できません**<br>&#x200B;この修正により、ユーザーがアクティビティ内の変更を削除できない問題が解決されます。変更は最初に追加のビューに再適用されます。 アクティビティ（アクティビティ ID 302467など）を編集する場合、変更を削除しようとすると何も影響がなく、ユーザーが不要な変更を削除できないようにします。 しかし、「さらにビューに適用」を使用して変更を再適用し、`Page Load` イベントに割り当てると、削除が突然予想通りに機能しました。 | TGT-54088 |
| [!UICONTROL Visual Experience Composer] （VEC） | 新しいVEC UI **<br>で**[!UICONTROL &#x200B; エクスペリエンスフラグメント &#x200B;]名が切り捨てられました | TGT-54312 |
| [!UICONTROL Visual Experience Composer] （VEC） | **収益指標に対して[!UICONTROL 詳細設定]を使用できません**<br>&#x200B;この修正は、[!UICONTROL 目標と設定]で[!UICONTROL 収益]指標に[!UICONTROL 詳細設定]を設定する際に、ユーザーが403 「アクセス拒否」エラーを検出した問題を解決します。 プライマリ目標に関連付けられた依存関係の条件を追加する際に問題が発生しました。バックエンドでは、既にアクティビティの作成と編集に十分な権限を持っているユーザーであっても、誤ってエディター権限が必要でした。 その結果、有効な設定にもかかわらず、アクティビティの保存に失敗しました。 このアップデートでは、権限チェックが修正され、適切なアクセス権を持つユーザーが禁止リソースエラーをトリガーせずに収益メトリックの依存関係を正常に追加できるようになりました。 | TGT-54092 |
| [!UICONTROL Visual Experience Composer] （VEC） | **選択した画像に「追加」ボタンが適用されない問題を修正しました**<br> アクティビティ作成プロセスで画像を選択または更新する際に、顧客が特定の画像を追加できない問題を修正しました。 例えば、顧客が特定のアセットを検索した際に「ipp」を検索したときに返された画像では、「[!UICONTROL 追加]」ボタンをクリックしても、選択した画像は適用されず、変更は作成されませんでした。 `Homepage-banner-1-moz.jpg`などの他の画像を選択しても、期待どおりに機能し続けました。 このアップデートにより、更新されたUIですべての有効な画像を一貫して適用できるようになります。 | TGT-53610 |
| [!UICONTROL Visual Experience Composer] （VEC） | **URL条件を削除すると、目標指標の設定がリセットされる問題を修正しました**<br>&#x200B;更新されたUIで、[!UICONTROL 目標]指標で1つのURL条件を削除すると、設定全体がリセットされる問題を修正しました。 お客様が[!UICONTROL &#x200B; コンバージョン &#x200B;] > [!UICONTROL &#x200B; ページを表示]の下に保存されたURL条件を削除しようとすると、目標タイプが予期せず[!UICONTROL Mboxを表示]に切り替わり、以前に設定されたすべての設定が削除されました。 このアップデートにより、選択したURL条件のみが削除され、残りのすべての目標設定が維持されます。 | TGT-53271 |
| [!UICONTROL Visual Experience Composer] （VEC） | **検索でサブフォルダーが検索されない問題を修正しました**<br> オファーを検索しても、更新されたUIのサブフォルダーから結果が返されない問題を修正しました。 顧客がオファーを見つけることができるのは、そのオファーが保存されているフォルダーに手動で移動した場合のみであり、検索動作がAPI機能と一致しません。 検索でフォルダーを繰り返し検索できるようになったため、顧客は各フォルダーを個別に開くことなく、オファーを見つけることができます。 | TGT-51954 |
