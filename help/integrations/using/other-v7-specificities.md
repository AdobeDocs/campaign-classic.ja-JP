---
product: campaign
title: その他のv7統合の詳細
description: Campaign v8でも利用できる統合のCampaign v7 オンプレミスおよびハイブリッド展開にのみ適用される内容について説明します
feature: Integrations
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: 187621a5-98a5-4137-b448-3a17c1934003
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
source-git-commit: 130c4ff598cebc007b35158b6f85310c3fc54609
workflow-type: tm+mt
source-wordcount: '1011'
ht-degree: 39%
---
# その他のv7統合の詳細 {#other-v7-specificities}

Campaign v7およびv8では、次の統合が一般的です。 これらのドキュメントは、[Campaign v8 ドキュメント &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/integration){target="_blank"}に記載されています。 このページでは、オンプレミスおよびハイブリッドのデプロイメントにのみ適用される内容について説明します。

## Adobe Experience Cloudトリガー {#triggers}

この機能の使用方法について詳しくは、[Campaign v8 ドキュメント &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/ac-triggers){target="_blank"}を参照してください。

オンプレミスおよびハイブリッドのデプロイメントの詳細は次のとおりです。

* Experience Cloud トリガーを実装するには、設定ファイル **config-&lt;instance-name>.xml**&#x200B;のDeveloper コンソールプロジェクトに認証タイプを更新し、`config -reload`を実行してパイプライン化されたプロセスを再起動します。

  ```
  <pipelined ... authType="imsJwtToken"  ... />
  ```

* パイプラインオプションを設定したら、変更を有効にするためにパイプライン化されたプロセスを再起動します。

  ```
  nlserver restart pipelined@instance
  ```

* パイプライン化されたプロセスが「マスク pipelined@instanceに対応するタスクがありません」というエラーで失敗した場合、ご使用のAdobe Campaignではパイプラインがサポートされていません。 パイプライン化された要素が設定ファイルに存在するかどうかを確認します。 そうでない場合は、Campaign 20.3/Gold Standard 11以降にアップグレードします。
* パイプライン化されたプロセスが「サブジェクトは有効な組織またはクライアントである必要があります」というエラーで失敗した場合は、組織ID （ImsOrgId）が&#x200B;**serverConf.xml** ファイルで設定されていることを確認してください。 また、インスタンス設定ファイルの空の組織IDがデフォルトの組織IDを上書きするかどうかを確認します。 該当する場合は、削除します。

## Adobe Experience Manager {#aem}

この機能の使用方法について詳しくは、[Campaign v8 ドキュメント &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/ac-aem){target="_blank"}を参照してください。

オンプレミスおよびハイブリッドのデプロイメントの詳細は次のとおりです。

