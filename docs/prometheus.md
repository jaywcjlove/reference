Prometheus 备忘清单
===

[Prometheus](https://prometheus.io) 是开源的监控与告警系统，本清单列出常用配置、PromQL 查询语句和告警规则，基于 v3
<!--rehype:style=padding-top: 12px;-->

入门
---

### 快速启动

```shell
$ docker run -p 9090:9090 prom/prometheus
```

挂载自己的配置文件

```shell
$ docker run -p 9090:9090 \
    -v ./prometheus.yml:/etc/prometheus/prometheus.yml \
    prom/prometheus
```

启动后访问 `http://localhost:9090`

### 最小配置

```yaml
global:
  scrape_interval: 15s      # 默认 1m
  evaluation_interval: 15s  # 默认 1m

scrape_configs:
  - job_name: node
    static_configs:
      - targets: ["10.0.0.1:9100"]
        labels:
          env: prod
```

### 检查与重载

```shell
$ promtool check config prometheus.yml
$ promtool check rules rules.yml

# 重载配置
$ kill -HUP <pid>
# 需要启动参数 --web.enable-lifecycle
$ curl -X POST localhost:9090/-/reload
```

### 指标类型

类型 | 说明
:- | :-
`Counter` | 只增不减，如请求总数
`Gauge` | 可增可减，如内存用量
`Histogram` | 按桶统计分布，如请求耗时
`Summary` | 在客户端计算分位数
<!--rehype:className=left-align-->

### 指标格式

```bash
# HELP http_requests_total 请求总数
# TYPE http_requests_total counter
http_requests_total{method="GET",code="200"} 1027
http_requests_total{method="GET",code="500"} 3
```

`名称{标签="值"} 样本值`

### 常用端口

组件 | 端口
:- | :-
Prometheus | `9090`
Pushgateway | `9091`
Alertmanager | `9093`
node_exporter | `9100`
mysqld_exporter | `9104`
blackbox_exporter | `9115`
<!--rehype:className=left-align-->

PromQL 基础
---

### 选择器

```bash
# 瞬时向量
http_requests_total
http_requests_total{job="api", code="200"}

# 区间向量：最近 5 分钟
http_requests_total{job="api"}[5m]
```

### 标签匹配

符号 | 说明
:- | :-
`=` | 等于
`!=` | 不等于
`=~` | 匹配正则
`!~` | 不匹配正则
<!--rehype:className=left-align-->

```bash
http_requests_total{code=~"5..", path!~"/health.*"}
```

正则需匹配整个标签值

### 时间单位

单位 | 说明
:- | :-
`ms` | 毫秒
`s` | 秒
`m` | 分钟
`h` | 小时
`d` | 天
`w` | 周
`y` | 年（365 天）
<!--rehype:className=left-align-->

可以组合，如 `1h30m`

### 时间偏移

```bash
# 1 小时前的值
http_requests_total offset 1h

# 指定时间戳
http_requests_total @ 1767225600

# 与昨天同一时刻相比
sum(rate(http_requests_total[5m]))
  / sum(rate(http_requests_total[5m] offset 1d))
```

`offset` 与 `@` 必须紧跟在选择器之后

### 运算符

类别 | 运算符
:- | :-
算术 | `+` `-` `*` `/` `%` `^`
比较 | `==` `!=` `>` `<` `>=` `<=`
集合 | `and` `or` `unless`
<!--rehype:className=left-align-->

比较运算默认用于过滤，加 `bool` 则返回 `0` 或 `1`

```bash
node_load1 > 4
node_load1 > bool 4
```

### 子查询

```bash
# 最近 1 小时内每分钟计算一次 QPS，取最大值
max_over_time(
  rate(http_requests_total[5m])[1h:1m]
)
```

聚合与函数
---

### 聚合运算符
<!--rehype:wrap-class=row-span-2-->

运算符 | 说明
:- | :-
`sum` | 求和
`avg` | 平均值
`min` / `max` | 最小值 / 最大值
`count` | 序列数量
`count_values` | 统计各个值出现的次数
`topk` / `bottomk` | 最大 / 最小的 k 个序列
`quantile` | 分位数
`stddev` / `stdvar` | 标准差 / 方差
`group` | 分组，结果值均为 1
<!--rehype:className=left-align-->

```bash
# 只保留指定标签
sum by (job) (rate(http_requests_total[5m]))

# 去掉指定标签
sum without (instance) (node_load1)

# 请求量最高的 5 个接口
topk(5, sum by (path) (rate(http_requests_total[5m])))
```

### Counter 函数

函数 | 说明
:- | :-
`rate(v[5m])` | 每秒平均增长率
`irate(v[5m])` | 按最后两个样本计算的瞬时增长率
`increase(v[1h])` | 时间段内的增长量
`resets(v[1h])` | 计数器重置次数
<!--rehype:className=left-align-->

先 `rate` 再 `sum`，顺序反过来会算错计数器重置

### Gauge 函数

函数 | 说明
:- | :-
`delta(v[1h])` | 首尾差值
`deriv(v[1h])` | 每秒变化率（线性回归）
`predict_linear(v[4h], 3600)` | 预测 3600 秒后的值
`changes(v[1h])` | 值变化的次数
<!--rehype:className=left-align-->

### 时间段聚合

```bash
avg_over_time(node_load1[1h])
max_over_time(node_load1[1h])
min_over_time(node_load1[1h])
quantile_over_time(0.95, node_load1[1h])
last_over_time(node_load1[1h])
```

### 分位数
<!--rehype:wrap-class=col-span-2-->

```bash
# 各服务 95% 的请求耗时
histogram_quantile(
  0.95,
  sum by (job, le) (rate(http_request_duration_seconds_bucket[5m]))
)

# 平均耗时
sum(rate(http_request_duration_seconds_sum[5m]))
  / sum(rate(http_request_duration_seconds_count[5m]))
```

经典直方图聚合时必须保留 `le` 标签

### 其它函数

函数 | 说明
:- | :-
`absent(v)` | 序列不存在时返回 1
`clamp_min(v, 0)` | 限制最小值
`round(v, 0.1)` | 四舍五入
`time()` | 查询执行时的时间戳
`sort_desc(v)` | 降序排列
`vector(0)` | 把标量转换为向量
<!--rehype:className=left-align-->

### 改写标签

```bash
# 从 instance 中取出主机名，写入 host 标签
label_replace(
  up, "host", "$1", "instance", "(.*):.*"
)
```

参数依次为：向量、目标标签、替换内容、源标签、正则

### 向量匹配
<!--rehype:wrap-class=col-span-2-->

```bash
# 只按指定标签匹配
sum by (job) (rate(http_requests_total{code=~"5.."}[5m]))
  / on (job) sum by (job) (rate(http_requests_total[5m]))

# 多对一：从右侧带入 version 标签
rate(http_requests_total[5m])
  * on (instance) group_left (version) app_info
```

`on` 指定匹配的标签，`ignoring` 指定忽略的标签；`group_left` 表示左侧为“多”的一方

常用查询
---

### CPU 使用率

```bash
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

### 内存使用率

```bash
100 * (1 -
  node_memory_MemAvailable_bytes
  / node_memory_MemTotal_bytes
)
```

### 磁盘

```bash
# 使用率
100 * (1 -
  node_filesystem_avail_bytes{fstype!="tmpfs"}
  / node_filesystem_size_bytes
)
# 4 小时后是否写满
predict_linear(
  node_filesystem_avail_bytes[1h], 4 * 3600
) < 0
```

### 网络流量

```bash
# 入站，单位 bit/s
8 * sum by (instance) (
  rate(node_network_receive_bytes_total{device!="lo"}[5m])
)
```

### 错误率

```bash
100 *
  sum(rate(http_requests_total{code=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m]))
```

### 存活检查

```bash
# 抓取失败的目标
up == 0
# 每个任务的在线实例数
sum by (job) (up)
# 运行时间（秒）
time() - process_start_time_seconds
```

规则与告警
---

### 引用规则文件

```yaml
# prometheus.yml
rule_files:
  - rules/*.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["localhost:9093"]
```

### 记录规则

```yaml
groups:
  - name: http
    rules:
      - record: job:http_requests:rate5m
        expr: >
          sum by (job)
          (rate(http_requests_total[5m]))
```

预先计算常用或耗时的查询

### 告警规则
<!--rehype:wrap-class=row-span-2-->

```yaml
groups:
  - name: node
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 5m
        keep_firing_for: 5m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.instance }} 已离线"
          description: "任务 {{ $labels.job }}"
      - alert: HighLoad
        expr: node_load1 > 8
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "负载过高：{{ $value }}"
```

字段 | 说明
:- | :-
`for` | 持续满足条件多久后触发
`keep_firing_for` | 条件消失后继续保持多久
`labels` | 附加标签，用于告警路由
`annotations` | 告警说明，支持模板
<!--rehype:className=left-align-->

### Alertmanager

```yaml
route:
  receiver: default
  group_by: [alertname]
  group_wait: 30s
  repeat_interval: 4h
receivers:
  - name: default
    webhook_configs:
      - url: http://localhost:5001/
```

### 告警状态

状态 | 说明
:- | :-
`inactive` | 未满足条件
`pending` | 已满足条件，未达到 `for` 时长
`firing` | 已触发并发送
<!--rehype:className=left-align-->

### 测试规则
<!--rehype:wrap-class=col-span-2-->

```yaml
# test.yml，运行 promtool test rules test.yml
rule_files: [rules.yml]
tests:
  - interval: 1m
    input_series:
      - series: 'up{job="node", instance="a"}'
        values: "0x10"  # 0 之后再重复 10 次
    alert_rule_test:
      - eval_time: 6m
        alertname: InstanceDown
        exp_alerts:
          - exp_labels: { severity: critical, job: node, instance: a }
            exp_annotations:
              summary: a 已离线
              description: 任务 node
```

配置与接口
---

### 服务发现

```yaml
scrape_configs:
  - job_name: file
    file_sd_configs:
      - files: ["targets/*.json"]
  - job_name: pods
    kubernetes_sd_configs:
      - role: pod
```

### 重写标签
<!--rehype:wrap-class=col-span-2-->

```yaml
scrape_configs:
  - job_name: pods
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:        # 抓取前，作用于目标
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_pod_phase]
        regex: Succeeded|Failed
        action: drop
    metric_relabel_configs: # 抓取后，作用于样本
      - source_labels: [__name__]
        regex: go_gc_.*
        action: drop
```

### 数据保留

```yaml
# prometheus.yml
storage:
  tsdb:
    retention:
      time: 30d
```

默认保留 15 天。启动参数 `--storage.tsdb.retention.time` 已弃用

### HTTP API
<!--rehype:wrap-class=col-span-2-->

```shell
# 瞬时查询
$ curl -G localhost:9090/api/v1/query \
    --data-urlencode 'query=up == 0'

# 区间查询
$ curl -G localhost:9090/api/v1/query_range \
    --data-urlencode 'query=node_load1' \
    -d start=2026-01-01T00:00:00Z -d end=2026-01-01T01:00:00Z -d step=60s

# 抓取目标的状态
$ curl localhost:9090/api/v1/targets
```

### 命令行查询

```shell
$ promtool query instant \
    http://localhost:9090 'up'
$ promtool query labels \
    http://localhost:9090 job
```

另见
---

- [Prometheus 官方文档](https://prometheus.io/docs/) _(prometheus.io)_
- [PromQL 函数](https://prometheus.io/docs/prometheus/latest/querying/functions/) _(prometheus.io)_
- [MySQL 备忘清单](./mysql.md)
