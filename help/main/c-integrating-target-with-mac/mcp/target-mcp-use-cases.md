---
solution: Target
product: target
title: Adobe Target MCP Server - ユースケースとウォークスルー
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
source-git-commit: e40476928a33591d0812ff466314bc714cfe131b
workflow-type: tm+mt
source-wordcount: '895'
ht-degree: 0%
---
# [!DNL Adobe Target] MCP サーバー – ユースケースとウォークスルー {#target-mcp-use-cases}

>[!AVAILABILITY]
>
>[!DNL Adobe Target] MCP サーバーは、**パブリック Beta**&#x200B;のすべてのユーザーが利用できます。 現在、**Claude Web**、**Claude Desktop**、**Claude Code**、**Cursor**、および&#x200B;**ChatGPT**&#x200B;でサポートされています。

このページでは、クイックルックアップからマルチステップ分析およびレポートタスクまで、自然言語プロンプトを使用して[!DNL Adobe Target] MCP サーバーで達成できることについて説明します。

>[!IMPORTANT]
>
>Model Context Protocol （MCP）は新しいオープンソースの標準であり、セキュリティや信頼性に関するリスクが生じる可能性があります。 Adobe MCP サーバーの統合と関連ドキュメントは、いかなる保証も受けることなく、「現状のまま」提供されます。
>
>MCP クライアントまたはサーバーをAdobe製品に接続することは、お客様が選択した設定であり、お客様はMCP統合のセキュリティと適合性を評価する責任があります。 Adobeは、設定ミス、MCPの誤用、サードパーティ実装の脆弱性、またはMCP対応ワークフローを通じて実行された意図しないアクションから生じる問題については責任を負いません。
>
>リスクを軽減するために、Adobeでは、本番稼働前にサンドボックス環境で統合をテストし、MCPで開始されるすべてのアクションと応答を慎重にレビューおよび検証してから、確認または依存することを推奨しています。

## ユースケース {#mcp-use-cases}

次の例は、自然言語を使用して[!DNL Adobe Target] MCP サーバーを操作する方法を示しています。

| 目標 | プロンプト例 |
|---|---|
| **実験ステータス監査** | 「ホームページで現在アクティブなA/B テストは何ですか？ ステータス、トラフィックの割り当て、および各実行期間を表示します。」 |
| **パフォーマンスレビュー** | 「統計的有意性に達したアクティブなテストをすべて表示します。どのエクスペリエンスが成功していますか？」 |
| **収益分析** | 「AT4821 アクティビティの注文と収益レポートを取得し、どのエクスペリエンスが訪問者あたりの売上が最も多いかを要約します。」 |
| **A4T レポート** | 「チェックアウト最適化テスト用のA4T レポートを取得し、Analytics側のコンバージョンデータを要約します。」 |
| **アクティビティのインサイト** | 「私の「サマーセールバナー」テストのインサイトを得てください。パフォーマンスはどのような感じで、異常はありますか？」 |
| **オーディエンス管理** | 「モバイルユーザーをターゲットとしているすべてのオーディエンスをリストアップし、そのユーザーがどのアクティビティに関連しているかを表示します。」 |
| **QAとプレビュー** | 「アクティビティ 12345のQA プレビューURLを生成して、アクティブ化する前にすべてのバリエーションを確認できるようにします。」 |
<!-- | **Recommendations review** | "List all Recommendations criteria configured in this account and summarize the algorithm types in use." | -->
| **実装監査** | 「at.jsのどのバージョンが設定され、現在アクティブな応答トークンは何ですか？」 |
| **監査を変更** | 「過去30日間に行われたアクティビティの変更と、98765の変更内容をすべて表示します。」 |
| **A/B テストを作成** |「ホームページヒーロー画像テスト」と呼ばれるA/B テストを作成し、ホームページヒーローのmboxを対象とする「Control」と「Variant」の2つのエクスペリエンスを使用します。」 |
| **オファーを作成** | 「すべての夏アイテムが20% オフのプロモーションバナー付きの「サマーセールバナー」というHTML オファーを作成します。」 |
| **オーディエンスを作成** | 「カリフォルニア州のモバイルユーザーをターゲットとする、「カリフォルニア州からのモバイル訪問者」というオーディエンスを作成します。」 |
| **XT アクティビティを作成** |「別の地域の訪問者に別のヒーローバナーを表示する、「Geo Personalization」というエクスペリエンスのターゲット設定アクティビティを作成します。」 |
| **アクティビティのスケジュール** |「アクティビティのスケジュールを更新して、6月1日に開始し、6月30日に終了12345るようにします。」 |
| **アクティブ化または一時停止** | 「アクティビティ 12345をアクティブ化」または「ホームページヒーローテストを一時停止」します。 |
| **トラフィックの分割を更新** | 「アクティビティ 12345のトラフィックの分割を70% コントロールと30% バリアント Aに変更します。」 |
| **バリエーションを追加** | 「オファー67890ータを使用して、A/B アクティビティ 12345に「ホリデーテーマ」という新しいバリエーションを追加します。」 |

