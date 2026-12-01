---
solution: Target
product: target
title: Adobe Target MCP サーバーのユースケースとウォークスルー
description: Adobe Target MCP サーバーの一般的なユースケースとステップバイステップのプロンプトウォークスルーをご覧ください。
feature: Integrations
topic: Experimentation, Personalization, Artificial Intelligence
role: User, Developer
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '925'
ht-degree: 1%
---
# [!DNL Adobe Target] MCP サーバーのユースケースとチュートリアル {#target-mcp-use-cases}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Target] MCP サーバーが自然言語プロンプトからどのタスクを実行するかを説明します。プロンプトの例と、AI アシスタントが使用するツールについて説明します。

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>[!DNL Adobe Target] MCP サーバーは、**パブリック Beta**&#x200B;のすべてのユーザーが利用できます。 現在、**Claude Web**、**Claude Desktop**、**Claude Code**、**Cursor**、および&#x200B;**ChatGPT**&#x200B;でサポートされています。

[!DNL Adobe Target] MCP サーバーは、クイックルックアップからマルチステップ分析およびレポート作成まで、自然言語プロンプトで表現されるタスクを処理します。

>[!IMPORTANT]
>
>Model Context Protocol （MCP）は新しいオープンソースの標準であり、セキュリティや信頼性に関するリスクが生じる可能性があります。 Adobe MCP サーバーの統合と関連ドキュメントは、いかなる保証も受けることなく、「現状のまま」提供されます。
>
>MCP クライアントまたはサーバーをAdobe製品に接続することは、お客様が選択した設定であり、お客様はMCP統合のセキュリティと適合性を評価する責任があります。 Adobeは、設定ミス、MCPの誤用、サードパーティ実装の脆弱性、またはMCP対応ワークフローを通じて実行された意図しないアクションから生じる問題については責任を負いません。
>
>リスクを軽減するために、Adobeでは、本番稼働前にサンドボックス環境で統合をテストし、MCPで開始されるすべてのアクションと応答を慎重にレビューおよび検証してから、確認または依存することを推奨しています。

## ユースケース {#mcp-use-cases}

次のプロンプトの例では、[!DNL Adobe Target] MCP サーバーの主なタスクについて説明しています。

| 目標 | プロンプト例 |
|---|---|
| **実験ステータス監査** | 「ホームページで現在アクティブなA/B テストは何ですか？ ステータス、トラフィックの割り当て、および各実行期間を表示します。」 |
| **パフォーマンスレビュー** | 「統計的有意性に達したアクティブなテストをすべて表示します。どのエクスペリエンスが成功していますか？」 |
| **収益分析** | 「AT4821 アクティビティの注文と収益レポートを取得し、どのエクスペリエンスが訪問者あたりの売上が最も多いかを要約します。」 |
| **A4T レポート** | 「チェックアウト最適化テスト用のA4T レポートを取得し、Analytics側のコンバージョンデータを要約します。」 |
| **アクティビティのインサイト** | 「私の「サマーセールバナー」テストのインサイトを得てください。パフォーマンスはどのような感じで、異常はありますか？」 |
| **オーディエンス管理** | 「モバイルユーザーをターゲットとしているすべてのオーディエンスをリストアップし、そのユーザーがどのアクティビティに関連しているかを表示します。」 |
| **QAとプレビュー** | 「アクティビティ 12345のQA プレビューURLを生成して、アクティブ化する前にすべてのバリエーションを確認できるようにします。」 |
| **実装監査** | 「どのバージョンのat.jsが設定され、現在アクティブな応答トークンは何ですか？」 |
| **監査の変更** | 「過去30日間に行われたアクティビティの変更と98765の作成者をすべて表示します。」 |
| **A/B テストの作成** | 「ホームページヒーローのmboxをターゲットとする「Control」と「Variant」の2つのエクスペリエンスを使用して、「Homepage Hero Image Test」というA/B テストを作成します。」 |
| **オファーを作成** | 「サマーセールのバナー」と呼ばれるHTMLオファーを作成し、夏の商品を「20% オフ」のプロモーションバナーを付けます。」 |
| **オーディエンスの作成** | 「カリフォルニア州のモバイルユーザーをターゲットにした「カリフォルニアからのモバイル訪問者」というオーディエンスを作成します。」 |
| **XT アクティビティの作成** | 「異なる地域の訪問者に対して異なるヒーローバナーを表示する、「Geo Personalization」と呼ばれるエクスペリエンスターゲティング活動を作成します。」 |
| **アクティビティのスケジュール** | 「6月1日から6月30日に終了する活動12345のスケジュールを更新します。」 |
| **アクティブ化または一時停止** | &quot;Activate activity 12345&quot;または&quot;Pause the Homepage Hero Test.&quot; |
| **分割されたトラフィックの更新** | 「アクティビティ 12345のトラフィックの分割を70% コントロールと30% バリアント Aに変更します。」 |
| **バリアントを追加** | 「オファー67890を使用して、「Holiday Theme」という名前の新しいバリエーションをA/B アクティビティ 12345追加します。」 |

