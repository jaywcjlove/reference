PowerCLI 备忘清单
===

[PowerCLI](https://developer.broadcom.com/powercli) 是管理 VMware vSphere 的 PowerShell 模块，本清单列出常用命令。单台主机的命令行管理见 [ESXCLI 备忘清单](./esxcli.md)
<!--rehype:style=padding-top: 12px;-->

入门
---

### 安装

```powershell
Install-Module -Name VCF.PowerCLI
```

模块已由 `VMware.PowerCLI` 更名为 `VCF.PowerCLI`，建议使用 PowerShell 7.4 或更高版本

### 初始设置

```powershell
# 自签名证书（仅用于测试环境）
Set-PowerCLIConfiguration `
  -InvalidCertificateAction Ignore

# 是否加入客户体验计划
Set-PowerCLIConfiguration `
  -ParticipateInCeip $false
```

### 连接与断开

```powershell
$cred = Get-Credential
Connect-VIServer -Server vc.example.com `
  -Credential $cred

# 当前连接
$global:DefaultVIServer

Disconnect-VIServer -Server vc.example.com
```

### 获取帮助

```powershell
Get-Command -Module VMware.VimAutomation.Core
Get-Help New-VM -Examples
```

### 试运行与确认

```powershell
# 只显示将要执行的操作
Remove-VM web01 -WhatIf
# 跳过确认提示
Stop-VM web01 -Confirm:$false
# 不等待任务完成
Stop-VM web01 -RunAsync
```

虚拟机
---

### 查询
<!--rehype:wrap-class=col-span-2-->

```powershell
Get-VM
Get-VM -Name web*
Get-VM -Location (Get-Cluster Prod)

# 正在运行的虚拟机，按内存排序
Get-VM | Where-Object PowerState -eq PoweredOn |
  Sort-Object MemoryGB -Descending |
  Select-Object Name, NumCpu, MemoryGB, VMHost
```

### 电源操作

```powershell
Start-VM web01
# 通过 VMware Tools 正常关机、重启
Stop-VMGuest web01
Restart-VMGuest web01
# 直接断电、重置
Stop-VM web01
Restart-VM web01
```

### 新建
<!--rehype:wrap-class=col-span-2-->

```powershell
New-VM -Name web01 -VMHost esx01.example.com -Datastore ds1 `
  -NumCpu 2 -MemoryGB 4 -DiskGB 40 -NetworkName Prod

# 从模板部署
New-VM -Name web02 -Template (Get-Template ubuntu) `
  -VMHost esx01.example.com -Datastore ds1

# 克隆
New-VM -Name web03 -VM web01 -VMHost esx01.example.com
```

### 修改与删除

```powershell
Set-VM web01 -NumCpu 4 -MemoryGB 8
Set-VM web01 -Name web-old

# 仅从清单中移除
Remove-VM web01
# 同时删除磁盘文件
Remove-VM web01 -DeletePermanently
```

### 迁移

```powershell
# vMotion 到另一台主机
Move-VM web01 `
  -Destination (Get-VMHost esx02*)
# Storage vMotion
Move-VM web01 `
  -Datastore (Get-Datastore ds2)
```

### 快照
<!--rehype:wrap-class=col-span-2-->

```powershell
New-Snapshot -VM web01 -Name "升级前" -Memory -Quiesce

# 恢复
Set-VM web01 -Snapshot (Get-Snapshot -VM web01 -Name "升级前")

# 查找 7 天前的快照
Get-VM | Get-Snapshot |
  Where-Object Created -lt (Get-Date).AddDays(-7) |
  Select-Object VM, Name, Created, SizeGB

Get-Snapshot -VM web01 -Name "升级前" | Remove-Snapshot
```

### 磁盘

```powershell
Get-HardDisk -VM web01
New-HardDisk -VM web01 -CapacityGB 100 `
  -StorageFormat Thin
# 扩容，不支持缩小
Get-HardDisk -VM web01 |
  Select-Object -First 1 |
  Set-HardDisk -CapacityGB 80
```

### 网卡

```powershell
Get-NetworkAdapter -VM web01
New-NetworkAdapter -VM web01 `
  -NetworkName Prod -Type Vmxnet3 `
  -StartConnected
Get-NetworkAdapter -VM web01 |
  Set-NetworkAdapter -NetworkName Dev
```

### 客户机内操作

```powershell
Invoke-VMScript -VM web01 `
  -ScriptText "df -h" `
  -GuestCredential $cred

Copy-VMGuestFile -VM web01 `
  -Source ./app.conf -Destination /tmp/ `
  -LocalToGuest -GuestCredential $cred
```

需要虚拟机中运行 VMware Tools

主机与资源
---

### 主机

```powershell
Get-VMHost
Get-VMHost |
  Select-Object Name, Version, Build,
    CpuUsageMhz, MemoryUsageGB
# 进入、退出维护模式
Set-VMHost esx01* -State Maintenance
Set-VMHost esx01* -State Connected
```

### 集群与数据存储

```powershell
Get-Cluster
Get-Cluster Prod | Get-VMHost

# 剩余空间不足 100 GB
Get-Datastore |
  Where-Object FreeSpaceGB -lt 100
```

### 网络

```powershell
Get-VirtualSwitch -VMHost esx01*
Get-VirtualPortGroup -VMHost esx01*

$sw = Get-VirtualSwitch -VMHost esx01* `
  -Name vSwitch0
New-VirtualPortGroup -VirtualSwitch $sw `
  -Name Prod -VLanId 20
```

### 调用 ESXCLI
<!--rehype:wrap-class=col-span-2-->

```powershell
$esxcli = Get-EsxCli -VMHost esx01.example.com -V2

$esxcli.system.version.get.Invoke()
$esxcli.network.nic.list.Invoke()

# 带参数的命令
$a = $esxcli.network.nic.get.CreateArgs()
$a.nicname = "vmnic0"
$esxcli.network.nic.get.Invoke($a)
```

### 性能与事件

```powershell
Get-Stat -Entity web01 `
  -Stat cpu.usage.average `
  -Start (Get-Date).AddHours(-1)
# 可用的指标
Get-StatType -Entity web01

Get-VIEvent -Entity web01 -MaxSamples 20
```

常用脚本
---

### 导出虚拟机清单
<!--rehype:wrap-class=col-span-2-->

```powershell
Get-VM |
  Select-Object Name, PowerState, NumCpu, MemoryGB,
    @{ N = 'Host'; E = { $_.VMHost.Name } },
    @{ N = 'IP'; E = { $_.Guest.IPAddress -join ', ' } } |
  Export-Csv vms.csv -NoTypeInformation -Encoding utf8
```

### 批量操作

```powershell
# 批量创建
1..3 | ForEach-Object {
  New-VM -Name "node$_" `
    -Template (Get-Template ubuntu) `
    -VMHost esx01.example.com
}
```

另见
---

- [PowerCLI 官方文档](https://developer.broadcom.com/powercli) _(developer.broadcom.com)_
- [ESXCLI 备忘清单](./esxcli.md)
- [Powershell 备忘清单](./powershell.md)
