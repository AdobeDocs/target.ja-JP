---
keywords: レコメンデーションフィード；SAINT;ftp;sftp;csv;classifications;analytics classifications
description: フィードが、CSV ファイル、[!DNL Google Product Search] フィード形式、[!DNL Analytics]製品の分類を使用して[!DNL Adobe Target] [!DNL Recommendations]にエンティティを読み込む方法について説明します。
title: '[!DNL Target Recommendations]で[!UICONTROL &#x200B; フィード &#x200B;]を使用するにはどうすればよいですか？'
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=ja#premium newtab=true" tooltip="Target Premium に含まれる機能を確認してください。"
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
exl-id: 7b336a9e-23f4-4b09-9c8f-b9cb68162b1b
TQID: 'https://experienceleague.adobe.com/lXXX8XEXGtt1DDMI63Ck4AbCGDjzkxs60oW2nEnc0Go'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 54b57ef19de22df37ca3c04c0c07bca25e097e98
workflow-type: tm+mt
source-wordcount: '1996'
ht-degree: 25%
---
# フィード {#feeds}

>[!BEGINSHADEBOX]

**このページ：** フィードが[!DNL Adobe Target Recommendations]にエンティティを読み込む方法、使用可能なソースタイプ、フィードを作成およびテストする方法について説明します。

>[!ENDSHADEBOX]

フィードを使用して、[!DNL Adobe Target Recommendations]に読み込まれたエンティティを取得します。 エンティティは、CSV ファイル、[!DNL Google Product Search] フィード形式、[!DNL Adobe Analytics]製品の分類を使用して送信できます。

## フィードの概要 {#concept_D1E9C7347C5D4583AA69B02E79607890}

