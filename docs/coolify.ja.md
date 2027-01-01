# Coolify で BasisMultiWorld をデプロイする

この構成は Coolify の Docker Compose リソース1つで複数の Basis ワールドを運用します。
Basis サーバーのコンテナ1つが worlds.conf に記載された全ワールドを起動・監視し、
必要に応じて Caddy が Coolify Proxy の背後で HTTP/WebSocket をワールドごとに振り分けます。HTTPS は Coolify Proxy が終端します。従来の configure.sh と生成 Compose による
通常の Docker Compose 運用も引き続き利用できます。

## 1. Coolify リソースを作成

1. Coolify で https://github.com/nodokaha/Marusankakusikaku から Docker Compose リソースを作成します。
2. Compose ファイルのパスを coolify/compose.yaml にします。
3. 次節の環境変数を登録します。
4. Web クライアント / WSS を使う場合は COMPOSE_PROFILES=web と WEB_PLAYERS=yes を設定します。
   UDP のネイティブクライアントだけなら profile は不要です。
5. Web profile を有効にした場合、Coolify の caddy サービスにドメインを割り当て、内部ポートを 80 にします。
   DNS_ZONE、ハブのスラッグ、DNS_HOST.DNS_ZONE、および各ワールドのスラッグのドメインを登録してください。
   HTTPS は Coolify Proxy が担当し、Caddy が HTTP/WebSocket を各 Basis ワールドへ振り分けます。
6. Deploy します。イメージは GitHub Actions でビルドして GHCR
   （`ghcr.io/nodokaha/marusankakusikaku-basis` と
   `ghcr.io/nodokaha/marusankakusikaku-dashboard`）へ公開済みで、Coolify は取得だけを行います。
   パッケージは公開設定にするか、Coolify に GHCR の認証情報を登録してください。

ワールドごとに Coolify リソースを作る必要はありません。ヘルスチェック用ポートや
ダッシュボード用ポートは外部公開しないでください。

## 2. 環境変数

.env.example を基準に Coolify の Environment Variables に登録してください。最低限必要な項目：

| 変数 | 例 | 用途 |
| --- | --- | --- |
| CDN_BASE | https://cdn.example.com/basis | .BEE の相対 URL のベース |
| UNLOCK_PASSWORD | secret | バンドルのパスワード |
| BASIS_FIRST_ADMIN | did:key:... | 初回起動時の管理者 DID |
| WORLD_PORT_START | 4296 | UDP 公開ポート範囲の開始 |
| WORLD_PORT_END | 4298 | UDP 公開ポート範囲の終了 |

参加パスワードは HUB_PASSWORD、FOREST_PASSWORD のように設定します。
任意で <SLUG>_MOTD、<SLUG>_PEER_LIMIT、<SLUG>_API_KEY も指定できます。
スラッグは大文字化し、ハイフンを _ に置き換えた名前を使います。
worlds.conf の全ポートが公開範囲内に入るようにしてください。

Web クライアントを使う場合は追加で以下を設定します。

- WEB_PLAYERS=yes
- DNS_ZONE=worlds.example.com（実際にこのサーバーを向くドメイン）
- DNS_HOST=vm1（単一の DNS ラベル。既定値は vm1）
- 任意で WEB_CLIENT_URL=https://play.worlds.example.com

HTTPS 証明書は Coolify Proxy が自動取得・更新します。この Compose からホストの 80/443 を公開しないでください。
WSS は Proxy 経由で通常の HTTPS ポート 443 を使い、ゲーム通信の UDP は Basis コンテナに直接転送されます。
既定の 172.30.42.0/24 が他の Docker ネットワークと重複する場合は PROXY_NET を変更してください。Coolify Proxy はこのリソースネットワークにも接続するため、同じ PROXY_NET を Caddy と Basis の信頼対象にします。

## 3. ワールド設定

デプロイ前にリポジトリの worlds.conf を編集します。1行目がハブで、UDP 4296 を推奨します。

```text
hub      4296   Hub.BEE       My Hub
forest   4297   Forest.BEE    Forest Walk
city     4298   City.BEE      City at Night
```

バンドルは HTTPS の完全な URL、または CDN_BASE からの相対パスを指定できます。
ワールド設定、プレイヤーセーブ、サーバーに保存したプロップ、Default Library は
basis-data 名前付きボリュームの /data/worlds/<slug> に保存されます。

Basis コンテナは設定したポート範囲の UDP を公開します。ファイアウォールでは使用する UDP ポートだけを許可してください。
ネイティブクライアントには従来どおり DNS SRV レコードが必要です。dns-records.sh で BIND 形式のレコードを生成してください。

## 4. 永続化と更新

