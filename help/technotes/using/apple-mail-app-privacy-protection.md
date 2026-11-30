---
product: campaign
title: Apple のメールアプリにおけるメールプライバシー保護
feature: Technote, Privacy, Privacy Tools
description: Apple のメールプライバシー保護機能がキャンペーンに与える影響を学ぶ
exl-id: e044b35a-b49f-408a-900d-2afe8ff10212
TQID: 'https://experienceleague.adobe.com/i3aMiL43o3Sj7aR1u2KJmlMVe3UiS6j-tLc5augCryk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: ab81f6c3-9317-564f-af92-6670a8784294
    internal-label: Technote
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: ac9c0a9c-8a76-4419-bd64-9c34c5782666
    internal-label: Privacy
  - id: ac72e249-ebbf-4bb6-96c9-596af925419a
    internal-label: Privacy tools
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: c91e1492fa82d528f1f69892a1714787bb592e19
workflow-type: tm+mt
source-wordcount: '2232'
ht-degree: 97%
---
# Apple のメールアプリにおけるメールプライバシー保護

## 変更点

2021年、Apple は、ネイティブのメールアプリに新しいプライバシー保護機能を導入しました。 このアプリには、Apple のメールプライバシー保護機能が含まれるようになりました。 基本的に、送信者は、Apple のメールプライバシー保護機能を有効にすることを選択した受信者に関する情報を、トラッキングピクセルを使用して収集できなくなります。

## キャンペーンに与える影響

Adobe Campaign には、トラッキングピクセルを使用してメールの開封数を追跡する機能が用意されています。 この機能は、ターゲティングやキャンペーンだけでなく、指標にも使用できます。 例えば、メールの開封率を使用して、キャンペーンの有効性とユーザーエンゲージメントを測定できます。 つまり、キャンペーンでは、セグメント化、ターゲティングおよび指標が影響を受ける可能性があります。

## 実行すべきアクション

Apple の新機能は、メールプライバシー保護の観点から、業界に今後登場するものの形です。 アドビの推奨事項に従うことを強くお勧めします。

### キャンペーントリガーへの影響を評価

