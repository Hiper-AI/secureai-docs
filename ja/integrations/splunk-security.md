---
id: splunk-security
title: "Splunk セキュリティの統合"
sidebarTitle: "Splunk"
icon: "/img/icons/splunk.svg"
sidebar_label: "Splunk セキュリティ"
description: "統合ガイド: HTTP Event Collector (HEC) を介した Splunk SIEM と HiperAI の接続"
---
# Splunk セキュリティの統合

統合ガイド: Splunk SIEM と HiperAI の接続

このガイドでは、HTTP Event Collector (HEC) 経由で HiperAI からセキュリティ ログを受信するように Splunk を構成するために必要な手順について説明します。

## 連携方法を選ぶ

Splunk と SecureAI の連携方法は 2 つあります。どちらの場合も SecureAI はイベントを Splunk の HTTP イベントコレクター (HEC) に送るため、このガイドのステップ 1 から 6 は常に必要です。違うのは、Splunk がそのイベントをどう扱うかです。

<Tabs>
<Tab title="オプション 1: 公式アプリ (推奨)">

Splunkbase から [HiperAI SecureAI](https://splunkbase.splunk.com/app/10907) アプリをインストールします。Hiper AI が公開している無料のアプリで、Splunk Enterprise と Splunk Cloud のバージョン 9.0 から 10.6 で動作します。アプリには次が含まれます。

- すべての `secureai:*` ソースタイプのフィールド抽出。
- CIM へのマッピング (Authentication、Alerts、Data Loss Prevention、Change の各データモデル)。Splunk Enterprise Security が SecureAI の検出結果を取り込めます。
- **SecureAI Overview** ダッシュボード: セキュリティの検出結果、DLP によるブロック、サインインの失敗、SMLTP ゲートウェイの判定、ユーザーごとの AI 利用、エンドポイントエージェントのアクティビティ。
- 無効の状態で入っているサンプルアラート 3 件。

<div class="mac-window">
  ![Splunkbase の HiperAI SecureAI アプリ](/img/splunk%20images/0%20-%20Splunkbase%20listing.png)
</div>

インストールするには、Splunk で **[App] > [他の App を検索]** を開き、`HiperAI SecureAI` を検索して **[インストール]** をクリックします。[Splunkbase](https://splunkbase.splunk.com/app/10907) からパッケージをダウンロードし、**[App] > [App の管理] > [ファイルから App をインストール]** でアップロードすることもできます。

アプリは `secureai_logs` インデックスを検索します。別のインデックスを使う場合は、**[設定] > [サーチの詳細設定] > [サーチマクロ]** で `secureai_index` マクロを変更してください。

その後、ステップ 1 から 6 に従って HEC を設定します。

</Tab>
<Tab title="オプション 2: HEC のみ">

Splunk には何もインストールしません。イベントは JSON のままインデックスに入り、SPL で検索できますが、CIM マッピング、ダッシュボード、サンプルアラートはありません。

ステップ 1 から 6 に従って HEC を設定します。後でアプリをインストールすると、インデックスにあるイベントもアプリで扱えます。

</Tab>
</Tabs>

## ステップ 1: 新しいインデックスを作成する

まず、アプリケーションのログを保存する専用のスペースを作成します。

### A. Splunk ホーム画面から、[設定] > [インデックス] に移動します。

<div class="mac-window">
  ![Splunk 設定インデックス](/img/splunk%20images/1%20-%20Splunk%20Integration.png)
</div>

### B. 右上隅にある [新しいインデックス] ボタンをクリックします。

### C. インデックスを構成します。

- **インデックス名**: `secureai_logs` (SecureAI コンソールとアプリの既定値です。スクリーンショットには別の名前が表示されています)
- 他のすべてのオプションは、標準構成のデフォルト値のままにします。
- [**保存**] をクリックします。

<div class="mac-window">
  ![Splunk インデックス設定](/img/splunk%20images/2%20-%20Splunk%20Integration.png)
</div>

新しいインデックスが作成され、データを受信できるようになりました。

## ステップ 2: HTTP イベント コレクター (HEC) を有効にする

次に、Splunk が受信データ要求をリッスンしていることを確認します。

### A. [設定] > [データ入力] に移動します。

<div class="mac-window">
  ![Splunk データ入力](/img/splunk%20images/3%20-%20Splunk%20Integration.png)
</div>

### B. [ローカル入力] で、[HTTP イベント コレクター] をクリックします。

<div class="mac-window">
  ![Splunk HTTP イベントコレクター](/img/splunk%20images/4%20-%20Splunk%20Integration.png)
</div>

### C. 右上隅にある [グローバル設定] をクリックします。

### D. 次の構成を確認します。

- **すべてのトークン**: 有効にする必要があります。
- **SSL を有効にする**: (オプション) これは運用環境に推奨されますが、初期テストでは無効にすることができます。
- **HTTP ポート番号**: ポートが 8088 であることを確認します。
- [**保存**] をクリックします。

<div class="mac-window">
  ![Splunk HEC グローバル設定](/img/splunk%20images/5%20-%20Splunk%20Integration.png)
</div>

## ステップ 3: HEC トークンを作成する

トークンは、アプリケーションが Splunk で認証するために使用する安全なアクセス キーです。

### A. HTTP イベント コレクター ページに戻ります ([設定] > [データ入力] > [HTTP イベント コレクター])。

### B. [新しいトークン] ボタンをクリックします。

<div class="mac-window">
  ![Splunk 新しいトークン ボタン](/img/splunk%20images/6%20-%20Splunk%20Integration.png)
</div>

### C. トークン構成 (タブ 1):

- **名前**: `token_secureai_app`
- **説明**: (オプション) 簡単な説明を追加します。
- **インデクサーの確認を有効にする**: **重要**: このチェックボックスがオフになっていることを確認してください。
- [**次へ**] をクリックします。

<div class="mac-window">
  ![Splunk トークンの設定](/img/splunk%20images/7%20-%20Splunk%20Integration.png)
</div>

### D. 入力設定 (タブ 2):

- **ソース タイプ**: [選択]をクリックします。検索フィールドに「`_json`」と入力し、リストから選択します。これにより、Splunk が JSON 形式のデータを期待するように指示されます。
- **許可されたインデックス**: [利用可能なインデックス] 列で、作成したインデックス (`secureai_logs`) を見つけてクリックし、[選択されたインデックス] 列に移動します。
- **デフォルトのインデックス**: ドロップダウン メニューから `secureai_logs` を選択します。

<div class="mac-window">
  ![Splunk入力設定](/img/splunk%20images/8%20-%20Splunk%20Integration.png)
</div>

- [**レビュー**] をクリックしてから、**送信** をクリックします。

<div class="mac-window">
  ![Splunk のレビューと送信](/img/splunk%20images/9%20-%20Splunk%20Integration.png)
</div>

### E. トークン値をコピーします。

Splunk はトークン値を表示します。すぐにコピーして安全な場所に保存します。これは、アプリケーションで構成する必要があるトークンです。

<div class="mac-window">
  ![Splunk トークン値](/img/splunk%20images/10%20-%20Splunk%20Integration.png)
</div>

## ステップ 4: 情報を最終決定して共有する

これでほぼ完了です。最後のステップだけです。

### A. 情報を収集する

統合を完了するには、アプリケーションには次の 3 つの情報が必要です。

1. **HEC URL**: Splunk サーバーのアドレスと HEC ポート (例: `http://splunk.yourcompany.com:8088/services/collector`)。
2. **HEC トークン**: 前の手順でコピーした値。
3. **インデックス名**: 作成したインデックスの名前 (`secureai_logs`)。

<div class="mac-window">
  ![Splunk インデックス情報](/img/splunk%20images/11%20-%20Splunk%20Integration.png)
</div>

### B. ファイアウォール ルールを確認する

アプリケーションサーバーと Splunk サーバー間のファイアウォールが HEC ポート (通常は TCP 8088) 上のトラフィックを許可していることを確認してください。

## ステップ 5: データ形式 (ソースタイプ) に関する注意

SecureAI は各イベントのソースタイプをイベントの種類から `secureai:<イベントの種類>` の形で設定します (例: `secureai:policy_violation`、`secureai:audit_log`)。この値はトークンで選択した `_json` を上書きするため、追加の作業は不要です。

SecureAI のすべてのイベントを検索するには `sourcetype="secureai:*"` を使うか、アプリをインストールした場合は `` `secureai_events` `` マクロを使います。各イベントの `_time` には到着時刻ではなく発生時刻が入り、インデックスはコンソールで入力したものになります。

## ステップ 6: 統合を確認する

SecureAI アプリケーションに統合の詳細を入力すると、接続が正しく機能していることを確認できます。

### A. 接続をテストする

アプリケーション内の「接続のテスト」ボタンを使用します。これにより、テスト イベントが Splunk インデックスに送信されます。

<div class="mac-window">
  ![Splunk テスト接続](/img/splunk%20images/12%20-%20Splunk%20Integration.png)
</div>

イベントが正しく送信された場合は成功メッセージが表示され、提供されたデータのいずれかが間違っている場合はエラー メッセージが表示されます。

### B. Splunk でテスト イベントを見つける

イベントが Splunk に到着したかどうかを確認するには、検索とレポート アプリに移動します。

検索バーで、インデックスの検索を実行します (例: `index="secureai_logs"`)。

時間範囲を「過去 24 時間」に設定します。結果にテスト ログが表示されるはずです。

<div class="mac-window">
  ![Splunk の検索結果](/img/splunk%20images/13%20-%20Splunk%20Integration.png)
</div>

**注意**: ネットワーク トラフィックとシステム負荷によっては、Splunk にログが表示されるまでに最大 10 分かかる場合があります。

## 完了しました!

これらの手順により、Splunk インスタンスは SecureAI と統合するように完全に構成されます 😎。