Haxe 备忘清单
===

[Haxe](https://haxe.org/) 是一种静态类型的跨平台编程语言，同一份代码可以编译为 JavaScript、C++、Java、Python、PHP 等目标。本清单基于 Haxe 4.3

入门
----

### Hello World

```haxe
class Main {
  static function main() {
    // 输出: Main.hx:4: Hello, World!
    trace("Hello, World!");
  }
}
```

保存为 `Main.hx`，文件名（模块名）必须以大写字母开头

### 编译运行

```bash
# 直接解释执行
$ haxe --main Main --interp
# 编译为 JavaScript
$ haxe --main Main --js main.js
# 编译为 Python
$ haxe --main Main --python main.py
# 编译为 C++（需要 hxcpp 库）
$ haxelib install hxcpp
$ haxe --main Main --cpp out
```

### 构建文件

```bash
# build.hxml
--class-path src
--main Main
--library utest
--define analyzer-optimize
--js bin/main.js
```

执行 `haxe build.hxml`，多个目标之间用 `--next` 分隔

### 变量

```haxe
var age:Int = 18;
var name = "小明";   // 类型推断
final max = 100;     // 不能重新赋值
var a = 1, b = 2;

age += 1;
trace(age);          // => 19
trace(a + b + max);  // => 103
```

### 注释与输出

```haxe
// 单行注释
/* 多行注释 */

trace("带文件名和行号");  // => 带文件名和行号
trace("多个值", 1, true); // 可以同时输出多个值
// 不带位置信息，仅限 sys 目标
Sys.println("纯文本");   // => 纯文本
```

`trace` 可以用 `--no-traces` 在编译时移除

### 模块级函数

```haxe
function add(a:Int, b:Int):Int {
  return a + b;
}

trace(add(1, 2)); // => 3
```

Haxe 4.2 起，函数和变量可以直接定义在模块中，不需要放在类里

类型
----

### 基本类型

| 类型 | 说明 |
| :- | :- |
| `Int` | 整数 |
| `Float` | 双精度浮点数 |
| `Bool` | `true` / `false` |
| `String` | 字符串 |
| `Void` | 无返回值 |
| `Dynamic` | 跳过类型检查 |
| `Any` | 任意类型，使用前需要转换 |
| `Null<T>` | 可为空的 `T` |
<!--rehype:className=show-header-->

### 类型转换

```haxe
trace(Std.parseInt("42"));     // => 42
trace(Std.parseInt("abc"));    // => null
trace(Std.parseFloat("1.5"));  // => 1.5
trace(Std.int(2.9));           // => 2
trace(Std.string(3) + "个");   // => 3个
trace(Std.isOfType("a", String)); // => true
```

`Int` 可隐式转为 `Float`，反过来需要 `Std.int`

### 运算符
<!--rehype:wrap-class=row-span-2-->

| 运算符 | 说明 |
| :- | :- |
| `+` `-` `*` `/` `%` | 算术，`/` 总是返回 `Float` |
| `++` `--` | 自增、自减 |
| `==` `!=` `<` `>` `<=` `>=` | 比较 |
| `&&` `\|\|` `!` | 逻辑 |
| `&` `\|` `^` `~` `<<` `>>` `>>>` | 位运算 |
| `? :` | 三元 |
| `...` | 整数区间 |
| `??` `??=` | 空值合并（4.3） |
| `?.` | 空值安全访问（4.3） |
| `is` | 类型检查（4.2） |
<!--rehype:className=show-header-->

### 空值处理

```haxe
var s:Null<String> = null;
trace(s ?? "默认");  // => 默认
trace(s?.length);    // => null

s ??= "abc";
trace(s?.length);    // => 3
```

在类上添加 `@:nullSafety` 可开启空安全检查

### 匿名结构

```haxe
typedef User = {
  final name:String;
  var ?age:Int; // 可选字段
}

var u:User = {name: "小明"};
trace(u.name); // => 小明
trace(u.age);  // => null
```

### 类型检查与转换

```haxe
var v:Any = "hi";
if (v is String) {
  var s = cast(v, String); // 安全转换，失败会抛出异常
  trace(s.length); // => 2
}
```

不带类型的 `cast v` 不做任何检查

字符串
----

### 字符串插值

```haxe
var name = "Haxe";
// 只有单引号支持插值
trace('你好, $name');       // => 你好, Haxe
trace('1 + 1 = ${1 + 1}');  // => 1 + 1 = 2
trace("不插值: $name");     // => 不插值: $name
trace('价格: $$5');         // => 价格: $5
```

### 常用方法

```haxe
var s = "Hello Haxe";
trace(s.length);            // => 10
trace(s.toUpperCase());     // => HELLO HAXE
trace(s.charAt(0));         // => H
trace(s.indexOf("Haxe"));   // => 6
trace(s.indexOf("x"));      // => 8
trace(s.substr(6, 2));      // => Ha
trace(s.substring(0, 5));   // => Hello
trace(s.split(" ").length); // => 2
```

### StringTools

```haxe
using StringTools;

var s = "  a-b  ";
trace(s.trim());                 // => a-b
trace(s.trim().replace("-", "+")); // => a+b
trace("abc".startsWith("ab"));   // => true
trace("abc".contains("bc"));     // => true
trace("7".lpad("0", 3));         // => 007
trace(StringTools.hex(255));     // => FF
```

### 正则表达式

```haxe
var r = ~/(\d+)-(\d+)/;
if (r.match("tel 010-1234")) {
  trace(r.matched(0)); // => 010-1234
  trace(r.matched(2)); // => 1234
}
trace(~/\s+/g.replace("a  b c", "_")); // => a_b_c
trace(~/,/g.split("a,b,c").length);    // => 3
```

集合
----

### 数组
<!--rehype:wrap-class=row-span-2-->

```haxe
var a = [3, 1, 2];
a.push(4);
a.unshift(0);
trace(a);              // => [0,3,1,2,4]
trace(a.length);       // => 5
trace(a[1]);           // => 3
trace(a.pop());        // => 4
trace(a.shift());      // => 0
trace(a.indexOf(2));   // => 2
trace(a.contains(9));  // => false

a.sort((x, y) -> x - y);
trace(a);              // => [1,2,3]
trace(a.slice(0, 2));  // => [1,2]
trace(a.concat([4]));  // => [1,2,3,4]
trace(a.join("-"));    // => 1-2-3
trace(a.map(x -> x * 2));      // => [2,4,6]
trace(a.filter(x -> x > 1));   // => [2,3]
```

### 数组推导

```haxe
var squares = [for (i in 0...5) i * i];
trace(squares); // => [0,1,4,9,16]

var evens = [for (i in 0...10) if (i % 2 == 0) i];
trace(evens);   // => [0,2,4,6,8]
```

### Map

```haxe
var ages = ["小明" => 18, "小红" => 20];
ages["小刚"] = 22;
trace(ages["小明"]);         // => 18
trace(ages.exists("无"));    // => false
trace(ages.get("无"));       // => null
ages.remove("小刚");

var total = 0;
for (name => age in ages) {
  total += age;
}
trace(total);                // => 38
```

空 Map：`new Map<String, Int>()`，遍历顺序不保证与插入顺序一致

### Lambda

```haxe
using Lambda;

var a = [1, 2, 3, 4];
trace(a.fold((x, sum) -> sum + x, 0)); // => 10
trace(a.exists(x -> x > 3));           // => true
trace(a.foreach(x -> x > 0));          // => true
trace(a.find(x -> x > 2));             // => 3
trace(a.count(x -> x % 2 == 0));       // => 2
```

流程控制
----

### 条件

```haxe
var score = 75;
if (score >= 90) {
  trace("优秀");
} else if (score >= 60) {
  trace("及格"); // => 及格
} else {
  trace("不及格");
}

// if 是表达式，有返回值
var r = if (score >= 60) "过" else "挂";
trace(r); // => 过
```

### 循环

```haxe
// 0...3 不包含 3
for (i in 0...3) Sys.print('$i ');
Sys.println(""); // => 0 1 2

for (i => v in ["a", "b"]) {
  trace('$i: $v');
}
// => 0: a
// => 1: b

var n = 3;
while (n > 0) {
  n--;
  if (n == 1) break;
}
trace(n); // => 1

do n++ while (n < 5);
trace(n); // => 5
```

### switch 与模式匹配
<!--rehype:wrap-class=row-span-2-->

```haxe
function describe(v:Array<Int>):String {
  return switch v {
    case []: "空";
    case [x]: '一个: $x';
    case [1, _]: "以 1 开头";
    case [x, y] if (x == y): "相同";
    case _: "其他";
  }
}

trace(describe([]));        // => 空
trace(describe([5]));       // => 一个: 5
trace(describe([1, 9]));    // => 以 1 开头
trace(describe([2, 2]));    // => 相同
trace(describe([1, 2, 3])); // => 其他

var day = 6;
trace(switch day {
  case 6 | 7: "周末";
  default: "工作日";
}); // => 周末
```

不需要 `break`，匹配枚举时编译器会检查是否遗漏分支

### 异常

```haxe
import haxe.Exception;

try {
  throw new Exception("出错了");
} catch (e:Exception) {
  trace(e.message); // => 出错了
}

try {
  throw "任意值";
} catch (e:String) {
  trace(e);         // => 任意值
}
```

Haxe 没有 `finally`

函数
----

### 参数

```haxe
function greet(name:String, greeting = "你好"):String {
  return '$greeting, $name';
}

// ? 表示可选，默认为 null
function size(?s:String):Int {
  return s == null ? 0 : s.length;
}

// 剩余参数
function sum(...nums:Int):Int {
  var t = 0;
  for (n in nums) t += n;
  return t;
}

trace(greet("小明"));       // => 你好, 小明
trace(greet("小明", "嗨")); // => 嗨, 小明
trace(size());              // => 0
trace(sum(1, 2, 3));        // => 6
trace(sum(...[4, 5]));      // => 9
```

### 箭头函数与函数类型

```haxe
var add = (a:Int, b:Int) -> a + b;
trace(add(1, 2)); // => 3

var op:(Int, Int) -> Int = (a, b) -> a * b;
trace(op(3, 4));  // => 12

// 部分应用
var add5 = add.bind(5, _);
trace(add5(1));   // => 6
```

### 静态扩展

```haxe
class IntTools2 {
  public static function double(i:Int):Int {
    return i * 2;
  }
}
```

在其他模块中使用：

```haxe
using IntTools2;

trace(21.double()); // => 42
```

第一个参数的类型就是被扩展的类型

面向对象
----

### 类
<!--rehype:wrap-class=row-span-2-->

```haxe
class Person {
  public static var count = 0;

  public final name:String;
  public var age:Int;

  var secret = "x"; // 默认为 private

  public function new(name:String, age = 0) {
    this.name = name;
    this.age = age;
    count++;
  }

  public function toString():String {
    return '$name($age)';
  }
}

var p = new Person("小明", 18);
trace(p);            // => 小明(18)
trace(Person.count); // => 1
```

`private` 成员在子类中也可以访问，相当于其他语言的 `protected`

### 属性

```haxe
class Circle {
  public var r(default, set):Float = 1;
  public var area(get, never):Float;
  // 外部只读
  public var id(default, null):Int = 7;

  public function new() {}

  function set_r(v:Float):Float {
    return r = v < 0 ? 0 : v;
  }

  function get_area():Float {
    return 3 * r * r;
  }
}

var c = new Circle();
c.r = 2;
trace(c.area); // => 12
c.r = -1;
trace(c.r);    // => 0
trace(c.id);   // => 7
```

### 继承与接口
<!--rehype:wrap-class=row-span-2-->

```haxe
interface Speaker {
  function sound():String;
}

abstract class Animal implements Speaker {
  public function new() {}

  public abstract function sound():String;

  public function describe():String {
    return "动物: " + sound();
  }
}

class Dog extends Animal {
  public function sound():String {
    return "汪";
  }

  override public function describe():String {
    return super.describe() + "!";
  }
}

var a:Animal = new Dog();
trace(a.describe());   // => 动物: 汪!
trace(a is Speaker);   // => true
```

`final class` 不能被继承，抽象类需要 Haxe 4.2

### 泛型

```haxe
class Box<T> {
  public var value:T;

  public function new(value:T) {
    this.value = value;
  }
}

function longest<T:{var length(default, never):Int;}>(a:T, b:T):T {
  return a.length >= b.length ? a : b;
}

trace(new Box(7).value);      // => 7
trace(longest("ab", "abc"));  // => abc
```

### 枚举
<!--rehype:wrap-class=row-span-2-->

```haxe
enum Shape {
  Dot;
  Circle(r:Float);
  Rect(w:Float, h:Float);
}

function area(s:Shape):Float {
  return switch s {
    case Dot: 0;
    case Circle(r): 3 * r * r;
    case Rect(w, h): w * h;
  }
}

trace(area(Rect(2, 3))); // => 6
trace(area(Dot));        // => 0
trace(Circle(1));        // => Circle(1)

var isRound = Circle(2).match(Circle(_));
trace(isRound);          // => true
```

枚举的构造器可以携带参数，即代数数据类型

### 抽象类型

```haxe
abstract Meters(Float) from Float to Float {
  @:op(A + B)
  static function add(a:Meters, b:Meters):Meters;

  @:to
  public function toText():String {
    return this + "m";
  }
}

var d:Meters = 1.5;
var text:String = d + (2 : Meters);
trace(text); // => 3.5m
```

编译后只剩底层类型，没有运行时开销

### 枚举抽象

```haxe
enum abstract Color(String) to String {
  var Red = "#f00";
  var Green = "#0f0";
}

var c:Color = Red;
trace(c);            // => #f00
trace(c == Green);   // => false
```

进阶
----

### 条件编译

```haxe
#if js
trace("JavaScript");
#elseif (cpp || java)
trace("原生");
#else
trace("其他"); // => 其他
#end

#if (haxe >= "4.3.0")
trace("支持 ??"); // => 支持 ??
#end
```

自定义标志：`haxe -D my_flag`，在代码中用 `#if my_flag` 判断

### 元数据

| 元数据 | 说明 |
| :- | :- |
| `@:keep` | 防止被死代码消除 |
| `@:native("名称")` | 指定生成代码中的名称 |
| `@:nullSafety` | 开启空安全检查 |
| `@:deprecated` | 使用时给出警告 |
| `@:generic` | 为每个类型参数生成单独的类 |
| `@:expose` | 导出到 JavaScript |
<!--rehype:className=show-header-->

### JSON

```haxe
import haxe.Json;

var o:{name:String, tags:Array<Int>} =
  Json.parse('{"name": "Haxe", "tags": [1, 2]}');
trace(o.name);              // => Haxe
trace(o.tags.length);       // => 2
trace(Json.stringify([1, 2])); // => [1,2]
```

### 文件读写

```haxe
import sys.FileSystem;
import sys.io.File;

File.saveContent("demo.txt", "第一行\n第二行");
trace(File.getContent("demo.txt").split("\n").length); // => 2
trace(FileSystem.exists("demo.txt")); // => true
FileSystem.deleteFile("demo.txt");
```

`sys` 包只能用于 C++、Python、Java 等系统目标，浏览器中不可用

### 调用 JavaScript

```haxe
import js.Browser;

@:native("Math")
extern class JsMath {
  static function hypot(a:Float, b:Float):Float;
}

class Main {
  static function main() {
    var el = Browser.document.getElementById("app");
    el.textContent = 'hypot: ${JsMath.hypot(3, 4)}';
    // 直接嵌入 JavaScript
    js.Syntax.code("console.log({0})", el);
  }
}
```

### 宏

```haxe
import haxe.macro.Expr;

class Macros {
  // 在编译时执行，返回的表达式会插入调用处
  public static macro function buildTime():Expr {
    return macro $v{Date.now().toString()};
  }
}
```

调用方式与普通静态函数相同：`Macros.buildTime()`

### haxelib

| 命令 | 说明 |
| :- | :- |
| `haxelib install <库>` | 安装库 |
| `haxelib list` | 已安装的库 |
| `haxelib update <库>` | 更新库 |
| `haxelib remove <库>` | 删除库 |
| `haxelib git <库> <地址>` | 从 Git 安装 |
| `haxelib newrepo` | 为当前目录创建本地库 |
<!--rehype:className=show-header-->

另见
----

- [Haxe 官网](https://haxe.org/) _(haxe.org)_
- [Haxe 手册](https://haxe.org/manual/introduction.html) _(haxe.org)_
- [标准库 API](https://api.haxe.org/) _(api.haxe.org)_
- [在线运行 Haxe](https://try.haxe.org/) _(try.haxe.org)_
