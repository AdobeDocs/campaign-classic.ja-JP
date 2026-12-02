---
product: campaign
title: 最新リリース
description: 最新の Campaign Classic v7 リリースノート
feature: Release Notes
role: User
level: Beginner
exl-id: d65869ca-a785-4327-8e8d-791c28e4696c
TQID: 'https://experienceleague.adobe.com/Xq9y8r6xU-hypq1Eeo9ijaiGng7qqkWVqiCXW5fYx2c'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 8d0251fca564105652db7015893d93c5429e0c43
workflow-type: ht
source-wordcount: '1645'
ht-degree: 100%
---
# 最新リリース {#latest-release}

このページには、**最新の Campaign Classic v7 リリース**&#x200B;の新機能、改善点および修正点が記載されています。 新しいビルドごとに、色分けされたステータスが表示されます。 Campaign Classic v7 のビルドステータスについて詳しくは、[このページ](rn-overview.md)を参照してください。

## リリース 7.4.5 {#release-7-4-5}

### ビルド 9421 {#build-9421}

[!BADGE 一般公開（GA）]{type=Positive url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ja#rn-statuses" tooltip="一般公開（GA）"}

_2026年11月18日（PT）_

#### セキュリティの強化 {#security-7-4-5-9421}

アドビは、重大な脆弱性に対処する Adobe Campaign Classic のセキュリティアップデートをリリースしました。 オンプレミスおよびハイブリッドのデプロイメントのお客様には、可能な限りすぐにアップデートをインストールすることをお勧めします。 アドビがホストするインスタンスは既に修正されており、お客様のアクションは必要ありません。

ビルドを読み込み、デプロイメントを完了するには、Adobe Campaign サーバー（nlserver）の再起動が必要です。 再起動後、修正はデフォルトでアクティブになります。

### ビルド 9420 {#build-9420}

[!BADGE 非推奨（廃止予定）]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ja#rn-statuses" tooltip="非推奨（廃止予定）"}

_2026年10月15日（PT）_

#### 修正点 {#fixes-7-4-5}

* Analytics 外部アカウントで「Gone」（410）エラーが発生し、処理に失敗することがある問題を修正しました。 （NEO-99019）
* 対応するメッセージが正常に送信されたにもかかわらず、一部の配信がパーソナライゼーション保留ステータスのまま停止する問題を修正しました。 （NEO-94471）
* 内部ロックメカニズムが再試行ループに入り、サーバーの CPU 使用率が高くなる問題を修正しました。 （NEO-94845）
* データモデルの更新が断続的に失敗することがある問題を修正しました。 （NEO-84347、NEO-84824）
* 配信の作成または編集中に「スパムチェックに失敗しました」というエラーが誤って表示される問題を修正しました。 （NEO-53888）
* ソフトバウンスが繰り返し発生した後、受信者が想定どおりに強制隔離されない問題を修正しました。 （NEO-94422）

## リリース 7.4.4 {#release-7-4-4}

### ビルド 9404 {#build-9404}

[!BADGE 一般公開（GA）]{type=Positive url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ja#rn-statuses" tooltip="一般公開（GA）"}

_2026年11月18日（PT）_

#### セキュリティの強化 {#security-7-4-4-9404}

アドビは、重大な脆弱性に対処する Adobe Campaign Classic のセキュリティアップデートをリリースしました。 オンプレミスおよびハイブリッドのデプロイメントのお客様には、可能な限りすぐにアップデートをインストールすることをお勧めします。 アドビがホストするインスタンスは既に修正されており、お客様のアクションは必要ありません。

ビルドを読み込み、デプロイメントを完了するには、Adobe Campaign サーバー（nlserver）の再起動が必要です。 再起動後、修正はデフォルトでアクティブになります。

### ビルド 9403 {#build-9403}

[!BADGE 非推奨（廃止予定）]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ja#rn-statuses" tooltip="非推奨（廃止予定）"}

_2026年10月15日（PT）_

#### セキュリティの強化 {#security-7-4-4-9403}

アドビは、重大な脆弱性に対処する Adobe Campaign Classic のセキュリティアップデートをリリースしました。 オンプレミスおよびハイブリッドのデプロイメントのお客様には、可能な限りすぐにアップデートをインストールすることをお勧めします。 アドビがホストするインスタンスは既に修正されており、お客様のアクションは必要ありません。 詳しくは、[セキュリティ情報](https://www.adobe.com/trust/security/products/campaign/apsb26-162.html){target="_blank"}を参照してください。

ビルドを読み込み、デプロイメントを完了するには、Adobe Campaign サーバー（nlserver）の再起動が必要です。 再起動後、修正はデフォルトでアクティブになります。


### ビルド 9402 {#build-9402}

[!BADGE 非推奨（廃止予定）]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ja#rn-statuses" tooltip="非推奨（廃止予定）"}

_2026年9月11日（PT）_

#### セキュリティの強化 {#security-7-4-4-9402}

アドビは、重大な脆弱性に対処する Adobe Campaign Classic のセキュリティアップデートをリリースしました。 オンプレミスおよびハイブリッドのデプロイメントのお客様には、可能な限りすぐにアップデートをインストールすることをお勧めします。 アドビがホストするインスタンスは既に修正されており、お客様のアクションは必要ありません。 詳しくは、[セキュリティ情報](https://helpx.adobe.com/jp/security/products/campaign/apsb26-142.html){target="_blank"}を参照してください。

ビルドを読み込み、デプロイメントを完了するには、Adobe Campaign サーバー（nlserver）の再起動が必要です。 再起動後、修正はデフォルトでアクティブになります。

### ビルド 9401 {#build-9401}

[!BADGE 非推奨（廃止予定）]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ja#rn-statuses" tooltip="非推奨（廃止予定）"}

_2026年8月25日（PT）_

#### セキュリティの強化 {#security-7-4-4-9401}

アドビは、重大な脆弱性に対処する Adobe Campaign Classic のセキュリティアップデートをリリースしました。 オンプレミスおよびハイブリッドのデプロイメントのお客様には、可能な限りすぐにアップデートをインストールすることをお勧めします。 アドビがホストするインスタンスは既に修正されており、お客様のアクションは必要ありません。 詳しくは、[セキュリティ情報](https://helpx.adobe.com/jp/security/products/campaign/apsb26-134.html){target="_blank"}を参照してください。

ビルドを読み込み、デプロイメントを完了するには、Adobe Campaign サーバー（nlserver）の再起動が必要です。 再起動後、修正はデフォルトでアクティブになります。

#### 外部 URL 許可リストのアップデート {#security-enhancement-url-validation-9401}

このリリースには、配信コンテンツと添付ファイルに使用される外部 URL 許可リストのアップデートが含まれています。 現在参照しているすべてのドメインが、インスタンスの承認済み許可リストに追加されていることを確認してください。

Campaign 管理者として、コントロールパネルを使用し、現在配信で使用されている外部 URL を許可リストに追加し、今後の新しい外部 URL に対して同じプロセスに従ってください。 影響を受ける配信への影響を回避するために、このアクティビティを 2026年9月5日（PT）までに完了してください。 手順について詳しくは、[URL 権限の追加](https://experienceleague.adobe.com/ja/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}を参照してください。

### ビルド 9400 {#build-9400}

[!BADGE 非推奨（廃止予定）]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ja#rn-statuses" tooltip="非推奨（廃止予定）"}

_2026年8月11日（PT）_

このビルドには、いくつかの製品の強化、セキュリティ修正、Adobe Analytics コネクタ用の Adobe Analytics 2.0 API へのアップグレードが含まれています。

#### セキュリティの強化 {#security-7-4-4-9400}

アドビは、重大な脆弱性に対処する Adobe Campaign Classic のセキュリティアップデートをリリースしました。 オンプレミスおよびハイブリッドのデプロイメントのお客様には、可能な限りすぐにアップデートをインストールすることをお勧めします。 アドビがホストするインスタンスは既に修正されており、お客様のアクションは必要ありません。 詳しくは、[セキュリティ情報](https://helpx.adobe.com/jp/security/products/campaign/apsb26-123.html){target="_blank"}を参照してください。

ビルドを読み込み、デプロイメントを完了するには、Adobe Campaign サーバー（nlserver）の再起動が必要です。 再起動後、修正はデフォルトでアクティブになります。

#### Adobe Analytics 2.0 アップグレード {#analytics-2-0-7-4-4}

Adobe Analytics 1.4 API は提供が終了する予定です。 Adobe Analytics コネクタを使用する場合は、このビルドにアップグレードし、デプロイメントとユースケースに応じて、いくつかの移行手順を完了する必要があります。 [Adobe Analytics 2.0 API への移行方法の詳細情報](../../technotes/using/analytics-2-migration.md)。

## リリース 7.4.3 {#release-7-4-3}

### ビルド 9399 {#build-9399}

[!BADGE 非推奨（廃止予定）]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ja#rn-statuses" tooltip="非推奨（廃止予定）"}

_2026年8月3日（PT）_

#### セキュリティの強化 {#security-7-4-3-9399}

アドビは、重大な脆弱性に対処する Adobe Campaign Classic のセキュリティアップデートをリリースしました。 オンプレミスおよびハイブリッドのデプロイメントのお客様には、可能な限りすぐにアップデートをインストールすることをお勧めします。 アドビがホストするインスタンスは既に修正されており、お客様のアクションは必要ありません。 詳しくは、[セキュリティ情報](https://helpx.adobe.com/jp/security/products/campaign/apsb26-120.html){target="_blank"}を参照してください。

ビルドを読み込み、デプロイメントを完了するには、[Adobe Campaign サーバー（nlserver）の再起動](../../production/using/usual-commands.md#restart-services)が必要です。 再起動後、修正はデフォルトでアクティブになります。

### ビルド 9398 {#build-9398}

[!BADGE 非推奨（廃止予定）]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ja#rn-statuses" tooltip="非推奨（廃止予定）"}

_2026年7月29日（PT）_

#### セキュリティの強化 {#security-7-4-3-9398}

アドビは、重大な脆弱性に対処する Adobe Campaign Classic のセキュリティアップデートをリリースしました。 オンプレミスおよびハイブリッドのデプロイメントのお客様には、可能な限りすぐにアップデートをインストールすることをお勧めします。 アドビがホストするインスタンスは既に修正されており、お客様のアクションは必要ありません。 詳しくは、[セキュリティ情報](https://helpx.adobe.com/jp/security/products/campaign/apsb26-114.html){target="_blank"}を参照してください。

ビルドを読み込み、デプロイメントを完了するには、[Adobe Campaign サーバー（nlserver）の再起動](../../production/using/usual-commands.md#restart-services)が必要です。 再起動後、修正はデフォルトでアクティブになります。

### ビルド 9397 {#build-9397}

[!BADGE 非推奨（廃止予定）]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ja#rn-statuses" tooltip="非推奨（廃止予定）"}

_2026年6月30日（PT）_

#### セキュリティの強化 {#security-7-4-3-9397}

このビルドにはセキュリティ修正が含まれており、以前の Campaign Classic v7 ビルドに取って代わるものです。 このビルドは、オンプレミスおよびハイブリッドのデプロイメントでは非推奨（廃止予定）になりました。これらのデプロイメントモードのお客様には、[ビルド 9398](#build-9398) 以降にアップグレードして、可能な限りすぐにアップデートをインストールすることをお勧めします。

#### その他の変更 {#changes-7-4-3-9397}

デフォルトでは、webForm.jsp はクライアントから提供された `ctx` パラメーターを無視するようになりました。 これは、デフォルトでは「true」に設定されている `disableCtxInWebForm` パラメーターによって制御されます。

現在、webForm リクエストで `ctx` パラメーターを渡している場合、この動作を一時的に再度有効にするには、以下を <web> config-<instance>.xml ファイルの要素に追加します。 この使用を段階的に廃止する計画を立てます。

```
<web>
  ...
  <jsp disableCtxInWebForm="false" />
  ...
</web>
```

### ビルド 9396 {#build-9396}

[!BADGE 非推奨（廃止予定）]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ja#rn-statuses" tooltip="非推奨（廃止予定）"}

_2026年6月9日（PT）_

このビルドにはセキュリティ修正が含まれています。

### ビルド 9394 {#build-9394}

[!BADGE 非推奨（廃止予定）]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ja#rn-statuses" tooltip="非推奨（廃止予定）"}

>[!CAUTION]
>
> コンソールのアップグレードは必須です。

_2026年3月31日_

#### セキュリティの強化 {#security-7-4-3}

* 最適なセキュリティ、安定性、コンプライアンスを維持するために、Debian はバージョン 13 に、PostgreSQL はバージョン 17 にアップグレードされました。 [互換性マトリックス](compatibility-matrix.md)を参照してください。

#### 修正点 {#fixes-7-4-3}

>[!NOTE]
>
> 以下に示す修正は、連続する7.4.3 ビルドで段階的にロールアウトされています。 **[!UICONTROL ヘルプ／バージョン情報…]** [メニュー](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)に移動して、最新の 9394@28aaec9 ビルドを使用していることを確認します。 詳細については、アドビ担当者にお問い合わせください。

* バーコードコンポーネントで高さパラメーターに上限が設定されていなかった問題を修正しました。これは、セキュリティ上の脆弱性につながる可能性がありました。 （NEO-89984）
* ワークフローを介して作成されたリスト内の列挙フィールドに一時的な名前属性がなく、インターフェイスに誤ったまたは空白の列挙ラベルが表示される問題を修正しました。 （NEO-91158）
* 重複排除アクティビティを使用してワークフローで targetData フィールドを使用する際に、パーソナライゼーションエラーにより配信の準備が失敗する問題を修正しました。 （NEO-87693）
* PostgreSQL 15 で、型変換の要件により、1 文字の文字列フィールドを他の文字列と連結できない問題を修正しました。 （NEO-88028）
* 親と子の配信 ID の不一致により、分散型マーケティングの協調キャンペーンのトラッキングログがデータベースに書き込まれない問題を修正しました。 （NEO-86836）
* 配信ログで、正常に送信されたにもかかわらずメッセージがキャンセルされたことが示される問題を修正しました。特に、ウェーブスケジュールを使用した配信に影響していました。 （NEO-78933）
* データベースのクリーンアップワークフローがデータを効率的にパージできない問題を修正しました。これは、パフォーマンスに影響を及ぼす可能性がありました。 （NEO-76439）

<!-- BUILD 7.0.9394.28aaec9 -->

* 一部の配信について、配信統計が完全に再計算されない問題を修正しました。特に、成功指標に影響が生じていました。 （NEO-88106）<!-- moved from original 7.4.3 GA Fixes section -->
* 欠落しているアップストリーム ターゲティングスキーマを参照する特定のワークフローを開くと、クライアントコンソールがクラッシュする可能性がある問題を修正しました。 （NEO-28727）
* インストールパッケージからバージョンファイルが欠落していたため、起動に失敗した後にクライアントコンソールのバージョンを特定できない問題を修正しました。 （NEO-94798）

<!--
other fixes - ommitted from release notes

Internal/non-customer-facing:

* Fixed an internal DevOps build race condition when copying the `teradata_timezones.txt` file during build packaging. (NEO-66532) — internal only; the Jira description states "No impact for customers: either it builds (99.9% of the time) or it does not."
* Fixed an internal CI/CD issue where AWS CodeBuild jobs could fail randomly on EC2 Docker containers when copying files during build. (NEO-90823) — internal CI/CD infrastructure only

Customer-specific hotfixes:

* Fixed an issue where coupon assignment could fail during delivery message preparation due to a SQL syntax error when looking up coupon codes. (NEO-92857) — Verizon only
* Fixed an issue where the error count and status in the `nms:address` table were not consistently updated on the marketing server after recurring soft bounces, causing recipients to not be quarantined as expected even though they were correctly flagged on the mid-sourcing server. (NEO-94422) — Walgreens only
-->

