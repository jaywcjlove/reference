Excel / WPS 函数公式备忘清单
===

这是一份面向日常办公与数据处理的 Excel / WPS 常用函数公式快速参考清单，全部采用经典兼容函数（Excel 2010+ / Mac Excel / WPS 通用）。
<!--rehype:style=padding-top: 12px;-->

查数与匹配
---

### VLOOKUP 防错精确匹配

```excel
=IFERROR(VLOOKUP(A2, Sheet2!$A:$D, 2, 0), "未找到")
```

- 第 4 参数务必填 `0`（精确匹配）
- 查找列必须在底表区域的第 1 列；用 `IFERROR` 避免 `#N/A`

### INDEX + MATCH 双向万能匹配

```excel
=IFERROR(INDEX(Sheet2!$A:$A, MATCH(B2, Sheet2!$C:$C, 0)), "")
```

突破 `VLOOKUP` 只能往右查的限制，支持从右往左查且插入列不出错。

### 多条件组合查数

```excel
=IFERROR(VLOOKUP(A2&B2, Sheet2!$A:$E, 4, 0), "")
```

在底表 A 列提前合并两列作为辅助列（如 `=B2&C2`），兼容所有旧版 Excel 与 WPS。

### 模糊包含匹配

```excel
=IFERROR(VLOOKUP("*"&A2&"*", Sheet2!$A:$B, 2, 0), "")
```

用通配符 `*` 匹配包含关键词的记录。

条件统计与汇总
---

### 条件求和（SUMIF / SUMIFS）

```excel
# 单条件求和
=SUMIF($A:$A, "华东", $C:$C)

# 多条件求和（求和区域在前）
=SUMIFS($D:$D, $A:$A, "华东", $B:$B, ">=2026-01-01")
```

### 条件计数与去重计数

```excel
# 单条件计数
=COUNTIF($A:$A, "已完成")

# 多条件计数
=COUNTIFS($A:$A, "研发部", $C:$C, ">80")

# 统计不重复项个数（通用经典写法）
=SUMPRODUCT(1/COUNTIF(A2:A100, A2:A100&""))
```

### 条件平均值与极值

```excel
=IFERROR(AVERAGEIFS($D:$D, $A:$A, "华东", $D:$D, ">0"), 0)
```

文本清洗与提取
---

### 清理空格与不可见字符

```excel
=TRIM(CLEAN(A2))
```

合并多个来源表格前先清理首尾空格、换行符与不可见字符，防止 `VLOOKUP` 匹配失败。

### 按分隔符拆分文本

```excel
# 提取 "-" 左侧内容
=LEFT(A2, FIND("-", A2)-1)

# 提取 "-" 右侧内容
=MID(A2, FIND("-", A2)+1, LEN(A2))
```

### 18 位身份证提取生日、性别与年龄

```excel
# 提取出生日期
=TEXT(MID(A2, 7, 8), "0000-00-00")

# 提取性别（第 17 位奇男偶女）
=IF(MOD(MID(A2, 17, 1), 2)=1, "男", "女")

# 计算周岁年龄
=DATEDIF(TEXT(MID(A2, 7, 8), "0000-00-00"), TODAY(), "Y")
```

### 手机号中间 4 位脱敏

```excel
=REPLACE(A2, 4, 4, "****")
```

日期、考勤与预警
---

### 工龄与天数差（DATEDIF）

```excel
# 精确工龄（年+月）
=DATEDIF(B2, TODAY(), "Y")&"年"&DATEDIF(B2, TODAY(), "YM")&"个月"

# 剩余天数
=C2-TODAY()
```

### 合同 / 证件到期提醒

```excel
=IF(C2="", "", IF(C2<TODAY(), "已过期", IF(C2-TODAY()<=30, "30天内到期", "正常")))
```

### 计算工作日（排除周末）

```excel
=NETWORKDAYS(A2, B2)
```

数据核对、排名与排错
---

### 标出重复项与两表差异

```excel
# 标出本列重复值
=IF(COUNTIF($A$2:$A$100, A2)>1, "重复", "唯一")

# 核对 A2 是否存在于 Sheet2 A 列
=IF(COUNTIF(Sheet2!$A:$A, A2)>0, "存在", "缺失")
```

### 排名与区间评级

```excel
# 降序排名（分数高排第 1）
=RANK(B2, $B$2:$B$100, 0)

# 多档评级
=IF(B2>=90, "优秀", IF(B2>=75, "良好", IF(B2>=60, "合格", "待提升")))
```

### 常见错误码速查

错误码 | 常见原因 | 排查方法
:- | :- | :-
`#N/A` | 查找函数未找到匹配项 | 检查两端空格、文本/数字格式是否一致，套 `IFERROR`
`#VALUE!` | 文本参与了算术运算 | 用 `VALUE()` 转数值或用 `SUM()` 替代 `+`
`#DIV/0!` | 除数为 0 或空单元格 | 套 `IFERROR(A2/B2, 0)`
`#REF!` | 引用的单元格或列被删除 | 撤销删除或修正区域引用
`#NAME?` | 函数名拼错或中文引号 | 检查函数拼写及英文双引号 `""`
<!--rehype:className=left-align-->

常用快捷键
---

快捷键 (Win) | 快捷键 (Mac) | 功能说明
:- | :- | :-
`F4` | `Cmd + T` | 切换绝对引用 `$A$1` / 相对引用
`Ctrl + Shift + L` | `Cmd + Shift + F` | 开启 / 关闭筛选
`Alt + =` | `Cmd + Shift + T` | 一键自动求和
`Ctrl + E` | `Ctrl + E` | 智能填充（快速拆分/合并）
`Ctrl + ;` | `Ctrl + ;` | 插入当前日期
<!--rehype:className=left-align-->

相关工具
---

- [Excel / WPS 交互式公式速查与填空生成器](https://dandelion-promise520.github.io/excel-formula-cheatsheet/) — 支持按场景搜索、填列号一键生成可复制公式（MIT 开源单文件）
