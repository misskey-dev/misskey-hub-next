# CDN Configuration

We strongly recommend using a CDN such as [Cloudflare](https://www.cloudflare.com/) when publishing your Misskey server.

Using a CDN provides the following benefits

- Reduce server load by having static content cached
- Less exposure of the server's IP address which can mitigate DoS attacks, etc.

## Cache

The Misskey Client is completely static and does not require a server to operate. Thus, the entire Misskey Client can be cached by the CDN with the exception of the Misskey API which cannot be cached.

Please configure your CDN in the following way:

- Cache all requests except `/api/*`

:::tip

You don't have to purge cache when updating Misskey.

:::

さらに、CDNのデフォルト設定では、コンテンツのキャッシュ期間が1時間など、短い期間になっている場合があります。
アップロードされたカスタム絵文字のファイルなど、コンテンツの内容が変化することのないURLが効率的にキャッシュされるようにするため、キャッシュ期間をより伸ばすか(例えば短くとも1日以上)、MisskeyサーバーがHTTPレスポンスのヘッダーとして送信するキャッシュ期間指定をCDNが順守するような設定にすることを推奨します。

## CDNの追加機能について

CDNによっては、サーバーが送信するWebページ内容を最適化する機能(JavaScriptをminifyする等)が提供されている場合があります。
Misskeyは、既に最適化されており、それらの機能は益がないばかりか、Misskeyが利用するWeb仕様と互換性がないために不具合を発生させることがあります。
そのため、CDNの最適化内容にもよりますが、基本的にこれらの機能を使用することは推奨しません。

