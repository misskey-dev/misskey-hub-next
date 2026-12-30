# Configuración CDN

Recomendamos encarecidamente el uso de un CDN como [Cloudflare](https://www.cloudflare.com/) al publicar tu servidor Misskey.

El uso de una CDN ofrece las siguientes ventajas

- Reducir la carga del servidor almacenando en caché el contenido estático
- Menor exposición de la dirección IP del servidor, lo que puede mitigar ataques DoS, etc.

## Caché

El Cliente Misskey es completamente estático y no requiere un servidor para funcionar. Por lo tanto, todo el Cliente Misskey puede ser almacenado en caché por la CDN con la excepción de la API Misskey que no puede ser almacenada en caché.

Por favor configura tu CDN de la siguiente manera:

- Cachea todas las peticiones excepto `/api/*`

:::tip

No es necesario purgar la caché al actualizar Misskey.

:::

さらに、CDNのデフォルト設定では、コンテンツのキャッシュ期間が1時間など、短い期間になっている場合があります。
アップロードされたカスタム絵文字のファイルなど、コンテンツの内容が変化することのないURLが効率的にキャッシュされるようにするため、キャッシュ期間をより伸ばすか(例えば短くとも1日以上)、MisskeyサーバーがHTTPレスポンスのヘッダーとして送信するキャッシュ期間指定をCDNが順守するような設定にすることを推奨します。

## CDNの追加機能について

CDNによっては、サーバーが送信するWebページ内容を最適化する機能(JavaScriptをminifyする等)が提供されている場合があります。
Misskeyは、既に最適化されており、それらの機能は益がないばかりか、Misskeyが利用するWeb仕様と互換性がないために不具合を発生させることがあります。
そのため、CDNの最適化内容にもよりますが、基本的にこれらの機能を使用することは推奨しません。

