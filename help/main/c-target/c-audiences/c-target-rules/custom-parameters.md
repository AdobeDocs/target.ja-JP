---
keywords: カスタムパラメーター、ターゲットカスタムパラメーター、targetpageparams、ターゲットmboxパラメーター
description: オーディエンスで使用するカスタムパラメーターを[!DNL Adobe Target]に渡す方法について説明します。
title: カスタムパラメーターに基づいて訪問者をターゲティングできますか？
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f0669888-6b9e-4738-9ed4-0418ea56fffa
TQID: https://experienceleague.adobe.com/IiMsTLXIYWfd8vXInIfyQtFZ4RDNTe28bPfvqFgi77U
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
source-wordcount: '572'
ht-degree: 11%
---
# カスタムパラメーター {#custom-parameters}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Target]に渡されたカスタムパラメーターに基づいてオーディエンスを作成する方法と、それらをターゲティングする際に考慮すべき点について説明します。

>[!ENDSHADEBOX]

カスタムパラメーターは、[!DNL Adobe Target]のmbox パラメーターです。 mboxに渡されたmbox パラメーター、または`targetPageParams`関数で渡されたmbox パラメーターは、オーディエンスで使用するために&#x200B;**[!UICONTROL カスタム]** カテゴリに表示されます。 詳しくは、[&#x200B; パラメーターをグローバル mboxに渡す](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html?lang=ja){target=_blank}を参照してください。

mbox パラメーターに基づいてカスタムオーディエンスを作成する場合、`mboxParameter`は`mboxName`の入力を求めなくなりました。 mbox 名はオプションになりました。 この変更により、複数のmboxのパラメーターを使用したり、エッジにまだ記録されていないパラメーターを参照したりすることが可能になります。

## カスタムパラメーターに基づくオーディエンスの作成 {#create}

どのmboxが渡すかに関係なく、mbox パラメーターの値に基づいて訪問者をターゲットにするオーディエンスを作成します。

1. [!DNL Target] インターフェイスで、「**[!UICONTROL オーディエンス]**」 > 「**[!UICONTROL オーディエンスを作成]**」をクリックします。

1. オーディエンスに名前を付け、オプションの説明を追加します。

1. **[!UICONTROL カスタム]**&#x200B;をオーディエンスビルダーペインにドラッグ&amp;ドロップし、次のいずれかの方法で目的のパラメーターを選択します。

   * Select リストからパラメーター名を入力するか、パラメーター名の最初の文字を入力するか、パラメーター名を入力します。
   * mbox名が既知であるがパラメーター名が不明な場合は、**[!UICONTROL Filter by]** ドロップダウンリストを使用して、目的のパラメーターを渡す既知のmboxでフィルタリングします。

   どちらの選択方法でも、mboxとパラメーターの間にリンクはありません。 オーディエンスは、そのパラメーターを渡すすべてのmboxのパラメーターに基づいて機能します。 既存のオーディエンスを編集すると、作成時に指定したmbox名がフィルタリング条件に表示されます。

   >[!NOTE]
   >
   >**[!UICONTROL フィルター条件]** ドロップダウンリストから選択したmboxは、アクティビティの作成時に保存されません。 このオプションは、選択したmboxに基づいてパラメーターのみをフィルタリングします。

1. 評価基準を選択します。

   * 値を比較するには：次の値を含む（大文字と小文字を区別しない）、次を含まない（大文字と小文字を区別しない）、次に等しい、次より大きい、次より大きい、次より小さい、次より小さい、次から始まる、次で終わる。
   * パラメーターまたはその値が存在するかどうかを確認するには：パラメーターが存在する、パラメーターが存在しない、パラメーター値が存在する、パラメーター値が存在しない、パラメーター値が存在しない、パラメーターまたは値が存在しない。

   ![カスタムパラメーターオーディエンス](assets/custom.png)

1. 各値を新しい行に入力します。

1. （オプション）オーディエンスの追加ルールを設定します。

1. 「**[!UICONTROL Done]**」をクリックします。

## オーディエンス定義カード {#definition-card}

オーディエンスの[定義の詳細ポップアップカード &#x200B;](/help/main/c-target/c-audiences/audiences.md#section_11B9C4A777E14D36BA1E925021945780)には、**[!UICONTROL ルール]** セクションにパラメーター名が表示されます。 フィルタリングに使用する mbox への参照はありません。

>[!NOTE]
>
>[!DNL Target] 18.5.1 リリース（2018年5月22日（PT））より前に作成されたカスタムオーディエンスの場合、mbox名はオーディエンスの定義ポップアップカードに表示されません。 カスタムオーディエンスをもう一度保存して、カードにmbox名を表示します。

## 注意点 {#considerations}

* オーディエンスおよびアクティビティは、特定の mbox 用に評価されます。 例えば、グローバル mboxが特定のパラメーターを渡したが、リージョン mboxが渡さない場合、そのパラメーターをターゲットとするアクティビティまたはオーディエンスは、リージョン mboxで適格ではありません。
* ターゲティングは、mboxPC、mboxSession、mbox3rdPartyId、mboxMCSDID、mboxMCAVID、mboxMCGVID、mboxCount、mboxId、mboxVersionなどの内部mbox パラメーターでは評価されません。

## トレーニングビデオ {#training-video}

+++ オーディエンスの作成

このビデオでは、オーディエンスカテゴリの使用に関する情報を示します。

* オーディエンスの作成
* オーディエンスカテゴリの定義

>[!VIDEO](https://video.tv.adobe.com/v/3507771?captions=jpn)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-custom-parameters.md}}
