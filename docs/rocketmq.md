RocketMQ 备忘清单
===

这是一份 [Apache RocketMQ](https://rocketmq.apache.org/zh/) 5.x 的快速参考备忘单，包含启动服务、`mqadmin` 管理命令以及 Java 客户端收发消息的常用写法。

入门
---

### 核心概念
<!--rehype:wrap-class=row-span-2-->

| 名称 | 说明 |
| :- | :- |
| `NameServer` | 路由注册中心，保存 Broker 地址 |
| `Broker` | 存储并投递消息 |
| `Proxy` | 5.x 新增，处理 gRPC 客户端请求 |
| `Topic` | 主题，消息的分类 |
| `MessageQueue` | 主题下的队列，存储与并行消费的单位 |
| `Tag` | 标签，用于同一主题内过滤 |
| `Key` | 业务标识，用于查询消息 |
| `Producer` | 生产者 |
| `Consumer Group` | 消费者分组，组内消费者分摊消息 |
<!--rehype:className=style-list-->

### 启动服务
<!--rehype:wrap-class=row-span-2-->

```bash
# 需要 64 位系统与 JDK 1.8+
$ cd rocketmq-all-5.*-bin-release

# 1. 启动 NameServer
$ nohup sh bin/mqnamesrv &
$ tail -f ~/logs/rocketmqlogs/namesrv.log

# 2. 启动 Broker 与 Proxy
$ nohup sh bin/mqbroker -n localhost:9876 \
  --enable-proxy &
$ tail -f ~/logs/rocketmqlogs/proxy.log
```

### 关闭服务

```bash
$ sh bin/mqshutdown broker
$ sh bin/mqshutdown namesrv
```

### 默认端口

| 端口 | 说明 |
| :- | :- |
| `9876` | NameServer |
| `10911` | Broker（Remoting 协议） |
| `8081` | Proxy（gRPC 协议，5.x 客户端） |
| `8080` | Proxy（Remoting 协议） |
<!--rehype:className=left-align-->

### 收发测试

```bash
$ export NAMESRV_ADDR=localhost:9876
$ sh bin/tools.sh \
  org.apache.rocketmq.example.quickstart.Producer
$ sh bin/tools.sh \
  org.apache.rocketmq.example.quickstart.Consumer
```

mqadmin 命令
---

### 主题管理
<!--rehype:wrap-class=col-span-2 row-span-2-->

```bash
# 创建或更新主题
$ sh bin/mqadmin updateTopic -n localhost:9876 -c DefaultCluster -t TestTopic
# 创建顺序消息主题
$ sh bin/mqadmin updateTopic -n localhost:9876 -c DefaultCluster -t OrderTopic \
  -o true -a +message.type=FIFO
# 创建延时消息主题
$ sh bin/mqadmin updateTopic -n localhost:9876 -c DefaultCluster -t DelayTopic \
  -a +message.type=DELAY
# 创建事务消息主题
$ sh bin/mqadmin updateTopic -n localhost:9876 -c DefaultCluster -t TxTopic \
  -a +message.type=TRANSACTION
# 主题列表、路由、统计
$ sh bin/mqadmin topicList -n localhost:9876
$ sh bin/mqadmin topicRoute -n localhost:9876 -t TestTopic
$ sh bin/mqadmin topicStatus -n localhost:9876 -t TestTopic
# 删除主题
$ sh bin/mqadmin deleteTopic -n localhost:9876 -c DefaultCluster -t TestTopic
```

### 集群状态

```bash
$ sh bin/mqadmin clusterList -n localhost:9876
$ sh bin/mqadmin brokerStatus \
  -n localhost:9876 -b localhost:10911
```

### 常用选项

| 选项 | 说明 |
| :- | :- |
| `-n` | NameServer 地址，多个用 `;` 分隔 |
| `-c` | 集群名称 |
| `-b` | Broker 地址 |
| `-t` | 主题名称 |
| `-g` | 消费者分组 |
<!--rehype:className=left-align-->

### 消费者分组
<!--rehype:wrap-class=col-span-2-->

```bash
# 创建或更新分组
$ sh bin/mqadmin updateSubGroup -n localhost:9876 -c DefaultCluster -g TestGroup
# 查看消费进度与堆积
$ sh bin/mqadmin consumerProgress -n localhost:9876 -g TestGroup
# 查看在线的消费者
$ sh bin/mqadmin consumerConnection -n localhost:9876 -g TestGroup
# 按时间重置消费位点
$ sh bin/mqadmin resetOffsetByTime -n localhost:9876 -g TestGroup -t TestTopic -s now
```

### 查询消息

```bash
# 按消息 ID
$ sh bin/mqadmin queryMsgById \
  -n localhost:9876 -t TestTopic -i 消息ID
# 按 Key
$ sh bin/mqadmin queryMsgByKey \
  -n localhost:9876 -t TestTopic -k 业务Key
```

消息类型
---

### 类型对比
<!--rehype:wrap-class=col-span-2-->

| 类型 | `message.type` | 特点 | 场景 |
| :- | :- | :- | :- |
| 普通消息 | `NORMAL` | 消息之间相互独立 | 解耦、异步 |
| 顺序消息 | `FIFO` | 同一消息组内按发送顺序消费 | 订单状态流转 |
| 延时消息 | `DELAY` | 到指定时间后才可消费 | 超时关闭订单 |
| 事务消息 | `TRANSACTION` | 与本地事务保持最终一致 | 跨系统数据一致 |
<!--rehype:className=left-align-->

从 5.0 起，消息类型应与主题的 `message.type` 一致

### 消费重试

| 名称 | 说明 |
| :- | :- |
| `%RETRY%分组名` | 重试主题 |
| `%DLQ%分组名` | 死信主题 |
| `16` | 默认最大重试次数 |
<!--rehype:className=left-align-->

超过最大重试次数的消息进入死信主题，消费逻辑需自行保证幂等

Java 客户端 (5.x)
---

### 添加依赖

```xml
<dependency>
  <groupId>org.apache.rocketmq</groupId>
  <artifactId>rocketmq-client-java</artifactId>
  <version>${rocketmq-client-java-version}</version>
</dependency>
```

### 发送普通消息
<!--rehype:wrap-class=col-span-2 row-span-2-->

```java
ClientServiceProvider provider = ClientServiceProvider.loadService();
ClientConfiguration configuration = ClientConfiguration.newBuilder()
    // Proxy 地址，不是 NameServer 地址
    .setEndpoints("localhost:8081")
    .build();

Producer producer = provider.newProducerBuilder()
    .setTopics("TestTopic")
    .setClientConfiguration(configuration)
    .build();

Message message = provider.newMessageBuilder()
    .setTopic("TestTopic")
    .setTag("TagA")
    .setKeys("order-1001")
    .setBody("你好".getBytes(StandardCharsets.UTF_8))
    .build();

SendReceipt receipt = producer.send(message);
System.out.println(receipt.getMessageId());
```

### 顺序与延时消息

```java
// 顺序消息：同一消息组内有序
provider.newMessageBuilder()
    .setTopic("OrderTopic")
    .setMessageGroup("order-1001")
    .setBody(body)
    .build();

// 延时消息：10 分钟后投递
provider.newMessageBuilder()
    .setTopic("DelayTopic")
    .setDeliveryTimestamp(
        System.currentTimeMillis()
        + Duration.ofMinutes(10).toMillis())
    .setBody(body)
    .build();
```

### 消费消息 (PushConsumer)
<!--rehype:wrap-class=col-span-2-->

```java
FilterExpression filter = new FilterExpression("TagA || TagB", FilterExpressionType.TAG);

PushConsumer consumer = provider.newPushConsumerBuilder()
    .setClientConfiguration(configuration)
    .setConsumerGroup("TestGroup")
    .setSubscriptionExpressions(Collections.singletonMap("TestTopic", filter))
    .setMessageListener(messageView -> {
        System.out.println(messageView.getMessageId());
        // 返回 FAILURE 或抛出异常会触发重试
        return ConsumeResult.SUCCESS;
    })
    .build();
```

### 主动拉取 (SimpleConsumer)

```java
SimpleConsumer consumer = provider
    .newSimpleConsumerBuilder()
    .setClientConfiguration(configuration)
    .setConsumerGroup("TestGroup")
    .setAwaitDuration(Duration.ofSeconds(30))
    .setSubscriptionExpressions(
        Collections.singletonMap("TestTopic", filter))
    .build();

// 最多取 16 条，15 秒内未确认会再次投递
for (MessageView m : consumer.receive(
        16, Duration.ofSeconds(15))) {
    consumer.ack(m);
}
```

### 事务消息
<!--rehype:wrap-class=col-span-2-->

```java
Producer producer = provider.newProducerBuilder()
    .setClientConfiguration(configuration)
    .setTopics("TxTopic")
    // 服务端回查：根据本地事务结果返回 COMMIT 或 ROLLBACK
    .setTransactionChecker(view -> TransactionResolution.COMMIT)
    .build();

Transaction transaction = producer.beginTransaction();
producer.send(message, transaction);
try {
    // 执行本地事务
    transaction.commit();
} catch (Exception e) {
    transaction.rollback();
}
```

### 过滤方式

```java
// 按标签
new FilterExpression("TagA || TagB",
    FilterExpressionType.TAG);

// 按属性（SQL92）
// Broker 需开启 enablePropertyFilter=true
new FilterExpression(
    "region = 'hangzhou' AND price > 100",
    FilterExpressionType.SQL92);
```

另见
---

- [RocketMQ 官方文档](https://rocketmq.apache.org/zh/docs/) _(rocketmq.apache.org)_
- [RocketMQ 客户端](https://github.com/apache/rocketmq-clients) _(github.com)_
- [RocketMQ Dashboard](https://github.com/apache/rocketmq-dashboard) _(github.com)_
