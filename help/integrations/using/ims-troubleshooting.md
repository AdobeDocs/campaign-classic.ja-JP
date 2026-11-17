---
product: campaign
title: IMS のトラブルシューティング
description: IMS のトラブルシューティング
feature: Configuration
badge-v7-prem: label="On-premise/hybrid only" type="Caution" url="https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/architecture-and-hosting-models/hosting-models-lp/hosting-models.html?lang=ja" tooltip="Applies to on-premise and hybrid deployments only"
audience: integrations
content-type: reference
topic-tags: connecting-via-an-adobe-id
exl-id: 1ce89c3a-1fe6-4ed6-9547-2eb9713a0ec3
TQID: 'https://experienceleague.adobe.com/cUoMAlp8ExhammApiilFqRyrOkyyqxk1om0AifZVxb0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 368b67eeb68b0944be5db674fd6a18914dea86ad
workflow-type: tm+mt
source-wordcount: '500'
ht-degree: 86%
---
# IMS のトラブルシューティング{#ims-troubleshooting}


以下で紹介するトラブルシューティングのヒントは、**オンプレミス版**&#x200B;および&#x200B;**ハイブリッド版**&#x200B;のお客様が IMS 統合を使用する際によく発生する問題を解決するのに役立ちます。 **ホスト版**&#x200B;のお客様は、アドビにお問い合わせください。

>[!NOTE]
>
>Campaign v7 から v8 への移行の一環として、Campaign Classic のドキュメントセットを効率化および再編成しました。 共通機能は、Campaign v8 ドキュメントセットでのみ使用できるようになりました。 Adobe IDでのログインとログインに関する問題のトラブルシューティングについて詳しくは、[Campaign v8 ドキュメント &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/new/connect){target=_blank}を参照してください。
>
>[![画像](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/new/connect){target="_blank"}

**外部アカウント**

以下の情報で、外部アカウントを **1 つ**&#x200B;のみ設定します。

* **内部名**：Adobe_Marketing_Cloud
* **タイプ**：Adobe Experience Cloud

同じ設定値を持つ重複した外部アカウントはすべて削除します。

**製品コンテキスト**

外部アカウントに「**製品コンテキスト**」フィールドがある場合、その値が **dma_campaign_classic** に設定されていることを確認します。

Campaignと[!DNL Adobe CX Enterprise]の製品コンテキストが同じであることを確認してください。

例えば、**製品コンテキスト**&#x200B;が表示されない場合、Campaignと[!DNL CX Enterprise]の両方で、デフォルトの製品コンテキストは&#x200B;**dma_campaign**&#x200B;である必要があります。 **製品コンテキスト** フィールドが表示される場合、デフォルトの製品コンテキストは、Campaignと[!DNL CX Enterprise]の両方で&#x200B;**dma_campaign_classic**&#x200B;である必要があります。

**[!UICONTROL IMS サーバー URL]**

Campaign の **Adobe Marketing Cloud** 外部アカウントで、**[!UICONTROL IMS サーバー URL]** が `adobeid-na1.services.adobe.com` または `ims-na1.adobelogin.com` であることを確認します。 また、ステージングと本番用のインスタンスがいずれも、同じ IMS 本番エンドポイントを指していることを確認します。

**関連付けマスク**

* ログインを試みているユーザーが、Enterprise Dashboard でオペレーターグループの一員であることを確認します。
* **[!UICONTROL 関連付けマスク]**&#x200B;が、Enterprise Dashboard でユーザーのオペレーターグループ名の接頭辞であることを確認します。
* スペースが含まれておらず、スペルの誤りがないことを確認します。
* Campaign のオペレーターグループ名が変更されておらず、以下の構文に従っていることを確認します

```
<Association Mask> + <Operator Group Name in Campaign> = Complete name of the operator group in Enterprise Dashboard
```

**スコープ**

Campaign 外部アカウントで定義されるスコープは、IMS によりプロビジョニングされているスコープのサブセットでなければなりません。

**コールバック URL**

**コールバック URL** は「https://」から始まり、許可リストに追加される必要があります。 **コールバック URL** が対応するインスタンスにリンクされていることを確認します。 例えば、本番用インスタンスは本番用 URL にリダイレクトする必要があります。

**クライアント ID と秘密鍵**

クライアント ID は、Campaign 外部アカウントと IMS によりプロビジョニングされた設定との間で一致します。

入力されたクライアント秘密鍵が正しいことを確認します。

**サーバーの再起動**

Campaign 外部アカウントで上記のいずれかの設定を変更した場合は、サーバーを再起動します。

**よく発生するエラーと実行可能な解決策**

* ユーザーが adobe.com のページにリダイレクトされる。

  **[!UICONTROL コールバック URL]** に関する問題が起きています。 上記の手順を参考に、**[!UICONTROL コールバック URL]** の設定を確認してください。

* 「ログインには、式に一致する権限がありません」というメッセージが表示される。

  上記の手順を参考に、**[!UICONTROL 関連付けマスク]**&#x200B;とオペレーターグループの設定を確認してください。

* ユーザーが Adobe ID ログインページにアクセスできない。

  上記の手順を参考に、スコープの設定を確認してください。