AEM専用のセキュリティゾーンを作成することを強くお勧めします。 詳しくは、[&#x200B; インストールガイド &#x200B;](../../installation/using/security-zones.md)を参照してください。 Adobe Experience Managerがログインとパスワードを使用してAdobe Campaignに接続できるようにするには、**serverConf.xml**&#x200B;設定ファイルを開き、選択したセキュリティゾーンの&#x200B;**allowUserPassword**&#x200B;属性にアクセスし、**true**&#x200B;に設定します。

## Assets {#assets}

この機能の使用方法について詳しくは、[Campaign v8 ドキュメント &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"}を参照してください。

オンプレミスおよびハイブリッドのデプロイメントの詳細は次のとおりです。

Adobe Campaign オンプレミス環境のコンテキストでは、AEM Assetsもオンプレミスでない限り、Assetsとの統合は使用できません。

Adobe Experience Cloud から共有されるアセットは、メールやランディングページで次のように使用できます。

1. 新しいメールまたは新しいランディングページを作成します。

   Adobe Experience Manager アセットライブラリのアセットを使用する場合は、[統合の設定](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/configuring-access-to-assets#integrating-with-aem-assets){target="_blank"}時に作成された配信テンプレートを使用します（Campaign v8 ドキュメント）。

   この特定のテンプレートがない場合、配信の&#x200B;**プロパティ**&#x200B;で、「**[!UICONTROL コンテンツ編集モード]**」（「**[!UICONTROL 詳細]**」タブ）が「**DCE**」に設定され、AEM Assets リソースライブラリへのアクセスに使用する AEM 外部アカウントが入力されていることを確認してください。

1. 編集ウィンドウで、「画像を追加」オプションを選択します。

   * [標準編集モード](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/defining-the-email-content.html?lang=ja#adding-images){target="_blank"}を使用している場合、**[!UICONTROL 画像]**／**[!UICONTROL 共有アセットを選択]**&#x200B;を選択します。

     ![](assets/dam_insert_image_standard.png)

   * [詳細編集モード &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/content/editing-html-content/about-campaign-html-editor){target="_blank"} （Campaign v8 ドキュメント） （DCE）を使用している場合は、画像ブロックに移動し、コンテキストメニューから「**[!UICONTROL 共有アセットを選択]**」を選択します。

     ![](assets/dam_insert_image_dce.png)

     >[!NOTE]
     >
     >DCE を使用している場合、[web にアクセス](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/new/campaign-ui#ui-access){target="_blank"}（Campaign v8 ドキュメント）している Adobe Campaign から共有画像を挿入することはできません。

1. 表示される選択ウィンドウで画像を選択し、確定します。

   Adobe Campaign インスタンスの設定により、Adobe Experience Cloud ライブラリまたは AEM Assets ライブラリからの画像を使用できます。 「[Assetsへのアクセスの設定](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"} （Campaign v8 ドキュメント）」の節を参照してください。

   ![](assets/dam_shared_image_selection.png)

>[!NOTE]
>
>Adobe Target との統合を使用している場合、共有画像をデフォルト画像として使用できます。 [このページ &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/ac-at){target="_blank"} （Campaign v8 ドキュメント）を参照してください。

## Adobe Target {#target}

この機能の使用方法について詳しくは、[Campaign v8 ドキュメント &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/connect/ac-at){target="_blank"}を参照してください。

オンプレミスおよびハイブリッドのデプロイメントの詳細は次のとおりです。

ホスト型またはハイブリッド型のお客様は、Adobe担当者に連絡して、Adobe Targetとの統合を設定してください。 以下の手順は、オンプレミスのお客様にのみ適用されます。

この統合には以下が必要です。

* [!DNL Adobe CX Enterprise]およびAdobe Targetの組織
* Adobe Campaign との接続を確立するために指定された Adobe Target ローボックス

Adobe Campaign でこの統合を設定するには、次の手順に従います。

1. **[!UICONTROL Adobe Experience Cloud との統合]**&#x200B;ビルトインのパッケージをインストールします。 [詳細情報](../../platform/using/working-with-data-packages.md#installing-a-standard-package)

   このパッケージを使用すると、Digital Asset Manager を介して共有アセットにアクセスできます。

1. Adobe Experience Cloud を介して共有された画像をメールで使用するには、IMS（Adobe ID 接続サービス）を介して接続を有効にします。 [詳細情報](../../integrations/using/about-adobe-id.md)
1. **[!UICONTROL 管理／プラットフォーム／オプション]**&#x200B;を参照して、 Adobe Target のサーバーおよび組織（テナント）オプションを設定します。

   ![](assets/tar_options.png)

   * **[!UICONTROL TNT_EdgeServer]**：統合に使用されるAdobe Target サーバー。 このオプションは、デフォルトで選択されています。 この値は Adobe Target の&#x200B;**[!UICONTROL ドメインサーバー]**&#x200B;に対応し、値 **/m2** が続きます。 例：**tt.omtrdc.net/m2**。
   * **[!UICONTROL TNT_TenantName]**: Adobe Target組織名。 この値は Adobe Target の&#x200B;**[!UICONTROL クライアント]**&#x200B;名に対応します。

>[!CAUTION]
>
>ハイブリッドアーキテクチャとホストアーキテクチャの場合、これらのオプションは、[ミッドソーシングサーバー](../../installation/using/mid-sourcing-server.md)と[実行インスタンス](../../message-center/using/configuring-instances.md#execution-instance)を含むすべてのサーバーで設定する必要があります。

## オーディエンスの共有 {#audience-sharing}

この機能の使用方法について詳しくは、[Campaign v8 ドキュメント &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences){target="_blank"}を参照してください。

オンプレミスおよびハイブリッドのデプロイメントの詳細は次のとおりです。

オーディエンス共有の統合用にAdobeにリクエストを送信する前に、Adobe Identity Management System （IMS）がシステムで有効になっていることを確認します。 [詳細情報](../../integrations/using/about-adobe-id.md)。
