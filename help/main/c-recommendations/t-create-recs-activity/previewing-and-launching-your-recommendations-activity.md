---
keywords: レコメンデーション；オファー；プレビュー；ローンチ；ステータス；条件；アルゴリズム
description: Adobe [!DNL Target] Recommendations アクティビティをプレビューして、アクティビティを開始する前に結果が使用可能であることを確認する方法を説明します。
title: Recommendations アクティビティをプレビューして起動するにはどうすればよいですか？
feature: Recommendations
role: User
level: Intermediate
exl-id: 60391778-4d48-4c41-a7c5-fedcfabf2530
TQID: 'https://experienceleague.adobe.com/21swhpZie0QN09m0LB7VwVO-9U6GWxQ0kbthPlnns18'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '1365'
ht-degree: 0%
---
# レコメンデーションアクティビティのプレビューと起動 {#preview-launch-recs-activity}

>[!BEGINSHADEBOX]

**このページで：** アルゴリズムの状態を確認し、推奨事項をプレビューし、[!DNL Recommendations] アクティビティをアクティブ化する方法を説明します。

>[!ENDSHADEBOX]

アクティビティを開始する前に推奨事項をプレビューすると、結果が使用可能であることを確認できます。 これは、[Recommendations オファー](/help/main/c-recommendations/recommendations-as-an-offer.md)を含む&#x200B;**[!UICONTROL Recommendations]**、**[!UICONTROL A/B テスト]**、および&#x200B;**[!UICONTROL Experience Targeting]** （XT）アクティビティに適用されます。 [!DNL Target Recommendations]は、レコメンデーションをプレビューする複数の方法を提供します。

## アルゴリズムのステータスの確認 {#check-status}

アクティビティの作成後、[!DNL Recommendations]はアルゴリズムを実行してレコメンデーションを生成します。 このアルゴリズムを実行するには数時間かかる場合があります。

アルゴリズムのステータスは、[!DNL Recommendations] アクティビティの&#x200B;**[!UICONTROL 概要]** ページのアクティビティ ダイアグラムに基準と共に一覧表示されます。

