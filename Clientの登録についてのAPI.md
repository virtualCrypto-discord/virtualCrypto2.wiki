[OpenID Connect Dynamic Client Registration 1.0 incorporating errata set 1](https://openid.net/specs/openid-connect-registration-1_0.html)をベースに仕立て上げました。
読まなくても利用できますが読むと助けになることがあるかもしれません。

Personal Access Tokenを使用して  
TODO: 適当なURL  
へ登録リクエストをJSON形式で送信してください。

使用可能なパラメータを示します。

* redirect_uris
  * authorizationエンドポイントから認証後にどこへリダイレクトするかの設定です。
  * 空の配列を指定する必要があります。
    * redirect_uriを使用しないにもかかわらず前述の仕様では必須とされているためです。
* response_types
  * authorizationエンドポイントからどのような情報を返却するかの設定です。
  * 空の配列を指定する必要があります。
  * redirect_uriを使用しないため不要ですが`["code"]`が前述の仕様ではデフォルトとされているためです。
* grant_types
  * トークンエンドポイントへどのようなリクエストを投げるかの設定です。
  * `"unbound_authorization_code"`を含む必要があります。
    * 前述の仕様ではauthorization_codeがデフォルトとされていますがauthorization_codeとはclient_idに結び付けられていないcodeが発行される点で異なるためべつのgrant_typeを用意しました。
    * unbound_authorization_codeはvirtualCryptoの拡張です。
  * また、refresh tokenを使用する場合は`"refresh_token"`も含めなければなりません。
* application_type
  * アプリケーションの種類の設定です。
  * `"native"`を指定する必要があります。
* client_name
  * アプリケーション名の設定です。
  * 任意ですが指定することが望ましいです。
  * TODO: いい感じの制限
* client_uri
  * アプリケーションのwebsiteへのリンクです。
  * 任意です。
  * httpsスキームまたはhttpスキームが使用できます。
  * TODO: 字数制限
* logo_uri
  * アプリケーションのアイコンの設定です。
  * 任意ですが指定することが望ましいです。
  * httpsスキームとdataスキームが使用できます。
  * TODO: 字数制限
* discord_support_server_invite_slug
  * discordの招待リンクの末尾です。
  * 任意です。
  * これはvirtualCryptoの拡張です。