---
keywords: プロファイルスクリプト；プロファイルスクリプト属性；相互排他的なアクティビティ
description: プロファイル属性を使用して、複数のアクティビティを比較するテストをAdobe [!DNL Target]で設定する方法を説明します。各アクティビティに同じ訪問者が参加しないようにします。
title: プロファイルスクリプトを使用して、相互排他的なアクティビティをテストできますか？
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: b0b23887-3339-411e-9f5c-64f9d1ba778c
TQID: https://experienceleague.adobe.com/9BA1U7UXUyrBWjUohZpXj-v-O-DepEISMFgkaDnVuPU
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
source-wordcount: '750'
ht-degree: 22%
---
# プロファイルスクリプトを使用して相互に排他的なアクティビティをテストする {#mutually-exclusive-activities}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;では、[!DNL Adobe Target]のプロファイル属性を使用して、同じ訪問者を各アクティビティに参加させることなく、2つ以上のアクティビティを比較するテストを設定する方法について説明します。

>[!ENDSHADEBOX]

相互に排他的なアクティビティのテストを実行すると、1 つのアクティビティの訪問者が他のアクティビティのテスト結果に影響するのを防ぐことができます。 訪問者が複数のアクティビティに参加する場合、1つのアクティビティを持つ訪問者の体験に起因するポジティブまたはネガティブな上昇率か、複数のアクティビティ間のやり取りが1つ以上のアクティビティの結果に影響したかどうかを判断するのは難しい場合があります。

たとえば、コマースシステムでは、青ではなく赤い「カートに追加」ボタンを赤く表示することと、5段階から2段階に減らす新しいチェックアウトプロセスというふたつの領域をテストすることができます。 両方のアクティビティで成功イベント（購入完了）が同じ場合、赤いボタンがコンバージョンを向上させるかどうか、またはチェックアウトプロセスが改善されたために、同じコンバージョンが増加したかどうかを判断するのは難しい場合があります。 テストを相互に排他的なアクティビティに分割することで、各変更を個別にテストできます。

## 始める前に {#before-you-begin}

これらのプロファイルスクリプトを使用する場合は、次の情報に注意してください。

* プロファイルスクリプトは、アクティビティが起動する前に実行する必要があり、アクティビティの期間はスクリプトを変更しない必要があります。
* この手法は、アクティビティ内のトラフィック量を減らし、アクティビティの実行が長くなる可能性があります。 アクティビティの期間を見積もる際に、この事実を考慮に入れましょう。

## 2つのアクティビティを設定する {#two-activities}

2つのアクティビティを設定して、それぞれ異なる訪問者のグループを表示し、両方のアクティビティに訪問者が参加しないようにします。

1. 訪問者を、それぞれ異なるアクティビティが表示されるグループにソートするには、プロファイル属性を作成します。 プロファイル属性によって、訪問者を複数のグループのいずれかに分類することができます。 「twogroups」というプロファイル属性を設定するには、次のスクリプトを作成します。

   ```javascript
   if (!user.get('twogroups')) { 
       var ran_number = Math.floor(Math.random() * 100); 
       if (ran_number <= 49) { 
           return 'GroupA'; 
       } else { 
           return 'GroupB'; 
       } 
   }
   ```

   スクリプトの次の行によって、訪問者のグループが決まります。

   | 折れ線グラフ | 機能 |
   | --- | --- |
   | `if (!user.get('twogroups'))` | 現在の訪問者に&#x200B;*twogroups* プロファイル属性を設定するかどうかを指定します。 属性が既に設定されている場合、それ以上の操作は必要ありません。 |
   | `var ran_number=Math.floor(Math.random() *100)` | ran_numberと呼ばれる新しい変数を宣言し、その値を0から1の間のランダムな10進数に設定し、それを100で乗算し、100 （0-100）の範囲を作成するために切り捨てます。 この範囲は、アクティビティを表示する訪問者の割合を指定するのに便利です。 |
   | `if (ran_number <= 49)` | 訪問者がどのグループに属しているかを決定するルーチンを開始します。 0 から 49 の範囲の数値が返された場合、訪問者は GroupA に割り当てられます。 番号が50 ～ 100の場合、訪問者はグループ Bに割り当てられます。 グループは、訪問者がどのアクティビティを閲覧するかを決定します。 |

1. プロファイル属性を作成した後、ユーザープロファイルパラメーター`user.twogroups`がGroupAに指定された値と一致することを要求することで、目的の母集団をターゲットとする最初のアクティビティを設定します。

   >[!NOTE]
   >
   >ページの最初のmboxを選択します。 このコードは、訪問者がアクティビティを体験するかどうかを決定します。 ブラウザーで最初に検出される mbox である限り、その mbox を使用して値を設定できます。

1. ユーザープロファイル パラメーター`user.twogroups`がGroupBに指定された値と一致するように、2番目のアクティビティを設定します。

## 3つ以上のアクティビティを設定する {#three-or-more}

3つ以上の相互排他的アクティビティの設定は、2つのアクティビティの設定と似ていますが、プロファイル属性JavaScriptを変更して、各アクティビティに対して個別のグループを作成し、各アクティビティを誰が見るかを決定する必要があります。 乱数の生成は、奇数または偶数のグループが作成されるかどうかによって異なります。

例えば、4 つのグループを作成する場合は、次の JavaScript を使用します。

```javascript
if (!user.get('fourgroups')) { 
    var ran_number = Math.floor(Math.random() * 100); 
    if (ran_number <= 24) { 
        return 'GroupA'; 
    } else if (ran_number <= 49) { 
        return 'GroupB'; 
    } else if (ran_number <= 74) { 
        return 'GroupC'; 
    } else { 
        return 'GroupD'; 
    } 
}
```

この例では、訪問者をグループに割り当てる乱数の生成に使用する計算は、2 つのグループを作成する場合の計算と同じです。 小数の乱数は、生成された後、丸められて整数となります。

### 奇数のグループを使用 {#odd-groups}

奇数のグループ、または100が均等に分割されない任意の数が作成された場合は、小数を整数に丸めないでください。 小数点以下を丸めないと、非整数範囲を指定できます。 これを行うには、次の行を変更します。

| | 折れ線グラフ |
| --- | --- |
| 交換 | `var ran_number=Math.floor(Math.random()*100);` |
| 次を使用 | `var ran_number=Math.random()*100;` |

例えば、訪問者を 3 つのグループに均等に配分するには、次のコードを使用します。

```javascript
if (!user.get('threegroups')) { 
    var ran_number = Math.random() * 100; 
    if (ran_number <= 32.33) { 
        return 'GroupA'; 
    } else if (ran_number <= 65.66) { 
        return 'GroupB'; 
    } else { 
        return 'GroupC'; 
    } 
}
```

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-use-profile-scripts-to-test-mutually-exclusive-activities.md}}