フィードを使用すると、[&#x200B; エンティティ &#x200B;](/help/main/c-recommendations/c-products/products.md)を渡したり、ページ上で利用できない情報や、ページから直接送信できない情報でmbox データを拡張したりできます。 たとえば、マージン、売上原価（COGS）などがあります。 フィードでは、製品ID、カテゴリ、名前、メッセージ、その他の属性など、詳細な項目情報を[!DNL Recommendations]に渡すこともできます。

[!DNL Target]製品分類ファイルまたは[!DNL Google Product Search] ファイルから、[!DNL Recommendations] サーバーに送信する列を選択できます。

各項目に関するこれらのデータは、次のことに使用できます。

* デザインの値の表示
* 基準の包含ルールの定義
* アイテムを異なるコレクションに並べ替える
* レコメンデーションへの除外の適用

アイテムの説明は、フィードまたはmboxを使用して[!DNL Target]に渡すことができます。 [!DNL Target]がエンティティフィードとmboxの両方を使用してデータを収集すると、最新のデータが優先されます。 通常、mbox のほうが頻繁に閲覧されるので、mbox のデータが最新になります。 まれにエンティティフィードのデータと mbox のデータが同時に収集されたものである場合、mbox のデータが使用されます。

アップロードされたエンティティとエンティティ属性は、61日後に有効期限が切れます。 つまり、以下のとおりです。

* カタログの内容が期限切れにならないように、フィードは少なくとも毎月実行する必要があります。

* フィードファイルから項目を削除しても、その項目はカタログから削除されません。 カタログからアイテムを削除するには、[!DNL Target] UIまたはAPIを使用して、手動でアイテムを削除します。 または、アイテム属性（在庫など）を変更して、そのアイテムが検討から除外されるようにします。

* 少なくとも60日ごとにフィードファイルをアップロードして、レコメンデーション活動の中断を防ぎましょう。 フィード ファイル （またはその他のエンティティ更新方法）にアイテムが少なくとも60日ごとに1回含まれていない場合、[!DNL Target]は、アイテムが関連性がなくなったと推測し、カタログから削除します。

### フィード リスト

**[!UICONTROL フィード]** リスト （**[!UICONTROL Recommendations]** > **[!UICONTROL フィード]**）には、作成したフィードに関する情報が表示されます。 次の列が含まれています。

| 列 | 説明 |
|---|---|
| **Name** | 作成時に指定されたフィードの名前。 フィードの名前を編集するには、フィード自体を編集する必要があります。 新しい名前でフィードを保存すると、フィードが更新されます。 |
| **ステータス** | フィードの現在のステータス。 問題が表示されたフィード **[!UICONTROL アップロードに失敗しました]**&#x200B;または&#x200B;**[!UICONTROL 部分的に読み込まれました]**。 フィードをSelectして詳細ダイアログを開きます。<!--Links to restore when feed-statuses.md is visible: [status](/help/main/c-recommendations/c-products/feed-statuses.md) and [Find out why a feed failed](/help/main/c-recommendations/c-products/feed-statuses.md#upload-errors).--> |
| **タイプ** | タイプには、[CSV](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA)、[[!DNL Google Product Feed]](/help/main/c-recommendations/c-products/feeds.md#section_8EFA98B5BC064140B3F74534AA93AFFF)、および[Analytics Classifications](/help/main/c-recommendations/c-products/feeds.md#section_79E430D2C75443BEBC9AA0916A337E0A)が含まれます。 |
| **項目** | フィード内の項目数を表示します。 |
| **スケジュール** | フィードの更新スケジュールが表示されます：**[!UICONTROL 毎日]**、**[!UICONTROL 毎週]**、**[!DNL Every 2 Weeks]**、または&#x200B;**[!UICONTROL なし]**。 |
| **最終更新日** | フィードが最後に更新された日時と、フィードを更新したユーザーの名前が表示されます。 |

* **[!UICONTROL 表をカスタマイズ]** アイコン （![表をカスタマイズ アイコン &#x200B;](/help/main/assets/icons/ColumnSetting.svg)）をクリックして、表示する列を選択または選択解除します。
* **[!UICONTROL 情報]** アイコン （![情報アイコン &#x200B;](/help/main/assets/icons/InfoOutline.svg)）をクリックすると、最後のアップロード日とフィードのURLを表示するカードが表示されます。
* **[!UICONTROL 詳細アクション]** アイコン （![詳細アクション アイコン &#x200B;](/help/main/assets/icons/MoreSmallList.svg)）をクリックして、次のアクションにアクセスします。**[!UICONTROL 非アクティブ化]**、**[!DNL Edit]**、**[!UICONTROL アップロード履歴を表示]**、**[!UICONTROL コピー]**、**[!UICONTROL 削除]**。

## Source タイプ {#source-types}

次の節では、エンティティの送信に使用できるソースタイプについて説明します。

### CSV {#section_65CC1148C7DD448FB213FDF499D35FCA}

[!DNL Adobe]独自のCSV アップロード形式を使用して.csv ファイルを作成できます。 このファイルには、製品の予約済み属性とカスタム属性に関する表示情報が含まれています。 個々の環境に合った属性をアップロードするためには、ヘッダー行の `CustomN` を、使用する属性名に変更します。 以下の例では、`entity.Custom1` が `entity.availability` に変更されています。 このファイルを [!DNL Recommendations] サーバーに一括アップロードできます。

.csv形式を使用すると、[!DNL Google] フィード形式よりも次の利点があります。

* .csv形式では、フィールドマッピングは必要ありません。
* .csv形式は、複数の値の属性をサポートします（以下の例を参照）。
* .csv形式では、最大100個のカスタム属性をサポートします。 必要なカスタム属性が 100 個を超える場合は、2 つ目のフィードファイルを作成し、カスタム属性の別のセットを指定できます。

ページにmboxがない場合や、サイトで使用できない項目で表示情報を補足する場合は、一括アップロード方法を使用して表示情報を送信します。 例えば、サイトに公開されていない可能性のある在庫情報の送信などができます。

.csv ファイル、Google Product Feed、または[!DNL Analytics]製品分類フィードを使用してアップロードされたデータは、データベース内の既存のエンティティ属性値を上書きします。 Mbox リクエストで価格情報を送信し、ファイルで異なる価格値を送信した場合、mbox リクエストで送信された値は、ファイル内の値で上書きされます。 この例外は、`categoryId` エンティティの属性で、この場合、カテゴリの値は上書きされる代わりに 250 文字制限まで追加されます。

>[!IMPORTANT]
>
>意図的でない限り、.csv ファイルで値を二重引用符（&quot;）で囲まないでください。 値を二重引用符で囲む場合は、値を別の二重引用符で囲んでエスケープする必要があります。 エスケープしていない二重引用符は、レコメンデーションフィードの適切な読み込みを妨げます。

例えば、以下の構文は間違っています。

```
"Apples "Bananas" Grapes"",
```

以下の構文は、正しいです。

```
"Apples ""Bananas"" Grapes""",
```

既存の値を空白の値で上書きすることはできません。 別の値を渡して、既存の値を上書きします。 販売価格の場合、一般的な解決策は、実際の「NULL」または他のメッセージを渡すことです。 次に、テンプレートルールを記述して、その値の品目を除外します。

商品のエンティティが正常にアップロードされてから約 2 時間後に、この商品が管理者インターフェイスで使用できるようになります。

+++ .csv ファイルのサンプル

```
## RECSRecommendations Upload File 
## RECS''## RECS'' indicates a Recommendations pre-process header. Please do not remove these lines. 
## RECS 
## RECSUse this file to upload product display information to Recommendations. Each product has its own row. Each line must contain 19 values and if not all are filled a space should be left. 
## RECSThe last 100 columns (entity.custom1 - entity.custom100) are custom. The name 'customN' can be replaced with a custom name such as 'onSale' or 'brand'. 
## RECSIf the products already exist in Recommendations then changes uploaded here will override the data in Recommendations. Any new attributes entered here will be added to the product''s entry in Recommendations. 
## RECSentity.id,entity.name,entity.categoryId,entity.message,entity.thumbnailUrl,entity.value,entity.pageUrl,entity.inventory,entity.margin,entity.last_updated_by,entity.multi_english,entity.availability,entity.tax_country,entity.tax_region,entity.tax_rate,entity.product_type,entity.item_group_id,entity.color,entity.size,entity.brand,entity.gtin 
na3456,RipCurl Watch with Titanium Dial,Watches & Sport,Cutting edge titanium with round case,https://example.com/s7/na3456_Viewer,425,https://example.com/shop/en-us/na3456_RipCurl,24,0.25,csv,"[""New"",""Web"",""Sales"",""[1,2,34,5]""]",in stock,US,CA,9.25,Shop by Category > Watches,dz1,Titanium,44mm,RipCurl,"075380 01050 5" 
na3457,RipCurl Watch with Black Dial,Watches & Sport,Cutting edge matte black with round case,https://example.com/s7/na3457_Viewer,275,https://example.com/shop/en-us/na3457_RipCurl,24,0.27,csv,"[""New"",""Web"",""Sales"",""[1,2,34,5]""]",in stock,US,CA,9.25,Shop by Category > Watches,dz1,Black,44mm,RipCurl,"075340 01060 7"
```

+++

### [!DNL Google] {#section_8EFA98B5BC064140B3F74534AA93AFFF}

>[!NOTE]
>
>データを[!DNL Google]に送信する必要はありません。 ファイルが定義済みの[!DNL Google]属性名を使用している場合は、独自のデータを読み込み、更新をスケジュールできます。

[!DNL Google Product Search] フィードの種類は、[!DNL Adobe]独自のCSV形式ではなく[!DNL Google]形式を使用します。 既存の[!DNL Google Product Feed]を再利用して、商品データを[!DNL Recommendations]にインポートできます。

[!DNL Recommendations]は、[!DNL Google] フィード仕様に従い、Google[&#128279;](https://support.google.com/merchants/answer/188494?hl=en&topic=2473824&ctx=topic#US)によって定義された属性を使用する.xml、.txt、および.tsv ファイルを受け入れます。 フィードのURLまたはFTPの場所を指定して、[!DNL Recommendations] サーバーがファイルを取得し、カタログを構築できるようにします。

[!DNL Google] フィードをホストしているサーバーは、POST メソッドを許可する必要があります。

次の要件と制限事項を念頭に置いてください。

* 商品ページ mboxは、そのページにレコメンデーションを表示したり、ビューベースのアルゴリズムに対する商品ビューを追跡したりするために、引き続き必要です。
* [!DNL Google] フィードでは、カスタム属性の複数の値をサポートしていません。

フィードは、保存してアクティブ化すると実行され、最初の実行時間よりも1時間遅れて毎日のフィードが実行されます。

+++ .xml形式の[!DNL Google Product Search] フィードのサンプル

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?> 
<feed xmlns="https://www.w3.org/2005/Atom" xmlns:ns2="https://base.google.com/ns/1.0" xmlns:ns3="https://base.google.com/cns/1.0"> 
    <title>Product Feed</title> 
    <link href="https://example.com"/> 
    <updated>2017-12-13T08:45:04.918-08:00</updated> 
    <author> 
        <name>Product Feed Author</name> 
    </author> 
    <id>https://example.com</id> 
    <entry> 
        <title>RipCurl Watch with Titanium Dial</title> 
        <description>Cutting edge Titanium with Round case</description> 
        <ns2:id>na3452</ns2:id> 
        <ns2:link>https://example.com/shop/en-us/na3452_RipCurl</ns2:link> 
        <ns2:availability>in stock</ns2:availability> 
        <ns2:condition>NEW</ns2:condition> 
        <ns2:google_product_category>Watches &amp; Sport</ns2:google_product_category> 
        <ns2:gtin>075380 01050 5</ns2:gtin> 
        <ns2:image_link>https://example.com/s7/na3452_Viewer</ns2:image_link> 
        <ns2:mobile_link>https://m.example.com/s7/na3452_Viewer</ns2:mobile_link> 
        <ns2:mpn>71050</ns2:mpn> 
        <ns2:price>425</ns2:price> 
        <ns2:product_review_average>5.0</ns2:product_review_average> 
        <ns2:product_review_count>30</ns2:product_review_count> 
        <ns2:product_type>Shop by Category > Watches </ns2:product_type> 
        <ns2:brand>RipCurl</ns2:brand> 
        <ns2:sale_price>375</ns2:sale_price> 
        <ns2:tax> 
          <ns2:country>US</ns2:country> 
          <ns2:region>CA</ns2:region> 
          <ns2:rate>9.25</ns2:rate> 
          <ns2:tax_ship>y</ns2:tax_ship> 
        </ns2:tax> 
        <ns2:is_bundle>N</ns2:is_bundle> 
    </entry> 
    <entry> 
        <title>RipCurl Watch with Black Dial</title> 
        <description>Cutting edge matte black with Round case</description> 
        <ns2:id>na3453</ns2:id> 
        <ns2:link>https://example.com/shop/en-us/na3453_RipCurl</ns2:link> 
        <ns2:availability>in stock</ns2:availability> 
        <ns2:condition>NEW</ns2:condition> 
        <ns2:google_product_category>Watches &amp; Sport</ns2:google_product_category> 
        <ns2:gtin>075380 013450 5</ns2:gtin> 
        <ns2:image_link>https://example.com/s7/na3453_Viewer</ns2:image_link> 
        <ns2:mobile_link>https://m.example.com/s7/na3453_Viewer</ns2:mobile_link> 
        <ns2:mpn>71050</ns2:mpn> 
        <ns2:price>275</ns2:price> 
        <ns2:product_review_average>4.8</ns2:product_review_average> 
        <ns2:product_review_count>23</ns2:product_review_count> 
        <ns2:product_type>Shop by Category > Watches </ns2:product_type> 
        <ns2:brand>RipCurl</ns2:brand> 
        <ns2:sale_price>249</ns2:sale_price> 
        <ns2:tax> 
          <ns2:country>US</ns2:country> 
          <ns2:region>CA</ns2:region> 
          <ns2:rate>9.25</ns2:rate> 
          <ns2:tax_ship>y</ns2:tax_ship> 
        </ns2:tax> 
        <ns2:is_bundle>N</ns2:is_bundle> 
    </entry> 
</feed> 
```

+++

+++ .tsv形式の[!DNL Google Product Search] フィードのサンプル

```
id    title    description    link    price    condition    availability    image_link    tax    shipping_weight    shipping    google_product_category    product_type    item_group_id    color    size    gender    age_group    pattern    brand    gtin    mpn 
na3454    RipCurl Watch with Titanium Dial    Cutting edge titanium with round case    https://example.com/shop/en-us/na3454_RipCurl    425    new    in stock    https://example.com/s7/na3452_Viewer    US:CA:9.25:y    1.5 oz    US:::0.00 USD    Watches & Sport    Shop by Category > Watches    dz1    Black    44mm    male    adult    Solid    RipCurl    075380 01050 5    DZ1437 
na3455    RipCurl Watch with Black Dial    Cutting edge matte black with round case    https://example.com/shop/en-us/na3455_RipCurl    275    new    in stock    https://example.com/s7/na3452_Viewer    US:CA:9.25:y    1.5 oz    US:::0.00 USD    Watches & Sport    Shop by Category > Watches    dz1    Black    44mm    male    adult    Solid    RipCurl    075340 01060 7    DZ1446
```

+++

### [!DNL Analytics]製品の分類 {#section_79E430D2C75443BEBC9AA0916A337E0A}

[!DNL Adobe Analytics]製品分類は、推奨事項に使用できる唯一の分類です。 この分類ファイルについて詳しくは、[分類について](https://experienceleague.adobe.com/docs/analytics/components/classifications/c-classifications.html?lang=ja)を参照してください。 レコメンデーションに必要なすべての情報が現在の実装で使用できるわけではないので、分類ファイルに追加する場合は、このユーザーガイドに従ってください。

>[!IMPORTANT]
>
>[!DNL Analytics]製品分類を使用してエンティティ データを[!DNL Recommendations]に読み込む前に、これが推奨される方法ではないことに注意してください。
>
> その際は次の点にご注意ください。
>
>* エンティティ属性を更新すると、最大で 24 時間の遅延が生じます。
>* [!DNL Target]は&#x200B;**[!UICONTROL 製品分類]**&#x200B;のみをサポートしています。 [!DNL Analytics]製品SKUは、[!DNL Recommendations] `entity.id`と同じレベルにマッピングする必要があります。 カスタム [!DNL Analytics]分類は、**[!UICONTROL Adobe Consulting サービス]**&#x200B;を使用して設計できます。 ご質問がある場合は、アカウントマネージャーにお問い合わせください。

## フィードを作成 {#steps}

フィードを作成して、製品やサービスについての情報を [!DNL Recommendations] に挿入します。

ソースによって、カタログを構築するエンティティ データを[!DNL Recommendations]が取得する場所が決まります。

1. [!DNL Target] インターフェイス内から、**[!UICONTROL Recommendations]** > **[!UICONTROL Feeds]** > **[!UICONTROL Create Feed]**&#x200B;をクリックします。

   ![&#x200B; フィード ページの作成](../assets/feeds_1.png)

1. フィードにわかりやすい名前を指定します。

1. **[!UICONTROL Sourceの種類]**&#x200B;を選択します。

   * **[!UICONTROL CSV]**
   * **[!UICONTROL Google製品フィード]**
   * **[!UICONTROL Analytics分類]**

   **[!UICONTROL CSV]**&#x200B;および&#x200B;**[!UICONTROL Google Product Feed]**&#x200B;のフィードの種類について詳しくは、[Source types](#source-types)を参照してください。 また、[&#x200B; モデル CSV ガイドをダウンロード &#x200B;](/help/main/c-recommendations/c-products/assets/EntityFileUploadTemplate.csv)して、フィードを正しくフォーマットできます。

   ![&#x200B; フィード ページの作成](../assets/feeds_2.png)

1. （条件付き） **[!UICONTROL CSV]**&#x200B;または&#x200B;**[!UICONTROL Google Product Feed]**&#x200B;を選択した場合は、フィードにアクセスできる場所を指定します。

   * **FTP**：FTP を選択した場合は、FTP サーバー情報、ログイン資格情報、ファイル名、FTP ディレクトリを指定します。 より安全なアップロードのために、FTPとSSL （FTPS）を使用できます。

     +++ サポートされているFTP サーバー設定

     * FTP および FTPS は、パッシブ FTP を使用するように設定する必要があります。
     * FTPSの場合は、明示的なFTPS接続を受け入れるようにサーバーを設定します。
     * 接続を開始するポートを手動で指定できます（例：`ftp://ftp.yoursite.com:2121`）。 ポートを指定しない場合、デフォルト FTP または FTPS ポートが使用されます。

     +++

   * **SFTP**: SFTP サーバーのホスト名またはIP アドレス、ポート（デフォルト：22）、ユーザー名、ディレクトリ、およびファイル名を入力します。 認証には、パスワード、SSH秘密鍵、またはその両方を入力します。

     +++ サポートされているSFTP サーバー設定と制限

     * 認証は、パスワード、SSH秘密鍵、またはその両方を使用します。 少なくとも1つは必要です。
     * お客様がキーペアを生成して所有します。 SFTP ユーザーの`authorized_keys` ファイルに公開鍵をインストールし、秘密鍵をPEM テキストとしてTargetに貼り付けます。 使用可能なキータイプは、RSA、Ed25519、ECDSAで、PEM （`-----BEGIN RSA PRIVATE KEY-----`）、PKCS#8 （`-----BEGIN PRIVATE KEY-----`）、またはOpenSSH （`-----BEGIN OPENSSH PRIVATE KEY-----`）形式です。
     * パスフレーズで保護された秘密鍵はサポートされていません。フィードを保存することはできません。
     * Targetは秘密鍵を暗号化して保存し、再表示しません。 回転させるには、フィードを編集して新しいキーを入力します。
     * `sftp://`接頭辞、ポート、またはパスを使用せずに、裸のホスト名またはIP アドレスを入力します。 デフォルト以外のポートには、「ポート」フィールドを使用します。
     * サーバーホストキーは最初の接続時に受け入れられます。Adobeとの指紋交換は必要ありません。
     * SFTPは、Target インターフェイスおよびRecommendations APIで使用できますが、従来のRecommendations Classic管理インターフェイスでは使用できません。 AdobeはSFTP エンドポイントをホストしません。お客様がホストするサーバーを使用してください。
     * SFTP サーバーは、インターネットからアクセス可能であり、Adobe Targetのダウンロードアドレスからのインバウンド接続を許可する必要があります。

     +++

   * **URL**: **[!UICONTROL URL]**&#x200B;を選択した場合は、URLを指定します。

1. （条件付き） **[!UICONTROL Analytics Classifications]**&#x200B;を選択した場合は、ドロップダウンリストからレポートスイートを選択します。

<!--
1. Before you save the feed, you can click **[!UICONTROL Test Connection]** to check that [!DNL Target] can reach your feed over URL, FTP, or SFTP. 

    Note that the test does not save the feed, so you can find and fix problems with the URL or the credentials before the feed starts to fail.

    ![Create Feed page](../assets/feeds_9.png)
-->

1. **[!UICONTROL 次]**&#x200B;の矢印をクリックして、**[!UICONTROL スケジュール]** オプションを表示し、更新オプションを選択します。

   * **[!UICONTROL 日別]**
   * **[!UICONTROL 週単位]**
   * **[!UICONTROL 2週間ごとに]**
   * **[!UICONTROL なし]**：更新をスケジュールしません。 このフィードを実行したくない場合に、これを選択します。

   ![&#x200B; フィード ページの作成](../assets/feeds_3.png)

1. フィードを実行する時間を指定します。

   このオプションは、ブラウザーで使用されるタイムゾーンに基づいています。 別のタイムゾーンの時間を使用したい場合、タイムゾーンに応じて時間を計算する必要があります。

1. **[!UICONTROL 次]**&#x200B;矢印をクリックして&#x200B;**[!UICONTROL マッピング]** オプションを表示し、データを[!DNL Target]定義にマッピングする方法を指定します。

   ![&#x200B; フィード ページの作成](../assets/feeds_4.png)

1. （オプション）フィードを環境（ホストグループ）に所属させたい場合、ホストグループを選択します。

   デフォルトでは、フィードはすべてのホストグループに所属しています。 これで、このフィードの品目はどの環境でも利用できるようになります。 詳しくは、[ホスト](/help/main/administrating-target/hosts.md#hosts)を参照してください。

1. 「**[!UICONTROL Save]**」をクリックします。

<!--
After you create or edit a feed, it runs immediately, then updates according to your settings. The feed must sync, process, and index before its data is available. Processing continues even if you close [!DNL Target], and you can follow the progress in the **[!UICONTROL Feeds]** list with the [feed status](/help/main/c-recommendations/c-products/feed-statuses.md#status).
-->

索引付け時には、製品とフィードのヘッダーが個々の値の前に表示されるため、既に製品を検索し、コレクション、除外、デザイン、アクティビティを作成できます。

「Success」ステータスは、ファイルが正しく見つけて解析されたことを意味します。 そのデータはインデックス作成の後にのみ使用できます。大きなファイルの場合は時間がかかります。 エラーは、誤ったURLまたはFTP情報、不足しているファイル、または解析エラーが原因で発生する可能性があります。

## トレーニングビデオ

以下のビデオは、この記事で説明した概念についてさらに詳しく説明しています。

+++ レコメンデーションのフィードについて

このビデオには、次の情報が含まれています。

* フィードの目的の説明
* フィードの値の説明

>[!VIDEO](https://video.tv.adobe.com/v/33951?captions=jpn)

+++

+++ フィードを作成

このビデオには、次の情報が含まれています。

* フィードの設定
* 使用するフィードのタイプの説明

>[!VIDEO](https://video.tv.adobe.com/v/33950?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-products-feeds.md}}
