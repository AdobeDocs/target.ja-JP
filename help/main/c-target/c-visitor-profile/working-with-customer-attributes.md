---
keywords: 顧客関係管理;顧客レコードサービス;crs;crm;mbox3rdpartyid;顧客属性;ターゲティング;csv;crm;adobe experience cloud people
description: 顧客関係管理（CRM） データベースのエンタープライズ顧客データを[!DNL Adobe Target]のコンテンツのターゲティングに使用する方法を説明します。
title: 顧客属性およびその使用方法とは
feature: Audiences
role: User, Admin, Developer
level: Intermediate, Experienced
exl-id: 4a36230a-ae86-42a2-b6fe-60e7ab45e1a8
TQID: https://experienceleague.adobe.com/Ahg5FSw4ugzcnpccVs6s5r5JMe37Oet4lEbC8CS21u4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '1531'
ht-degree: 38%
---
# 顧客属性 {#customer-attributes}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Target]のコンテンツのターゲティングに顧客関係管理（CRM） データベースのエンタープライズ顧客データを使用する方法と、最も頻繁に発生する問題を解決する方法について説明します。

>[!ENDSHADEBOX]

顧客関係管理（CRM）データベースのエンタープライズ顧客データは、顧客属性サービスを使用して[!DNL Adobe Target]のコンテンツターゲティングに使用できます。

複数のソースから収集し、CRM データベースに保管されている企業顧客データを [!DNL Target] で使用することで、最も関連性の高いコンテンツを戦略的に配信でき、特に再訪問者に対して効果を発揮します。 オーディエンスと顧客属性は、データの収集と分析をテストと最適化でつなぎ合わせ、データとインサイトを実用的なものにします。

## 顧客属性の仕組み {#overview}

[顧客属性](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/attributes.html?lang=ja) サービスは[!DNL Adobe Experience Cloud]の一部であり、企業に顧客データを[!DNL Experience Cloud] プラットフォームにプッシュするツールを提供します。

[!DNL Experience Cloud] に転送されたデータは、[!DNL Experience Cloud] のすべてのワークフローで利用できます。 [!DNL Target]は、属性に基づいてリピーターをターゲティングするためにこのデータを使用します。 [!DNL Adobe Analytics]はこれらの属性を使用し、分析とセグメント化に使用できます。

![CRS の例](/help/main/c-target/c-visitor-profile/assets/crs.png)

## 始める前に {#before-you-begin}

顧客属性および[!DNL Target]を使用する場合は、次の情報を考慮してください。

### 前提条件とアップロード {#prerequisites-uploads}

