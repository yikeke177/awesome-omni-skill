# CONTEXT.md 格式

## 结构

```md
# {上下文名称}

{用一两句话描述这个上下文是什么，以及它存在的原因。}

## Language

**Order**:
{用一两句话对这个术语进行定义}
_Avoid_: Purchase, transaction

**Invoice**:
A request for payment sent to a customer after delivery.
_Avoid_: Bill, payment request

**Customer**:
A person or organization that places orders.
_Avoid_: Client, buyer, account
```

## 规则

- **要有明确的取舍。** 当同一个概念有多种词汇可选时，选择最合适的一个，并在 `_Avoid_` 下列出其他备选词。
- **定义要简洁。** 最多一到两句话。重点定义它“是什么”，而不是“它做什么”。
- **只包含这个项目上下文特有的术语。** 一般编程概念（如超时、错误类型、工具函数模式）不应出现在这里，即使项目中大量使用也一样。在添加术语前，先问自己：这是这个上下文特有的概念，还是通用编程概念？只有前者才适合收录。
- **当自然形成主题簇时，使用子标题分组。** 如果所有术语都属于同一个紧密相关的领域，也可以使用平铺列表。

## 单上下文仓库与多上下文仓库

**单上下文仓库（大多数仓库）：** 仓库根目录下只有一个 `CONTEXT.md`。

**多上下文仓库：** 仓库根目录下的 `CONTEXT-MAP.md` 会列出各个上下文所在位置，以及它们之间的关系：

```md
# Context Map

## Contexts

- [Ordering](./src/ordering/CONTEXT.md) — 接收并跟踪客户订单
- [Billing](./src/billing/CONTEXT.md) — 生成发票并处理支付
- [Fulfillment](./src/fulfillment/CONTEXT.md) — 管理仓库拣货和发货

## Relationships

- **Ordering → Fulfillment**: Ordering 发出 `OrderPlaced` 事件；Fulfillment 消费该事件以开始拣货
- **Fulfillment → Billing**: Fulfillment 发出 `ShipmentDispatched` 事件；Billing 消费该事件以生成发票
- **Ordering ↔ Billing**: 共享 `CustomerId` 和 `Money` 的类型定义
```

技能会根据情况推断应该采用哪种结构：

- 如果存在 `CONTEXT-MAP.md`，就读取它来找到各个上下文
- 如果只有根目录下的 `CONTEXT.md`，则说明是单上下文仓库
- 如果两者都不存在，则在第一次解析术语时，按需创建根目录下的 `CONTEXT.md`

当存在多个上下文时，要推断当前主题与哪个上下文最相关；如果无法确定，就向用户提问。
