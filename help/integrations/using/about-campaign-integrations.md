---
product: campaign
title: Campaign 統合について
description: アドビの各ソリューションが提供する様々な機能を Campaign と組み合わせることができます
feature: Overview
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: ceb584da-bc97-4b71-9499-59df5e6d10c3
TQID: 'https://experienceleague.adobe.com/PUFoWjnwax8oHM3dH-FJDH7b26p4qNBMaJfm2qWGNz0'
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
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 503b0c03759c7ca69626252699555a1c7724c324
workflow-type: tm+mt
source-wordcount: '925'
ht-degree: 58%
---
# Adobe Campaign 統合の基本を学ぶ {#about-campaign-integrations}

[!DNL Adobe CX Enterprise]は、共通のデータ プラットフォーム上に構築されたクラス最高の統合ソリューションの包括的なセットであり、強力なソリューションとアプリの共通セットを備えています。

Adobe Campaignと[!DNL CX Enterprise] ソリューション間で利用できる機能統合について詳しくは、[このページ &#x200B;](https://experienceleague.adobe.com/ja/docs/core-services/interface/administration/integrations){_blank}を参照してください。

Adobe Campaign と統合できるアドビのソリューションとアプリサービスの完全なリスト、および関連ドキュメントについては、[この節](#experience-cloud-integrations)を参照してください。

>[!NOTE]
>
>Campaign v7 から v8 への移行の一環として、Campaign Classic のドキュメントセットを効率化および再編成しました。 共通機能は、Campaign v8 ドキュメントセットでのみ使用できるようになりました。 Campaignとソリューションの接続について詳しくは、[Campaign v8 ドキュメント &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/integration){target=_blank}を参照してください。
>
>[![画像](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/integration){target="_blank"}

>[!CAUTION]
>
>これらの統合では、Adobe ID 経由でログインするために、Adobe ID 管理システム（IMS）を実装する必要があります。 詳しくは、[このページ](../../integrations/using/about-adobe-id.md)を参照してください。
>

## ソリューションのリンク {#working-with-experience-cloud-solutions}

複数のソリューションを[!DNL CX Enterprise]にリンクできます。 **組織**&#x200B;は、管理者がグループとユーザーを設定し、[!DNL CX Enterprise]のシングルサインオン （SSO）を制御できるようにする顧客エンティティです。 組織は、すべての[!DNL CX Enterprise]製品とソリューションにまたがるログイン会社のような役割を果たします。 ほとんどの場合、組織は勤務先の会社名です。 ただし、1 つの会社が多くの組織を持つことができます。

組織管理と[!DNL CX Enterprise] アカウントのリンクについて詳しくは、[Adobe Experience Cloud ヘルプポータル &#x200B;](https://experienceleague.adobe.com/ja/docs/core-services/interface/administration/organizations){_blank}を参照してください。

## ID と Cookie の管理 {#id-and-cookies}

Adobe Campaignをインストールする場合、または既存のインストールを[!DNL CX Enterprise]と統合する場合、[Adobe Experience Cloud Identity Service](https://experienceleague.adobe.com/ja/docs/id-service/using/home){_blank}が有効になります。 このサービスは、Adobe Campaign がトラッキング機能のために最初に使用した永続 Cookie を置き換えます。

Adobe Experience Cloud Identity Service （ID サービス）は、[!DNL CX Enterprise]内のすべてのソリューションの訪問者を識別する汎用的で永続的なIDを提供します。

ユニーク訪問者 ID が受信者に割り当てられ、トラッキングログが生成されます。 この ID は、**[!UICONTROL nms:trackingLogRcp]** テーブルの「**[!UICONTROL 依頼者 UUID（@sourceID）]**」フィールドに保存されます。 **そのため、訪問者 ID サービスが実装される前に存在していた受信者のトラッキングデータは、これ以降使用することはできません。**

その後、IDは、同じCNAMEを持つ他の[!DNL CX Enterprise]個のソリューションによって認識されます。 [詳細情報](https://experienceleague.adobe.com/ja/docs/id-service/using/reference/analytics-reference/cname){_blank}。

## [!DNL CX Enterprise]統合 {#experience-cloud-integrations}

次の表は、使用可能な[!DNL CX Enterprise]統合ドキュメントへのアクセスを提供します。

### v7およびv8に共通の統合 {#v8-documentation}

これらの統合は、Campaign v7およびv8に共通しています。 これらのドキュメントは、Campaign v8 ドキュメントにのみ記載されています。 オンプレミスおよびハイブリッドのデプロイメントにのみ適用される情報は、表にリンクされているページで利用できます。

<table> 
 <thead> 
  <tr> 
   <th> ソリューションとアプリ<br /> </th> 
   <th> ユースケース<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe Experience Manager</strong><br /> </td> 
   <td> Adobe Campaign データベースにマッピングされたメールコンテンツやフォームを <strong>Adobe Experience Manager</strong> で直接作成するには、この統合を設定します。<br /> <p>Adobe Campaign と Adobe Experience Manager の統合について詳しくは、<a href="https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/ac-aem" target="_blank">こちら</a>を参照してください。 <a href="other-v7-specificities.md#aem"> オンプレミスおよびハイブリッドの詳細</a>も参照してください。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Target</strong><br /> </td> 
   <td> Adobe Campaign で作成、送信されたメールが開封されたときに <strong>Adobe Target</strong> が動的に自動生成した画像を挿入するには、この統合を設定します。<br /> <p>Adobe Campaign と Adobe Target の統合について詳しくは、<a href="https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/ac-at" target="_blank">こちら</a>を参照してください。 <a href="other-v7-specificities.md#target"> オンプレミスおよびハイブリッドの詳細</a>も参照してください。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Audience Manager</strong><br /> </td> 
   <td> この統合を構成して、お使いのCX Enterprise ソリューションとアプリ間でオーディエンスを共有します。<br /> <p>Adobe Campaign と Adobe Audience Manager の統合について詳しくは、<a href="https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences" target="_blank">こちら</a>を参照してください。 <a href="other-v7-specificities.md#audience-sharing"> オンプレミスおよびハイブリッドの詳細</a>も参照してください。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Assets</strong><br /> </td> 
   <td> CX Enterprise ライブラリのアセットを、Adobe Campaignで作成されたメールやランディングページに挿入するには、この統合機能を設定します。<br /> <p>Adobe CampaignとAssetsの連携について<a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">詳細情報</a>。 <a href="other-v7-specificities.md#assets"> オンプレミスおよびハイブリッドの詳細</a>も参照してください。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>AEM Assets</strong><br /> </td> 
   <td> Adobe Campaign で作成したメールとランディングページに <strong>AEM Assets</strong> ライブラリからアセットを挿入するには、この統合を設定します。<br /> <p>Adobe Campaign と AEM Assets の統合について詳しくは、<a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">こちら</a>を参照してください。 <a href="other-v7-specificities.md#assets"> オンプレミスおよびハイブリッドの詳細</a>も参照してください。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Experience Cloud Triggers</strong><br /> </td> 
   <td> <strong>Adobe Experience Cloud Triggers</strong>と Adobe Campaign の統合を設定すると、web サイト上で Adobe Analytics によってトラッキングされている特定の動作に対する反応としてパーソナライズされたメールを送信できます。<br /> <p>Adobe Campaign と Experience Cloud Triggers の統合について詳しくは、<a href="https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/ac-triggers" target="_blank">こちら</a>を参照してください。 <a href="other-v7-specificities.md#triggers"> オンプレミスおよびハイブリッドの詳細</a>も参照してください。</p><br /> </td> 
  </tr> 
 </tbody> 
</table>

### V7統合 {#v7-documentation}

<table> 
 <thead> 
  <tr> 
   <th> ソリューションとアプリ<br /> </th> 
   <th> ユースケース<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>アドビのリアルタイムカスタマーデータプラットフォーム（RTCDP）</strong><br /> </td> 
   <td> Adobe Campaign と Adobe Real-time Customer Data Platform（RTCDP）間の統合を設定すると、セグメントデータを共有して、オーディエンスを Adobe Campaign にインポートできます。<br /> <p>Campaign とアドビのリアルタイム顧客データプラットフォーム（CDP）の統合について詳しくは、<a href="../../integrations/using/get-started-sources-destinations.md">こちら</a>を参照してください。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe ID 管理システム（IMS）- Adobe ID</strong><br /> </td> 
   <td> 他のCX Enterprise ソリューションと同じAdobe IDを使用してAdobe Campaignに接続するようにAdobe IMSを構成します。<br /> CX Enterprise統合に関連する特定の機能を使用するには、Adobe IDを使用してログインする必要があります。<br /> <p>Adobe Campaign での Adobe ID の実装について詳しくは、<a href="../../integrations/using/about-adobe-id.md">こちら</a>を参照してください。</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Analytics Connector</strong><br /> </td> 
   <td> メールキャンペーン後のユーザー行動に関するセグメントについて、Adobe Campaign と Adobe Analytics を連携させるには、この統合を設定します。 このコネクタは、Adobe Campaign から配信された メールキャンペーンの指標と属性を Adobe Analytics に送信します。<br /> <p>Campaign と Analytics のコネクタでの統合に関する<a href="../../integrations/using/gs-aa.md">詳細情報</a>。</p><br /> </td> 
  </tr> 
 </tbody> 
</table>
