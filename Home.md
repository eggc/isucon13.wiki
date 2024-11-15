# インフラ構成

最初の設定では、サーバーは一台しかない。インフラ構成的には下記のような感じ。
普通のブラウザの場合は名前解決はパブリックDNSにアクセスするので自分で名前解決とかしないけど
今回のアプリケーション構成ではブラウザに相当するエージェントが自分でサーバーに名前解決を要求する前提となってる。
なのでブラウザで動作確認するときは自前で名前解決するかDNSサーバ設定しないといけない。
ベンチマークの時はエージェントがDNSサーバへの名前解決リクエストを大量に飛ばしてくる。

```mermaid
graph TD
    subgraph User_Device[ベンチマーカー]
        User[ユーザー]
    end
    
    User -->|名前解決リクエスト| powerDNS
    User -->|HTTPSリクエスト| Nginx
    
    subgraph Server[サーバー]
        Nginx[Nginx]
        Rails[Puma]
        Vite[Viteでビルド済みjs]
        MySQL[MySQL]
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
sudo mysql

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

```mermaid
erDiagram
    users {
        BIGINT id PK
    }

    icons {
        BIGINT id PK
        BIGINT user_id FK
    }

    themes {
        BIGINT id PK
        BIGINT user_id FK
    }

    livestreams {
        BIGINT id PK
        BIGINT user_id FK
    }

    reservation_slots {
        BIGINT id PK
    }

    tags {
        BIGINT id PK
    }

    livestream_tags {
        BIGINT id PK
        BIGINT livestream_id FK
        BIGINT tag_id FK
    }

    livestream_viewers_history {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT livestream_id FK
    }

    livecomments {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT livestream_id FK
    }

    livecomment_reports {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT livestream_id FK
        BIGINT livecomment_id FK
    }

    ng_words {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT livestream_id FK
    }

    reactions {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT livestream_id FK
    }

    users ||--o| icons : has
    users ||--o| themes : has
    users ||--o| livestreams : has
    livestreams ||--o| livestream_tags : has
    tags ||--o| livestream_tags : has
    users ||--o| livestream_viewers_history : has
    livestreams ||--o| livestream_viewers_history : has
    users ||--o| livecomments : has
    livestreams ||--o| livecomments : has
    users ||--o| livecomment_reports : reports
    livestreams ||--o| livecomment_reports : has
    users ||--o| ng_words : has
    livestreams ||--o| ng_words : has
    users ||--o| reactions : reacts
    livestreams ||--o| reactions : has
```

# 案1

3台使う場合の案

```mermaid
graph TD
    subgraph User_Device[ベンチマーカー]
        User[ユーザー]
    end
    
    User -->|名前解決リクエスト| powerDNS
    User -->|HTTPSリクエスト| Nginx
    
    subgraph Server1
        Nginx
        Vite[Viteでビルド済みjs]
        MySQL1
        powerDNS
    end

    subgraph Server2
        Rails[Puma]
        memcached
    end

    subgraph Server3
        MySQL2
    end
    
    Nginx -->|APIリクエスト| Rails
    Nginx -->|静的ファイル配信| Vite
    powerDNS --> |isudns にアクセス|MySQL1
    Rails --> |isupipe にアクセス|MySQL2
    Rails --> memcached
```

静的ファイル配信とか DNS の負荷は大したことないなら Server1 でも Rails 動かした方がいい