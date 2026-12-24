Verilog 备忘清单
===

[Verilog](https://ieeexplore.ieee.org/document/1620780) 是一种硬件描述语言 (HDL)，用于数字电路的设计、仿真与综合。本清单基于 Verilog-2005，并包含 SystemVerilog 的常用扩展

入门
----

### 第一个模块

```verilog
// 与门
module and_gate (
  input  wire a,
  input  wire b,
  output wire y
);
  assign y = a & b;
endmodule
```

一个模块对应一块硬件，端口是它的引脚

### 仿真运行

使用开源仿真器 [Icarus Verilog](https://steveicarus.github.io/iverilog/)

```bash
# 安装
$ brew install icarus-verilog
$ sudo apt install iverilog

# 编译并运行
$ iverilog -o sim top.v tb.v
$ vvp sim

# 启用 SystemVerilog
$ iverilog -g2012 -o sim top.sv
# 只检查语法
$ iverilog -t null top.v
```

### 注释与标识符

```verilog
// 单行注释
/* 多行
   注释 */
wire data_valid;  // 区分大小写
wire Data_Valid;  // 另一个信号
wire \bus[0] ;    // 转义标识符，以空格结尾
```

### 模块例化
<!--rehype:wrap-class=col-span-2-->

```verilog
module half_adder (input a, b, output sum, carry);
  assign sum   = a ^ b;
  assign carry = a & b;
endmodule

module full_adder (input a, b, cin, output sum, cout);
  wire s1, c1, c2;
  // 按名称连接（推荐）
  half_adder u0 (.a(a), .b(b), .sum(s1), .carry(c1));
  // 按位置连接
  half_adder u1 (s1, cin, sum, c2);
  assign cout = c1 | c2;
endmodule
```

### 四值逻辑

| 值 | 含义 |
| :- | :- |
| `0` | 逻辑 0 / 假 |
| `1` | 逻辑 1 / 真 |
| `x` | 未知值 |
| `z` | 高阻态 |
<!--rehype:className=show-header-->

`reg` 未赋值前为 `x`，未驱动的 `wire` 为 `z`

数据类型
----

### 线网与变量

```verilog
wire       en;       // 1 位线网
wire [7:0] bus;      // 8 位总线
reg        q;        // 1 位变量
reg  [3:0] count;    // 4 位变量
reg signed [7:0] s;  // 有符号数
integer    i;        // 32 位有符号数
real       r;        // 浮点数，不可综合
time       t;        // 64 位，保存仿真时间
```

### wire 与 reg

| 类型 | 赋值位置 |
| :- | :- |
| `wire` | `assign` 或模块输出 |
| `reg` | `always` / `initial` 块 |
<!--rehype:className=show-header-->

`reg` 不一定综合为寄存器，组合逻辑的 `always` 块中同样使用 `reg`

### 数字字面量
<!--rehype:wrap-class=row-span-2-->

格式为 `位宽'进制数值`

```verilog
module literals;
  initial begin
    $display("%b", 4'b1010);      // 1010
    $display("%0d", 8'hFF);       // 255
    $display("%0d", 8'd200);      // 200
    $display("%0d", 6'o17);       // 15
    $display("%b", 8'b1010_0101); // 10100101
    $display("%b", 4'bx);         // xxxx
    $display("%b", 4'b1z0x);      // 1z0x
    $display("%0d", -8'sd5);      // -5
    $display("%0d", 4'd18);       // 2
  end
endmodule
```

- `b` 二进制、`o` 八进制、`d` 十进制、`h` 十六进制
- 超出位宽时截去高位
- 省略位宽时至少为 32 位

### 数组与存储器

```verilog
// 256 个 8 位字
reg [7:0] mem [0:255];
reg [7:0] byte0;

initial begin
  mem[0] = 8'hA5;
  byte0  = mem[0];
end
```

### 参数
<!--rehype:wrap-class=row-span-2-->

```verilog
module counter #(
  parameter WIDTH = 8
) (
  input                  clk, rst,
  output reg [WIDTH-1:0] q
);
  // 不能从外部修改
  localparam MAX = {WIDTH{1'b1}};

  always @(posedge clk)
    if (rst || q == MAX) q <= 0;
    else                 q <= q + 1'b1;
endmodule

module top (input clk, rst, output [3:0] q);
  // 例化时覆盖参数
  counter #(.WIDTH(4)) u0 (
    .clk(clk), .rst(rst), .q(q)
  );
endmodule
```

### 位选择

```verilog
wire [31:0] w = 32'h12345678;
wire        b = w[0];      // 0
wire [7:0]  h = w[31:24];  // 8'h12
// 从第 8 位起，向上取 8 位
wire [7:0]  u = w[8 +: 8];  // 8'h56
// 从第 15 位起，向下取 8 位
wire [7:0]  d = w[15 -: 8]; // 8'h56
```

运算符
----

### 算术与移位

| 运算符 | 示例 | 结果 |
| :- | :- | :- |
| `+` `-` `*` | `4'd3 * 4'd2` | `4'd6` |
| `/` | `7 / 2` | `3` |
| `%` | `-7 % 2` | `-1` |
| `**` | `2 ** 3` | `8` |
| `<<` | `4'b0011 << 2` | `4'b1100` |
| `>>` | `4'b1000 >> 2` | `4'b0010` |
| `>>>` | `4'sb1000 >>> 2` | `4'b1110` |
<!--rehype:className=show-header-->

`>>>` 仅对有符号数填充符号位

### 位运算与缩减

| 运算符 | 示例 | 结果 |
| :- | :- | :- |
| `~` | `~4'b1010` | `4'b0101` |
| `&` | `4'b1100 & 4'b1010` | `4'b1000` |
| `\|` | `4'b1100 \| 4'b1010` | `4'b1110` |
| `^` | `4'b1100 ^ 4'b1010` | `4'b0110` |
| 缩减与 | `&4'b1111` | `1'b1` |
| 缩减或 | `\|4'b0000` | `1'b0` |
| 缩减异或 | `^4'b1011` | `1'b1` |
<!--rehype:className=show-header-->

缩减运算符只有一个操作数，结果为 1 位

### 逻辑与比较

| 运算符 | 说明 |
| :- | :- |
| `!` `&&` `\|\|` | 逻辑非、与、或 |
| `>` `<` `>=` `<=` | 大小比较 |
| `==` `!=` | 相等，含 `x` / `z` 时结果可能为 `x` |
| `===` `!==` | 全等，`x` / `z` 也参与比较 |
| `sel ? a : b` | 条件运算符 |
<!--rehype:className=show-header-->

### 拼接与复制

```verilog
wire [3:0] a = 4'b1010;
wire [3:0] b = 4'b0011;
wire [7:0] c = {a, b};       // 10100011
wire [7:0] r = {2{a}};       // 10101010
// 符号扩展：4 位 -> 8 位
wire [7:0] e = {{4{a[3]}}, a}; // 11111010

wire       carry;
wire [3:0] sum;
assign {carry, sum} = a + b;
```

赋值与过程块
----

### 连续赋值

```verilog
wire a, b, sel;
wire y, z;

assign y = sel ? a : b;
// 三态输出
assign z = sel ? a : 1'bz;
```

右侧信号变化时立即更新，用于组合逻辑

### 组合逻辑

```verilog
reg  y;
wire a, b, sel;

always @(*) begin
  if (sel) y = a;
  else     y = b;
end
```

使用阻塞赋值 `=`，并为每个分支赋值，否则会产生锁存器

### 时序逻辑

```verilog
wire clk, rst_n, d;
reg  q;

// 异步复位（低有效）的 D 触发器
always @(posedge clk or negedge rst_n)
  if (!rst_n) q <= 1'b0;
  else        q <= d;
```

使用非阻塞赋值 `<=`

### 阻塞与非阻塞
<!--rehype:wrap-class=col-span-2-->

```verilog
module swap;
  reg [3:0] a, b;
  initial begin
    // 非阻塞：先计算所有右侧，再同时更新
    a = 1; b = 2;
    a <= b;
    b <= a;
    #1 $display("%0d %0d", a, b); // 2 1

    // 阻塞：按顺序立即更新
    a = 1; b = 2;
    a = b;
    b = a;
    $display("%0d %0d", a, b);    // 2 2
  end
endmodule
```

### 赋值规则

- 时序逻辑使用 `<=`
- 组合逻辑使用 `=`
- 不要在同一个 `always` 块中混用两者
- 不要在多个 `always` 块中给同一变量赋值

流程控制
----

### if / else

```verilog
reg  [1:0] grade;
wire [6:0] score;

always @(*) begin
  if (score >= 90)      grade = 2'd2;
  else if (score >= 60) grade = 2'd1;
  else                  grade = 2'd0;
end
```

### case

```verilog
wire [1:0] sel;
wire [3:0] a, b, c;
reg  [3:0] y;

always @(*) begin
  case (sel)
    2'b00:   y = a;
    2'b01:   y = b;
    2'b10,
    2'b11:   y = c;
    default: y = 4'b0;
  endcase
end
```

### casez

```verilog
wire [3:0] req;
reg  [1:0] idx;

// 优先编码器，? 表示不关心的位
always @(*) begin
  casez (req)
    4'b1???: idx = 2'd3;
    4'b01??: idx = 2'd2;
    4'b001?: idx = 2'd1;
    default: idx = 2'd0;
  endcase
end
```

### 循环
<!--rehype:wrap-class=row-span-2-->

```verilog
module loops;
  integer i;
  initial begin
    for (i = 0; i < 3; i = i + 1)
      $display("for %0d", i);

    i = 0;
    while (i < 3) i = i + 1;

    repeat (3) $display("repeat");

    // 用命名块提前退出
    begin : search
      forever begin
        i = i + 1;
        if (i == 10) disable search;
      end
    end
    $display("i = %0d", i); // i = 10
  end
endmodule
```

次数固定的 `for` 可以综合，会展开为并行的硬件

### generate
<!--rehype:wrap-class=row-span-2-->

```verilog
module xor_n #(
  parameter N = 4,
  parameter INVERT = 0
) (
  input  [N-1:0] a, b,
  output [N-1:0] y
);
  genvar i;
  generate
    for (i = 0; i < N; i = i + 1) begin : g_bit
      if (INVERT)
        assign y[i] = ~(a[i] ^ b[i]);
      else
        assign y[i] = a[i] ^ b[i];
    end
  endgenerate
endmodule
```

在编译时按参数重复或选择硬件

### function

```verilog
module parity (input [7:0] d, output p);
  // 只能包含组合逻辑，不能有延时
  function odd;
    input [7:0] v;
    odd = ^v;
  endfunction

  assign p = odd(d);
endmodule
```

### task

```verilog
module use_task;
  // 可以包含延时，可以有多个输出
  task add;
    input  [7:0] a, b;
    output [8:0] s;
    begin
      #1 s = a + b;
    end
  endtask

  reg [8:0] r;
  initial begin
    add(8'd200, 8'd100, r);
    $display("%0d", r); // 300
  end
endmodule
```

常用电路
----

### 计数器

```verilog
module counter8 (
  input            clk, rst_n, en,
  output reg [7:0] q
);
  always @(posedge clk or negedge rst_n)
    if (!rst_n)  q <= 8'd0;
    else if (en) q <= q + 8'd1;
endmodule
```

### 移位寄存器

```verilog
module shift8 (
  input            clk, din,
  output reg [7:0] q
);
  always @(posedge clk)
    q <= {q[6:0], din};
endmodule
```

### 上升沿检测

```verilog
module rise (input clk, sig, output pulse);
  reg last;
  always @(posedge clk) last <= sig;
  assign pulse = sig & ~last;
endmodule
```

### 有限状态机
<!--rehype:wrap-class=col-span-2 row-span-2-->

```verilog
// 检测序列 101（可重叠）
module detect_101 (
  input  clk, rst_n, din,
  output found
);
  localparam IDLE = 2'd0, S1 = 2'd1,
             S10  = 2'd2, S101 = 2'd3;
  reg [1:0] state, next;

  // 1. 状态寄存器
  always @(posedge clk or negedge rst_n)
    if (!rst_n) state <= IDLE;
    else        state <= next;

  // 2. 次态逻辑
  always @(*)
    case (state)
      IDLE:    next = din ? S1   : IDLE;
      S1:      next = din ? S1   : S10;
      S10:     next = din ? S101 : IDLE;
      S101:    next = din ? S1   : S10;
      default: next = IDLE;
    endcase

  // 3. 输出逻辑
  assign found = (state == S101);
endmodule
```

### 单端口 RAM

```verilog
module ram (
  input            clk, we,
  input      [7:0] addr, din,
  output reg [7:0] dout
);
  reg [7:0] mem [0:255];
  always @(posedge clk) begin
    if (we) mem[addr] <= din;
    dout <= mem[addr];
  end
endmodule
```

### 两级同步器

```verilog
// 将异步信号同步到 clk 时钟域
module sync2 (input clk, d, output reg q);
  reg meta;
  always @(posedge clk) begin
    meta <= d;
    q    <= meta;
  end
endmodule
```

测试平台
----

### 完整示例
<!--rehype:wrap-class=col-span-2 row-span-2-->

```verilog
`timescale 1ns / 1ps

module dut (input clk, rst_n, output reg [3:0] q);
  always @(posedge clk or negedge rst_n)
    if (!rst_n) q <= 0;
    else        q <= q + 1;
endmodule

module tb;
  reg        clk = 0;
  reg        rst_n = 0;
  wire [3:0] q;

  dut u0 (.clk(clk), .rst_n(rst_n), .q(q));

  always #5 clk = ~clk;  // 100 MHz 时钟

  initial begin
    $dumpfile("wave.vcd");  // 导出波形
    $dumpvars(0, tb);
    #12 rst_n = 1;
    repeat (5) @(posedge clk);
    #1;
    if (q !== 4'd5) $display("FAIL: q = %0d", q);
    else            $display("PASS");
    $finish;
  end
endmodule
```

使用 `gtkwave wave.vcd` 查看波形

### 延时与事件

| 写法 | 说明 |
| :- | :- |
| `#10` | 延时 10 个时间单位 |
| `@(posedge clk)` | 等待上升沿 |
| `@(negedge clk)` | 等待下降沿 |
| `@(a or b)` | 等待任一信号变化 |
| `wait (ready)` | 等待条件为真 |
<!--rehype:className=show-header-->

延时不可综合，仅用于仿真

### 系统任务

| 任务 | 说明 |
| :- | :- |
| `$display` | 打印并换行 |
| `$write` | 打印，不换行 |
| `$monitor` | 信号变化时自动打印 |
| `$time` | 当前仿真时间 |
| `$random` | 32 位有符号随机数 |
| `$readmemh` | 从十六进制文件加载存储器 |
| `$finish` | 结束仿真 |
| `$signed` | 转换为有符号数 |
| `$clog2` | 以 2 为底的对数，向上取整 |
<!--rehype:className=show-header-->

### 格式化占位符

| 占位符 | 说明 |
| :- | :- |
| `%b` | 二进制 |
| `%h` | 十六进制 |
| `%d` | 十进制 |
| `%0d` | 十进制，不补空格 |
| `%s` | 字符串 |
| `%t` | 时间 |
| `%m` | 当前模块的层次路径 |
<!--rehype:className=show-header-->

### 编译指令

```verilog
`timescale 1ns / 1ps  // 时间单位 / 精度
`define WIDTH 8
`default_nettype none // 禁止隐式声明线网

module directives;
  reg [`WIDTH-1:0] data = 8'd3;
`ifdef DEBUG
  initial $display("data = %0d", data);
`endif
endmodule
```

使用 `iverilog -DDEBUG` 定义宏

SystemVerilog
----

### logic 与专用过程块

```systemverilog
module sv_reg (
  input  logic       clk, rst_n,
  input  logic [7:0] d,
  output logic [7:0] q,
  output logic       zero
);
  // 时序逻辑
  always_ff @(posedge clk or negedge rst_n)
    if (!rst_n) q <= '0;
    else        q <= d;

  // 组合逻辑
  always_comb zero = (q == '0);
endmodule
```

`logic` 可代替大部分 `reg` 和 `wire`

### 枚举与结构体

```systemverilog
module sv_types;
  typedef enum logic [1:0] {
    IDLE, RUN, DONE
  } state_t;

  typedef struct packed {
    logic       valid;
    logic [6:0] data;
  } packet_t;

  state_t  s = RUN;
  packet_t p = 8'h85;

  initial begin
    $display("%s", s.name());  // RUN
    $display("%0d", p.valid);  // 1
    $display("%0d", p.data);   // 5
  end
endmodule
```

### package

```systemverilog
package math_pkg;
  parameter int W = 8;
  function automatic int max(int a, int b);
    return a > b ? a : b;
  endfunction
endpackage

module use_pkg;
  import math_pkg::*;
  initial $display("%0d", max(3, W)); // 8
endmodule
```

### 循环与队列

```systemverilog
module sv_loops;
  int q[$];  // 队列
  initial begin
    for (int i = 0; i < 3; i++)
      q.push_back(i * i);
    foreach (q[i])
      $display("%0d", q[i]); // 0 1 4
    $display("%0d", q.size()); // 3
  end
endmodule
```

### 断言

```systemverilog
module sv_assert;
  logic [3:0] a = 4'd3;
  initial begin
    assert (a < 10)
      else $error("a = %0d", a);
  end
endmodule
```

### 接口
<!--rehype:wrap-class=col-span-2-->

```systemverilog
interface stream_if;
  logic       valid;
  logic [7:0] data;
  modport src (output valid, data);
  modport dst (input  valid, data);
endinterface

module producer (stream_if.src s);
  assign s.valid = 1'b1;
  assign s.data  = 8'h42;
endmodule

module sv_top;
  stream_if bus ();
  producer u0 (.s(bus));
  initial #1 $display("%h", bus.data); // 42
endmodule
```

常见错误
----

### 意外的锁存器

```verilog
wire en, d;
reg  bad, good;

// 错误：en 为 0 时 bad 保持旧值
always @(*)
  if (en) bad = d;

// 正确：先给默认值
always @(*) begin
  good = 1'b0;
  if (en) good = d;
end
```

### 位宽与符号
<!--rehype:wrap-class=col-span-2-->

```verilog
module pitfalls;
  reg        [3:0] a = 4'd15;
  reg signed [3:0] s = -4'sd1;
  reg        [3:0] sum4;
  reg        [4:0] sum5;
  initial begin
    sum4 = a + 1;
    sum5 = a + 1;
    $display("%0d %0d", sum4, sum5);     // 0 16
    // 有符号数与无符号数混用时按无符号数比较
    $display("%b", s < 4'd1);            // 0
    $display("%b", s < $signed(4'd1));   // 1
  end
endmodule
```

另见
----

- [Icarus Verilog 文档](https://steveicarus.github.io/iverilog/) _(steveicarus.github.io)_
- [HDLBits 在线练习](https://hdlbits.01xz.net/wiki/Main_Page) _(hdlbits.01xz.net)_
- [Verilator 文档](https://verilator.org/guide/latest/) _(verilator.org)_
- [GTKWave 波形查看器](https://gtkwave.sourceforge.net/) _(gtkwave.sourceforge.net)_
