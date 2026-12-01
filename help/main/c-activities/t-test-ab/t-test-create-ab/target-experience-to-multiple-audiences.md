---
keywords: 複数オーディエンス;エクスペリエンスバージョン;ターゲットエクスペリエンスバージョン
description: A/B アクティビティで同じエクスペリエンスのバージョンを使用して、異なるオーディエンスセグメントをターゲットにする方法を説明します。
title: A/B アクティビティで複数のエクスペリエンスバージョンを使用できますか？
feature: A/B Tests
role: User
level: Intermediate, Experienced
exl-id: 7afe36f0-ec46-4d63-bfff-45d2c8923a04
TQID: 'https://experienceleague.adobe.com/FleyH-u5cWI5vku9E4-RMWeIc95WgPy-VQ-eytxka18'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ab2570eb-4844-49aa-8334-e91a345525e5
    internal-label: A/B Tests
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 6ed3522b6a25faa04f28ac3e12bb2b24ce601766
workflow-type: tm+mt
source-wordcount: '488'
ht-degree: 8%
---
# A/B テストの複数のエクスペリエンスオーディエンス {#multiple-experience-audiences}

>[!BEGINSHADEBOX]

**このページ：**&#x200B;次の手順を含むユースケースとベストプラクティスで示された、A/B アクティビティで同じエクスペリエンスのバージョンを使用して、異なるオーディエンスをターゲットにする方法について説明します。

>[!ENDSHADEBOX]

[!DNL Adobe Target]個のA/B アクティビティで、同じエクスペリエンスのバージョンを異なるオーディエンスにターゲットにすることができます。 **[!UICONTROL Visual Experience Composer]** （VEC）またはフォームベースのExperience Composerで、1つのエクスペリエンスに複数のオーディエンスを設定できます。

バージョンに関わらず、エクスペリエンスのデータが収集されるので、レポートには各バージョンのパフォーマンスではなく、エクスペリエンスのパフォーマンスが表示されます。 訪問者は、プロファイルの変更に応じてエクスペリエンスオーディエンスを切り替えることもできます。 アクティビティが発生するまで、同じエクスペリエンスに留まることはありません。

## ユースケース {#use-case}

2つのエクスペリエンスをテストします。

* 地域ターゲットのバナー

* 一般的なバナー。

各地域のバナーは異なる必要がありますが、テストの目的は、地域ターゲティングが一般的なコンテンツよりも優れたパフォーマンスを発揮するかどうかを判断することです。

各地域に対して個別のエクスペリエンスを設定する場合、各地域のパフォーマンスを測定します。 地域ターゲット設定が一般的なバナーと比較して、成功目標を達成するのに役立つかどうかを測定することはありません。

この場合、位置情報に特化したエクスペリエンスのバージョンが必要です。これにより、位置情報に特化していないコントロールに対して、位置情報をターゲットにしたエクスペリエンスをテストできます。

地域固有のバージョンを設定するには、次の手順を実行します。

1. [通常通りに A/B アクティビティを作成](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)します。

   複数のバージョンを持つエクスペリエンスを設定する場合は、次の手順に従って、各バージョンのオーディエンスを選択します。

1. エクスペリエンスを選択し、**[!UICONTROL 設定]**/**[!UICONTROL 複数のオーディエンス]**&#x200B;をクリックします。

1. **[!UICONTROL エクスペリエンスオーディエンス]** ペインで、**[!UICONTROL オーディエンスを追加]** アイコン （![追加アイコン &#x200B;](/help/main/assets/icons/Add.svg)）をクリックし、ターゲットにする最初のオーディエンスを選択します。 各オーディエンスについて繰り返します。

   オーディエンスがまだ存在しない場合は、[&#x200B; オーディエンスを作成し](/help/main/c-target/c-audiences/create-audience.md)設定します。

1. 続けてアクティビティを設定します。

## ベストプラクティス {#best-practices}

* 相互排他的なオーディエンスを選択。 訪問者が複数のオーディエンスに適格である場合、これらのオーディエンスすべてのコンテンツが返され、最後にリストされたオーディエンスのコンテンツがページに表示されます。 これは、VECで作成されたアクティビティに適用されます。
* ダイアグラムで定義されたアクティビティ入力オーディエンスは、AND条件を使用してエクスペリエンスオーディエンスと組み合わされます。 アクティビティに入るには、訪問者がアクティビティオーディエンスとエクスペリエンスオーディエンスのいずれかに適格である必要があります。
* レポートのセグメントとして、同じオーディエンスを追加します。 これにより、エクスペリエンス AとBの高レベルでのテスト結果を確認し、「ブラウザー言語ja_JP」のみを対象としたエクスペリエンス AとBの低レベルでのテスト結果を確認できます。 これは、[!DNL Target] ベースのレポートにのみ機能し、[!DNL Analytics] ベースのレポートには機能しません。

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-t-test-create-ab-target-experience-to-multiple-audiences.md}}
