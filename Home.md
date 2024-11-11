# インフラ構成

最初の設定では、サーバーは一台しかない。インフラ構成的には下記のような感じ。
普通のブラウザの場合は名前解決はパブリックDNSにアクセスするので自分で名前解決とかしないけど
今回のアプリケーション構成ではブラウザに相当するエージェントが自分でサーバーに名前解決を要求する前提となってる。
なのでブラウザで動作確認するときは自前で名前解決するかDNSサーバ設定しないといけない。
ベンチマークの時はエージェントがDNSサーバへの名前解決リクエストを大量に飛ばしてくる。

```mermaid
graph TD
    subgraph User_Device[ユーザエージェント]
        User[ユーザー]
    end
    
    User -->|名前解決リクエスト| powerDNS
    User -->|HTTPSリクエスト| Nginx
    
    subgraph Server[サーバー]
        Nginx[Nginx]
        Rails[Rails API サーバー]
        Vite[Viteでビルド済みjs]
        MySQL[MySQL データベース]
        powerDNS
    end
    
    Nginx -->|APIリクエスト| Rails
    Nginx -->|静的ファイル配信| Vite
    Rails --> |isupipe にアクセス|MySQL
    powerDNS --> |isudns にアクセス|MySQL
```

HTTPS リクエストのドメインはユーザページごとにサブドメインを持っている。
サブドメインの場合、*.u.isucon.local 全部を同じサーバーに振り分けるのではまずいのだろうか？
DNS水攻めとかに弱くなるのかもしれない。

URL | 内容
-- | --
https://pipe.u.isucon.local/ | ホーム画面
https://test001.u.isucon.local/user | test001 のユーザ画面
https://nanami970.u.isucon.local/watch/7839 | nanami970 の動画

# データベーススキーマ

```
# 環境変数ロード
export $(grep -v '^#' env.sh | xargs)

mysql -u $ISUCON13_MYSQL_DIALCONFIG_USER -P $ISUCON13_MYSQL_DIALCONFIG_PORT -h $ISUCON13_MYSQL_DIALCONFIG_ADDRESS -p${ISUCON13_MYSQL_DIALCONFIG_PASSWORD:-isucon}

show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| isudns             |
| isupipe            |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
6 rows in set (0.02 sec)
```