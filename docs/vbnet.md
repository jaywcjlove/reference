VB.NET 备忘清单
===

[VB.NET](https://learn.microsoft.com/zh-cn/dotnet/visual-basic/) (Visual Basic .NET) 是运行在 .NET 平台上的面向对象编程语言，本清单提供基本语法和常用方法的快速参考

入门
----

### Hello World

```vbnet
Imports System

Module Program
  Sub Main(args As String())
    ' 输出: Hello, World!
    Console.WriteLine("Hello, World!")
  End Sub
End Module
```

VB.NET 不区分大小写，语句以换行结束，不需要分号

### 创建与运行

```bash
# 新建控制台项目
$ dotnet new console -lang VB -o MyApp
$ cd MyApp
# 编译并运行
$ dotnet run
# 发布
$ dotnet publish -c Release
```

源文件扩展名为 `.vb`，项目文件为 `.vbproj`

### 注释与续行

```vbnet
' 单行注释
REM 也是注释

' 运算符、逗号、括号后可以直接换行
Dim total = 1 +
            2
' 其他位置用 空格 + 下划线 续行
Dim name _
  As String = "VB"
' 冒号分隔同一行的多条语句
Dim a = 1 : Dim b = 2
Console.WriteLine(total + a + b) ' => 6
```

### 变量与常量

```vbnet
Dim age As Integer = 18
Dim city = "北京"        ' 类型推断
Dim x, y As Integer      ' 都是 Integer，默认 0
Const Pi As Double = 3.14159

Console.WriteLine(age)   ' => 18
Console.WriteLine(x + y) ' => 0
```

### 编译选项

```vbnet
Option Strict On    ' 禁止隐式收缩转换和后期绑定
Option Explicit On  ' 变量必须先声明（默认）
Option Infer On     ' 允许类型推断
Option Compare Text ' 字符串比较忽略大小写
```

写在文件最前面，推荐始终开启 `Option Strict`

### 输入与输出

```vbnet
Console.Write("请输入姓名: ")
Dim input = Console.ReadLine()
Console.WriteLine($"你好, {input}")
Console.WriteLine("{0} + {1}", 1, 2) ' 1 + 2
```

数据类型
----

### 基本类型
<!--rehype:wrap-class=row-span-2-->

| 类型 | 说明 | 字面量 |
| :- | :- | :- |
| `Boolean` | 布尔 | `True` |
| `Byte` | 8 位无符号整数 | `CByte(1)` |
| `Short` | 16 位整数 | `1S` |
| `Integer` | 32 位整数 | `1` / `1I` |
| `Long` | 64 位整数 | `1L` |
| `Single` | 单精度浮点 | `1.5F` |
| `Double` | 双精度浮点 | `1.5` / `1.5R` |
| `Decimal` | 高精度小数 | `1.5D` |
| `Char` | 单个字符 | `"a"c` |
| `String` | 字符串 | `"abc"` |
| `Date` | 日期时间 | `#2026-01-31#` |
| `Object` | 任意类型 | |
<!--rehype:className=show-header-->

### 数字字面量

```vbnet
Console.WriteLine(&HFF)      ' => 255
Console.WriteLine(&B1010)    ' => 10
Console.WriteLine(&O17)      ' => 15
Console.WriteLine(1_000_000) ' => 1000000
```

### 可空类型

```vbnet
Dim n As Integer? = Nothing
Console.WriteLine(n.HasValue)  ' => False
Console.WriteLine(If(n, -1))   ' => -1
n = 5
Console.WriteLine(n.Value + 1) ' => 6
```

### 类型转换
<!--rehype:wrap-class=col-span-2-->

```vbnet
Console.WriteLine(CInt("42") + 1)  ' => 43
Console.WriteLine(CInt(2.5))       ' => 2
Console.WriteLine(CInt(3.5))       ' => 4
Console.WriteLine(Fix(2.9))        ' => 2
Console.WriteLine(CStr(3) & "个")  ' => 3个
Console.WriteLine(CBool(1))        ' => True

Dim num As Integer
If Integer.TryParse("12x", num) Then
  Console.WriteLine(num)
Else
  Console.WriteLine("无法转换")    ' => 无法转换
End If
```

`CInt` 采用银行家舍入（四舍六入五成双），截断小数用 `Fix`

### 引用类型转换

```vbnet
Dim obj As Object = "文本"
' 类型必须完全一致，否则抛出异常
Dim s1 = DirectCast(obj, String)
' 失败时返回 Nothing
Dim list = TryCast(obj, ArrayList)

Console.WriteLine(s1)                  ' => 文本
Console.WriteLine(list Is Nothing)     ' => True
Console.WriteLine(TypeOf obj Is String) ' => True
```

运算符
----

### 算术

| 运算符 | 说明 | 示例 |
| :- | :- | :- |
| `+` `-` `*` | 加、减、乘 | |
| `/` | 浮点除法 | `7 / 2` → `3.5` |
| `\` | 整数除法 | `7 \ 2` → `3` |
| `Mod` | 取余 | `7 Mod 2` → `1` |
| `^` | 乘方 | `2 ^ 3` → `8` |
| `&` | 字符串连接 | `"a" & 1` → `"a1"` |
<!--rehype:className=show-header-->

支持 `+=`、`-=`、`*=`、`/=`、`\=`、`^=`、`&=`，没有 `++` 和 `--`

### 比较与逻辑

| 运算符 | 说明 |
| :- | :- |
| `=` `<>` | 等于、不等于 |
| `<` `>` `<=` `>=` | 大小比较 |
| `Is` `IsNot` | 是否同一引用 |
| `Like` | 模式匹配 |
| `Not` | 非 |
| `AndAlso` `OrElse` | 短路与、短路或 |
| `And` `Or` `Xor` | 不短路，也用于按位运算 |
<!--rehype:className=show-header-->

### 示例

```vbnet
Console.WriteLine(7 \ 2)   ' => 3
Console.WriteLine(7 / 2)   ' => 3.5
Console.WriteLine(2 ^ 10)  ' => 1024
Console.WriteLine("a1" Like "[a-z]#") ' => True

Dim s As String = Nothing
' AndAlso 短路，不会访问 s.Length
Console.WriteLine(s IsNot Nothing AndAlso s.Length > 0) ' => False
```

字符串
----

### 插值与格式化

```vbnet
Dim user = "小明"
Dim price = 12.5
Console.WriteLine($"{user}: {price:F2}") ' => 小明: 12.50
Console.WriteLine($"[{user,4}]")         ' => [  小明]
Console.WriteLine((255).ToString("X"))   ' => FF
Console.WriteLine((0.256).ToString("0.0%")) ' => 25.6%
```

### 引号与多行

```vbnet
' 两个双引号表示一个双引号
Console.WriteLine("他说 ""你好""") ' => 他说 "你好"

' 反斜杠不转义
Console.WriteLine("C:\temp\new")   ' => C:\temp\new

' 字符串可以直接跨行
Dim text = "第一行
第二行"
Console.WriteLine(text.Contains(vbLf)) ' => True
```

换行常量：`vbCrLf`、`vbLf`、`Environment.NewLine`，制表符：`vbTab`

### 常用方法
<!--rehype:wrap-class=row-span-2-->

```vbnet
Dim s = "  Hello VB  "
Dim t = s.Trim()
Console.WriteLine(t)                    ' => Hello VB
Console.WriteLine(t.Length)             ' => 8
Console.WriteLine(t.ToUpper())          ' => HELLO VB
Console.WriteLine(t.Replace("VB", "C#")) ' => Hello C#
Console.WriteLine(t.Substring(0, 5))    ' => Hello
Console.WriteLine(t.IndexOf("VB"))      ' => 6
Console.WriteLine(t.StartsWith("He"))   ' => True
Console.WriteLine(t(0))                 ' => H

Dim parts = "a,b,c".Split(","c)
Console.WriteLine(parts.Length)         ' => 3
Console.WriteLine(String.Join("-", parts)) ' => a-b-c
Console.WriteLine(String.IsNullOrEmpty("")) ' => True
```

### StringBuilder

```vbnet
Dim sb As New System.Text.StringBuilder()
For i = 1 To 3
  sb.Append(i).Append(";")
Next
Console.WriteLine(sb.ToString()) ' => 1;2;3;
```

循环中大量拼接字符串时使用

流程控制
----

### If

```vbnet
Dim score = 75
If score >= 90 Then
  Console.WriteLine("优秀")
ElseIf score >= 60 Then
  Console.WriteLine("及格") ' => 及格
Else
  Console.WriteLine("不及格")
End If

' 单行形式
If score > 0 Then Console.WriteLine("有效") ' => 有效

' 三元表达式，只计算需要的分支
Console.WriteLine(If(score >= 60, "过", "挂")) ' => 过
```

### Select Case

```vbnet
Dim n = 15
Select Case n
  Case 1
    Console.WriteLine("一")
  Case 2, 3
    Console.WriteLine("二或三")
  Case 4 To 10
    Console.WriteLine("四到十")
  Case Is > 10
    Console.WriteLine("大于十") ' => 大于十
  Case Else
    Console.WriteLine("其他")
End Select
```

每个 `Case` 执行完自动结束，不需要 `Break`

### For

```vbnet
For i = 1 To 3
  Console.Write(i & " ")
Next
Console.WriteLine() ' => 1 2 3

' 包含终值，Step 指定步长
For i = 10 To 0 Step -5
  Console.Write(i & " ")
Next
Console.WriteLine() ' => 10 5 0

For Each c In "abc"
  If c = "b"c Then Continue For
  Console.Write(c)
Next
Console.WriteLine() ' => ac
```

### While 与 Do

```vbnet
Dim i = 0
While i < 3
  i += 1
End While
Console.WriteLine(i) ' => 3

' 先判断：Do While / Do Until
Do Until i = 0
  i -= 1
Loop
Console.WriteLine(i) ' => 0

' 后判断：至少执行一次
Do
  i += 1
  If i = 5 Then Exit Do
Loop While True
Console.WriteLine(i) ' => 5
```

### 退出语句

| 语句 | 说明 |
| :- | :- |
| `Exit For` / `Exit Do` / `Exit While` | 跳出循环 |
| `Continue For` / `Continue Do` | 进入下一次循环 |
| `Exit Sub` / `Exit Function` | 退出过程 |
| `Return` | 返回（可带值） |
<!--rehype:className=show-header-->

集合
----

### 数组

```vbnet
' 括号内是最大下标，不是长度
Dim a(2) As Integer
Console.WriteLine(a.Length)  ' => 3

Dim nums = {3, 1, 2}
Array.Sort(nums)
Console.WriteLine(nums(0))   ' => 1

' 调整大小并保留原有元素
ReDim Preserve nums(3)
Console.WriteLine(nums.Length) ' => 4

' 二维数组
Dim grid = {{1, 2}, {3, 4}}
Console.WriteLine(grid(1, 0)) ' => 3
```

### List

```vbnet
Dim list As New List(Of String) From {"a", "b"}
list.Add("c")
list.Insert(0, "z")
list.Remove("b")
Console.WriteLine(list.Count)         ' => 3
Console.WriteLine(list(0))            ' => z
Console.WriteLine(list.Contains("c")) ' => True
```

### Dictionary

```vbnet
Dim ages As New Dictionary(Of String, Integer) From {
  {"小明", 18},
  {"小红", 20}
}
ages("小刚") = 22

Dim age As Integer
If ages.TryGetValue("小红", age) Then
  Console.WriteLine(age) ' => 20
End If
Console.WriteLine(ages.ContainsKey("无")) ' => False

For Each kv In ages
  Console.Write($"{kv.Key}={kv.Value};")
Next
Console.WriteLine() ' => 小明=18;小红=20;小刚=22;
```

### 元组

```vbnet
Dim p = (Name:="小明", Age:=18)
Console.WriteLine(p.Name) ' => 小明

Function MinMax(xs As Integer()) As (Min As Integer, Max As Integer)
  Return (xs.Min(), xs.Max())
End Function

Dim r = MinMax({3, 9, 1})
Console.WriteLine($"{r.Min} {r.Max}") ' => 1 9
```

过程与函数
----

### Sub 与 Function

```vbnet
' Sub 没有返回值
Sub Greet(name As String)
  Console.WriteLine($"你好, {name}")
End Sub

' Function 有返回值
Function Add(a As Integer, b As Integer) As Integer
  Return a + b
End Function

Greet("VB") ' => 你好, VB
Console.WriteLine(Add(1, 2)) ' => 3
```

### 参数

```vbnet
' 可选参数必须有默认值
Function Power(x As Integer, Optional n As Integer = 2) As Double
  Return x ^ n
End Function

' 可变参数
Function Sum(ParamArray xs As Integer()) As Integer
  Return xs.Sum()
End Function

Console.WriteLine(Power(3))          ' => 9
Console.WriteLine(Power(n:=3, x:=2)) ' => 8
Console.WriteLine(Sum(1, 2, 3))      ' => 6
```

### 按引用传递

```vbnet
' 默认 ByVal，ByRef 可以修改实参
Sub Swap(ByRef a As Integer, ByRef b As Integer)
  Dim t = a
  a = b
  b = t
End Sub

Dim x = 1, y = 2
Swap(x, y)
Console.WriteLine($"{x} {y}") ' => 2 1
```

### Lambda 与委托

```vbnet
Dim square = Function(n As Integer) n * n
Console.WriteLine(square(4)) ' => 16

Dim log As Action(Of String) =
  Sub(m) Console.WriteLine("> " & m)
log("ok") ' => > ok

Dim calc As Func(Of Integer, Integer, Integer) =
  Function(a, b)
    Return a * b
  End Function
Console.WriteLine(calc(3, 4)) ' => 12
```

已有的过程用 `AddressOf 过程名` 转为委托

### 迭代器

```vbnet
Iterator Function Evens(max As Integer) As IEnumerable(Of Integer)
  For i = 0 To max Step 2
    Yield i
  Next
End Function

Console.WriteLine(String.Join(",", Evens(6))) ' => 0,2,4,6
```

### 扩展方法

```vbnet
Module StringExtensions
  <System.Runtime.CompilerServices.Extension>
  Function Shout(s As String) As String
    Return s.ToUpper() & "!"
  End Function
End Module

Console.WriteLine("hi".Shout()) ' => HI!
```

扩展方法必须定义在 `Module` 中

面向对象
----

### 类
<!--rehype:wrap-class=row-span-2-->

```vbnet
Class Person
  ' 字段
  Private ReadOnly _id As Integer
  ' 自动属性
  Public Property Name As String
  Public Property Age As Integer = 0
  ' 只读自动属性
  Public ReadOnly Property Tags As New List(Of String)
  ' 静态成员
  Public Shared Count As Integer

  ' 构造函数
  Public Sub New(id As Integer, name As String)
    _id = id
    Me.Name = name
    Count += 1
  End Sub

  Public Overrides Function ToString() As String
    Return $"{_id}:{Name}"
  End Function
End Class

Dim p As New Person(1, "小明") With {.Age = 18}
Console.WriteLine(p)            ' => 1:小明
Console.WriteLine(p.Age)        ' => 18
Console.WriteLine(Person.Count) ' => 1
```

### 完整属性

```vbnet
Class Temperature
  Private _c As Double

  Public Property Celsius As Double
    Get
      Return _c
    End Get
    Set(value As Double)
      _c = Math.Max(value, -273.15)
    End Set
  End Property

  Public ReadOnly Property Fahrenheit As Double
    Get
      Return _c * 9 / 5 + 32
    End Get
  End Property
End Class

Dim t As New Temperature With {.Celsius = 100}
Console.WriteLine(t.Fahrenheit) ' => 212
```

### 继承
<!--rehype:wrap-class=row-span-2-->

```vbnet
MustInherit Class Animal
  Public MustOverride Function Sound() As String

  Public Overridable Function Describe() As String
    Return "动物: " & Sound()
  End Function
End Class

Class Dog
  Inherits Animal

  Public Overrides Function Sound() As String
    Return "汪"
  End Function

  Public Overrides Function Describe() As String
    Return MyBase.Describe() & "!"
  End Function
End Class

Dim a As Animal = New Dog()
Console.WriteLine(a.Describe()) ' => 动物: 汪!
```

### 接口

```vbnet
Interface IShape
  Function Area() As Double
End Interface

Class Square
  Implements IShape
  Public Property Side As Double

  Public Function Area() As Double Implements IShape.Area
    Return Side * Side
  End Function
End Class

Dim s As IShape = New Square With {.Side = 3}
Console.WriteLine(s.Area()) ' => 9
```

### 修饰符

| VB.NET | C# |
| :- | :- |
| `Friend` | `internal` |
| `Shared` | `static` |
| `MustInherit` | `abstract`（类） |
| `MustOverride` | `abstract`（成员） |
| `Overridable` | `virtual` |
| `Overrides` | `override` |
| `NotInheritable` | `sealed` |
| `Me` / `MyBase` | `this` / `base` |
| `Nothing` | `null` / `default` |
<!--rehype:className=show-header-->

### 结构与枚举

```vbnet
Structure Point
  Public X As Integer
  Public Y As Integer
End Structure

Enum Level
  Low = 1
  High
End Enum

Dim p1 As New Point With {.X = 1}
Dim p2 = p1 ' 值类型，复制一份
p2.X = 9
Console.WriteLine(p1.X)          ' => 1
Console.WriteLine(Level.High)    ' => 2
Console.WriteLine(Level.High.ToString()) ' => High
```

### 泛型

```vbnet
Class Box(Of T)
  Public Property Value As T
End Class

Function Largest(Of T As IComparable(Of T))(a As T, b As T) As T
  Return If(a.CompareTo(b) >= 0, a, b)
End Function

Dim b As New Box(Of Integer) With {.Value = 7}
Console.WriteLine(b.Value)            ' => 7
Console.WriteLine(Largest("a", "b"))  ' => b
```

### 事件

```vbnet
Class Button
  Public Event Click(sender As Object, e As EventArgs)

  Public Sub Press()
    RaiseEvent Click(Me, EventArgs.Empty)
  End Sub
End Class

Dim btn As New Button()
AddHandler btn.Click,
  Sub(sender, e) Console.WriteLine("已点击")
btn.Press() ' => 已点击
```

用 `RemoveHandler` 取消订阅，`WithEvents` 字段配合 `Handles` 子句可以声明式绑定

LINQ
----

### 查询语法

```vbnet
Dim nums = {5, 2, 8, 1}

Dim q = From n In nums
        Where n > 1
        Order By n Descending
        Select n * 10

Console.WriteLine(String.Join(",", q)) ' => 80,50,20
```

### 方法语法

```vbnet
Dim words = {"pear", "fig", "apple"}

Dim r = words.
  Where(Function(w) w.Length > 3).
  OrderBy(Function(w) w).
  Select(Function(w) w.ToUpper())

Console.WriteLine(String.Join(",", r))  ' => APPLE,PEAR
Console.WriteLine(words.Any(Function(w) w = "fig")) ' => True
Console.WriteLine(words.Sum(Function(w) w.Length))  ' => 12
```

### 分组

```vbnet
Dim words = {"ant", "bee", "ape"}

Dim groups = From w In words
             Group w By Key = w(0) Into Items = Group, Count()

For Each g In groups
  Console.WriteLine($"{g.Key} {g.Count}")
Next
' => a 2
' => b 1
```

异常、异步与文件
----

### 异常处理

```vbnet
Try
  Dim n = Integer.Parse("abc")
Catch ex As FormatException When ex.Message <> ""
  Console.WriteLine("格式错误") ' => 格式错误
Catch ex As Exception
  Console.WriteLine(ex.Message)
Finally
  Console.WriteLine("清理")     ' => 清理
End Try
```

抛出异常：`Throw New ArgumentException("无效参数")`，在 `Catch` 中单独写 `Throw` 会重新抛出并保留堆栈

### 异步

```vbnet
Async Function LoadAsync(id As Integer) As Task(Of String)
  Await Task.Delay(10)
  Return $"数据{id}"
End Function

Dim one = Await LoadAsync(1)
Console.WriteLine(one) ' => 数据1

Dim all = Await Task.WhenAll(LoadAsync(2), LoadAsync(3))
Console.WriteLine(String.Join(",", all)) ' => 数据2,数据3
```

`Await` 只能在 `Async` 过程中使用，`Sub Main` 不能是 `Async`，可调用 `MainAsync().GetAwaiter().GetResult()`

### 文件与 Using

```vbnet
Dim path = IO.Path.GetTempFileName()
IO.File.WriteAllText(path, "第一行" & vbLf & "第二行")

For Each line In IO.File.ReadLines(path)
  Console.WriteLine(line)
Next
' => 第一行
' => 第二行

' Using 结束时自动释放资源
Using reader As New IO.StreamReader(path)
  Console.WriteLine(reader.ReadLine()) ' => 第一行
End Using
IO.File.Delete(path)
```

### 日期

```vbnet
Dim d = #2026-01-31#
Console.WriteLine(d.ToString("yyyy/MM/dd"))  ' => 2026/01/31
Console.WriteLine(d.AddMonths(1).Day)        ' => 28
Console.WriteLine((#2026-03-01# - d).Days)   ' => 29
```

当前时间：`Date.Now`，当天零点：`Date.Today`

### XML 字面量

```vbnet
Dim name = "VB"
Dim doc = <book id="1">
            <title><%= name %></title>
          </book>
Console.WriteLine(doc.@id)            ' => 1
Console.WriteLine(doc.<title>.Value)  ' => VB
```

`<%= %>` 中嵌入表达式，这是 VB.NET 独有的语法

另见
----

- [Visual Basic 文档](https://learn.microsoft.com/zh-cn/dotnet/visual-basic/) _(learn.microsoft.com)_
- [Visual Basic 语言参考](https://learn.microsoft.com/zh-cn/dotnet/visual-basic/language-reference/) _(learn.microsoft.com)_
- [C# 备忘清单](./cs.md)