これらの変更が現在のキャンペーントリガーにどのような影響を与えるかを評価します。 メールの開封数がセグメント化、ターゲティング、またはリターゲティングの条件として使用されるワークフローを識別します。 [ヒントとテクニック](#find-email-open-tracking)を参照してください。

### データを保持

データを保持し、デバイスに関する現在の知識を統合します。 ユーザーエージェントに基づいて主要業績評価指標（KPI）を設定できます。 例えば、iOS と Apple のメールアプリを使用するユーザーのプロファイルに基づいて KPI を作成できます。 [ヒントとテクニック](#preserve-tracking-data)を参照してください。

### 保持期間を超えたトラッキングログをアーカイブ

Adobe Campaign の保持期間を超えたトラッキングログをアーカイブします。

1. キャンペーンインスタンスの保持期間を確認します。
1. アクティブなターゲットマッピングを再確認します。 標準のプロファイルテーブル（`nmsRecipient`）に加えてカスタムプロファイルテーブルを使用するかどうかを決定します。
1. Adobe Campaign からトラッキングログをエクスポートします。 ユーザーエージェントとオペレーティングシステムに関するデータを含むログを含めます。

### 開封率の現在の傾向を評価

iOS デバイスで Apple のメールアプリを使用しているオーディエンスの割合を特定します。
この評価を使用すると、潜在的な異常なギャップとその原因を識別できます。 ギャップの原因がキャンペーンのパフォーマンスの問題によるものか、Apple のプライバシー保護機能によるものなのかを判断できます。 [ヒントとテクニック](#measure-ios-footprint)を参照してください。

### キャンペーン戦略とパフォーマンス指標を再評価

何よりも、キャンペーン戦略とキャンペーンのパフォーマンス指標を積極的に再評価することを強くお勧めします。 クリックスルー、製品ビュー、購入数など、より信頼性の高い指標に再び焦点を当てることができます。

現在利用可能なデータを調べて、開封率と他の指標との相関関係を評価することをお勧めします。 これらの指標が一貫して相関している場合は、十分なレベルの信頼性でトリガーを向上させることができます。

## ヒントとテクニック

### iOS 全体のフットプリントを測定 {#measure-ios-footprint}

Adobe Campaign データからインサイトを収集するには、標準レポートを使用できます。

* **[!UICONTROL オペレーティングシステム]**&#x200B;レポート

  オペレーティングシステム別およびバージョン別の訪問者の割合を識別するには、このレポートを使用します。 [詳細情報](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports#operating-systems){target="_blank"}（Campaign v8 ドキュメント）。

  訪問者の合計数に関するオペレーティングシステム別の訪問者の分類を表示できます。

  ![](../../reporting/using/assets/s_ncs_user_os_report.png)

  オペレーティングシステム別に、オペレーティングシステムのバージョン別の訪問者の分類を表示できます。

  ![](../../reporting/using/assets/s_ncs_user_os_report2.png)

* **[!UICONTROL 開封数の分類]**&#x200B;レポート

  オペレーティングシステム別のメールの開封数の割合を識別するには、このレポートを使用します。 [詳細情報](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports#breakdown-of-opens){target="_blank"}（Campaign v8 ドキュメント）。

  ![](../../reporting/using/assets/dlv_useragent_report.png)

### メールの開封トラッキングの使用方法を決定 {#find-email-open-tracking}

メールの開封数がセグメント化、ターゲティング、リターゲティングの条件として使用されるワークフローを識別できます。

これを行うには、追跡されるリンク URL（**[!UICONTROL url/@type]**）の「**[!UICONTROL type]**」属性を使用します。 メールの開封数の場合、この属性は&#x200B;**[!UICONTROL 開封]**&#x200B;に設定されます。 この属性は、クエリエディター、ワークフローの&#x200B;**[!UICONTROL クエリ]**&#x200B;アクティビティおよび定義済みフィルターから利用できます。 この属性は、マーケティングキャンペーンのターゲティング条件として使用できます。

![](assets/identify-email-open-tracking-1.png)

この例では、マーケターは、過去 7 日以内に特定の配信メールを開き、過去 1 か月間購入した受信者に報酬オファーを送信したいと考えています。 ワークフロークエリでは、メールの開封数を様々な方法で使用できます。

* メールの開封数は、クエリのターゲティング条件として使用できます。

  フィルタリング条件として、特定の配信のトラッキングログの URL タイプを&#x200B;**[!UICONTROL 開封]**&#x200B;に設定する必要があることを指定できます。

  ![](assets/identify-email-open-tracking-2.png)

* 定義済みフィルターを使用できます。 詳しくは、[Campaign v8 ドキュメント](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/designing-queries/create-a-filter.html?lang=ja){target="_blank"}を参照してください。

  ![](assets/identify-email-open-tracking-3.png)

  この定義済みフィルターは、ワークフローのクエリアクティビティで使用できます。

  ![](assets/identify-email-open-tracking-4.png)

  >[!NOTE]
  >
  >ワークフローから、定義済みフィルターのターゲティング条件を表示できません。

メールの開封数がターゲティング条件として使用されるワークフローのリストを取得するには、`xtk:workflow` スキーマにクエリを実行する必要があります。 ワークフローのコンテンツは、XML 形式で「**[!UICONTROL XML メモ（データ）]**」フィールドに保存されます。

![](assets/identify-email-open-tracking-5.png)

ワークフローに次のコンテンツを含める必要があることを指定できます。

`expr="[url/@type] = 2"`

このターゲティング条件は、追跡される URL のタイプを&#x200B;**[!UICONTROL 開封]**&#x200B;に設定する必要があることを意味します。

![](assets/identify-email-open-tracking-6.png)

#### 実装の例とサンプルパッケージ

この実装の例を使用すると、メールの開封数がターゲティング条件として使用されるワークフローを識別し、選択したキャンペーンオペレーターに通知を送信できます。 この実装は、次の目的で使用できます。

* ターゲティングワークフローで、メールの開封数から別の KPI に切り替えた場合の潜在的な影響を測定できます。 メールの開封数を使用しない場合は、それ以上のアクションは必要ありません。
* 実装を再評価する際は、この例を使用して、ワークフローのスキップを回避できます。

この例では、単一のテクニカルワークフローでのカスタム実装を示します。

![](assets/identify-email-open-wkf-1.png)

>[!IMPORTANT]
>
>パッケージは例としてのみ提供され、アドビでは製品機能としてサポートしていません。
>
>場合によっては、サンプルコードをキャンペーンの実装に合わせて調整する必要があります。
>
>このサンプルパッケージのインストールと使用は、エンドユーザーのみが担当します。
>
>本番環境以外で、このパッケージをテストし、検証することを強くお勧めします。

[サンプルパッケージ](assets/PKG_Search_workflows_using_Opens_in_queries_V1.xml)をダウンロードしてインストールします。 [詳細情報](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/packages#import-packages){target="_blank"} （Campaign v8 ドキュメント）。

パッケージをインストールすると、インスタンスに標準テクニカルワークフローを含むフォルダーからワークフローにアクセスできます。

`/Administration/Production/Technical workflows/nmsTechnicalWorkflow`

ユーザーインターフェイスから、**[!UICONTROL 管理]**／**[!UICONTROL 実稼動]**／**[!UICONTROL テクニカルワークフロー]**&#x200B;を選択します。

![](assets/identify-email-open-tracking-8.png)

ワークフローは、次の主な手順で構成されます。

1. メールの開封数がターゲティング条件として使用されるワークフローをリストします。
1. メールの開封数がターゲティング条件として使用される定義済みフィルターをリストします。
1. これらの定義済みフィルターが使用されるワークフローをリストします。
1. ワークフローの 2 つのリストを 1 つのリストに結合します。
1. 指定したオペレーターにメール通知を送信します。

ワークフローは、次の詳細な手順で構成されます。

1. 最初のアクティビティは、`xtk:workflow` スキーマのクエリアクティビティです。 このアクティビティは、該当するインスタンスで、メールの開封数をターゲティング条件として含む明示的なワークフロークエリを検索するために使用されます。

   ![](assets/identify-email-open-tracking-9.png)

   ![](assets/identify-email-open-tracking-10.png)

   ![](assets/identify-email-open-tracking-11.png)

   結果として、ワークフローのリストが返されます。

   ![](assets/identify-email-open-tracking-12.png)

   この情報は再利用されるので、作業用テーブルの名前はグローバルワークフローインスタンス変数に保存されます。

   ![](assets/identify-email-open-tracking-13.png)

1. 2 番目のクエリは、メールの開封数を含む定義済みフィルターを検索するために使用されます。

   ![](assets/identify-email-open-tracking-14.png)

   ![](assets/identify-email-open-tracking-15.png)

   ![](assets/identify-email-open-tracking-16.png)

   結果として、定義済みフィルターのリストが返されます。

   ![](assets/identify-email-open-tracking-17.png)

1. この定義済みフィルターのリストは、これらのフィルターが使用されるワークフローの検索に使用されます。
1. 両方のワークフローリストが 1 つのリストに結合されます。

   この目的のために、JavaScript コードを使用します。

   ![](assets/identify-email-open-tracking-18.png)

   ```javascript
   const queryPredFilter = xtk.queryDef.create(
     <queryDef schema={vars.targetSchema} operation="select">
        <select>
          <node alias="@id" expr="@id" />
          <node alias="@name" expr="@name"  />
        </select>
        <where/>
     </queryDef>
       ).ExecuteQuery()
   
   var qDef =
     <queryDef schema="xtk:workflow" operation="select">
       <select>
         <node expr="@id"/>
         <node expr="@internalName"/>
         <node expr="@label"/>
       </select>
       <where>
         <condition boolOperator="OR" expr={"data like '%expr=[url/@type] = 2%'" }/>
       </where>
     </queryDef>
   
   for each (var filter in queryPredFilter) {       
   
      //logInfo (filter.@name);
      var condition;
      condition =<condition boolOperator="OR" expr={"data like '%" + filter.@name + "%'" }/>
      qDef.where.appendChild(condition);   
   
   }
   
   var queryWorkflowList = xtk.queryDef.create(qDef);
   var workflowList = queryWorkflowList.ExecuteQuery();
   
   var sWorkflowList = "";
   var iCount = 0
   for each (var workflow in workflowList) {       
   
      //logInfo ("Workflow ID: " + workflow.@id + " in " + instance.vars.mainTargetSchema);
   
      iWorkflowId = workflow.@id;
      iWorkflowName = workflow.@internaName;
      iWorkflowLabel = workflow.@label;
   
       xtk.session.Write(
             <{instance.vars.mainTargetSchema.split(':')[1]}
               _operation="insertOrUpdate"       
               _key="@id"
               xtkschema={instance.vars.mainTargetSchema}
               id={iWorkflowId}
               internaName={iWorkflowName}
               label={iWorkflowLabel}
             />
       )
   }
   ```

1. 重複したワークフローは、結合リストから削除されます。

   ![](assets/identify-email-open-tracking-19.png)

1. リストが空でないことを確認するテストが実行されます。

   ![](assets/identify-email-open-tracking-20.png)

   リストが空でない場合は、メール通知用の HTML テーブルに挿入されます。

   ![](assets/identify-email-open-tracking-21.png)

   ```js
   const queryWorkflow = xtk.queryDef.create(
       <queryDef schema={vars.targetSchema} operation="select">
           <select>
               <node alias="@id" expr="@id" />
               <node alias="@internalName" expr="@internalName"  />
               <node alias="@label" expr="@label"  />
           </select>
           <where/>
       </queryDef>
   ).ExecuteQuery()
   
   var sWorkflowList = '<table border="0" >';
   
   sWorkflowList = sWorkflowList + "<tr><th>Worklow Id</th><th>Name</th><th>Label</th></tr>";
   
   for each (var workflow in queryWorkflow) {       
   
      sWorkflowList = sWorkflowList + "<tr>" +
                       "<td>" + workflow.@id + "</td>" +
                       "<td>" + workflow.@internalName + "</td>" +
                       "<td>" + workflow.@label + "</td>" +
                       "</tr>";
   
   }
   
   sWorkflowList = sWorkflowList + "</table>";
   
   instance.vars.workflowList = sWorkflowList;
   ```

1. HTML テーブルが通知テンプレートに追加されます。

   ```js
   <%= instance.vars.workflowLIst%>
   ```

   ![](assets/identify-email-open-tracking-22.png)

   メール通知には、クエリのターゲティング条件としてメールの開封数を含むワークフローのリストが含まれます。

   ![](assets/identify-email-open-tracking-23.png)

### 現在のトラッキングデータを保持 {#preserve-tracking-data}

#### 影響を受けるデータ

プロファイルデータは、メールの開封数やクリックスルーなどのアクションからのトラッキングデータでエンリッチメントされます。 また、トラッキングでは、この情報が利用可能な場合は、ユーザーエージェントを通じて、ユーザーのデバイスに関する主な情報も提供します。

簡単に言うと、Adobe Campaign のトラッキングデータから次の情報が得られます。

* 特定のメールメッセージを通じて開封またはクリックスルーしたユーザーに関連付けられたプロファイル
* 開封日
* 使用したデバイス（例：iPhone または Mac）
* オペレーティングシステムとバージョン（例：iOS 15、macOS 12、Windows 10）
* アプリケーション（メールアプリケーションや web ブラウザーなど）とバージョン（Outlook 2019 など）

#### トラッキングデータを保持する必要がある理由

次のような複数の理由により、このデータを保持することを強くお勧めします。

* このデータは、Adobe Campaign によって期間限定で保持されます。 保持期間は、インスタンスの設定に応じて異なります。

  インスタンスの設定を確認します。 [詳細情報](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/privacy/security#consent){target="_blank"}。

* Apple の最近の変更以外にも、トラッキングデータを使用して計り知れない価値を追加し、オーディエンスのエンゲージメントを推進できます。
* Apple では、ネイティブのメールアプリとメールプライバシー保護機能にさらなる変更を行う可能性があります。

これらすべての理由から、このデータをできるだけ早くエクスポートすることを強くお勧めします。 そうしないと、オーディエンスの一部でトラッキングデータが悪影響を受ける可能性があります。

#### トラッキングデータを保持する方法

トラッキングデータを保存するには、Adobe Campaign から情報システムにエクスポートする必要があります。 [詳細情報](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import){target="_blank"}（Campaign v8 ドキュメント）。

>[!IMPORTANT]
>
>次の例は、デフォルトのプロファイルスキーマである、標準の `nms:Recipient` スキーマに焦点を当てています。 カスタムプロファイルに添付された追加のカスタムターゲットマッピングを使用する場合は、このエクスポート戦略をすべてのカスタムログテーブルに拡張することをお勧めします。 [詳細情報](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/target-mapping){target="_blank"}（Campaign v8 ドキュメント）。

##### 原則

デフォルトでは、`nms:Recipient` スキーマは、エクスポートが必要な 3 つのスキーマにリンクされます。

| スキーマ | コンテンツ |
| --- | --- |
| nms:trackingLogRcp | トラッキングデータ、つまりユーザー、時間、関連するメッセージ |
| nms:trackingUrl | メールの開封やクリックスルーなどの特性を含む、リンクに関する詳細 |
| nms:userAgent | デバイスに関する情報 |

テーブルは、データモデル内でリンクされます。

![](assets/data-schema-for-tracking-data.png)

これらの関係を使用して、1 つのエクスポートクエリを作成します。

![](assets/export-tracking-data-1.png)

リンクされたスキーマの有用な情報を使用して、このデータのエンリッチメントを行うことができます。

| スキーマ | コンテンツ |
| --- | --- |
| nms:Recipient | プロファイルに関連する詳細 |
| nms:Delivery | ユーザーが応答したメッセージに関する情報 |

結果は、Adobe Campaign でサポートされている外部ストレージソリューションにエクスポートできます。

* SFTP
* S3
* Azure Blob

##### 実装

この例では、Adobe Campaign からトラッキングデータをエクスポートする方法を示します。

1. クエリで始まるワークフローを作成します。

   最初のクエリは、過去 3 か月間のトラッキングログを取得するために使用されます。
   増分クエリを使用すると、まだエクスポートしていないレコードのみを抽出できます。

   **[!UICONTROL 追加データ]**&#x200B;ノードから必要な情報をすべて追加します。

   ![](assets/export-tracking-data-2.png)

1. **[!UICONTROL データ抽出（ファイル）]**&#x200B;アクティビティを追加します。 クエリからのすべてのデータを抽出ファイル形式にマッピングします。

   ![](assets/export-tracking-data-3.png)

   ファイル形式（TXT、CSV など）を選択します。

   ![](assets/export-tracking-data-4.png)

1. サポートされるストレージソリューションにファイルをアップロードするため、3 番目と最後のアクティビティを追加します。

![](assets/export-tracking-data-5.png)

##### 高度な実装：iOS デバイス別の分類

ワークフローを使用して、受信者が Apple のメールアプリを使用しているかどうかを判断できます。 トラッキングログは、デバイス別に分割できます。 例えば、クエリフィルターを使用して、iOS デバイス別にレコードを分類できます。

| アプリケーション | オペレーティングシステムまたはデバイス  | クエリフィルター |
| --- | --- | --- |
| Apple メール | iOS 15 | `operating System (Browser) contains 'iOS 15' and browser (Browser) contains 'ApplewebKit'` |
| Apple メール | iOS 14 または iOS 13 | `browser contains 'AppleWebKit' and operating System of browser contains 'iOS 14' or operating System of browser contains 'iOS 13'` |
| Apple メール | iOS モバイルデバイス：iPad、iPod、iPhone | `device (Browser) contains iPhone or device (Browser) equal to iPod or device (Browser) equal to iPad and browser (Browser) equal to 'AppleWebKit'` |
| Apple メール | iPhone、iPad または iPod | `browser (Browser) equal to 'AppleWebKit' and device (Browser) equal to iPhone or device (Browser) equal to iPod or device (Browser) equal to iPad` |
| Apple メール | Mac | `browser (Browser) equal to 'AppleWebKit' and operating System (Browser) contains 'Mac'` |
| Safari | macOS | `browser (Browser) equal to 'Safari' and device (Browser) equal to PC and operating System (Browser) contains 'Mac'` |
| Safari | モバイルデバイス | `browser (Browser) equal to 'Safari' and device (Browser) equal to iPad or device (Browser) equal to iPod or device (Browser) equal to iPhone` |

![](assets/export-tracking-data-6.png)

これらのルールは、様々な目的で使用できます。

* 外部ストレージソリューションにデータをエクスポートしてアーカイブ
* プロファイルに添付する KPI を計算
* 抑制リストを作成
* レポート

これらの例は、ワークフローを使用して iOS デバイス別にレコードを分類する方法を示します。

* 最初のワークフロー例は、次のアクティビティで構成されます。

  1. 最初の&#x200B;**[!UICONTROL クエリ]**&#x200B;アクティビティは、過去 3 か月間のすべてのメールの開封数を選択するために使用されます。
  1. **[!UICONTROL 分割]**&#x200B;アクティビティは、メールアプリケーション、ブラウザー、オペレーティングシステム、デバイス別に選択内容を分割するために使用されます。

  1. **[!UICONTROL 分割]**&#x200B;アクティビティの後には毎回、**[!UICONTROL 重複排除 - 重複]**&#x200B;アクティビティが続きます。 **[!UICONTROL 重複排除 - 重複]**&#x200B;アクティビティは、重複したメールアドレスを削除するために使用されます。

     **[!UICONTROL 重複排除 - 重複]**&#x200B;アクティビティは、様々なデバイスを使用する受信者に関する情報の損失を回避するために、**[!UICONTROL 分割]**&#x200B;アクティビティの後に配置されます。

  1. **[!UICONTROL 重複排除 - 重複]**&#x200B;アクティビティの後には毎回、**[!UICONTROL 終了]**&#x200B;アクティビティが続きます。

  このタイプのワークフローは、ターゲティング用に標準の受信者テーブルにのみ受信者を保存する場合に役立ちます。

  ![](assets/export-tracking-data-wkf-1.png)

* 2 番目のワークフロー例は、次のアクティビティで構成されます。

  1. 最初の&#x200B;**[!UICONTROL クエリ]**&#x200B;アクティビティは、過去 3 か月間のすべてのメールの開封数を選択するために使用されます。
  1. **[!UICONTROL 重複排除 - 重複]**&#x200B;アクティビティは、重複したメールアドレスを削除するために使用されます。
  1. **[!UICONTROL 分岐]**&#x200B;アクティビティは、次の場合に使用されます。

     * 1 つのトランジションでは、**[!UICONTROL ディメンションを変更]**&#x200B;アクティビティを使用して、トラッキングログが参照する受信者を検索します。
     * もう 1 つのトランジションでは、**[!UICONTROL 分割]**&#x200B;アクティビティを使用して、メールアプリケーション、ブラウザー、オペレーティングシステム、デバイス別に選択内容を分割します。

  1. **[!UICONTROL 分割]**&#x200B;アクティビティ後の各トランジションの後には、**[!UICONTROL 終了]**&#x200B;アクティビティが続きます。

  このタイプのワークフローは、標準の受信者テーブル以外のテーブルに受信者を保存する場合に役立ちます。

  ![](assets/export-tracking-data-wkf-2.png)
