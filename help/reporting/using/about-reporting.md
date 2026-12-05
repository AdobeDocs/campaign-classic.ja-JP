---
product: campaign
title: レポートの基本を学ぶ
description: Campaign Classic v7でのレポートについて説明し、Campaign v7およびv8に共通のページを見つける
feature: Reporting, Monitoring
exl-id: 5c0f1a52-3d4e-4b7a-9a59-6f1b2c8d7e41
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: 64e07f44352a5e0f6463e61cd3352c2193e553f3
workflow-type: tm+mt
source-wordcount: '616'
ht-degree: 24%
---
# レポートの基本を学ぶ {#reporting-overview}

>[!NOTE]
>
>Campaign v7 から v8 への移行の一環として、Campaign Classic のドキュメントセットを効率化および再編成しました。 共通機能は、Campaign v8 ドキュメントセットでのみ使用できるようになりました。 レポートについて詳しくは、[Campaign v8 ドキュメント &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target=_blank}を参照してください。
>
>[![画像](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}

Adobe Campaignでは、組み込みレポート、記述分析、カスタムレポート、キューブを使用して、データベースのデータに関する統計情報を作成できます。 これらの機能のほとんどは、Campaign v7およびv8に共通しています。これらの機能については、Campaign v8 ドキュメントを参照してください。 このページにはそれらを一覧表示します。 また、Campaign Classic v7に固有のものも示します。

## Campaign v7およびv8でのレポート {#v8-documentation}

* [&#x200B; レポートの基本を学ぶ](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}: レポートツールと組み込みレポート。
* [組み込みレポート &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports){target="_blank"}：アクセス方法、および[&#x200B; グローバルレポート &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports){target="_blank"}と[配信レポート &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/ac-reports/delivery-reports){target="_blank"}。
* [&#x200B; レポートのベストプラクティス &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/best-practices){target="_blank"}：ニーズを分析し、レポートのデザインを最適化します。
* [母集団を分析](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/analyzing-populations/about-descriptive-analysis){target="_blank"}: アシスタントを使用して記述的な分析レポートを作成し、それらを管理し、ユースケースを実行します。
* [新しいレポートを作成](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/custom-reports){target="_blank"}: カスタムレポートを作成する主な手順、次に[新しいレポートを作成する](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/creating-new-reports/creating-a-new-report){target="_blank"}、データ、テーブル、グラフ、レイアウト、条件付きコンテンツ、高度な機能、プロパティ、アクセスおよびアクションを収集します。
* [&#x200B; キューブの基本を学ぶ](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes){target="_blank"}: キューブとインジケーターを作成し、ピボットテーブルを使用してデータを調査します。

## Campaign v7のレポート詳細 {#v7-specificities}

### ボリューム {#volumes}

* Marketing Analytics モジュールを使用する場合、レポートデータは1,000万行を超えてはなりません。
* キューブに基づいたレポートは、500 万ファクト行未満のデータ量に対する標準としてのみ使用できます。

>[!CAUTION]
>
>**マーケティング分析**&#x200B;は Adobe Campaign のモジュールです。 キューブとピボットテーブルを使用できるように、インスタンスにインストールする必要があります。

### メール配信率 {#delivery-rates}

Campaign v7では、メール配信の&#x200B;**成功率**&#x200B;は次のように進化します。

* メッセージがMTAに中継されると、レートは100%で始まり、ログは&#x200B;**送信済み**&#x200B;になります。
* ハードバウンスが報告されると、レートは減少し、ログは&#x200B;**失敗**&#x200B;になります。
* 一時的なバウンスが報告された場合、レートは直ちに変更されず、ログは&#x200B;**送信済み**&#x200B;です。
* 一時的なバウンスの再試行が成功しても、レートは変更されず、ログは&#x200B;**送信済み**&#x200B;です。
* 再試行が失敗すると、率は減少し、ログは&#x200B;**失敗**&#x200B;になります。

Campaign v8では、電子メールフィードバックが電子メールフィードバックサービス（EFS）によって処理される場合、計算が異なります。 詳しくは、[&#x200B; データの鮮度とメール配信率](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports#data-freshness){target="_blank"}を参照してください。

### データの鮮度 {#data-freshness}

Campaign v7では、配信はマーケティングインスタンス上で実行され、MTA フィードバックのリターンを高速化できます。 Campaign v8では、配信ログがミッドソーシングインスタンスからマーケティングインスタンスに1時間ごとにコピーされ、カウンターは10分ごとに更新されます。
