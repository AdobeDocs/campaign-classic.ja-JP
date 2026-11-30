---
product: campaign
title: データパッケージの使用
description: データパッケージの使用
feature: Data Management, Package Export/Import
audience: platform
content-type: reference
topic-tags: administration-basics
exl-id: d3369b63-a29b-43b7-b2ad-d36d4f46c82e
TQID: 'https://experienceleague.adobe.com/6-rFCJnDmYMbjZazKrYQD--Y-qENi9PWxLvxamxoEvU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: d131faec-227e-5880-92f9-edb8b18bacb4
    internal-label: Package Export/Import
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b465480b35e0fa38bee7a1760a05f984b46e9366
workflow-type: tm+mt
source-wordcount: '218'
ht-degree: 64%
---

# データパッケージの使用{#working-with-data-packages}

## データパッケージについて {#about-data-packages}

Adobe Campaign では、パッケージシステムを通じて、プラットフォーム設定とデータをエクスポートまたはインポートできます。 パッケージには、様々な種類の設定や要素を含めることができ、フィルターされている場合とそうでない場合があります。

データパッケージを使用すると、XML 形式のファイル経由で Adobe Campaign データベース内のエンティティを表示できます。 パッケージに含まれる 1 つのエンティティは、それに該当するすべてのデータによって表現されます。

>[!NOTE]
>
>Campaign v7 から v8 への移行の一環として、Campaign Classic のドキュメントセットを効率化および再編成しました。 共通機能は、Campaign v8 ドキュメントセットでのみ使用できるようになりました。 データパッケージの書き出し、読み込み、管理の方法と、それらを整理するためのベストプラクティスについては、[&#x200B; データパッケージの操作](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/developer/packages){target="_blank"} （Campaign v8 ドキュメント）を参照してください。
>
>[![画像](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/ja/docs/campaign/campaign-v8/developer/packages){target="_blank"}

## ビルトインパッケージのインストール {#installing-a-standard-package}

標準パッケージは、Adobe Campaignの設定時にインストールされる組み込みパッケージです。 権限とデプロイメントモデルに応じて、新しいオプションやアドオンを取得した場合、または新しいオファーにアップグレードした場合、新しい標準パッケージをインポートできます。

インストールできるパッケージを確認するには、ライセンス契約を参照してください。

組み込みパッケージについて詳しくは、[このページ &#x200B;](../../installation/using/installing-campaign-standard-packages.md)を参照してください。
