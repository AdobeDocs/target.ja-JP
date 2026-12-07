---
keywords: プロファイルスクリプト;プロファイルスクリプト属性;プロファイルスクリプトのベストプラクティス;デバッグ;デバッグ;スクリプト;プロファイルスクリプト;属性;属性;パラメーター
description: 訪問者のプロファイルに保存されている訪問者固有の属性について説明し、Adobe [!DNL Target] アクティビティで使用できる情報を提供します。
title: プロファイル属性とは？
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: 6c689629-bbd3-461e-9a68-5b16d4eb4250
TQID: https://experienceleague.adobe.com/jW4BCxf12N2GRN4ZsxNR1xBd0upkEc-FjuTEQ4KvKis
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '2439'
ht-degree: 53%
---
# プロファイル属性 {#profile-attributes}

>[!BEGINSHADEBOX]

**このページでは、** [!DNL Adobe Target]の訪問者固有のプロファイル属性、プロファイルスクリプトの作成方法とデバッグ方法、スクリプトのベストプラクティスとJavaScript リファレンスについて説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target] のプロファイル属性は、訪問者に固有のパラメーターです。 これらの属性は、アクティビティで使用できる訪問者に関する情報を提供するために、訪問者のプロファイルに保存されます。

ユーザープロファイルには、web ページ訪問者の人口統計情報と行動情報が含まれます。 この情報には、年齢、性別、購入した製品、最終訪問時間などが含まれます。 [!DNL Target]は、この情報を使用して、その訪問者に提供されるコンテンツをパーソナライズします。 訪問者がweb サイトを閲覧する際、または訪問者が別のセッションに戻る際に、保存されたプロファイル属性を使用して、コンテンツのターゲティングやセグメントフィルタリング用の情報のログ記録を行うことができます。

## プロファイル属性タイプ {#attribute-types}

以下のタイプのプロファイル属性を利用できます。

