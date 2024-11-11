# インフラ構成

最初の設定では、サーバーは一台しかない。インフラ構成的には下記のような感じ。

```mermaid
graph TD
    subgraph User_Device[ブラウザ]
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
    Rails -->|DBクエリ| MySQL
```

HTTPS リクエストのドメインはユーザページごとにサブドメインを持っている。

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