---
product: campaign
title: SMS メッセージについて
description: Campaign Classic v7のSMS メッセージについて説明し、Campaign v7およびv8に共通のページを見つける
feature: SMS
role: User
exl-id: 17c41870-f88a-45a8-8384-fe7c1caab5fa
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 42177a5a7f07ed7b20667a89fddaa734ffb150ac
workflow-type: tm+mt
source-wordcount: '505'
ht-degree: 18%
---
# SMS メッセージについて{#about-sms-channel}

Adobe Campaignなら、SMS配信を作成し、パーソナライズされたテキストメッセージをオーディエンスに送信できます。

>[!NOTE]
>
>Campaign v7 から v8 への移行の一環として、Campaign Classic のドキュメントセットを効率化および再編成しました。 共通機能は、Campaign v8 ドキュメントセットでのみ使用できるようになりました。

>[!BEGINTABS]

>[!TAB SMS チャネルドキュメント]

SMS チャネルについて詳しくは、[Campaign v8 ドキュメント &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/send/sms/sms){target=_blank}を参照してください。


[![画像](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/send/sms/sms){target="_blank"}


>[!TAB SMS 配信作成]

SMS配信&#x200B;**を作成して送信するための主な手順については、Campaign v8 ドキュメント**&#x200B;を参照してください。

* [SMS配信の作成](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/create-sms){target="_blank"}: SMS配信の作成方法を説明します。
* [&#x200B; コンテンツを定義](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms-content){target="_blank"}: SMS配信のコンテンツを定義およびパーソナライズする方法を説明します。
* [Select the audience](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms-audience){target="_blank"}: SMS配信のオーディエンスを設定する方法を説明します。
* [SMS プルーフを送信](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms-proofs){target="_blank"}: SMS配信のプルーフを送信する方法を説明します。
* [&#x200B; オーディエンスに送信](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms-send){target="_blank"}: オーディエンスにSMS配信を送信する方法を説明します。


>[!TAB SMS チャネル設定]

Campaign v8 ドキュメント **でSMS チャネル**&#x200B;を設定する方法については、次のページを参照してください。

* [SMS配信設定](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/send/sms/config-sms/sms-delivery-settings){target="_blank"}: SMS配信の設定方法について説明します。
* [SMPP外部アカウント設定](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/send/sms/config-sms/smpp-external-account){target="_blank"}: SMPP外部アカウントの設定方法を説明します。
* [SMPP接続の検証](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/smpp-connection){target="_blank"}: SMPP接続の検証方法について説明します。
* [&#x200B; ミッドソーシングインフラストラクチャ &#x200B;](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/sms-mid-sourcing){target="_blank"}: ミッドソーシングインフラストラクチャでSMS配信を設定する方法について説明します。
* [SMPP コネクタの説明](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/smpp-connector-delivery){target="_blank"}：配信でのSMPP コネクタの設定について説明します。


>[!ENDTABS]

## Campaign Classic固有の設定 {#v7-specificities}

次のページでは、Campaign Classic v7に固有のSMS チャネル設定と操作について説明します。

* [&#x200B; スタンドアロン インスタンスでSMSを設定](sms-set-up.md): SMPP外部アカウントを作成し、文字変換、テキストエンコーディング、自動返信を設定します。
* [&#x200B; ミッドソーシングインフラストラクチャでのSMSの設定](sms-set-up-mid.md): ミッドソーシングサーバーとマーケティングサーバーでSMS オペレーターと外部アカウントを作成します。
* [SMS コネクタのプロトコルと設定](sms-protocol.md): SMPP プロトコル、PDUおよびコネクタ設定。
* [追加の設定](sms-send.md)：高度な送信パラメーター、受信メッセージ、inSMS スキーマ、自動応答。
* [SMS トラブルシューティング &#x200B;](troubleshooting-sms.md)：外部アカウント、プロバイダー、メッセージ送信に関する最も一般的な問題を診断します。
