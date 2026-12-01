---
solution: Target
product: target
title: Adobe Target MCP サーバーの概要
description: Adobe Target MCP サーバーの概要、主な機能、AI アシスタントへの接続方法をご紹介します。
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
source-git-commit: 0a5bc47bcf8c00d3652a321e2b5d5f71cefb7a68
workflow-type: tm+mt
source-wordcount: '1029'
ht-degree: 0%
---
# [!DNL Adobe Target] MCP サーバー {#target-mcp}

[!DNL Adobe Target] MCP統合により、A/B テストおよびパーソナライゼーションアクティビティを、AI アシスタントから直接検査、分析、管理できます。 [!DNL Target]の実験データとパーソナライゼーションデータを平易な言語のワークフローに変換します。UIを操作したり、API呼び出しを記述したりすることなく、実験ポートフォリオの監査、パフォーマンスレポートの確認、オーディエンスとオファーの探索、アクティビティの作成、更新を行うことができます。

>[!AVAILABILITY]
>
>[!DNL Adobe Target] MCP サーバーは現在、**Claude Web**、**Claude Desktop**、**Claude Code**、**Cursor**、および&#x200B;**ChatGPT**&#x200B;でサポートされています。 MCP互換アプリケーションのサポートは、今後のリリースで追加される予定です。


## モデル コンテキスト プロトコルとは何ですか？ {#mcp-overview}

マーケティング部門と最適化部門は、日々の作業を合理化するために、チャットベースのアプリケーションや開発者ツール（Anthropic Claude、OpenAI ChatGPT、Cursor、Microsoft Copilot Studioなど）への依存度を高めています。 これらのアプリケーションは、**Model Context Protocol （MCP）**&#x200B;をサポートしています。これは、アプリケーションがバックエンドツールを大規模言語モデル（LLM）に統一された方法で公開できるようにするオープンスタンダードです。

[!DNL Adobe Target]は、MCP互換アプリケーション内で実験およびパーソナライゼーション操作を直接表示するMCP サーバーを提供するようになりました。 [!DNL Adobe Target]は、意思決定と実行のレイヤーとして機能し、AI アシスタントが推論と説明を処理します。これにより、複数の製品画面を移動したり、[!DNL Adobe Target] REST APIに対してクエリを記述したりすることなく、最適化インサイトに迅速にアクセスできます。


>[!IMPORTANT]
>
>Model Context Protocol （MCP）は新しいオープンソースの標準であり、セキュリティや信頼性に関するリスクが生じる可能性があります。 Adobe MCP サーバーの統合と関連ドキュメントは、いかなる保証も受けることなく、「現状のまま」提供されます。
>
>MCP クライアントまたはサーバーをAdobe製品に接続することは、お客様が選択した設定であり、お客様はMCP統合のセキュリティと適合性を評価する責任があります。 Adobeは、設定ミス、MCPの誤用、サードパーティ実装の脆弱性、またはMCP対応ワークフローを通じて実行された意図しないアクションから生じる問題については責任を負いません。
>
>リスクを軽減するために、Adobeでは、本番稼働前にサンドボックス環境で統合をテストし、MCPで開始されるすべてのアクションと応答を慎重にレビューおよび検証してから、確認または依存することを推奨しています。

## 主な能力 {#mcp-capabilities}

[!DNL Adobe Target] MCP サーバーは、アクティビティ、オーディエンス、オファー、および実装設定に対する読み取りアクセスと書き込みアクセスの両方を提供します。 統合を活用することで、次のことが可能になります。

* **実験の調査と監査** - UIを移動することなく、任意のアクティビティのステータス、パフォーマンス、変更履歴、QA プレビューリンクを取得します。
* **結果を分析** - A/B、XT、AP、および自動ターゲットアクティビティのパフォーマンス、収益、およびA4T レポートを取得します。
* **アクティビティの探索** - A/BおよびXT アクティビティのリスト、検査、分析を行います。
* **アクティビティの作成と更新** – 新しいA/B アクティビティとエクスペリエンスのターゲティングアクティビティの作成、設定の更新、トラフィックの分割の管理、バリエーションの追加または削除、アクティビティの状態の制御（アクティベート、一時停止、非アクティベート）。
* **オーディエンスとオファーの検索と管理** - オーディエンス、HTML オファーおよびJSON オファーを一覧表示、検査、作成および更新します。
* **レコメンデーションの管理** – 基準、コレクション、デザイン、プロモーション、除外のリスト、検査、作成、更新、および製品カタログの検索。 Target Premium使用権限が必要です。
* **監査の実装** - at.js設定、応答トークン、エンティティごとのリビジョン履歴を確認します。

