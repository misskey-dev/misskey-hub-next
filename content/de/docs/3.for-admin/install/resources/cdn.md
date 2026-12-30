# CDN-Einstellungen

Bei der Veröffentlichung eines Misskey-Servers wird dringend empfohlen, ein CDN wie [Cloudflare](https://www.cloudflare.com/) zu verwenden.

Durch die Verwendung eines CDN ergeben sich die folgenden Vorteile:

- Durch das Cachen von statischen Inhalten kann die Serverlast reduziert werden
- Durch die Verschleierung der Server-IP-Adresse wird das Risiko von DoS-Angriffen verringert

## Zwischenspeicher

Misskey Web ist komplett statisch und benötigt keinen Server zum Betrieb. Daher kann der gesamte Misskey-Webinhalt von einem CDN gecacht werden.
Die Misskey-API kann jedoch nicht gecacht werden.

Bitte führe die folgenden Einstellungen für das CDN durch:

- Alle Anfragen außer `/api/*` cachen.

:::tip

Es ist nicht notwendig, den Cache zu leeren, wenn Misskey aktualisiert wird..

:::

さらに、CDNのデフォルト設定では、コンテンツのキャッシュ期間が1時間など、短い期間になっている場合があります。
アップロードされたカスタム絵文字のファイルなど、コンテンツの内容が変化することのないURLが効率的にキャッシュされるようにするため、キャッシュ期間をより伸ばすか(例えば短くとも1日以上)、MisskeyサーバーがHTTPレスポンスのヘッダーとして送信するキャッシュ期間指定をCDNが順守するような設定にすることを推奨します。

## CDNの追加機能について

CDNによっては、サーバーが送信するWebページ内容を最適化する機能(JavaScriptをminifyする等)が提供されている場合があります。
Misskeyは、既に最適化されており、それらの機能は益がないばかりか、Misskeyが利用するWeb仕様と互換性がないために不具合を発生させることがあります。
そのため、CDNの最適化内容にもよりますが、基本的にこれらの機能を使用することは推奨しません。

