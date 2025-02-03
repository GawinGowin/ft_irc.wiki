# ドメイン駆動設計(DDD)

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

## application
以下のサブディレクトリを持つことがある。
```
application/
├── use_case                # ユースケース（具体的な操作やフローを表現）
├── dto                     # DTO（データ転送用オブジェクト）
└── factory                 # ユースケースやDTOを生成するファクトリ（必要に応じて）
```
dto, factoryは必要に応じて必要

### use_case
  - dtoとfactoryが存在しない場合、applicationディレクトリとその役割は同一視される。
  - ユースケースは、アプリケーションが提供する具体的な操作や機能
  - ドメイン層のオブジェクト（エンティティ、値オブジェクト、ドメインサービス）を利用して処理を行う。
  - システムのビジネス的な動作のエントリポイント
  - 「何がしたいのか」
  - **domain** ディレクトリ内の要素に依存する

### dto
  - 外部のサービスとの通信に特化
  - ドメイン層のエンティティを通信に適した形に変形する等

### factory
  - ドメインオブジェクトそれ自体の生成にかかわるコード
  - 生成ロジックが複雑な場合などに使うことがある

## domain
以下のような例を考える
```
  └── /Domain
      ├── /Orders                  # 集約
      │   ├── Order.cpp             # 集約ルートのエンティティ
      │   ├── OrderLine.cpp         # エンティティ
      │   ├── IOrderRepository.cpp  # リポジトリインターフェース
      │   └── OrderService.cpp      # ビジネスロジック
      ├─ service/                  # ドメインサービス
      ├─ repository/               # リポジトリのインターフェース
      ├─ event/                    # ドメインイベント
      ├─                           # その他集約ルートやビジネスロジック

```
### 集約ルート
集約ルートはその集約のエントリポイントであり、その集約内の他のエンティティへのアクセスを管理します。

```cpp
// Order
namespace Domain.Orders
{
    public class Order
    {
        public Guid Id { get; private set; }
        public List<OrderLine> OrderLines { get; private set; }
        public decimal TotalAmount => OrderLines.Sum(ol => ol.TotalPrice);

        public Order(Guid id)
        {
            Id = id;
            OrderLines = new List<OrderLine>();
        }

        public void AddOrderLine(OrderLine orderLine)
        {
            // ビジネスロジック：追加前に検証するなどの処理
            OrderLines.Add(orderLine);
        }

        public void RemoveOrderLine(Guid orderLineId)
        {
            var orderLine = OrderLines.FirstOrDefault(ol => ol.Id == orderLineId);
            if (orderLine != null)
            {
                OrderLines.Remove(orderLine);
            }
        }
    }
}

```

### 値オブジェクト
オブジェクトの同一性ではなく、その値に注目して扱うオブジェクト
- 不変(**イミュータブル**)
- 変更する時は値のコピーを作って保存

### エンティティ
識別子によって一意に識別される、ドメインモデル内の主要なオブジェクト。
エンティティは、ビジネスロジックや状態を持ち、システム内での振る舞いやデータの整合性を管理します。<br>
例えば、「OrderLine」はエンティティ。<br>
- **集約ルートもしくはサービスを通じて操作される**
- 一意に識別 = IDをもつ
- 変更可能(**ミュータブル**)

```cpp
// OrderLine
namespace Domain.Orders
{
    public class OrderLine
    {
        public Guid Id { get; private set; }
        public string Product { get; private set; }
        public int Quantity { get; private set; }
        public decimal UnitPrice { get; private set; }
        
        public decimal TotalPrice => Quantity * UnitPrice;

        public OrderLine(Guid id, string product, int quantity, decimal unitPrice)
        {
            Id = id;
            Product = product;
            Quantity = quantity;
            UnitPrice = unitPrice;
        }

        public void UpdateQuantity(int newQuantity)
        {
            if (newQuantity < 0)
                throw new ArgumentException("Quantity cannot be negative");
            Quantity = newQuantity;
        }
    }
}
```

### service(ドメインサービス)
  - 例えばIDの重複チェックなどのバリデーション
  - ドメインサービスは外部システムに依存しない
  - 複数のエンティティや値オブジェクトにまたがるルールを司る
  - **ドメインサービスは、エンティティや値オブジェクトが持つべきではないビジネスロジックを担当する**
  - ビジネスロジックを含むサービスクラスもドメイン層内に配置され、集約ルートとやりとりを行います。
  - つまり、サービスではなく、集約ルートに実装するのもあり

```cpp
// OrderService
namespace Domain.Orders
{
    public class OrderService
    {
        private readonly IOrderRepository _orderRepository;

        public OrderService(IOrderRepository orderRepository)
        {
            _orderRepository = orderRepository;
        }

        public async Task CreateOrderAsync(Guid orderId)
        {
            // 新しい注文を作成
            var order = new Order(orderId);
            await _orderRepository.SaveAsync(order);
        }

        public async Task AddOrderLineToOrderAsync(Guid orderId, OrderLine orderLine)
        {
            // 注文を取得し、注文ラインを追加
            var order = await _orderRepository.GetByIdAsync(orderId);
            if (order == null)
            {
                throw new Exception("Order not found");
            }

            order.AddOrderLine(orderLine);
            await _orderRepository.SaveAsync(order);
        }

        public async Task RemoveOrderLineFromOrderAsync(Guid orderId, Guid orderLineId)
        {
            // 注文を取得し、注文ラインを削除
            var order = await _orderRepository.GetByIdAsync(orderId);
            if (order == null)
            {
                throw new Exception("Order not found");
            }

            order.RemoveOrderLine(orderLineId);
            await _orderRepository.SaveAsync(order);
        }
    }
}
```


### repository(リポジトリのインターフェース)
  - `application`層で実装されるような外部システムとの手続きのインターフェースのみを定義する

    ```tsx
    export interface OrderRepository {
        save(order: Order): Promise<void>;       // オーダーを保存する
        findById(orderId: OrderId): Promise<Order | null>; // IDで検索
        findAll(): Promise<Order[]>;            // すべてのオーダーを取得
    }
    ```

  - これを継承したものをapplicationで実装する

### ドメインイベント
  - いわゆる通知内容のオブジェクト      
    ```tsx
    export class OrderCreatedEvent {
        constructor(
            public readonly orderId: OrderId,
            public readonly createdAt: Date
        ) {}
    }
    ```

## Interfaceの命名に関して
例: アグリゲート(クラス: Server)の場合

1. 永続化に特化した場合
* IServerRepository
* ServerRepositoryInterface
* ServerPersistence
2. 操作管理や振る舞いを抽象化する場合
* IServerManager
* ServerService
* ServerHandler
3. 状態の読み出しやクエリ用のインターフェース
* IServerQuery
* ServerReader
* ServerView