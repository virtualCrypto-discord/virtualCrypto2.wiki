[OpenID Connect Dynamic Client Registration 1.0 incorporating errata set 1](https://openid.net/specs/openid-connect-registration-1_0.html)をベースに仕立て上げました。
読まなくても利用できますが読むと助けになることがあるかもしれません。

`/application register`を用いて、Clientを登録します。  
TODO: コマンド名これで大丈夫ですか?

パラメータを示します。


* refresh_token
  * refresh_tokenを使用するかどうかです。
  * 省略した場合refresh_tokenは使用できません。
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