| パラメータータイプ | 説明 |
|--- |--- |
| mbox | mbox を作成するときに、ページコードを介して直接渡されます。 「[&#x200B; パラメーターをグローバル Mboxに渡す](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=ja){target=_blank}」を参照してください。<P>**メモ**：[!DNL Target] には、mbox 呼び出しごとに 50 個の独自のプロファイル属性という制限があります。 50を超えるプロファイル属性を[!DNL Target]に渡す必要がある場合は、**[!UICONTROL Profile Update API]** メソッドを使用して渡します。 詳しくは、[&#x200B; プロファイルの更新](https://experienceleague.adobe.com/docs/target-dev/developer/api/profile-apis/profile-api-overview.html?lang=ja){target=_blank}を参照してください。 |
| プロファイル | JavaScript コードスニペットにより直接定義されます。 これらのスニペットは、現在の合計数（消費者の支出合計額など）を保存することができ、mbox リクエストごとに実行されます。 [&#x200B; プロファイルスクリプト &#x200B;](#profile-scripts)を参照してください。 |

## プロファイルスクリプト {#profile-scripts}

プロファイルスクリプトの属性は、関連する JavaScript コードスニペットを使用して定義します。 プロファイルスクリプトは、複数の訪問をまたいで訪問者の属性をキャプチャします。 サーバーサイド JavaScriptのフォームを使用して[!DNL Target]内で定義されたコードスニペットです。 例えば、プロファイルスクリプトは、訪問者がサイトにアクセスする頻度と、その訪問者が最後にアクセスした日時を記録できます。

プロファイルスクリプトは、プロファイルパラメーターとは異なります。 プロファイルパラメーターでは、[!DNL Target] の mbox コード実装を使用して、訪問者に関する情報を取得します。

### プロファイルスクリプトの作成 {#create}

JavaScriptのコードスニペットを使用して訪問者属性を取得するプロファイルスクリプトを作成します。 プロファイルスクリプトは、[!DNL Target] インターフェイスの「**[!UICONTROL オーディエンス]**」タブで使用できます。

1. **[!UICONTROL オーディエンス]**/**[!UICONTROL プロファイルスクリプト]**&#x200B;をクリックします。

   ![「プロファイルスクリプト」タブ](/help/main/c-target/c-visitor-profile/assets/create-script.png)

1. 次のいずれかのオプションを選択します。

   * **新しいプロファイルスクリプトを作成します。** 「**[!UICONTROL スクリプトを作成]**」をクリックし、スクリプトを作成します。

     ![プロファイルスクリプトを作成ダイアログボックス](/help/main/c-target/c-visitor-profile/assets/profile-script.png)

   * **既存のプロファイルスクリプトをコピーします：** **[!UICONTROL プロファイルスクリプト]** リストから、目的のスクリプトの詳細メニューをクリックし、**[!UICONTROL 複製]**&#x200B;をクリックします。 コピーを編集して、類似のプロファイルスクリプトを作成できます。

     ![プロファイルスクリプトを作成ダイアログボックス](/help/main/c-target/c-visitor-profile/assets/profile-script-2.png)

### プロファイルスクリプトの実行方法 {#how-scripts-run}

プロファイルスクリプトは、各場所リクエストでプロファイル属性「catchers」を実行します。 場所のリクエストを受信した場合、[!DNL Target] は実行するアクティビティを決定し、そのアクティビティおよびエクスペリエンスに適したコンテンツを表示します。 また、[!DNL Target] は、アクティビティの成功を追跡し、関連するプロファイルスクリプトを実行します。 このプロセスにより、訪問者の場所、時間帯、訪問者がサイトにアクセスした回数、訪問者が以前に購入したかどうかの情報など、訪問に関する情報を追跡することが可能になります。 この情報は、訪問者のプロファイルに追加され、サイト上での訪問者のアクティビティを追跡しやすくなります。

プロファイルスクリプト属性では、属性名の前に `user.` タグが挿入されます。 次に例を示します。

```
if (mbox.name == 'Track_Interest') { 
    if (profile.get('model') == "A5" &&; profile.get('subcat') == "KS6") { 
        return (user.get('A5KS6') || 0) + 1; 
    } 
}
```

次の事項に注意してください。

* `user.get('parameterName')` を含むコード内で、プロファイルスクリプト属性（それ自体を含む）を参照します。
* `user.setLocal('variable_name', 'value')` を使用すると、スクリプトを次回実行するとき（次の mbox リクエストの発生時）にアクセスされる可能性がある変数を保存できます。 `user.getLocal('variable_name')` の変数を参照します。 このプロセスは、最後のリクエストの日時が必要な場合に便利です。

  これらの値はプロファイルスクリプトと同じように保持されますが、設定されたスクリプト内でのみアクセスできます。

* パラメーターと値は、大文字と小文字を区別します。 アクティビティまたはテスト中に受け取ったパラメーターと値の大文字と小文字を一致させます。
* JavaScriptの構文について詳しくは、[JavaScriptのスクリプトプロファイルパラメーター](#javascript-reference)に関するリファレンスを参照してください。
* スクリプトを無効にした後も、パラメーターはプロファイルに残ります。 プロファイルに既にアクティビティのオーディエンスで使用されるパラメーターが含まれているユーザーは、そのアクティビティで選定されます。
* プロファイルスクリプトは、アクティビティで使用されている間は削除できません。
* あるプロファイルスクリプトの結果を別のプロファイルスクリプトで使用する、依存プロファイルスクリプトを作成することは推奨しません。 プロファイルスクリプトの実行順序は保証されません。

### プロファイルスクリプト情報カード {#info-cards}

プロファイルスクリプト情報ポップアップカードは、オファーインフォメーションカードと同様に、選択したプロファイルスクリプトを参照するアクティビティとその他のメタデータを表示します。 カードを開くには、リスト内の目的のプロファイルスクリプトの&#x200B;**[!UICONTROL 情報]** アイコン（**[!UICONTROL オーディエンス]** > **[!UICONTROL プロファイルスクリプト]**）をクリックします。

「**[!UICONTROL スクリプト情報]**」タブには、プロファイルスクリプトの名前、説明、スクリプトコードが含まれています。

![プロファイルスクリプト情報カード](assets/profile_script_info_card.png)

「**[!UICONTROL スクリプト使用状況]**」タブには、選択したプロファイルスクリプトを参照するオーディエンスとアクティビティが表示されます。 「**[!UICONTROL 詳細を表示]**」をクリックして開きます。

![プロファイルスクリプト情報カード／「スクリプトのスクリプトの使用状況」タブ](assets/profile_script_info_card_usage_tab.png)

>[!NOTE]
>
>「**[!UICONTROL スクリプト使用状況]**」タブには、次の状況で、選択したプロファイルスクリプトを参照するアクティビティが表示されません。
>
> * アクティビティは&#x200B;**[!UICONTROL ドラフト]**&#x200B;状態です。
> * アクティビティで使用されるコンテンツまたはオファーが、スクリプト変数（アクティビティ内のインラインオファーまたはオファーライブラリ内のオファー）を使用する場合。

### プロファイルスクリプトはTargetにより無効になっています {#disabled}

[!DNL Target] は、実行に時間がかかりすぎる場合や多くの命令がある場合など、特定の状況で、プロファイルスクリプトを自動的に無効化します。

プロファイルスクリプトが無効になっている場合、次に示すように、黄色の警告アイコン ![profile_script_invalid image](assets/profile_script_invalid.png)がTarget UIのプロファイルスクリプトの横に表示されます。

マウスポインターを重ねると、次のように、エラーの詳細が表示されます。

![profile_script_hover 画像](assets/profile_script_hover.png)

システムがプロファイルスクリプトを無効にする一般的な理由は次のとおりです。

* 未定義の変数が参照されています。
* 無効な値が参照されている。 このエラーは、多くの場合、URL 値およびその他のユーザー入力データを適切な検証なしに参照することが原因です。
* 使用される JavaScript 命令が多すぎる。 [!DNL Target]には、スクリプトごとに2,000件のJavaScript命令の制限がありますが、この制限は、JavaScriptを手動で読むことで計算することはできません。 例えば、Rhino は、すべての関数呼び出しと「新規」呼び出しを 100 個の命令として処理します。 任意の関数を呼び出すと、100 個の命令を消費します。 また、すべてのエントリデータのサイズ（URL 値など）は、命令数に影響を与える可能性があります。
* [&#x200B; ベストプラクティス &#x200B;](#best) セクションで強調表示されている項目はフォローされません。

## ベストプラクティス {#best}

次のガイドラインは、システムスクリプト停止を強制することなくスクリプトが処理されるように、正常に失敗する簡素化されたプロファイルスクリプトの作成に役立ちます。 これらのガイドラインは、効率的に動作することが証明されたベストプラクティスに基づいており、Rhino開発コミュニティの原則と推奨事項に沿って適用されます。

### シンプルなスクリプトの作成 {#write-simple}

* 現在のスクリプト値をユーザースクリプト内のローカル変数に設定し、フェイルオーバーを空白の文字列に設定します。
* ローカル変数を検証します。ローカル変数値が空白の文字列でないことを確認します。
* 正規表現の代わりに、文字列ベースの操作関数を使用します。
* またはwhile ループの代わりに、制限付きfor ループを使用します。
* プロファイルスクリプトをできるだけ小さく、簡単にします。
* 正規表現を使用しないか、単純な正規表現のみを使用します。 単純な式でも、評価には多くの命令を受けることができます。
* 正規表現では、先頭にドットとアスタリスクを置く（例：`/.*match/`、`/a|.*b/`）のはほとんど必要ありません。 正規表現検索は、文字列のすべての位置から開始（`^` でバインドされている場合を除く）されるので、ドットとアスタリスクは既に想定されています。 そうした正規表現が十分な長さ（数百文字以下）の入力データに一致すると、スクリプトの実行は中断されます。
* 再帰を避けます。
* プロファイルスクリプトが複雑になりすぎた場合は、代わりに、[レスポンストークン](/help/main/administrating-target/response-tokens.md)の使用を検討します。

### 制限内に収める {#limits}

プロファイルスクリプトで実行できる命令の数は制限されています。 命令の数を数えるのは明らかではありませんが、2,000命令を超えるスクリプトは自動的に無効になります。

| 制限 | 値 |
| --- | --- |
| スクリプト内の文字 | 1,300を超えないでください |
| スクリプト内のループ反復 | 50を超えないでください |
| スクリプトごとのJavaScriptの手順 | 2,000を超えないでください。 手順のカウント方法については、「[Profile scripts disabled by Target](#disabled)」を参照してください。 |
| 合計JavaScriptの手順 | [!DNL Adobe]さんは5,000件未満をお勧めします |
| アクティブなプロファイルスクリプト | 300を超えてはいけません |

スクリプトのパフォーマンスだけでなく、すべてのスクリプトを組み合わせたパフォーマンスにも注意してください。 各スクリプトはmbox呼び出しごとに実行されるため、必要な数のスクリプトのみを実行します。

### エラーのテストと処理 {#test-failures}

* [!DNL Target]に追加する前に、プロファイル スクリプトをパフォーマンス テストします。 すべてのプロファイルスクリプトは、すべての mbox リクエストで実行されます。 プロファイルスクリプトが正しく実行されない場合、mbox リクエストの実行に時間がかかり、トラフィックとコンバージョンに影響が及ぶ可能性があります。
* すべてが失敗した場合は、スクリプトをtry/catchにラップします。

詳しくは、JS Rhino エンジンのドキュメントを参照してください。

## プロファイルスクリプトのデバッグ {#debug}

>[!NOTE]
>
>プロファイルスクリプト [!DNL console.log] はサーバーサイドで実行するので、プロファイルスクリプト内でプロファイル値を出力しません。

プロファイルスクリプトのデバッグには、次のメソッドを使用できます。

* **プロファイルスクリプトを応答トークンとして追加：** [!DNL Target]で、**[!UICONTROL 管理]**&#x200B;をクリックし、**[!UICONTROL 応答トークン]**&#x200B;をクリックしてから、プロファイルスクリプトを有効にしてデバッグします。

  [!DNL Target]が含まれるサイトのページが読み込まれるたびに、[!DNL Target]からの応答の一部には、次に示すように、指定されたプロファイルスクリプトの値が含まれます。

  ![debug_profile_script_1 画像](assets/debug_profile_script_1.png)

* **mboxTrace デバッグツールを使用：**&#x200B;この方法では、**[!UICONTROL デバッガーツール]** セクションの&#x200B;**[!UICONTROL Target]** > **[!UICONTROL 管理]** > **[!UICONTROL 実装]** > **[!UICONTROL 認証トークンを生成]**&#x200B;をクリックして生成できる認証トークンが必要です。

  次に、次の2つのパラメーターを「?」の後のページ URLに追加します：`mboxTrace=window&authorization=YOURTOKEN`。

  これらのパラメーターを追加すると、プロファイルの実行前のスナップショットと後のスナップショットが表示されるので、応答トークンよりも情報が少し得られます。 また、使用可能なすべてのプロファイルも表示されます。

  ![debug_profile_script_2 画像](assets/debug_profile_script_2.png)

## データレイヤーからデータを取り込む {#data-layer}

プロファイルスクリプトは、サーバーサイドで実行されるため、データレイヤーにあるページを含むページを直接読み取ることができません。 データは、mbox リクエストまたはTarget[&#128279;](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=ja){target=_blank}にデータを取得する他の方法を通じて渡す必要があります。 データを [!DNL Target] に送信した後は、プロファイルスクリプトを使用して、データを mbox パラメーターまたはプロファイルパラメーターとして読み取ることができます。

## スクリプトプロファイルパラメーターに関する JavaScript リファレンス {#javascript-reference}

スクリプトプロファイルパラメーターを効果的に使用するには、JavaScriptの基本的な知識が必要です。 このセクションでは、この機能のクイックリファレンスとして機能します。

スクリプトプロファイルパラメーターは、「mbox/プロファイル」タブに表示されます。 JavaScript プログラムは、任意のJavaScript型（文字列、整数、配列など）を返すように記述できます。

### スクリプトプロファイルパラメーターの例 {#examples}

**名前：***user.recency*

```
var dayInMillis = 3600 * 24 * 1000;
if (mbox.name == 'orderThankyouPage') {
    user.setLocal('lastPurchaseTime', new Date().getTime());
}
var lastPurchaseTime = user.getLocal('lastPurchaseTime');
if (lastPurchaseTime) {
    return ((new Date()).getTime() - lastPurchaseTime) / dayInMillis;
}
```

日の変数をミリ秒単位で作成します。 mbox 名が `orderThankyouPage` の場合は、現在の日付と時間の値を取得するために、`lastPurchaseTime` と名前を付けたローカル（非表示）のユーザープロファイル属性を設定します。 前回購入時間の値が読み取られており、その値が定義されている場合、[!DNL Target] は 1 日のミリ秒数で割り算された、前回購入時間以降に経過した時間を返します（前回購入からの日数になります）。

**名前：***user.frequency*

```
var frequency = user.get('frequency') || 0;
if (mbox.name == 'orderThankyouPage') {
    return frequency + 1;
}
```

`frequency` と呼ばれる変数を作成し、以前の値、または以前の値がない場合は 0 に初期化します。 mbox 名が `orderThankyouPage` の場合、増分された値が返されます。

**名前：***user.monetaryValue*

```
var monetaryValue = user.get('monetaryValue') || 0;
if (mbox.name == 'orderThankyouPage') {
    return monetaryValue + parseInt(mbox.param('orderTotal'));
}
```

`monetaryValue` と呼ばれる変数を作成し、特定の訪問者の現在の値を検索します（または以前の値がない場合は 0 に設定します）。 mbox 名が `orderThankyouPage` の場合、以前の値と mbox に渡される `orderTotal` パラメーターの値を追加することによって、新しい金額が返されます。

**名前：** adobeQA

```
if (page.param("adobeQA"))
     return page.param("adobeQA");
else if (page.param("adobeqa"))
     return page.param("adobeqa");
else if (mbox.param("adobeQA"))
     return mbox.param("adobeQA");
```

ユーザーが[アクティビティ QA](/help/main/c-activities/c-activity-qa/activity-qa.md) を追跡する、`adobeQA` という名前の変数を作成します。

### オブジェクトとメソッド {#objects}

次のオブジェクトとメソッドは、スクリプトプロファイルパラメーターで参照できます。

| オブジェクトまたはメソッド | 詳細 |
| --- | --- |
| `page.url` | 現在の URL。 |
| `page.protocol` | このページに使用するプロトコル（http または https）。 |
| `page.domain` | 現在の URL ドメイン（最初のスラッシュより前のすべて）。 例えば、`http://www.acme.com/categories/men_jeans?color=blue&size=small` の `www.acme.com`。 |
| `page.query` | 現在のページのクエリ文字列。 「?」の後のすべて。 例えば、`http://www.acme.com/categories/mens_jeans?color=blue&size=small` の `blue&size=small`。 |
| `page.param('<par_name>')` | `<par_name>` に示すパラメーターの値。 例えば、URL `http://www.google.com/search?hl=en& q=what+is+asdf&btnG=Google+Search`の場合、`page.param('hl')`は「en」を返します。 |
| `page.referrer` | 上記と同じ一連の操作がリファラーとランディングに適用されます（たとえば、referrer.urlはリファラーのURL アドレスです）。 |
| `landing.url`、`landing.protocol`、`landing.query`、および `landing.param` | ページのものと同様ですが、ランディングページ用です。<P>ランディングページ URL が期待どおりに機能するには、`context`／`browser`／`host`を設定します。 |
| `mbox.name` | アクティブな mbox の名前。 |
| `mbox.param('<par_name>')` | アクティブな mbox 内で指定した名前の mbox パラメーター。 |
| `profile.get('<par_name>')` | `<par_name>` の名前のクライアントが作成したユーザープロファイルパラメーター。 例えば、ユーザーが「gender」と名前を付けたプロファイルパラメーターを設定した場合、値は「profile. gender」を使用して抽出できます。 現在の訪問者に設定された「`profile.<par_name>`」の値を返します。値が設定されていない場合は null が返されます。 `profile.get(<par_name>)` は関数呼び出しとして認定されます。 |
| `user.get('<par_name>')` | 現在の訪問者に設定された「`user.<par_name>`」の値を返します。値が設定されていない場合は null が返されます。 |
| `user.categoryAffinity` | 最適なカテゴリーの名前が返されます。 |
| `user.categoryAffinities` | 最適なカテゴリーを持つ配列が返されます。 |
| `user.isFirstSession` | 訪問者の最初のセッションである場合はtrueを返します。 |
| `user.browser` | HTTP ヘッダーにユーザーエージェントが返されます。 例えば、式ターゲットはSafari ユーザーのみをターゲットにできます：`if (user.browser != null && user.browser.indexOf('Safari') != -1) { return true; }` |

### 共通演算子 {#operators}

すべての標準 JavaScript 演算子が存在し、使用可能です。 JavaScript 演算子は、文字列および数字（他のデータタイプも同様）に使用できます。 以下はその簡単な説明です。

| 演算子 | 説明 |
| --- | --- |
| `==` | 等価を示します。 いずれかの辺の演算値が等しい場合に true を保持します。 |
| `!=` | 不等価を示します。 いずれかの辺の演算値が等しくない場合に true を保持します。 |
| `<` | 左辺の変数が右辺の変数より小さいことを示します。 変数が等しい場合は false に評価されます。 |
| `>` | 左辺の変数が右辺の変数より大きいことを示します。 変数が等しい場合は false に評価されます。 |
| `<=` | `<` と同様に、変数が等しい場合を除いて true に評価されます。 |
| `>=` | `>` と同様に、変数が等しい場合を除いて true に評価されます。 |
| `&&` | 論理演算子「AND」の左右に式を書いた場合は、両辺の式がともに true の場合にのみ true になります（そうでなければ false になります）。 |
| `\|\|` | 論理演算子「OR」の左右に式を書いた場合は、いずれかの辺の式が true の場合にのみ true になります（そうでなければ false になります）。 |
| `//` | ソースに含まれているすべての要素がターゲットブール値に含まれているかどうかを確認します（配列ソース、配列ターゲット）。<br>`//` ターゲット（regexpに対応）から部分文字列を抽出し、`Array/*String*/ decode(String encoding, String regexp, String target)`をデコードします。<br>この機能では、定数文字列値、グループ化（`condition1 \|\| condition2) && condition3`）、正規表現（`/[^a-z]$/.test(landing.referring.url)`）の使用もサポートしています。 |

## トレーニングビデオ {#training-video}

+++ プロファイルスクリプト

このビデオでは、プロファイルスクリプトの使用と作成に関する情報を説明します。

* プロファイルスクリプトの概要説明
* プロファイルスクリプトとプロファイルパラメーターの違いの説明
* シンプルなプロファイルスクリプトの作成
* 利用可能なオプションにアクセスするための利用可能なトークンメニューの使用
* プロファイルスクリプトの有効化と無効化

>[!VIDEO](https://video.tv.adobe.com/v/3507908?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-profile-parameters.md}}
