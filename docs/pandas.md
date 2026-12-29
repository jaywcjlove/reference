pandas 备忘清单
===

[pandas](https://pandas.pydata.org/) 是 [Python](./python.md) 的数据分析库。先运行「读取 CSV」创建 `df`，其余示例可单独运行（pandas 3.1.2 实测）

CSV
---
<!--rehype:body-class=cols-2-->

### 读取 CSV

每行是一笔订单，实付金额以元为单位。

```python
from io import StringIO
import pandas as pd

text = """店号,日期,实付,评分
001,2026-05-01,36,5
002,2026-05-01,48,4
001,2026-05-02,72,
003,待核对,25,3
"""
types = {
    "店号": "string",
    "评分": "Int64",
}
df = pd.read_csv(
    StringIO(text), dtype=types
)
```

读本地文件时，把 `StringIO(text)` 换成文件路径。店号按字符串读取，保留 `001` 的前导零。`Int64`（首字母大写）允许整数列有缺失值。

### 导出与回读

```python
path = "订单副本.csv"
df.to_csv(
    path, index=False, mode="x"
)
orders = pd.read_csv(
    path, dtype=types
)
orders["店号"].tolist()
# ['001', '002', '001', '003']
```

`index=False` 省去行索引。`mode="x"` 只新建文件，重跑时请换个文件名。

CSV 不保存列类型，回读时也要指定 `dtype`。一旦把 `001` 读成整数 `1`，再转成字符串只会得到 `"1"`。

查看与筛选
---
<!--rehype:body-class=cols-2-->

### 查看数据与选列

```python
df.shape             # (4, 4)，行、列
df.head(2)           # 前两行
df.dtypes            # 各列类型
df["实付"]           # Series
df[["实付"]]         # 单列 DataFrame
df[["店号", "实付"]]  # 按顺序选列
```

### 按标签或位置取值

```python
df.loc[0:2, "店号"]  # 标签 0、1、2
df.iloc[0:2, 0]     # 前两行的第一列
df.iloc[-1, 2]      # 最后一笔实付 25
```

`.loc` 按标签切片，包含结束标签。`.iloc` 按位置切片，从 0 开始，不含结束位置。

### 多条件筛选

```python
mask = (
    (df["店号"] == "001")
    & (df["实付"] >= 50)
)
df.loc[mask, ["日期", "实付"]]
#            日期  实付
# 2  2026-05-02    72
```

每个比较条件加括号。逐行判断用 `&`（且）、`|`（或）、`~`（取反）。

### 按条件修改

```python
out = df.copy()
out["回访"] = False
low = out["评分"] <= 3
out.loc[low, "回访"] = True
out.loc[out["回访"], "店号"].tolist()
# ['003']
```

用一次 `.loc[行条件, 列名]` 完成赋值。pandas 3 中，先筛行再给结果的列赋值无法更新原表。

清洗与汇总
---
<!--rehype:body-class=cols-2-->

### 查找与处理缺失值

```python
score = df["评分"]
score.isna().sum()           # 1
df.loc[score.isna(), "店号"]  # 001
df.dropna(subset=["评分"])    # 3 笔
score.mean()                 # 4.0
label = score.astype("string")
label = label.fillna("未评")
```

用 `isna()` 判断缺失。展示时用「未评」作标签，计算平均分时保留缺失值，避免把未评分算作零分。

### 解析日期

```python
day = pd.to_datetime(
    df["日期"],
    format="%Y-%m-%d",
    errors="coerce",
)
df.loc[day.isna(), "日期"]  # 待核对
day.dt.strftime("%Y-%m")   # 年月
recent = day >= "2026-05-02"
df.loc[recent, "实付"].tolist()
# [72]
```

`errors="coerce"` 把无法解析的日期转成 `NaT`。保留原列，便于查回原始文本。

### 按门店分组统计

```python
stats = df.groupby(
    "店号", as_index=False
).agg(
    订单数=("评分", "size"),
    已评数=("评分", "count"),
    实收=("实付", "sum"),
)
```

店号 | 订单数 | 已评数 | 实收
:- | -: | -: | -:
001 | 2 | 1 | 108
002 | 1 | 1 | 48
003 | 1 | 1 | 25
<!--rehype:className=show-header-->

`size` 统计组内行数，`count` 只统计该列非缺失值。`as_index=False` 让店号保留为普通列。

### 关联门店表并找出未匹配的订单

```python
shops = pd.DataFrame({
    "店号": ["001", "002"],
    "店名": ["东街店", "西街店"],
})
joined = df.merge(
    shops, on="店号", how="left",
    validate="m:1", indicator=True,
)
status = joined["_merge"]
miss = status == "left_only"
joined.loc[miss, "店号"].tolist()
# ['003']
```

左连接保留全部订单。`validate="m:1"` 要求右表店号唯一，遇到重复键会报错，避免一笔订单匹配多行。

另见
---

- [pandas 入门](https://pandas.pydata.org/docs/user_guide/10min.html)
- [读取 CSV 的参数](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html)
- [分组操作](https://pandas.pydata.org/docs/user_guide/groupby.html)
- [表关联](https://pandas.pydata.org/docs/reference/api/pandas.merge.html)