* **[!UICONTROL 顧客属性]** サービスを使用する前に、いくつかの前提条件を満たす必要があります。 詳しくは、[顧客属性](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/attributes.html?lang=ja#section_BD38693AFBF34926BA28E964963B4EA0)を参照してください。
* [顧客属性データファイルとソース &#x200B;](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=ja)に記載されているように、ファイルのアップロードに関する制限に注意してください。 ベストプラクティスは次のとおりです。

  * 単一の大きなファイル（[指定された制限](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=ja)の範囲内）をアップロードします。 複数の小さなファイルよりも、単一の大きなファイルの方が望ましいです。
  * アップロードを複数のファイルに分割する必要がある場合は、バッチで次のファイルを送信する前に、バッチ内の各ファイルが完全に処理されていることを確認してください。

### データの可用性 {#data-availability}

* CRM データベースの顧客属性（訪問者プロファイル）データがすべて [!DNL Experience Cloud] に転送され、[!DNL Target] でのターゲティングに利用できることを、[!DNL Adobe] は必ずしも保証するものではありません。 現在の設計では、わずかな割合のデータ（大規模な生産バッチの 0.1％以下）はオンボードされない可能性があります。
* [!DNL Experience Cloud]から[!DNL Target]にインポートされた顧客属性データの有効期間は、訪問者プロファイルの有効期間（デフォルトでは14日間）によって異なります。 詳しくは、[訪問者プロファイルの有効期間](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md#visitor-profile-lifetime)を参照してください。

### 訪問者特定 {#visitor-identification}

* `vst.*` パラメーターが訪問者を識別する唯一の要素である場合、`authState`が未認証（0）である限り、既存の「認証済み」プロファイルは取得されません。 プロファイルは、`authState` が AUTHENTICATED (1) に変更された場合のみ利用されます。

  例えば、訪問者の特定に `vst.myDataSource.id` パラメーター（`myDataSource` はデータソースのエイリアス）を使用しており、MCID もサードパーティ ID も存在しない場合には、パラメーター `vst.myDataSource.authState=0` を使用しても、顧客属性インポートにより作成されるなどしたプロファイルが取得されることはありません。 認証済みプロファイルを取得する動作が必要であれば、`vst.myDataSource.authState` の値が「1 (AUTHENTICATED)」になっている必要があります。

* 次の文字は`mbox3rdPartyID`で送信できません：プラス記号（+）とスラッシュ（/）を転送します。

## [!DNL Target]でのCRM データの使用 {#use-crm-data}

顧客データファイルを[!DNL Customer Attributes] サービスにアップロードし、[!DNL Target]を属性にサブスクライブすることで、[!DNL Target]でCRM データを使用します。

[!DNL Target] で CRM データを使用する手順は次の図のとおりです。

![CRM ワークフロー](/help/main/c-target/c-visitor-profile/assets/crm_workflow.png)

次の各タスクを完了するための詳細な手順については、[顧客属性ソースの作成とデータファイルのアップロード &#x200B;](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/t-crs-usecase.html?lang=ja)を参照してください。

1. [!DNL Experience Cloud]で、メニューアイコン（![&#x200B; メニューアイコン &#x200B;](/help/main/c-target/c-visitor-profile/assets/menu-icon.png)）をクリックし、**[!UICONTROL 顧客属性]**&#x200B;をクリックします。

   ![人物](/help/main/c-target/c-visitor-profile/assets/people.png)

1. データファイルを作成します。

   顧客データをCRMからCSV形式にエクスポートし、.csv ファイルを作成します。 アップロード用に zip ファイルまたは gzip ファイルを作成することもできます。 CSV ファイルの最初の行がヘッダーであり、すべての行（顧客データ）のエントリ数が同じであることを確認します。

   次の図に、エンタープライズ顧客データファイルの例を示します。

   ![CRS サンプル](/help/main/c-target/c-visitor-profile/assets/CRS_sample.png)

   次の図に、エンタープライズ顧客の .csv ファイルの例を示します。

   ![CSV サンプル](/help/main/c-target/c-visitor-profile/assets/CRS_CSV_sample.png)

1. 属性ソースを作成し、データファイルをアップロードします。

   データソースとエイリアス IDの名前と説明を指定します。 エイリアス IDは、`VisitorAPI.js`の顧客属性コードで使用する一意のIDです。

   >[!IMPORTANT]
   >
   >データソース名と属性名にピリオドを含めることはできません。

   データファイルは、ファイルアップロード要件に準拠する必要があり、100 MBを超えてはなりません。 ファイルが大きすぎたり、データを定期的にアップロードする必要がある場合は、代わりにFTPを介してファイルをアップロードできます。

   * **HTTPS:** .csv データファイルをドラッグ&amp;ドロップするか、**[!UICONTROL 参照]**&#x200B;をクリックしてファイルシステムからアップロードします。
   * **FTP：** FTP リンクをクリックして [FTP 経由でファイルをアップロード](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-upload-attributes-ftp.html?lang=ja)します。 まず、Adobeが提供するFTP サーバーのパスワードを入力します。 パスワードを指定し、**[!UICONTROL 完了]**&#x200B;をクリックします。

   次に、CSV、ZIP、またはGZIP ファイルをFTP サーバーに転送します。 このファイル転送が正常に完了したら、同じ名前と `.fin` 拡張子の新しいファイルを作成します。 この空のファイルをサーバーに転送します。 これは、転送の終了を示し、[!DNL Experience Cloud]はデータファイルの処理を開始します。

1. スキーマを検証します。

   検証プロセスにより、表示名と説明をアップロードされた属性（文字列、整数、数値など）にマッピングできます。 各属性を正しいデータタイプ、表示名、説明にマッピングします。

   スキーマの検証が完了したら、**[!UICONTROL 保存]**&#x200B;をクリックします。 ファイルのアップロード時間はサイズによって異なります。

   ![スキーマの検証](/help/main/c-target/c-visitor-profile/assets/SchemaValidate.png)

1. 購読を設定し、属性ソースを有効にします。

   「**[!UICONTROL 購読を追加]**」をクリックしてから、これらの属性を購読するソリューションを選択します。 [購読の構成](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/subscription.html?lang=ja)は、[!DNL Experience Cloud] とソリューションの間のデータフローを設定します。 属性ソースを有効化すると、購読しているソリューションでデータが利用できるようになります。 アップロードされた顧客レコードは、web サイトまたはアプリケーションからの受信ID シグナルと照合されます。 この手順に適用される制限については、[制限](#limits)を参照してください。

### 制限 {#limits}

データファイルのアップロードと属性のサブスクライブでは、次の制限に注意してください。

| 制限 | 値 |
| --- | --- |
| HTTP メソッドを使用した各アップロードの最大ファイルサイズ | 100 MB |
| FTP メソッドを使用した各アップロードの最大ファイルサイズ | 4 GB |
| 購読が許可される属性の数 | [!DNL Target Standard]の場合は5、[!DNL Target Premium]の場合は200 |

## [!DNL Target] での顧客属性の使用 {#use-in-target}

顧客属性は、[!DNL Target]で次の方法で使用できます。

### ターゲティングオーディエンスの構築 {#targeting-audiences}

[!DNL Target]で、オーディエンスの作成時に&#x200B;**[!UICONTROL 訪問者プロファイル]** セクションから顧客属性を選択します。 リスト内の顧客属性はすべて接頭辞 &lt; data_source_name > が付きます。 これらの属性を、必要に応じて他のデータ属性と組み合わせることで、オーディエンスを構築します。

![Target オーディエンス](/help/main/c-target/c-visitor-profile/assets/TargetAudience.png)

### トークンを使用したプロファイルスクリプトの作成 {#profile-scripts}

顧客属性は、形式`crs.get('<Datasource Name>.<Attribute name>')`を使用してプロファイルスクリプトで参照できます。

このプロファイルスクリプトはオファーで直接使用し、現在の訪問者に属する属性を配信できます。

### Web サイトでmbox3rdPartyIDを使用する {#mbox3rdpartyid}

実装を成功させるには、`mbox3rdPartyId`をパラメーターとして`targetPageParams()` メソッド内のグローバル mboxに渡します。 `mbox3rdPartyId` の値は、CSV データファイルの顧客 ID に設定する必要があります。

```javascript
<script type="text/javascript">
            function targetPageParams() {
               return 'mbox3rdPartyId=2000578';
            }
</script>
```

### Experience Cloud ID サービスの使用 {#experience-cloud-id}

Experience Cloud ID サービスを使用する場合は、ターゲティングで顧客属性を使用するように、顧客IDと認証状態を設定する必要があります。 詳しくは、[顧客IDと認証状態](https://experienceleague.adobe.com/docs/id-service/using/reference/authenticated-state.html?lang=ja)を参照してください。

[!DNL Target]での顧客属性の使用について詳しくは、[顧客属性データの作成とアップロード &#x200B;](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-crs-usecase.html?lang=ja)を参照してください。

## 頻繁に発生する問題 {#issues}

顧客属性と[!DNL Target]を操作する際に、次の問題が発生する可能性があります。

| 問題 | 詳細 |
| --- | --- |
| プロファイルが大きすぎることが原因で顧客属性が削除される | ユーザーのプロファイルの特定のフィールドに文字制限はありませんが、プロファイルが64 Kを超えた場合、プロファイルが再度64 K未満になるまで、最も古い属性を削除することで切り捨てられます。 |
| 数日後でも[!DNL Target]のオーディエンスライブラリに属性が一覧表示されない | その場合は、パイプラインの接続に問題が生じているケースがほとんどです。 解決策として、顧客属性チームにフィードの再公開を依頼します。 |
| 属性に基づく配信が適切に機能しない | プロファイルがまだエッジで更新されていません。 解決策として、顧客属性チームにフィードの再公開を依頼します。 |
| 実装に関する問題 | 訪問者IDが正しく渡されませんでした（IDは`setCustomerId`ではなく`mboxMCGVID`で渡されました）。または、訪問者IDが正しく渡されましたが、認証状態が認証済みに設定されていないか、`mbox3rdPartyId`が正しく渡されませんでした。 |
| `mboxUpdate`が正しく実行されませんでした | `mboxUpdate`は`mbox3rdPartyId`で正しく実行されませんでした。 |
| 顧客属性は[!DNL Target]にインポートされていません | 顧客属性データが[!DNL Target]に見つからない場合は、インポートが過去&#x200B;*x*&#x200B;日以内に行われたことを確認してください。ここで、*x*&#x200B;は[!DNL Target] [訪問者プロファイルのライフタイム &#x200B;](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md)値（デフォルトでは14日）です。 |

## トレーニングビデオ {#training-video}

+++ 顧客属性を使用したオフラインデータのアップロード

このビデオでは、オフライン CRM、ヘルプデスク、POSなどのマーケティングデータを[!DNL Customer Attributes] サービスにインポートし、既知のIDを使用して訪問者に関連付ける方法を説明します。

>[!VIDEO](https://video.tv.adobe.com/v/17802t1/)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-working-with-customer-attributes.md}}