[!DNL Adobe Target] MCP サーバーは、アクティビティの作成とレポートからオーディエンス管理、QA プレビュー、レコメンデーション設定まで、11のカテゴリで62のツールを公開します。 パラメーターの完全なリファレンスについては、[MCP サーバーツールのリファレンス &#x200B;](target-mcp-tools-reference.md)を参照してください。

ステップバイステップのプロンプトウォークスルーを含め、[!DNL Adobe Target] MCP サーバーで何ができるかを調べるには、[&#x200B; ユースケースとウォークスルー](target-mcp-use-cases.md)を参照してください。

前提条件、クライアント固有の設定、トラブルシューティングなど、[!DNL Adobe Target] MCP サーバーをAI アシスタントに接続するには、[開始](target-mcp-get-started.md)を参照してください。

## よくある質問 {#mcp-faq}

+++どのMCP クライアントがサポートされていますか？

[!DNL Adobe Target] MCP サーバーは現在、**Claude Web**、**Claude Desktop**、**Claude Code**、**Cursor**、および&#x200B;**ChatGPT**&#x200B;で利用できます。 今後のリリースで、MCP互換アプリケーションのサポートが追加される可能性があります。
+++

+++MCP経由でアクセスできる[!DNL Adobe Target] オブジェクトは何ですか？

アクティビティ（A/B、XT、AP）、オーディエンス、オファー、プロパティ、mbox、応答トークン、at.js設定、A4T レポート、エンティティの変更履歴、およびRecommendations設定（条件、コレクション、デザイン、プロモーション、除外、カタログ検索）にアクセスして管理できます。 MCP サーバーは、読み取り操作と書き込み操作の両方をカバーする62のツールを公開します。 レコメンデーションツールにはTarget Premiumの使用権限が必要であり、プレミアム以外のアカウントでは使用できません。
+++

+++MCP サーバーはアクティビティを作成または変更できますか？

はい。 MCP サーバーは、A/Bおよびエクスペリエンスのターゲティングアクティビティの作成、アクティビティ設定の更新、トラフィック分割の管理、バリエーションの追加または削除、アクティビティのアクティブ化、一時停止、非アクティブ化などの書き込み操作をサポートします。 書き込み操作には編集者の役割以上が必要です。アクティブ化と非アクティブ化には承認者の役割が必要です。
+++

+++MCP サーバーを使用するには開発者アクセス権が必要ですか？

いいえ。 MCP サーバーは、マーケティングとテクノロジーの両方のペルソナ向けに設計されています。 マーケターは、サポートされているMCP クライアントで自然言語プロンプトを使用してMarketoとやり取りできます。一方、開発者は、Claude CodeやCursorなどのツールで自然言語プロンプトを使用できます。
+++

+++[!DNL Adobe Target] データはMCP クライアントプロバイダーに送信されますか？

プロンプトを送信すると、MCP クライアントは、関連するコンテキスト（MCP サーバーから返された[!DNL Adobe Target] データを含む）をモデルに送信して処理する場合があります。 本番データに接続する前に、MCP クライアントプロバイダーのプライバシーおよびデータ処理ポリシーを確認してください。 Adobeのデータ処理は、[Adobe プライバシーポリシー](https://www.adobe.com/jp/privacy.html)および[&#x200B; データ保護条件](https://www.adobe.com/go/dpt-ww)に準拠しています。
+++

+++書き込み操作によって、ライブアクティビティに意図しない変更が生じる可能性がありますか？

書き込みツールには、安全注釈と確認ゲートが含まれているため、ユーザーの明示的な確認なしに状態を変更するアクションが実行されることはありません。 Adobeでは、本番環境で書き込みツールを使用する前にサンドボックス環境で統合をテストし、MCPで開始されたすべてのアクションを確認する前に慎重に確認することをお勧めします。
+++

+++[!DNL Adobe Target]でどのような権限が必要ですか？

**Observer**&#x200B;以上の役割は、すべての読み取り専用ツールへのアクセスを許可します。 書き込みツール （作成、更新）には、**編集者**&#x200B;以上の役割が必要です。 **承認者**&#x200B;の役割は、状態変更ツール （アクティブ化、非アクティブ化）に必要です。 現在のアクセス レベルが不明な場合は、[!DNL Adobe Target]管理者にお問い合わせください。
+++

+++複数のTarget組織またはプロパティでMCP サーバーを使用できますか？

MCP サーバーは、認証されたAdobe IMS資格情報に関連付けられている組織に対する操作をスコープします。 その組織内で複数のプロパティにアクセスできる場合は、`list_target_properties` ツールを使用してプロパティでクエリを実行し、それに応じて後続のリクエストをフィルタリングできます。
+++

## 関連リソース {#mcp-related}

* [基本を学ぶ](target-mcp-get-started.md)
* [ユースケースとチュートリアル](target-mcp-use-cases.md)
* [MCP サーバーツールリファレンス](target-mcp-tools-reference.md)
* [モデル コンテキスト プロトコル ドキュメント](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target]管理者API リファレンス](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}
* [カーソルのドキュメント](https://docs.cursor.com/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp.md}}
