---
product: campaign
title: データのインポートとエクスポート
description: インポートとエクスポート、およびオンプレミスとハイブリッドのデプロイメントに固有の情報について説明するCampaign v8 ページを検索します
feature: Monitoring
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 2cbf3f2b-515c-4aef-80c7-b26a76d7f434
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 12%
---

# データのインポートとエクスポート {#import-and-export-data}

Campaignでは、ファイルからデータベースにデータを読み込み、そこからデータを抽出できます。 インポートとエクスポートのアシスタントを使用してワンショットジョブを実行したり、ワークフローで自動化したりできます。

>[!NOTE]
>
>Campaign v7 から v8 への移行の一環として、Campaign Classic のドキュメントセットを効率化および再編成しました。 共通機能は、Campaign v8 ドキュメントセットでのみ使用できるようになりました。 このページでは、これらのページの一覧を示し、オンプレミスおよびハイブリッドのデプロイメントに固有の情報について説明します。
>
>[![画像](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"}

## Campaign v8 ドキュメントでの読み込みと書き出し {#v8-documentation}

* [&#x200B; データの読み込みと書き出し](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"} （Campaign v8 ドキュメント）：すべての読み込みと書き出しのページの概要。
* [読み込みと書き出しのアシスタントを使用](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} （Campaign v8 ドキュメント）：読み込みまたは書き出しの手順を手順ごとに設定し、フィールドをマッピングし、データを紐付けてエラーを処理します。
* [例の読み込み](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/data/import-export/import-operations-samples){target="_blank"} （Campaign v8 ドキュメント）：受信者のリストの読み込み、新しいレコードの追加、データの更新、挿入、およびエンリッチを行う汎用例。
* [&#x200B; ジョブの実行を監視](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/data/import-export/monitoring-jobs-execution){target="_blank"} （Campaign v8 ドキュメント）：読み込みと書き出しのジョブを追跡し、ログと拒否を読み取り、ステータスを理解します。
* [&#x200B; ファイルの圧縮と暗号化](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} （Campaign v8 ドキュメント）：書き出したファイルをzip形式で暗号化し、読み込んだファイルを解凍して復号化します。
* [SFTP サーバーのベストプラクティス &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} （Campaign v8 ドキュメント）: SFTP サーバーを安全に使用し、接続の問題をトラブルシューティングします。
* [&#x200B; インポートとエクスポートのベストプラクティス &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/data/import-export/import-export-best-practices){target="_blank"} （Campaign v8 ドキュメント）：データの一貫性を維持し、一般的なエラーを回避します。

## オンプレミスおよびハイブリッドのデプロイメント専用 {#on-premise-hybrid}

### 圧縮および暗号化ユーティリティのインストール {#install-utilities}

Adobe Campaignのインストールがオンプレミスの場合は、使用するユーティリティ（GPGやGZIPなど）と、必要なキー（暗号化キー）をアプリケーションサーバーにインストールします。 次に、[&#x200B; ファイルの圧縮と暗号化](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} （Campaign v8 ドキュメント）で説明されている手順に従います。

### 前処理コマンドの設定 {#preprocessing-commands}

ハイブリッドデプロイメントを使用している場合は、サーバー設定ファイル（serverConf.xml）から直接ファイルを展開または復号化するために使用される前処理コマンドを設定できます。 [&#x200B; サーバー設定ファイル &#x200B;](../../installation/using/the-server-configuration-file.md#preprocesscommand)で前処理コマンドを設定する方法を説明します。

### 必要Campaign コントロールパネル構成 {#control-panel}

GPG キーを管理するか、Campaign コントロールパネルを使用してSFTP サーバーストレージをモニターするには、[最新のGA ビルド &#x200B;](../../rn/using/rn-overview.md)でインスタンスをアップグレードする必要があります。 バージョンを確認する方法については、[この節](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)を参照してください。

Campaign コントロールパネルで生成されたキーを使用してファイルを復号化するには、インスタンスもAWSでホストする必要があります。 インスタンスが AWS でホストされているかどうかを確認するには、[このページ](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=ja){target="_blank"}で詳しく説明されている手順に従ってください。

### 「ホスト名を解決できませんでした」エラーのトラブルシューティング {#resolve-host-name}

「ホスト名を解決できませんでした」というエラーが発生してファイル転送が失敗した場合、セッションログと許可リストに加えるチェックについては、[SFTP サーバーのベストプラクティス &#x200B;](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} （Campaign v8 ドキュメント）を参照してください。 さらに、Adobe Campaign サーバーにアクセスできる場合は、次の点を確認してください。

1. サーバー名がローカル DNS サーバーに追加されているかどうかを確認します。
1. はい場合は、Adobe Campaign サーバーで次のコマンドを実行して、IP アドレスを取得します。

   `nslookup <server domain name>`

   これにより、FTP サーバーが動作しており、Adobe Campaign アプリケーションサーバーから到達可能であることが確認されます。

1. Adobe Campaign サーバーからSFTP サーバーへのtracert コマンドとtelnet コマンドを実行して、接続に問題がないかどうかを確認します。
