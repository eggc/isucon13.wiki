サーバーは一台しかない。インフラ構成的には下記のような感じ。

```mermaid
graph TD
    subgraph User_Device[ブラウザ]
        User[ユーザー]
    end
    
    User -->|HTTPSリクエスト| Nginx
    
    subgraph Server[サーバー]
        Nginx[Nginx]
        Rails[Rails API サーバー]
        Vite[Viteでビルド済みjs]
        MySQL[MySQL データベース]
    end
    
    Nginx -->|APIリクエスト| Rails
    Nginx -->|静的ファイル配信| Vite
    Rails -->|DBクエリ| MySQL
```