![Recommendations アクティビティの概要ページ &#x200B;](/help/main/c-recommendations/t-create-recs-activity/assets/recs-overview-new.png)

ステータスは次のいずれかになります。

* **[!UICONTROL Results Ready]**: アルゴリズムが結果を返しました。
* **[!UICONTROL 結果の準備ができていません]**: アルゴリズムの実行が完了していません。
* **[!UICONTROL フィード エラー]**: カスタム条件フィード ファイルを取得できませんでした。

![結果ダイアログボックス &#x200B;](/help/main/c-recommendations/c-algorithms/assets/criteria_status_multi.png)

## アルゴリズム実行時間の推定 {#algorithm-run-time}

条件を含むアクティビティが保存されると、[!DNL Target]は、選択したコレクション、条件、デザイン、およびプロモーションに基づいて推奨事項を計算します。 必要な時間は、レコメンデーションロジック、データ範囲、カタログ内の項目数、顧客が生成した行動データの量、行動データソースによって異なります。 行動データソースは、処理時間に最も大きな影響を与えます。

### mbox

mboxが行動データソースの場合、条件は作成後すぐに実行されます。 行動データの量とカタログのサイズに応じて、アルゴリズムの実行には最大12時間かかります。

条件設定を変更すると、通常、アルゴリズムが再実行されます。 変更によっては、再実行が完了するまで、以前に計算された推奨事項が使用できない場合があります。 より大きな変更の場合は、再実行が完了するまで、バックアップまたはデフォルトのコンテンツのみが使用できます。

変更されていないアルゴリズムは、選択したデータ範囲に応じて、12 ～ 48時間ごとに[!DNL Target]自動的に再実行されます。

### [!DNL Adobe Analytics]

[!DNL Adobe Analytics]が行動データソースの場合、条件が使用可能になるまでの時間は、選択したレポートスイートとルックバックウィンドウが別の条件に既に使用されているかどうかに応じて異なります。 特定のルックバックウィンドウでレポートスイートを初めて使用する場合、[!DNL Target Recommendations]は、行動データを[!DNL Analytics]からダウンロードするのに2～7日かかることがあります。

新しい条件または編集された条件のタイミングと継続的なアルゴリズム実行のタイミングについては、[Data Source](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#data-source)のデータソース **ドロップダウンでAnalyticsが使用できる**&#x200B;条件の可用性を参照してください。

>[!NOTE]
>
>**[!UICONTROL 最近閲覧した項目]**&#x200B;は、オフラインアルゴリズムを実行する必要がなく、結果はすぐに使用できます。 Mbox データに基づく&#x200B;**[!UICONTROL Top Viewed]**&#x200B;および&#x200B;**[!UICONTROL Top Sellers]** アルゴリズムは、一般に、計算が簡単であるため、非常に迅速に結果を生成します。 これらのアルゴリズムは、デザインの変更をプレビューしたり、行動データが正しく収集されていることを確認したりするための優れたオプションです。

## QA リンクを使用したプレビュー {#preview-qa-link}

アルゴリズムが結果の準備ができたら、結果を[!DNL Adobe Target]の[QA リンク &#x200B;](/help/main/c-activities/c-activity-qa/activity-qa.md)機能でプレビューできます。 QA リンクは、**[!UICONTROL アクティビティ]**&#x200B;の概要ページの&#x200B;**[!UICONTROL アクティビティの場所]** セクションで利用でき、ページに推奨事項を表示します。

![注目の製品](/help/main/c-recommendations/t-create-recs-activity/assets/featured-products.png)

>[!NOTE]
>
>デフォルトでは、[!DNL Target]はQA リンクに必要なオーディエンスにユーザーを自動的に追加します。 この設定がオフになっていて、アクティビティにターゲティングルールがある場合、ユーザープロファイルは、レコメンデーションを含むエクスペリエンスを表示するためにこれらのターゲティングルールを満たす必要があります。

QA モードには次の動作があります。

* [!DNL Target] QA モードはCookieに保存され、ページ間で保持されます。 QA モードが終了していない場合、QA結果はサイト全体で引き続き表示されます。 QA モードを終了するには、[bookmarklet](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md)を使用します。
* QA モードでは、サイトを参照しても、プロファイルの&#x200B;**[!UICONTROL 最近閲覧したアイテム]**&#x200B;または&#x200B;**[!UICONTROL 最近購入したアイテム]**&#x200B;には影響しません。 この動作は、生産行動データの意図しない汚染を避けるために設計されています。 **[!UICONTROL 最近閲覧したアイテム]**&#x200B;または&#x200B;**[!UICONTROL ユーザーベースのレコメンデーション]**&#x200B;の条件の結果をプレビューするには、まずQA モード以外のサイトを参照し、同じセッションを使用してQA モードリンクを開きます。

## CSV ダウンロードによるプレビュー {#preview-csv}

結果をダウンロードすると、特定の推奨項目を監査できます。 これは、**[!UICONTROL この項目を閲覧した人、その項目を閲覧した人]**&#x200B;などのアルゴリズムで特に役立ちます。推奨項目は、訪問者が現在閲覧している項目によって異なり、カタログには数千または数百万の異なる項目が含まれる場合があります。

1. アクティビティ内の少なくとも1つのアルゴリズムに対して&#x200B;**[!UICONTROL Results Ready]** ステータスが表示されるまで待ちます。 それ以前は、結果をダウンロードできません。

1. **[!UICONTROL アクティビティ]**&#x200B;の概要ページで、右上隅のメニューアイコンをクリックし、**[!UICONTROL データのダウンロード]**&#x200B;をクリックします。

   ![&#x200B; データオプションのダウンロード &#x200B;](/help/main/c-recommendations/t-create-recs-activity/assets/download-data.png)

1. ダウンロードしたCSV ファイルを開いて、推奨項目を確認します。

   ![おすすめアイテムのCSV ファイル &#x200B;](/help/main/c-recommendations/t-create-recs-activity/assets/recommended-items.png)

ファイルには、推奨される項目が左から右にリストされます。この例では、最も頻繁に閲覧されます。 推奨事項は環境で区切られています。 この例では、実稼動環境のみが推奨事項を持っています。

アスタリスク （*）で始まる行には、[&#x200B; バックアップ項目](/help/main/c-recommendations/c-algorithms/backup-recs.md)が一覧表示されます。 アルゴリズムの推奨項目（基準）がデザインのすべてのスロットを埋めることができない場合、バックアップ項目が表示されます。

「**[!UICONTROL これを閲覧した人、見た人]**」などのキー値に基づくアルゴリズムの場合、キー値（「この」項目）は左端の列にあります。 Recommendation_X列には、推奨アイテム（「そのアイテム」）が左から右に表示されます。

非常に大きな結果セットを持つアクティビティの場合、**[!UICONTROL データをダウンロード]** オプションがエラー`Error while fetching recommendation data file.`で失敗する可能性があります。これは、生成されたCSVが、1回のダウンロードでユーザーインターフェイスが返すことができる応答サイズを超えた場合に発生します。

>[!NOTE]
>
>結果のダウンロードは、**[!UICONTROL ユーザーベースのレコメンデーション]** アルゴリズムを含むアクティビティ、または&#x200B;**[!UICONTROL 最近閲覧したアイテム]**&#x200B;のレコメンデーションロジックを使用する条件では使用できません。

### 人気ベースおよびキーベースのアルゴリズム用のCSV ダウンロード形式 {#format}

CSV ダウンロードファイルは、バックエンド条件の実行後に生成された結果を一貫して反映します。

* **人気ベースのアルゴリズム（キーベース以外）**: ファイルに含まれるのは次のとおりです。

  * バックアップの推奨事項の行にアスタリスク（*）が付いている
  * アルゴリズム設定に基づいてレコメンデーションを一覧表示する別の行

* **キーベースのアルゴリズム**: ファイルに含まれるのは次のとおりです。

  * 人気ベースのアルゴリズムに関しては、バックアップ行
  * キー値形式の複数行。最初のエントリはキーの製品IDで、続いて推奨候補を表すコンマ区切りの製品IDです

## アクティビティをアクティブ化します。 {#activate-activity}

アクティビティをアクティブ化するとアクティビティが起動し、ステータスが&#x200B;**[!UICONTROL Live]**&#x200B;に変わります。

「**[!UICONTROL アクティビティの概要]**」タブで、「**[!UICONTROL ステータス]**」ドロップダウン矢印をクリックし、「**[!UICONTROL アクティブ化]**」を選択します。 アクティビティが現在&#x200B;**[!UICONTROL 非アクティブ]**&#x200B;状態にある場合、ドロップダウンリストには「**[!UICONTROL 非アクティブ]**」というラベルが付けられます。 数秒から数分後、ステータスが&#x200B;**[!UICONTROL Live]**&#x200B;に切り替わります。

同じドロップダウンリストを使用して、アクティビティをディアクティベートまたはアーカイブすることもできます。

## 設定の変更時に中断を避ける {#avoid-disruptions}

ライブアクティビティで[!DNL Recommendations]個のコレクション、条件、プロモーション、デザイン設定を変更すると、アルゴリズムの結果が無効になり、アルゴリズムのステータスが&#x200B;**[!UICONTROL 準備ができていません]**&#x200B;に変更される場合があります。

ライブアクティビティの中断を避けるために、推奨されるアプローチは、アクティビティのコピーを変更してから、元のコピーを置き換えることです。

1. 元のアクティビティ（アクティビティ 1）と変更する基準を複製して、新しいアクティビティ（アクティビティ 2）を作成します。
1. 複製されたアクティビティ（アクティビティ 2）とその基準に変更を加え、アルゴリズムが結果を生成するのを待ちます。
1. 変更されたアクティビティ（アクティビティ 2）をプレビューし、結果が必要なものであることを確認します。
1. 新しいアクティビティ（アクティビティ 2）をアクティブ化します。
1. 元のアクティビティ（アクティビティ 1）を非アクティブにします。

履歴レポートの結果を同じアクティビティに保持する必要がある場合は、別のアプローチが可能です。 このアプローチは、推奨事項の可用性に一時的な混乱をもたらす可能性があります。

1. 元のアクティビティ（アクティビティ 1）と変更する基準を複製して、新しいアクティビティ（アクティビティ 2）を作成します。
1. 複製されたアクティビティ（アクティビティ 2）とその基準に変更を加え、アルゴリズムが結果を生成するのを待ちます。
1. 変更されたアクティビティ（アクティビティ 2）をプレビューし、結果が必要なものであることを確認します。
1. 変更したアクティビティ（アクティビティ 2）を一時停止し、設定と基準を元のアクティビティ（アクティビティ 1）に切り替えます。
1. 元のアクティビティ（アクティビティ 1）をプレビューし、結果が必要なものであることを確認します。
1. 元のアクティビティ（アクティビティ 1）を再アクティブ化します。

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-t-create-recs-activity-previewing-and-launching-your-recommendations-activity.md}}
