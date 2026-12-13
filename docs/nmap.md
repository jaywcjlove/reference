Nmap 备忘清单
===

该备忘单提供了使用 [Nmap](https://nmap.org/)（网络映射器）进行主机发现、端口扫描、服务与版本探测、操作系统识别以及 NSE 脚本引擎的常用方法，供快速参考。

入门
----
<!--rehype:body-class=cols-3-->

### 基本用法
<!--rehype:wrap-class=col-span-1-->

```shell
$ nmap [扫描类型] [选项] {目标}
```

### 安装
<!--rehype:wrap-class=col-span-1-->

Debian / Ubuntu

```shell
$ sudo apt install nmap
```

CentOS / RHEL

```shell
$ sudo yum install nmap
```

macOS

```shell
$ brew install nmap
```

### 目标指定
<!--rehype:wrap-class=col-span-1-->

```shell
$ nmap 192.168.1.1              # 单个 IP
$ nmap 192.168.1.1-100          # IP 范围
$ nmap 192.168.1.0/24           # CIDR 网段
$ nmap scanme.nmap.org          # 域名
$ nmap -iL hosts.txt            # 从文件读取目标
$ nmap 192.168.1.1 10.0.0.1     # 多个目标
```

主机发现
----
<!--rehype:body-class=cols-4-->

### 常用选项
<!--rehype:wrap-class=col-span-2-->

选项 | 示例 | 说明
:- | :- | :-
`-sn`  | nmap -sn 192.168.1.0/24    | 仅主机发现(Ping 扫描)，不扫描端口
`-Pn`  | nmap -Pn 192.168.1.1       | 跳过主机发现，假定所有主机在线
`-PS`  | nmap -PS22,80 10.0.0.1     | TCP SYN 发现(半开放)
`-PA`  | nmap -PA22,80 10.0.0.1     | TCP ACK 发现
`-PU`  | nmap -PU53 10.0.0.1        | UDP 发现
`-PE`  | nmap -PE 10.0.0.1          | ICMP Echo 请求发现
`-PR`  | nmap -PR 10.0.0.1          | ARP 发现(局域网)
`-n`   | nmap -n 10.0.0.1           | 不进行 DNS 解析
`-R`   | nmap -R 10.0.0.1           | 总是进行 DNS 解析

### 仅列出存活主机
<!--rehype:wrap-class=col-span-2-->

```shell
# 扫描整个网段，列出存活主机
$ nmap -sn 192.168.1.0/24
```

> `-sP` 是 `-sn` 的旧别名，作用相同。

端口扫描
----
<!--rehype:body-class=cols-4-->

### 扫描类型
<!--rehype:wrap-class=col-span-3-->

选项 | 示例 | 说明
:- | :- | :-
`-sS`  | nmap -sS 192.168.1.1    | TCP SYN 扫描(默认，半开放，需要 root)
`-sT`  | nmap -sT 192.168.1.1    | TCP Connect 扫描(完成三次握手)
`-sU`  | nmap -sU 192.168.1.1    | UDP 扫描
`-sA`  | nmap -sA 192.168.1.1    | TCP ACK 扫描(探测防火墙规则)
`-sW`  | nmap -sW 192.168.1.1    | TCP 窗口扫描
`-sM`  | nmap -sM 192.168.1.1    | TCP Maimon 扫描
`-sN`  | nmap -sN 192.168.1.1    | TCP Null 扫描
`-sF`  | nmap -sF 192.168.1.1    | TCP FIN 扫描
`-sX`  | nmap -sX 192.168.1.1    | TCP Xmas 扫描
`-sO`  | nmap -sO 192.168.1.1    | IP 协议扫描

### 端口指定
<!--rehype:wrap-class=col-span-1-->

```shell
$ nmap -p 80 192.168.1.1           # 单个端口
$ nmap -p 80,443 192.168.1.1       # 多个端口
$ nmap -p 1-1000 192.168.1.1       # 端口范围
$ nmap -p- 192.168.1.1             # 全部 65535 个端口
$ nmap --top-ports 10 192.168.1.1  # 常见 10 个端口
$ nmap -F 192.168.1.1              # 快速扫描(Top 100)
$ nmap -p U:53,T:21-25 192.168.1.1 # UDP 与 TCP 组合
```

服务与版本探测
----
<!--rehype:body-class=cols-3-->

### 版本探测
<!--rehype:wrap-class=col-span-1-->

```shell
$ nmap -sV 192.168.1.1
```

探测开放端口上的服务及版本。

### 选项
<!--rehype:wrap-class=col-span-2-->

选项 | 说明
:- | :-
`-sV`                | 探测服务与版本
`--version-intensity <0-9>` | 探测强度(默认 7)
`--version-light`    | 轻量级探测(强度 2)
`--version-all`      | 尝试所有探测(强度 9)
`--version-trace`    | 显示版本探测的详细信息

操作系统探测
----
<!--rehype:body-class=cols-3-->

### 检测操作系统
<!--rehype:wrap-class=col-span-1-->

```shell
$ nmap -O 192.168.1.1
```

### 选项
<!--rehype:wrap-class=col-span-2-->

选项 | 说明
:- | :-
`-O`             | 启用操作系统探测
`--osscan-limit` | 无法确定时跳过探测
`--osscan-guess` | 更积极地猜测操作系统
`--fuzzy`        | 推测不精确的系统识别结果

NSE 脚本引擎
----
<!--rehype:body-class=cols-4-->

### 运行脚本
<!--rehype:wrap-class=col-span-2-->

```shell
$ nmap -sC 192.168.1.1               # 使用默认脚本
$ nmap --script=smb-enum-shares 192.168.1.1
$ nmap --script=vuln 192.168.1.1     # 漏洞检测脚本
$ nmap --script=banner 192.168.1.1   # 获取服务 Banner
```

### 脚本分类
<!--rehype:wrap-class=col-span-2-->

分类 | 说明
:- | :-
`auth`      | 认证相关
`broadcast` | 广播探测
`brute`     | 暴力破解
`default`   | 默认脚本(`-sC`)
`discovery` | 信息发现
`dos`       | 拒绝服务(谨慎使用)
`exploit`   | 漏洞利用
`external`  | 依赖外部服务
`fuzzer`    | 模糊测试
`intrusive` | 侵入式脚本
`malware`   | 恶意软件检测
`safe`      | 安全脚本
`version`   | 版本探测
`vuln`      | 漏洞检测

时序与性能
----
<!--rehype:body-class=cols-3-->

### 时序模板
<!--rehype:wrap-class=col-span-1-->

```shell
$ nmap -T4 192.168.1.1
```

模板 | 说明
:- | :-
`-T0` | 偏执(Paranoid)
`-T1` | 鬼祟(Sneaky)
`-T2` | 礼貌(Polite)
`-T3` | 正常(Normal，默认)
`-T4` | 激进(Aggressive)
`-T5` | 疯狂(Insane)

### 性能选项
<!--rehype:wrap-class=col-span-2-->

选项 | 说明
:- | :-
`--min-rate <num>`       | 最小发包速率
`--max-rate <num>`       | 最大发包速率
`--min-parallelism <num>` | 最小并行探测数
`--max-parallelism <num>` | 最大并行探测数
`--host-timeout <time>`  | 单个主机超时
`--scan-delay <time>`    | 探测间隔延迟
`--max-retries <num>`    | 端口探测重试次数

防火墙与 IDS 规避
----
<!--rehype:body-class=cols-3-->

### 常用规避选项
<!--rehype:wrap-class=col-span-2-->

选项 | 示例 | 说明
:- | :- | :-
`-f`         | nmap -f 192.168.1.1           | 数据包分片
`--mtu`      | nmap --mtu 24 192.168.1.1     | 指定 MTU 大小
`-D`         | nmap -D 10.0.0.1,192.168.1.1  | 诱饵扫描(Decoy)
`-S`         | nmap -S 10.0.0.5 192.168.1.1  | 伪造源地址
`-g`         | nmap -g 53 192.168.1.1        | 指定源端口
`--data-length` | nmap --data-length 100 192.168.1.1 | 添加随机数据
`--ttl`      | nmap --ttl 64 192.168.1.1     | 设置 TTL 值
`--spoof-mac` | nmap --spoof-mac 0 192.168.1.1 | 伪造 MAC 地址

### 说明
<!--rehype:wrap-class=col-span-1-->

规避技术主要用于测试防火墙与 IDS 的防护能力，请仅在授权范围内使用。

输出格式
----
<!--rehype:body-class=cols-3-->

### 输出选项
<!--rehype:wrap-class=col-span-2-->

选项 | 示例 | 说明
:- | :- | :-
`-oN`  | nmap -oN scan.txt 192.168.1.1   | 标准文本输出
`-oX`  | nmap -oX scan.xml 192.168.1.1   | XML 输出
`-oG`  | nmap -oG scan.gnmap 192.168.1.1 | Grepable 输出
`-oA`  | nmap -oA scan 192.168.1.1       | 同时输出三种格式
`-v`   | nmap -v 192.168.1.1             | 增加详细程度(-vv 更详细)
`--open` | nmap --open 192.168.1.1       | 只显示开放端口

### 组合示例
<!--rehype:wrap-class=col-span-1-->

```shell
$ nmap -sS -sV -O -oA scan 192.168.1.1
```

常用示例
----
<!--rehype:body-class=cols-3-->

### 全面扫描
<!--rehype:wrap-class=col-span-1-->

```shell
$ nmap -A -T4 192.168.1.1
```

等价于 `-sV -sC -O --traceroute`

### 全端口快速扫描
<!--rehype:wrap-class=col-span-1-->

```shell
$ nmap -p- --min-rate 1000 192.168.1.1
```

### 扫描整个网段
<!--rehype:wrap-class=col-span-1-->

```shell
$ nmap -sS -sV 192.168.1.0/24
```