ワールドごとにコンテナを分けます（`maru`、`sankaku`、`sikaku`、`cyberia`）。
ダッシュボードもワールドごとに別コンテナです。AccountServ は `sankaku` ワールドの
プロセス内で動くため、AccountServ の更新で止まるのは `sankaku` だけです。
ダッシュボードの更新ではワールドは止まりません。

Coolify の名前付きボリュームは再デプロイ後も保持されます。

- basis-data：ワールド設定・セーブ・保存済みプロップ・Default Library。
  ワールドごとに `/data/worlds/<slug>` に入ります
- caddy-data / caddy-state：Caddy の状態（TLS 証明書は Coolify Proxy が管理）

全ワールドのコンテナが同じ `basis-data` ボリュームをマウントし、各ワールドの
`/data/worlds/<slug>` はそのまま使います。1コンテナ構成からの移行でデータのコピーは
不要です。ボリューム名も中のパスも変わりません。移行時にボリュームを消さないでください。
分離構成の初回デプロイでは全ワールドが一度止まります。その後はワールドごとに更新できます。

他のワールドを止めずに1つのワールドを更新する手順：

1. ダッシュボードで人数を確認し、人がいないワールドから先に更新します。
2. 事前に知らせる場合は、Coolify で `<SLUG>_MAINTENANCE_NOTICE`
   （例：`SANKAKU_MAINTENANCE_NOTICE`）を設定し、そのワールドのサービスだけを
   再起動します。お知らせはワールドの MOTD に追加されます。更新後は消してください。
3. Coolify でそのワールドのサービスだけを再起動・再デプロイします。他のワールドと
   ダッシュボードは動き続けます。更新中のワールドに入っていた人は切断され、
   healthy になってから入り直せます。
4. サービスが healthy でダッシュボードが応答することを確認してから、次のワールドへ進みます。

ソースのピンは `coolify/pins.env`（`BASIS_REF`、`SANKAKU_BASIS_REF`、`WEBSOCKET_REF`、
`ACCOUNTSERV_REF`、`DASHBOARD_REF`）にあります。更新は `coolify/pins.env` を編集する
PRをマージします。`main` では「Docker images」ワークフローが両イメージをビルドして
GHCRへpushし（`latest` と、切り戻し用の `sha-<コミット>`）、続いて、署名したGitHub pushイベントで Coolify の
manual webhookを呼びます。composeは常に `latest` を `pull_policy: always` で
取得します。サーバーはCIが作り
終えたイメージを取得するだけです。worlds.conf や実行時環境変数の変更時は、
対象サービスを再デプロイしてください。

CIデプロイの初期設定（一度だけ）：

1. Coolifyでこのアプリケーションの自動デプロイを「Deploy on push (webhooks)」にし、
   ブランチを `main` にします。ワークフローは両イメージのpush後に、署名した
   GitHub pushイベントをmanual webhookへ送ります。
2. GitHub側にこのリポジトリからCoolifyへのwebhookがあれば外します
   （Settings > Webhooks）。残すとpush直後にも発火し、イメージ完成前の
   デプロイと二重デプロイが起きます。
3. GitHubのリポジトリSecrets（Settings > Secrets and variables > Actions）に
   `COOLIFY_WEBHOOK_URL`（CoolifyのWebhooks画面にあるmanual webhook URL。
   末尾は `/webhooks/source/github/events/manual`）と
   `COOLIFY_MANUAL_WEBHOOK_SECRET`（同じ画面にあるGitHub用webhook secret）を
   登録します。Coolify APIトークンは要りません。値はリポジトリへ書きません。
4. GHCRパッケージ2件を公開設定にするか、CoolifyにGHCR認証情報を登録します。
5. deployジョブがCloudflareで403になる場合は、CoolifyドメインのWAFルールで
   manual webhookパス（`/webhooks/source/github/events/manual`）を
   GitHub Actionsから許可します。secretがCoolify側と合わない場合や、
   ブランチ・リポジトリがアプリケーションと合わない場合も403になります。

切り戻しは、`coolify/compose.yaml` の両イメージタグを一時的に `latest` から前の
`sha-<コミット>` へ変えて再デプロイし、不要になったら戻します（マージコミットを
revertして、そのビルドを待つ方法もあります）。
切り戻しで `basis-data` ボリュームには触れないため、ワールドのデータはそのまま残ります。

各ボリューム、.env、worlds.conf をバックアップしてください。

## 制限事項

- ワールドの更新では、そのワールドに入っている人は切断されます。UDP セッションは
  新しいコンテナへ移りません。再起動後に入り直してください。
- WebSocket transport はイメージに含まれます。Caddy を使うには WEB_PLAYERS=yes と Compose profile web の両方が必要です。Coolify で caddy サービスの内部ポート 80 に各ドメインを割り当ててください。TLS は Coolify Proxy が 443 で終端するため、Caddy の 80/443 をホストに公開しません。
