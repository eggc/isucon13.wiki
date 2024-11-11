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
        VARCHAR name
        VARCHAR display_name
        VARCHAR password
        TEXT description
    }

    icons {
        BIGINT id PK
        BIGINT user_id FK
        LONGBLOB image
    }

    themes {
        BIGINT id PK
        BIGINT user_id FK
        BOOLEAN dark_mode
    }

    livestreams {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR title
        TEXT description
        VARCHAR playlist_url
        VARCHAR thumbnail_url
        BIGINT start_at
        BIGINT end_at
    }

    reservation_slots {
        BIGINT id PK
        BIGINT slot
        BIGINT start_at
        BIGINT end_at
    }

    tags {
        BIGINT id PK
        VARCHAR name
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
        BIGINT created_at
    }

    livecomments {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT livestream_id FK
        VARCHAR comment
        BIGINT tip
        BIGINT created_at
    }

    livecomment_reports {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT livestream_id FK
        BIGINT livecomment_id FK
        BIGINT created_at
    }

    ng_words {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT livestream_id FK
        VARCHAR word
        BIGINT created_at
    }

    reactions {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT livestream_id FK
        VARCHAR emoji_name
        BIGINT created_at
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