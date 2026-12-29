ESXCLI 备忘清单
===

[ESXCLI](https://developer.broadcom.com/tools/esxcli/latest) 是管理 VMware ESX / ESXi 主机的命令行工具，本清单列出常用命令。批量管理 vCenter 见 [PowerCLI 备忘清单](./powercli.md)
<!--rehype:style=padding-top: 12px;-->

入门
---

### 介绍

命令由命名空间逐级组成

```shell
esxcli <命名空间> [子命名空间] <命令> [选项]
```

在主机的 ESXi Shell 或 SSH 会话中直接运行

### 获取帮助

```shell
# 查看命名空间下的内容
$ esxcli network
# 查看命令的选项
$ esxcli network ip interface list --help
# 列出所有命令
$ esxcli esxcli command list
```

### 命名空间

命名空间 | 说明
:- | :-
`system` | 系统设置、维护模式、日志
`hardware` | CPU、内存、平台信息
`network` | 网卡、虚拟交换机、防火墙
`storage` | 适配器、设备、文件系统
`software` | VIB 与映像配置文件
`vm` | 虚拟机进程
<!--rehype:className=left-align-->

系统
---

### 主机信息

```shell
$ esxcli system version get
$ esxcli system hostname get
$ esxcli hardware platform get
$ esxcli hardware cpu list
$ esxcli hardware memory get
```

### 设置主机名

```shell
$ esxcli system hostname set \
    --fqdn=esx01.example.com
```

`--fqdn` 不能与 `--host`、`--domain` 同时使用

### 维护模式

```shell
$ esxcli system maintenanceMode get
# 进入
$ esxcli system maintenanceMode set \
    --enable true
# 退出
$ esxcli system maintenanceMode set \
    --enable false
```

### 重启与关机
<!--rehype:wrap-class=col-span-2-->

```shell
$ esxcli system shutdown reboot --reason "安装补丁"
$ esxcli system shutdown poweroff --reason "更换硬件"

# 延迟 60 秒
$ esxcli system shutdown reboot --delay 60 --reason "安装补丁"
```

必须先进入维护模式，`--reason` 为必填项

### 日志

```shell
$ esxcli system syslog config get
# 发送到远程日志服务器
$ esxcli system syslog config set \
    --loghost='udp://10.0.0.5:514'
$ esxcli system syslog reload
```

网络
---

### 物理网卡

```shell
$ esxcli network nic list
$ esxcli network nic get -n vmnic0
$ esxcli network nic stats get -n vmnic0
$ esxcli network nic down -n vmnic1
$ esxcli network nic up -n vmnic1
```

### VMkernel 接口

```shell
$ esxcli network ip interface list
$ esxcli network ip interface ipv4 get
```

设置静态地址

```shell
$ esxcli network ip interface ipv4 set \
    -i vmk0 -t static \
    -I 10.0.0.10 -N 255.255.255.0
```

### DNS

```shell
$ esxcli network ip dns server list
$ esxcli network ip dns server add \
    --server=10.0.0.2
$ esxcli network ip dns server remove \
    --server=10.0.0.2
```

### 标准交换机
<!--rehype:wrap-class=col-span-2-->

```shell
$ esxcli network vswitch standard list
$ esxcli network vswitch standard add --vswitch-name=vSwitch1

# 添加上行链路
$ esxcli network vswitch standard uplink add \
    --uplink-name=vmnic1 --vswitch-name=vSwitch1

# 添加端口组并设置 VLAN
$ esxcli network vswitch standard portgroup add \
    --portgroup-name=Prod --vswitch-name=vSwitch1
$ esxcli network vswitch standard portgroup set \
    --portgroup-name=Prod --vlan-id=20
$ esxcli network vswitch standard portgroup list
```

### 连接与诊断

```shell
# 当前连接
$ esxcli network ip connection list
# ARP 表
$ esxcli network ip neighbor list
# 路由表
$ esxcli network ip route ipv4 list
# 从指定接口 ping
$ esxcli network diag ping \
    -I vmk0 -H 10.0.0.1
```

### 防火墙
<!--rehype:wrap-class=col-span-2-->

```shell
$ esxcli network firewall get
$ esxcli network firewall ruleset list

# 启用规则集
$ esxcli network firewall ruleset set --ruleset-id=ntpClient --enabled=true

# 只允许指定网段访问 SSH
$ esxcli network firewall ruleset set --ruleset-id=sshServer --allowed-all=false
$ esxcli network firewall ruleset allowedip add \
    --ruleset-id=sshServer --ip-address=10.0.0.0/24
```

存储
---

### 适配器

```shell
$ esxcli storage core adapter list
# 重新扫描所有适配器
$ esxcli storage core adapter rescan --all
```

### 设备与路径

```shell
$ esxcli storage core device list
$ esxcli storage core device list \
    -d naa.600xxxx
$ esxcli storage core path list
```

### 文件系统

```shell
# 已挂载的数据存储
$ esxcli storage filesystem list
# VMFS 与底层设备的对应关系
$ esxcli storage vmfs extent list
```

### NFS
<!--rehype:wrap-class=col-span-2-->

```shell
$ esxcli storage nfs list
$ esxcli storage nfs add --host=10.0.0.20 --share=/export/vm --volume-name=nfs01
$ esxcli storage nfs remove --volume-name=nfs01
```

### 设备健康状态

```shell
$ esxcli storage core device smart get \
    -d t10.NVMe____xxxx
```

软件与虚拟机
---

### VIB 管理

```shell
$ esxcli software vib list
$ esxcli software vib get -n <名称>
# 从离线包安装
$ esxcli software vib install \
    -d /vmfs/volumes/ds1/driver.zip
$ esxcli software vib remove -n <名称>
```

`-d` 与 `-v` 需要绝对路径；加 `--dry-run` 只检查不执行

### 升级主机
<!--rehype:wrap-class=col-span-2-->

```shell
# 1. 查看离线包中的映像配置文件
$ esxcli software sources profile list -d /vmfs/volumes/ds1/depot.zip

# 2. 进入维护模式后升级
$ esxcli software profile update \
    -d /vmfs/volumes/ds1/depot.zip -p <配置文件名>

# 3. 重启
$ esxcli system shutdown reboot --reason "升级"
```

### 强制结束虚拟机

```shell
# 查看 World ID
$ esxcli vm process list
$ esxcli vm process kill \
    --type=soft --world-id=<ID>
```

依次尝试 `soft`、`hard`、`force`，后两种可能丢失数据

另见
---

- [ESXCLI 命令参考](https://developer.broadcom.com/tools/esxcli/latest) _(developer.broadcom.com)_
- [PowerCLI 备忘清单](./powercli.md)