## ユースケースのチュートリアル {#mcp-use-case-walkthroughs}

次のチュートリアルでは、[!DNL Adobe Target] MCP サーバーで自然言語プロンプトを使用して一般的なタスクを完了する方法を示します。

+++A/B テストの作成

**プロンプト：**
「Homepage Hero Image Test」というA/B テストを作成し、現在のヒーローを表示する「Control」と、新しい夏テーマのヒーロー画像を表示する「Variant」の2つのエクスペリエンスを使用します。 ホームページ mboxをターゲットにします。」

AI アシスタントは`create_ab_activity` ツールを使用して、説明した設定を使用してアクティビティを作成します。 ツールは、新しいアクティビティ IDと、作成されたエクスペリエンスの確認を返します。

+++

+++アクティビティパフォーマンスの確認

**プロンプト：**
「過去30日間の「チェックアウトフロー最適化」アクティビティのパフォーマンス指標を表示します。」

AI アシスタントは、`get_ab_performance_report`または`get_xt_performance_report`を使用して、指定された期間のコンバージョン率、訪問者数、その他の指標を取得します（アクティビティタイプによって異なります）。

+++

+++オファーの管理

**プロンプト：**
「夏セールのバナー」というHTMLのオファーを作成し、「すべての夏アイテムが20% オフ」というプロモーションバナーを表示します。」

AI アシスタントは`create_target_offer` ツールを使用して、指定したHTML コンテンツでオファーを作成し、新しいオファーIDで確認を返します。

+++

+++オーディエンスの構築

**プロンプト：**
「カリフォルニア在住のモバイルデバイス上のユーザーをターゲットとする、「カリフォルニアからのモバイル訪問者」と呼ばれるオーディエンスを作成します。」

AI アシスタントは、説明から導き出された適切なターゲティングルールで`create_target_audience` ツールを使用します。

+++

+++QA プレビューリンクの生成

**プロンプト：**
「アクティビティ 12345のプレビューURLを生成して、各エクスペリエンスをテストできます」

AI アシスタントは、`preview_activity` ツールを使用して、オーディエンスターゲティングをバイパスするクリック可能なURLを生成し、ブラウザーで各エクスペリエンスを直接表示できるようにします。

+++

+++Experience Targeting アクティビティの作成

**プロンプト：**
「異なる地域の訪問者に対して異なるヒーローバナーを表示する、「Geo Personalization」と呼ばれるエクスペリエンスターゲティング活動を作成します。」

AI アシスタントは`create_xt_activity`を使用して、説明した地域に従って、オーディエンスベースのエクスペリエンスマッピングを使用してアクティビティを構築します。

+++

+++アクティビティのスケジューリング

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
