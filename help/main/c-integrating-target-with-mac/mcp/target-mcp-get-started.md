---
solution: Target
product: target
title: Adobe Target MCP サーバーの基本を学ぶ
description: 前提条件、クライアント設定、トラブルシューティングなど、Adobe Target MCP サーバーをAI アシスタントに接続する方法について説明します。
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
source-wordcount: '771'
ht-degree: 0%
---
# [!DNL Adobe Target] MCP サーバーの基本を学ぶ {#target-mcp-get-started}

>[!BEGINSHADEBOX]

**このページ：** [!DNL Adobe Target] MCP サーバーをAI アシスタントに接続し、接続を確認し、一般的な接続の問題を解決する方法を説明します。

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>[!DNL Adobe Target] MCP サーバーは、**パブリック Beta**&#x200B;のすべてのユーザーが利用できます。 現在、**Claude Web**、**Claude Desktop**、**Claude Code**、**Cursor**、および&#x200B;**ChatGPT**&#x200B;でサポートされています。

[!DNL Adobe Target] MCP サーバーをAI アシスタントに接続すると、そのアシスタントで[!DNL Target] ツールが使用できるようになります。これにより、アクティビティ、オーディエンス、オファーをプロンプトから検査および管理できます。

>[!IMPORTANT]
>
>Model Context Protocol （MCP）は新しいオープンソースの標準であり、セキュリティや信頼性に関するリスクが生じる可能性があります。 Adobe MCP サーバーの統合と関連ドキュメントは、いかなる保証も受けることなく、「現状のまま」提供されます。
>
>MCP クライアントまたはサーバーをAdobe製品に接続することは、お客様が選択した設定であり、お客様はMCP統合のセキュリティと適合性を評価する責任があります。 Adobeは、設定ミス、MCPの誤用、サードパーティ実装の脆弱性、またはMCP対応ワークフローを通じて実行された意図しないアクションから生じる問題については責任を負いません。
>
>リスクを軽減するために、Adobeでは、本番稼働前にサンドボックス環境で統合をテストし、MCPで開始されるすべてのアクションと応答を慎重にレビューおよび検証してから、確認または依存することを推奨しています。

## 前提条件 {#mcp-prerequisites}

[!DNL Adobe Target] MCP サーバーをMCP クライアントに接続する前に、次の条件を満たす必要があります。

* Adobe Experience Platform組織とのアクティブな[!DNL Adobe Target] ライセンス （Adobe Experience Cloud サブスクリプション）。
* サポートされているMCP互換アプリケーション（現在Claude Web、Claude Desktop、Claude Code、Cursor、またはChatGPT）。
* Adobe Admin Consoleで設定された[!DNL Adobe Target]権限。 必要な役割は、実行する操作によって異なります。
  * **Observer**&#x200B;以上：すべての読み取り専用ツールへのアクセス（検査、レポート、監査）
  * **編集者**&#x200B;役職以上：読み取りツールおよび書き込みツールへのアクセス（作成、更新）
  * **承認者**&#x200B;の役割：アクティブ化と非アクティブ化を含むすべてのツールへのアクセス

## [!DNL Adobe Target] MCP サーバーを接続します {#mcp-connect}

各MCP クライアントは同じURLでサーバーを登録し、ツールの最初の使用は認証を完了します。

>[!NOTE]
>
>[!DNL Adobe Target] MCP サーバーは、認証にOAuth 2.0を使用しています。 [!DNL Target] MCP ツールを初めて使用すると、ブラウザーはAdobe Experience Cloudにリダイレクトしてログインし、組織を選択して、要求された権限を付与します。 静的な認証情報は必要ありません。

**Claude DesktopまたはClaude Webから接続するには：**

1. MCP クライアントの設定を開き、MCP サーバーを追加します。
1. サーバーURLを入力してください：`https://targetmcp.adobe.io/mcp`
1. プロンプトが表示されたら、Adobe Experience Cloud資格情報を使用してAdobe IMSOAuth ログインを行います。
1. 認証後、すべてのツールを使用できます。 接続を確認するには、「アクティブなすべてのTarget アクティビティを一覧表示」というプロンプトを試してください。

**クラウドコードから接続するには：**

Claude CodeのMCP設定に以下を追加します。

```json
{
  "mcpServers": {
    "adobe-target": {
      "url": "https://targetmcp.adobe.io/mcp"
    }
  }
}
```

最初に使用する場合は、プロンプトが表示されたらOAuth ブラウザーフローを完了します。

**カーソルから接続するには：**

1. **カーソル**&#x200B;を開き、**設定** > **MCP** > **新しいグローバル MCP サーバーを追加**&#x200B;に移動します。
1. 次の設定を追加します。

   ```json
   {
     "mcpServers": {
       "target": {
         "type": "streamable-http",
         "url": "https://targetmcp.adobe.io/mcp"
       }
     }
   }
   ```

1. 設定を保存します。 次に、[!DNL Target] MCP サーバーが、使用可能なMCP サーバーの中に表示されます。

## トラブルシューティング {#mcp-troubleshooting}

+++OAuth フローが失敗するか、正しくリダイレクトされません

1. Adobe Experience Cloudから完全にログアウトします。
1. adobe.com ドメインのブラウザーのCookieを消去します。
1. 認証フローを再試行します。
1. プロンプトが表示されたら、正しい組織を選択します。
+++

+++間違った組織のアクティビティまたはデータが表示される

1. Adobe Experience Cloudから完全にログアウトします。
1. クライアント設定でMCP サーバーを切断して再接続します。
1. 再認証時に、正しい組織を慎重に選択します。
+++

+++ツールがエラーメッセージを返す

1. ユーザーが操作に必要な[!DNL Adobe Target]の役割を持っていることを確認します（[前提条件](#mcp-prerequisites)を参照）。 読み取り専用ツールにはObserver以上が必要であり、書き込みツールにはEditor以上が必要であり、アクティベーションとディアクティベーションには承認者が必要です。
1. 参照リソース（アクティビティ、オファー、オーディエンス）が組織内に存在することを確認します。
1. アクティビティ IDおよびその他の識別子が正しいことを確認します。
+++

+++MCP サーバーに接続できません

1. インターネット接続を確認します。
1. クライアント設定でMCP サーバーのURLが正しく入力されていることを確認します。
1. サーバーを削除し、MCP クライアント設定で再度追加します。
+++

## セキュリティと権限 {#mcp-security}

[!DNL Adobe Target] MCP サーバーは、Adobe ユーザーアカウントが表示または変更する権限を持つデータにのみアクセスできます。 すべての操作は、そのユーザーの[!DNL Target]の役割の割り当てとワークスペースの権限を尊重します。

サーバーは次のOAuth スコープを要求します。

* `AdobeID`：基本的なAdobe ID
* `openid`: OpenID Connect認証
* `additional_info.projectedProductContext`: テナントの検出
* `read_organizations`：組織レベルの操作
* `additional_info.roles`：役割ベースのアクセス制御

OAuth トークンは、各リクエストのAdobe IMSに対して検証され、MCP サーバーによって永続的に保存されません。 通信はすべてHTTPSを使用します。

## 関連リソース {#mcp-get-started-related}

* [概要](target-mcp.md)
* [ユースケースとチュートリアル](target-mcp-use-cases.md)
* [MCP サーバーツールリファレンス](target-mcp-tools-reference.md)
* [モデル コンテキスト プロトコル ドキュメント](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target]管理者API リファレンス](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-get-started.md}}
