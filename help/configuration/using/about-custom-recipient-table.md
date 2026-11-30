---
product: campaign
title: カスタム受信者テーブルについて
description: カスタム受信者テーブルについて
feature: Configuration, Custom Resources
role: User, Developer
exl-id: d8cea496-b3f3-420a-bf6e-b7cbb321b30d
TQID: 'https://experienceleague.adobe.com/Okjz7RRmzZCTCBNbBqR1nHDq7ML8WjrJrs1XR0aDZSE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: fbec0d30371fa85a6a3097c79dc25eff5652fd1c
workflow-type: tm+mt
source-wordcount: '374'
ht-degree: 12%
---

# カスタム受信者テーブルの使用{#about-custom-recipient-table}

Adobe Campaignには、すぐに使用できる関数とプロセスがリンクされている組み込みの受信者テーブルが用意されています。 このテーブルがデータモデルに適合しない場合は、カスタム（または外部）受信者テーブルを使用して、Campaignが外部データベースのデータを配信用プロファイルのセットとして処理できるようにします。

>[!NOTE]
>
>Campaign v7 から v8 への移行の一環として、Campaign Classic のドキュメントセットを効率化および再編成しました。 共通機能は、Campaign v8 ドキュメントセットでのみ使用できるようになりました。 このページでは、カスタム受信者テーブルの使用方法を説明するページを一覧表示します。
>
>[![画像](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/developer/schemas-forms/custom-recipient){target="_blank"}

## Campaign v8 ドキュメントのカスタム受信者テーブルの使用 {#v8-documentation}

* [&#x200B; カスタム受信者テーブルを使用する](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/developer/schemas-forms/custom-recipient){target="_blank"} （Campaign v8 ドキュメント）：原則、利点、推奨事項、制限事項。
* [&#x200B; スキーマ特性](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/schema-characteristics){target="_blank"} （Campaign v8 ドキュメント）：カスタム受信者テーブルに必要なスキーマ。
* [&#x200B; ターゲットマッピング &#x200B;](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/target-mapping){target="_blank"} （Campaign v8 ドキュメント）：カスタムテーブルとターゲットマッピングにリンクされたスキーマを作成します。
* [&#x200B; インターフェイスの設定](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/configuring-the-interface){target="_blank"} （Campaign v8 ドキュメント）：カスタムテーブルを操作するようにコンソールを設定します。
* [&#x200B; シードアドレス &#x200B;](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/seed-addresses){target="_blank"} （Campaign v8 ドキュメント）：カスタムテーブルでシードアドレスを使用します。
* [&#x200B; フィルターの作成](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/creating-filters){target="_blank"} （Campaign v8 ドキュメント）：カスタムテーブルの定義済みフィルターを作成します。
* [&#x200B; ワークフローを使用してプロファイルリストを作成](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/creating-a-profile-list-with-a-workflow){target="_blank"} （Campaign v8 ドキュメント）：ターゲティングワークフローを使用してリストを作成します。
* [&#x200B; ワークフローの管理](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/managing-workflows){target="_blank"} （Campaign v8 ドキュメント）：ワークフローのベースはカスタムテーブルです。
* [&#x200B; レポートの管理](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/managing-reports){target="_blank"} （Campaign v8 ドキュメント）：デフォルトの受信者テーブルに依存するレポートを調整します。
