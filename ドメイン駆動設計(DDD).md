DDDにおけるディレクトリ構造として、大きく4つのディレクトリに分かれた構造を持つ

```
.
├── application
├── domain
├── infra
└── interface
```

今回のリポジトリでは`/pkg`以下がこのディレクトリ構造を持つ

> [!NOTE]
> 以下の要素はあくまで例であり、これに必ずしも従う必要はない

# applicationディレクトリ
以下のサブディレクトリを持つことがある。
```
application/
├── use_case                # ユースケース（具体的な操作やフローを表現）
├── dto                     # DTO（データ転送用オブジェクト）
└── factory                 # ユースケースやDTOを生成するファクトリ（必要に応じて）
```
dto, factoryは必要に応じて必要

- use_case
  - dtoとfactoryが存在しない場合、applicationディレクトリとその役割は同一視される。
  - ユースケースは、アプリケーションが提供する具体的な操作や機能
  - ドメイン層のオブジェクト（エンティティ、値オブジェクト、ドメインサービス）を利用して処理を行う。
  - システムのビジネス的な動作のエントリポイント
  - 「何がしたいのか」
  - **domain** ディレクトリ内の要素に依存する

- dto
  - 外部のサービスとの通信に特化
  - ドメイン層のエンティティを通信に適した形に変形する等

- factory
  - ドメインオブジェクトそれ自体の生成にかかわるコード
  - 生成ロジックが複雑な場合などに使うことがある

# domain
```
domain/
│   ├─ model              # ドメインモデル（エンティティ、値オブジェクト）
│   │   ├─ # エンティティ
│   │   ├─ # 値オブジェクト
│   ├─ service            # ドメインサービス
│   ├─ repository         # リポジトリのインターフェース
│   ├─ event              # ドメインイベント
│   ├─ # 集約ルートやビジネスロジックもここに含まれる
```

- service(ドメインサービス)
  - 例えばIDの重複チェックなどのバリデーション
  - ドメインサービスは外部システムに依存しない
  - 複数のエンティティや値オブジェクトにまたがるルールを司る

- repository(リポジトリのインターフェース)
  - `infrastructure`層で実装されるような外部システムとの手続きのインターフェースのみを定義する

    ```tsx
    export interface OrderRepository {
        save(order: Order): Promise<void>;       // オーダーを保存する
        findById(orderId: OrderId): Promise<Order | null>; // IDで検索
        findAll(): Promise<Order[]>;            // すべてのオーダーを取得
    }
    ```

  - これを継承したものをinfrastructureで実装する

- ドメインイベント
  - いわゆる通知内容のオブジェクト      
    ```tsx
    export class OrderCreatedEvent {
        constructor(
            public readonly orderId: OrderId,
            public readonly createdAt: Date
        ) {}
    }
    ```