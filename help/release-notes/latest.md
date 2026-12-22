---
title: 連合オーディエンス構成リリースノート
description: 連合オーディエンス構成の最新のアップデートとリリースノート。
exl-id: d4dcaf31-93cd-4a4e-888a-cf1bbdc4ca03
TQID: https://experienceleague.adobe.com/AqtqibUr1TNXwQ9lrtVoQ3CBNwyjSMS64e4s8y4iTSc
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
source-git-commit: 062f7f55aafbbe5999c1a0d31ddea542f9b4b75d
workflow-type: ht
source-wordcount: '973'
ht-degree: 100%
---
# リリースノート

[!DNL Federated Audience Composition] は、新機能、既存機能の強化、およびバグ修正を継続的に提供します。 すべての変更は、このリリースノートにまとめられています。 [!DNL Federated Audience Composition] が [!DNL Adobe Experience Platform] でネイティブに構築され、最新のイノベーションや改善点を引き継いでいます。 以下の変更点について詳しくは、[Adobe Experience Platform リリースノート](https://experienceleague.adobe.com/docs/experience-platform/release-notes/latest.html?lang=ja){target="_blank"}を参照してください。

## 2026年9月リリース {#fac-26-09}

連合オーディエンス構成の 9月リリースでは、次の機能をサポートします。

| 連合接続とスキーマ向けの新しい統合エクスペリエンス |
| --- |
| Adobe Experience Platform UI 内で連合接続とスキーマに直接アクセスできるようになりました。 連合接続を作成する方法については、[Experience Platform UI での接続の作成ガイド](/help/connections/integrated.md)を参照してください。 スキーマを作成する方法については、[スキーマの概要](/help/data-modelling/schemas-integrated.md)を参照してください。 |

| 連合オーディエンス構成のオーディエンスに対するサンドボックスツールのサポート |
| --- |
| Experience Platform のサンドボックスツール機能を使用して、連合オーディエンス構成のオーディエンスをあるサンドボックスから別のサンドボックスに移動できるようになりました。 サンドボックスツールの使用について詳しくは、[サンドボックスツールガイド](https://experienceleague.adobe.com/ja/docs/experience-platform/sandbox/ui/sandbox-tooling)を参照してください。 |

### 機能強化 {#fac-26-09-improvements}

このリリースには、次の改善が含まれています。

- **連合オーディエンス構成オーディエンスのデータ有効期限の延長**

  連合オーディエンス構成のオーディエンスのデータ有効期限が 3650 日（10 年）に延長されました。

## 2026年7月リリース {#fac-26-07}

連合オーディエンス構成の 7月のリリースでは、次の機能をサポートします。

| CHE2（スイス）地域の一般公開（GA） |
| --- |
| CHE2（スイス）地域で連合オーディエンス構成インスタンスをプロビジョニングできるようになりました。 |

### 機能強化 {#fac-26-07-improvements}

このリリースには、次の改善が含まれています。

- **ジャーニーシミュレーションにおける連合オーディエンス構成オーディエンスのサポート**

  ジャーニーシミュレーションを使用すると、連合オーディエンス構成のオーディエンスで作成したジャーニーを、公開前にシミュレート済みユーザーでテストできるようになりました。 詳しくは、[ジャーニーシミュレーション入門ガイド](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/orchestrate-journeys/create-journey/simulate-journey/simulate-journey-gs)を参照してください。

## 2026年6月リリース {#fac-26-06}

連合オーディエンス構成の 6月リリースでは、次の機能をサポートします。

| Google [!DNL BigQuery] 向けの [!DNL Apigee] ゲートウェイサポートに対応した REST API コネクタ |
| --- |
| REST API コネクタを使用して Google [!DNL BigQuery] に接続できるようになりました。サービスアカウント認証を使用する場合は、[!DNL Apigee] ゲートウェイ経由で接続をルーティングすることも可能です。 [!DNL Apigee] を使用した接続について詳しくは、[接続の概要](/help/connections/home.md#apigee)を参照してください。 |

## 2026年5月リリース {#fac-26-05}

連合オーディエンス構成の 5月リリースでは、次の機能をサポートします。

| Google [!DNL BigQuery] 向けの Workload Identity Federation（WIF）認証 |
| --- |
| WIF 認証を使用して Google [!DNL BigQuery] に接続できるようになりました。 WIF 認証を使用した接続について詳しくは、[接続の概要](/help/connections/home.md#wif-configuration)を参照してください。 |

### 機能強化 {#fac-26-05-improvements}

このリリースには、次の改善が含まれています。

- **Adobe Journey Optimizer のオーディエンスを読み取りジャーニーで、連合オーディエンス構成のオーディエンスを使用したマルチエンティティターゲティング**

  Journey Optimizer のオーディエンスを読み取りジャーニーで、FAC オーディエンス属性を補足識別子として活用できるようになりました。 これにより、アカウントやサブスクリプションレベルなど、複数のエンティティでオーディエンスをアクティブ化できます。

  詳しくは、[ジャーニーでの補足識別子の使用ガイド](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/orchestrate-journeys/manage-journey/supplemental-identifier)を参照してください。

## 2026年4月リリース {#fac-26-04}

連合オーディエンス構成の 4月リリースでは、以下の機能と機能強化をサポートしています。

### 新機能 {#fac=26-04-feature}

| 新しいコネクタ - Teradata |
| --- |
| Teradata コネクタが連合オーディエンス構成で使用できるようになりました。 Teradata コネクタは、オーディエンスの作成およびオーディエンスのエンリッチメントのユースケースに使用できます。 Teradata コネクタについて詳しくは、[接続の概要](/help/connections/home.md)を参照してください。 |

### 機能強化 {#fac-26-04-improvements}

このリリースには、次の改善が含まれています。

- **Snowflake の暗号化されていないキーのサポート**

  キーペア認証を使用して Snowflake データウェアハウスに接続する際に、暗号化されていないキーを使用できるようになりました。

  Snowflake での暗号化されていないキーの使用について詳しくは、[接続の概要](/help/connections/home.md)を参照してください。

## 2026年3月リリース {#fac-26-03}

連合オーディエンス構成の 3月リリースでは、次の機能をサポートします。

### 新機能 {#fac-26-03-feature}

| AI を活用したセグメント化 |
| --- |
| AI アシスタント内で連合オーディエンス構成を自律的に作成できるようになりました。 AI アシスタントを使用してオーディエンスを作成する場合、AI アシスタントは、承認後にブラウザー内で実行されるプランを生成します。 AI アシスタントを使用してオーディエンスを作成する方法について詳しくは、[AI アシスタントの概要](/help/start/ai-assistant.md)を参照してください。 |

| 運用上のインサイト向け AI アシスタント |
| --- |
| 連合オーディエンス構成内の運用上のインサイトについて、AI アシスタントに質問できるようになりました。 サポート対象の領域には、接続、スキーマ、データモデルが含まれます。 このリリースでは、連合構成はサポートされて&#x200B;**いません**。 連合オーディエンス構成の AI アシスタントについて詳しくは、[AI アシスタントの概要](/help/start/ai-assistant.md)を参照してください。 |

## 2026年2月リリース {#fac-26-02}

連合オーディエンス構成の 2月リリースでは、次の機能をサポートします。

### 新機能 {#fac-26-02-feature}

| フィールドエンリッチメントのサポート |
| --- |
| 構成内で「フィールドを保存」アクティビティを使用できるようになりました。 フィールドを保存アクティビティを使用すると、外部ウェアハウスからデータを統合して Experience Platform スキーマをエンリッチし、追加の属性で Experience Platform スキーマを強化できます。 フィールドを保存アクティビティは、B2B スキーマと B2C スキーマの両方をサポートしています。 このアクティビティの使用について詳しくは、[アクティビティの概要](../compositions/activities.md#save-fields)を参照してください。 |

| Databricks の高度な認証サポート |
| --- |
| サービスプリンシパル認証または OAuth 2.0 を使用して、Databricks で連合オーディエンス構成に接続できるようになりました。 接続の作成について詳しくは、[接続の概要](../connections/home.md#create)を参照してください。 |

## 2026年1月リリース {#fac-26-01}

連合オーディエンス構成の 1月リリースでは、次の新機能と改善点をサポートしています。

### 新機能 {#fac-26-01-feature}

| Azure Synapse サービスプリンシパル認証のサポート |
| --- |
| サービスプリンシパルを使用して、Azure Synapse で連合オーディエンス構成に接続できるようになりました。 接続の作成について詳しくは、[接続の概要](../connections/home.md#create)を参照してください。 |

| Amazon Web Services（AWS）をご利用の Adobe Experience Platform のお客様向けの提供状況 |
| --- |
| Experience Platform インスタンスが AWS 上にある場合、連合オーディエンス構成を利用できるようになりました。 AWS 上の Experience Platform について詳しくは、[マルチクラウドの概要](https://experienceleague.adobe.com/ja/docs/experience-platform/landing/multi-cloud)を参照してください。 |

### 機能強化 {#fac-26-01-improvements}

このリリースには、次の改善が含まれています。

- **オーディエンスのデータ有効期限の設定**

  構成で&#x200B;**オーディエンスを保存**&#x200B;アクティビティを使用する際に、データの有効期限を設定できるようになりました。

  連合オーディエンス構成におけるデータの有効期限について詳しくは、[アクティビティガイド](../compositions/activities.md#save-audience)を参照してください。
