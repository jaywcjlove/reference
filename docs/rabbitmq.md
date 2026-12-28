RabbitMQ 备忘清单
===

这是一份 [RabbitMQ](https://www.rabbitmq.com/docs) 消息队列的快速参考备忘单，包含安装、命令行管理、交换机、队列以及消息确认的常用写法。

入门
---

### 核心概念
<!--rehype:wrap-class=row-span-2-->

| 名称 | 说明 |
| :- | :- |
| `Producer` | 生产者，发送消息 |
| `Consumer` | 消费者，接收消息 |
| `Exchange` | 交换机，按规则把消息路由到队列 |
| `Queue` | 队列，存储消息 |
| `Binding` | 交换机与队列之间的绑定关系 |
| `Routing Key` | 路由键，交换机据此选择队列 |
| `Connection` | 客户端与服务器的 TCP 连接 |
| `Channel` | 连接内的轻量级信道，大部分操作在此完成 |
| `Virtual Host` | 虚拟主机，隔离交换机、队列和权限 |
<!--rehype:className=style-list-->

### Docker 启动

```bash
$ docker run -d --name rabbitmq \
  -p 5672:5672 \
  -p 15672:15672 \
  rabbitmq:4-management
```

管理界面 <http://localhost:15672>，默认账号密码均为 `guest`（仅允许从本机登录）

### 默认端口

| 端口 | 说明 |
| :- | :- |
| `5672` | AMQP 0-9-1 与 AMQP 1.0 |
| `5671` | AMQP（TLS） |
| `15672` | 管理界面与 HTTP API |
| `15692` | Prometheus 指标 |
| `4369` | epmd，节点发现 |
| `25672` | 节点间与命令行工具通信 |
<!--rehype:className=left-align-->

### 客户端安装

```bash
# Python
$ pip install pika
# Node.js
$ npm install amqplib
# Go
$ go get github.com/rabbitmq/amqp091-go
```

### 连接地址

```bash
amqp://用户名:密码@主机:端口/虚拟主机
# 默认虚拟主机 / 需要写成 %2F
amqp://guest:guest@localhost:5672/%2F
```

命令行管理
---

### 服务与节点

```bash
# 查看节点状态
$ rabbitmqctl status
# 查看集群状态
$ rabbitmqctl cluster_status
# 停止 / 启动应用（不退出 Erlang 节点）
$ rabbitmqctl stop_app
$ rabbitmqctl start_app
# 检查节点是否正常运行
$ rabbitmq-diagnostics check_running
```

### 用户与权限

```bash
$ rabbitmqctl list_users
$ rabbitmqctl add_user admin 密码
$ rabbitmqctl change_password admin 新密码
$ rabbitmqctl set_user_tags admin administrator
# 依次为 配置、写、读 权限的正则
$ rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
$ rabbitmqctl delete_user guest
```

### 虚拟主机

```bash
$ rabbitmqctl list_vhosts
$ rabbitmqctl add_vhost dev
$ rabbitmqctl delete_vhost dev
$ rabbitmqctl list_permissions -p dev
```

### 查看运行情况
<!--rehype:wrap-class=col-span-2-->

```bash
# 队列名称、待投递数、未确认数、消费者数
$ rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers
$ rabbitmqctl list_exchanges name type durable
$ rabbitmqctl list_bindings
$ rabbitmqctl list_connections name user state
$ rabbitmqctl list_consumers
```

### 清空与删除队列

```bash
# 清空队列中的消息
$ rabbitmqctl purge_queue tasks
# 删除队列
$ rabbitmqctl delete_queue tasks
```

### 插件

```bash
$ rabbitmq-plugins list
$ rabbitmq-plugins enable rabbitmq_management
$ rabbitmq-plugins disable rabbitmq_management
```

### 策略
<!--rehype:wrap-class=col-span-2-->

```bash
# 名称以 cache. 开头的队列：消息 60 秒过期，最多 1000 条
$ rabbitmqctl set_policy cache-limit "^cache\." \
  '{"message-ttl":60000,"max-length":1000}' \
  --apply-to queues
$ rabbitmqctl list_policies
$ rabbitmqctl clear_policy cache-limit
```

交换机
---

### 交换机类型
<!--rehype:wrap-class=col-span-2-->

| 类型 | 路由规则 | 场景 |
| :- | :- | :- |
| `direct` | 路由键与绑定键完全相同 | 按级别、类型分发 |
| `fanout` | 忽略路由键，发给所有绑定的队列 | 广播 |
| `topic` | 路由键与通配符模式匹配 | 多维度订阅 |
| `headers` | 根据消息头匹配，忽略路由键 | 按属性分发 |
| 默认 `""` | 路由键等于队列名 | 直接发送到队列 |
<!--rehype:className=left-align-->

### topic 通配符

| 模式 | 说明 |
| :- | :- |
| `*` | 匹配一个单词 |
| `#` | 匹配零个或多个单词 |
| `*.error` | 匹配 `app.error`，不匹配 `app.db.error` |
| `app.#` | 匹配 `app`、`app.error`、`app.db.error` |
<!--rehype:className=left-align-->

### 发布订阅 (fanout)
<!--rehype:wrap-class=row-span-2-->

```python
import pika

connection = pika.BlockingConnection(
    pika.ConnectionParameters('localhost'))
channel = connection.channel()

channel.exchange_declare(
    exchange='logs', exchange_type='fanout')

# 临时队列：名称由服务器生成，连接断开后删除
result = channel.queue_declare(
    queue='', exclusive=True)
channel.queue_bind(
    exchange='logs', queue=result.method.queue)

channel.basic_publish(
    exchange='logs', routing_key='', body='广播消息')
```

### 主题订阅 (topic)
<!--rehype:wrap-class=col-span-2-->

```python
channel.exchange_declare(exchange='events', exchange_type='topic')
channel.queue_declare(queue='errors', durable=True)
channel.queue_bind(exchange='events', queue='errors', routing_key='#.error')

channel.basic_publish(exchange='events', routing_key='app.db.error', body='连接失败')
```

收发消息
---

### 生产者 (Python)
<!--rehype:wrap-class=row-span-2-->

```python
import pika

connection = pika.BlockingConnection(
    pika.ConnectionParameters('localhost'))
channel = connection.channel()

# durable：队列在服务器重启后保留
channel.queue_declare(queue='tasks', durable=True)

channel.basic_publish(
    exchange='',
    routing_key='tasks',
    body='你好',
    properties=pika.BasicProperties(
        # 消息写入磁盘
        delivery_mode=pika.DeliveryMode.Persistent
    ))

connection.close()
```

### 消费者 (Python)
<!--rehype:wrap-class=row-span-2-->

```python
import pika

connection = pika.BlockingConnection(
    pika.ConnectionParameters('localhost'))
channel = connection.channel()
channel.queue_declare(queue='tasks', durable=True)

def callback(ch, method, properties, body):
    print(body.decode())
    # 处理完成后再确认
    ch.basic_ack(delivery_tag=method.delivery_tag)

# 每个消费者最多同时持有 1 条未确认消息
channel.basic_qos(prefetch_count=1)
channel.basic_consume(
    queue='tasks', on_message_callback=callback)
channel.start_consuming()
```

### 生产者 (Node.js)

```js
import amqp from 'amqplib'

const conn = await amqp.connect('amqp://localhost')
const ch = await conn.createChannel()

await ch.assertQueue('tasks', { durable: true })
ch.sendToQueue('tasks', Buffer.from('你好'), {
  persistent: true
})

await ch.close()
await conn.close()
```

### 消费者 (Node.js)

```js
import amqp from 'amqplib'

const conn = await amqp.connect('amqp://localhost')
const ch = await conn.createChannel()

await ch.assertQueue('tasks', { durable: true })
await ch.prefetch(1)
await ch.consume('tasks', (msg) => {
  if (msg === null) return
  console.log(msg.content.toString())
  ch.ack(msg)
})
```

可靠性
---

### 消息确认

| 方法 | 说明 |
| :- | :- |
| `basic_ack` | 确认成功，消息从队列删除 |
| `basic_nack` | 拒绝一条或多条消息 |
| `basic_reject` | 拒绝一条消息 |
| `requeue=True` | 重新放回队列 |
| `requeue=False` | 丢弃，或转入死信交换机 |
<!--rehype:className=left-align-->

消费者断开连接时，未确认的消息会自动重新入队

### 发布确认

```python
channel.confirm_delivery()

try:
    channel.basic_publish(
        exchange='', routing_key='tasks',
        body='你好', mandatory=True)
except pika.exceptions.UnroutableError:
    print('没有队列能接收该消息')
except pika.exceptions.NackError:
    print('服务器拒绝了该消息')
```

### 死信队列

```python
channel.exchange_declare(
    exchange='dlx', exchange_type='direct')
channel.queue_declare(queue='dead', durable=True)
channel.queue_bind(
    exchange='dlx', queue='dead',
    routing_key='tasks')

channel.queue_declare(
    queue='tasks', durable=True,
    arguments={'x-dead-letter-exchange': 'dlx'})
```

消息被拒绝且不重新入队、过期、或队列超长时进入死信交换机

### 队列参数
<!--rehype:wrap-class=col-span-2-->

| 参数 | 说明 |
| :- | :- |
| `x-queue-type` | 队列类型：`classic`、`quorum`、`stream` |
| `x-message-ttl` | 消息过期时间（毫秒） |
| `x-expires` | 队列闲置多久后删除（毫秒） |
| `x-max-length` | 最多保存的消息条数 |
| `x-overflow` | 超长时的处理：`drop-head`、`reject-publish` |
| `x-dead-letter-exchange` | 死信交换机 |
| `x-dead-letter-routing-key` | 死信的路由键，默认沿用原路由键 |
| `x-single-active-consumer` | 同一时间只有一个消费者接收消息 |
<!--rehype:className=style-list-->

### 仲裁队列

```python
# 多副本队列，适合需要高可用的场景
channel.queue_declare(
    queue='orders',
    durable=True,
    arguments={
        'x-queue-type': 'quorum',
        'x-delivery-limit': 5
    })
```

投递超过 `x-delivery-limit` 次的消息会被丢弃或转入死信交换机

另见
---

- [RabbitMQ 官方文档](https://www.rabbitmq.com/docs) _(rabbitmq.com)_
- [RabbitMQ 入门教程](https://www.rabbitmq.com/tutorials) _(rabbitmq.com)_
- [rabbitmqctl 命令手册](https://www.rabbitmq.com/docs/man/rabbitmqctl.8) _(rabbitmq.com)_
