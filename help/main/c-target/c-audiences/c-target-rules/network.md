---
keywords: ターゲティング、network、ターゲットネットワーク、isp、domain name、接続速度、target isp、targetドメイン名、ターゲット接続速度
description: ネットワークの詳細に基づいて[!DNL Adobe Target]でオーディエンスを作成する方法を説明します。
title: ネットワークオプションに基づいて訪問者をターゲティングできますか？
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 0a479d6d-ca17-43b8-9a42-8e68f31d4d54
TQID: https://experienceleague.adobe.com/x6w2aeBu4enUJGJOFRIMidl2RaXRf-ZEwUErbB95yrY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '603'
ht-degree: 35%
---
# ネットワーク {#network}

>[!BEGINSHADEBOX]

**このページ：** ISP、ドメイン名、接続速度などのネットワークの詳細に基づいて、[!DNL Adobe Target]でオーディエンスを作成する方法を説明します。

>[!ENDSHADEBOX]

オーディエンスビルダーの[!UICONTROL &#x200B; ネットワーク &#x200B;] カテゴリは、ISP、ドメイン名、接続速度などのネットワークの詳細に基づいて訪問者をターゲットにします。

## ネットワークの詳細に基づいてオーディエンスを作成する {#create}

サイトへのアクセスに使用するネットワークに基づいて、訪問者を含めたり除外したりするためのオーディエンスを作成します。

1. [!DNL Target] インターフェイスで、「**[!UICONTROL オーディエンス]**」 > 「**[!UICONTROL オーディエンスを作成]**」をクリックします。

1. オーディエンスに名前を付け、オプションの説明を追加します。

1. **[!UICONTROL Network]**&#x200B;をオーディエンスビルダーペインにドラッグ&amp;ドロップします。

1. 「**[!UICONTROL Select]**」をクリックし、次のいずれかのオプションを選択します。 詳しくは、[&#x200B; ネットワークオプション &#x200B;](#network-options)を参照してください。

   * **ISP:**&#x200B;訪問者へのインターネットアクセスを提供する組織。
   * **ドメイン名：**&#x200B;訪問者のIP アドレスのドメイン名。
   * **接続速度：**&#x200B;訪問者のインターネット接続の種類。

1. （オプション）オーディエンスの追加ルールを設定します。

1. 「**[!UICONTROL Done]**」をクリックします。

次の図は、接続速度&#x200B;**[!UICONTROL Mobile]**&#x200B;のAT&amp;Tを使用している訪問者をターゲットとするオーディエンスを示しています。

![ネットワークターゲット](assets/target_network.png)

## ネットワークオプション {#network-options}

### ISP {#isp}

ISP は、加入者に対して、通常月額または年額の料金でインターネットアクセスを提供する企業です。 多くの ISP は、Web ホスティングや電子メールなどの追加のサービスを提供しています。 ISP フィールドには、商用 ISP（Comcast や TimeWarner など）または企業や教育機関などの法人を指定します。

>[!NOTE]
>
>ISPに基づいてターゲティングする場合は、一般名ではなくISP名を使用してください。 ルールが大文字と小文字を区別しないように構築されているか、常に小文字の形式を使用するようにしてください。

ISPとドメイン名の値をテストできます。 [https://www.whoismyisp.org](https://www.whoismyisp.org)は、ターゲティングに適したリソースです。 次の表に示すサンプル IP アドレスを使用するか、別のIP アドレスを入力します。 次に、`mboxOverride.browserIp=` URL パラメーターを使用して、そのIP アドレスを模倣します。

次に、米国で一般的な ISP の例を示します。

| 一般名 | ISP 名 | ドメイン名 | サンプルの IP アドレス |
|---|---|---|---|
| Cablevision | Cablevision Systems Corp. | &#42;.optonline.net | 68.196.130.239 |
| CenturyLink | Qwest Communications Company, LLC | &#42;.centurylink.net | 64.40.65.0 |
| Charter Communications | Charter Communications | &#42;.charter.com | 71.85.225.124 |
| Comcast | Comcast Cable Communications, Inc. | &#42;.comcast.net | 76.27.24.28 |
| Cox | Cox Communications Inc. | &#42;cox.net | 68.224.174.22 |
| Speakeasy | MegaPath Corporation | &#42;.speakeasy.net | 66.93.240.0 |
| Time Warner | Time Warner Cable Internet LLC | &#42;.res.rr.com | 72.229.28.185 |
| Verizon FiOS | MCI Communications Services, Inc.（商号：Verizon Business） | &#42;.fios.verizon.net | 173.68.112.34 |
| Vivint | Smartrove Inc. | &#42;.vivintwireless.net | 170.72.26.105 |
| AT&amp;T Wireless | AT | &#42;.mycingular.net |  |
| Sprint mobile | Sprint Personal Communications Systems | IP アドレス |  |
| T-Mobile | T-Mobile USA, Inc. | IP アドレス | 208.54.86.0 |
| Verizon Wireless | セルコ・パートナーシップ DBA Verizon Wireless | &#42;.myvzw.com | 70.195.74.199 |

### ドメイン名 {#domain-name}

ドメイン名は、訪問者のIP アドレスのドメイン名です。 [!DNL Target]で使用されているWeb サイトのドメイン名ではありません。 このドメイン名は、訪問者のIP アドレスに関連し、ホスト名と呼ばれることもあります。 これはISP名に似ています。 場合によっては、ホスト名がISP名をリブランドしたが、ドメイン名ではない企業の古い名前を参照している場合があります。

### 接続速度 {#connection-speed}

接続速度は、訪問者のインターネットへの接続速度です。 オプションには、ブロードバンド、ケーブル、ダイヤルアップ、モバイル、oc3、oc12、サテライト、t1、t2、ワイヤレス、xdslが含まれます。

このフィールドは、実際の速度自体ではなく、接続の種類に基づいています。 [!DNL Target] では、接続の正確な速度は判断できません。 ブロードバンド接続タイプは、他の接続タイプの表示がない場合に使用されるため、特定のタイプを選択できません。

## トレーニングビデオ {#training-video}

+++ オーディエンスの作成

このビデオでは、オーディエンスカテゴリの使用に関する情報を示します。

* オーディエンスの作成
* オーディエンスカテゴリの定義

>[!VIDEO](https://video.tv.adobe.com/v/3507771?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-network.md}}
