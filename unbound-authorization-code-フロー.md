これはRFC6749のauthorization codeフローに強く影響を受けて作成されている。

クライアントはユーザーからcodeを受け取った場合、速やかにトークンエンドポイントへ対して、codeを提示し、アクセストークンと、利用する場合はリフレッシュトークンを受け取らなければならない。  
codeは一度利用すると無効化される。万が一、トークンエンドポイントに対して、二度同じcodeが提示された場合それに紐づくすべてのtokenは失効する。

codeはclientに紐付けられていないゆえに、このフローにおいてはclientはクライアント認証を利用する必要がある。  
virtualCryptoはBasic認証を使用する。  
リクエストは以下のパラメータを含み、`application/x-www-form-urlencoded`を用いてサーバーに送信される。

* grant_type
  * `unbound_authorization_code`でなければならない。
* code
  * ユーザーから受け取ったcode