<!-- | **Recommendations review** | "List all Recommendations criteria configured in this account and summarize the algorithm types in use." | -->

## ユースケースのチュートリアル {#mcp-use-case-walkthroughs}

各ウォークスルーでは、共通タスクと、AI アシスタントがそれを完了するために使用するツールに関するプロンプトが表示されます。

+++A/B テストの作成

**プロンプト：**
「Homepage Hero Image Test」というA/B テストを作成し、現在のヒーローを表示する「Control」と、新しい夏テーマのヒーロー画像を表示する「Variant」の2つのエクスペリエンスを使用します。 ホームページ mboxをターゲットにします。」

AI アシスタントは`create_ab_activity` ツールを使用して、説明された設定を使用してアクティビティを作成します。 ツールは、新しいアクティビティのIDと、作成されたエクスペリエンスの確認を返します。

+++

+++アクティビティのパフォーマンスを確認する

**プロンプト：**
「過去30日間の「チェックアウトフロー最適化」アクティビティのパフォーマンス指標を表示します。」

AI アシスタントは、アクティビティのタイプに応じて`get_ab_performance_report`または`get_xt_performance_report`を使用し、指定された期間のコンバージョン率、訪問者数、その他の指標を取得します。

+++

+++オファーの管理

**プロンプト：**
「夏セールのバナー」というHTMLのオファーを作成し、「すべての夏アイテムが20% オフ」というプロモーションバナーを表示します。」

AI アシスタントは`create_target_offer` ツールを使用して、指定されたHTML コンテンツを含むオファーを作成し、新しいオファーのIDを含む確認を返します。

+++

+++オーディエンスの構築

**プロンプト：**
「カリフォルニア在住のモバイルデバイス上のユーザーをターゲットとする、「カリフォルニアからのモバイル訪問者」と呼ばれるオーディエンスを作成します。」

AI アシスタントは、説明から派生したターゲティングルールで`create_target_audience` ツールを使用します。

+++

+++QA プレビューリンクの生成

**プロンプト：**
「アクティビティ 12345のプレビューURLを生成して、各エクスペリエンスをテストできます」

AI アシスタントは`preview_activity` ツールを使用して、オーディエンスターゲティングをバイパスするクリック可能なURLを生成するため、各エクスペリエンスをブラウザーで直接表示できます。

+++

+++エクスペリエンスのターゲット設定アクティビティの作成

**プロンプト：**
「異なる地域の訪問者に対して異なるヒーローバナーを表示する、「Geo Personalization」と呼ばれるエクスペリエンスターゲティング活動を作成します。」

AI アシスタントは`create_xt_activity`を使用してアクティビティを構築し、説明された地域に従ったオーディエンスベースのエクスペリエンスマッピングを行います。

+++

+++アクティビティのスケジュール

**プロンプト：**
「5月1日から5月31日に終了する活動12345のスケジュールを更新します。」

AI アシスタントは`update_activity_schedule` ツールを使用して、新しい開始日と終了日をアクティビティに適用します。

+++

## 関連リソース {#mcp-use-cases-related}

* [概要](target-mcp.md)
* [基本を学ぶ](target-mcp-get-started.md)
* [MCP サーバーツールリファレンス](target-mcp-tools-reference.md)
* [モデル コンテキスト プロトコル ドキュメント](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target]管理者API リファレンス](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-use-cases.md}}
