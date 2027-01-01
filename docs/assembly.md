汇编语言备忘清单
===

本清单介绍 x86-64 汇编的寄存器、常用指令、调用约定与完整示例，使用 [NASM](https://www.nasm.us/doc/) 语法（Intel 风格），运行环境为 64 位 Linux
<!--rehype:style=padding-top: 12px;-->

入门
---

### Hello World
<!--rehype:wrap-class=row-span-2-->

```nasm
global _start

section .data
msg:  db  "Hello, world!", 10
len:  equ $ - msg

section .text
_start:
    mov   eax, 1          ; write
    mov   edi, 1          ; 标准输出
    lea   rsi, [rel msg]
    mov   edx, len
    syscall

    mov   eax, 60         ; exit
    xor   edi, edi        ; 返回值 0
    syscall
```

`10` 是换行符，`$` 表示当前地址

### 汇编、链接与运行

```bash
$ nasm -f elf64 hello.asm -o hello.o
$ ld hello.o -o hello
$ ./hello
```

使用 C 标准库时入口改为 `main`，用 `gcc` 链接

```bash
$ nasm -f elf64 main.asm -o main.o
$ gcc main.o -o main
```

### 程序的段

段 | 内容
:- | :-
`.text` | 代码，只读可执行
`.data` | 已初始化的数据
`.rodata` | 只读数据
`.bss` | 未初始化的数据，不占文件空间
<!--rehype:className=left-align-->

### 定义数据

```nasm
section .data
b1:   db  0x41          ; 1 字节
w1:   dw  1234          ; 2 字节
d1:   dd  100000        ; 4 字节
q1:   dq  1 << 40       ; 8 字节
f1:   dq  3.14          ; 双精度浮点
str1: db  "abc", 0      ; 以 0 结尾
arr:  dd  1, 2, 3, 4    ; 数组
zero: times 16 db 0     ; 重复 16 次
MAX:  equ 100           ; 常量，不占内存
```

### 预留空间

```nasm
section .bss
buf:   resb 64          ; 64 字节
nums:  resd 10          ; 10 个 4 字节
total: resq 1           ; 1 个 8 字节
```

寄存器
---

### 通用寄存器
<!--rehype:wrap-class=row-span-2-->

64 位 | 32 位 | 16 位 | 低 8 位
:- | :- | :- | :-
`rax` | `eax` | `ax` | `al`
`rbx` | `ebx` | `bx` | `bl`
`rcx` | `ecx` | `cx` | `cl`
`rdx` | `edx` | `dx` | `dl`
`rsi` | `esi` | `si` | `sil`
`rdi` | `edi` | `di` | `dil`
`rbp` | `ebp` | `bp` | `bpl`
`rsp` | `esp` | `sp` | `spl`
`r8`~`r15` | `r8d` | `r8w` | `r8b`

### 特殊寄存器

寄存器 | 说明
:- | :-
`rip` | 下一条指令的地址
`rsp` | 栈顶指针
`rbp` | 栈帧基址（可选）
`rflags` | 状态标志
`xmm0`~`xmm15` | 128 位，浮点与 SSE
`ymm0`~`ymm15` | 256 位，AVX
<!--rehype:className=left-align-->

### 写入部分寄存器

```nasm
mov   rax, -1
mov   eax, 1      ; 高 32 位清零，rax = 1

mov   rax, -1
mov   al, 1       ; 其余位不变
                  ; rax = 0xFFFFFFFFFFFFFF01
```

写 32 位寄存器会清零高 32 位，写 8/16 位不会

### 状态标志

标志 | 置 1 的条件
:- | :-
`ZF` | 结果为 0
`SF` | 结果为负（最高位为 1）
`CF` | 无符号溢出（进位或借位）
`OF` | 有符号溢出
`PF` | 结果低 8 位中 1 的个数为偶数
<!--rehype:className=left-align-->

数据传送
---

### 寻址方式
<!--rehype:wrap-class=row-span-2-->

```nasm
mov   rax, 42               ; 立即数
mov   rax, rbx              ; 寄存器
mov   rax, [rel total]      ; 全局变量
mov   rax, [rbx]            ; 寄存器间接
mov   rax, [rbx + 8]        ; 加偏移
mov   eax, [rbx + rcx*4]    ; 数组元素
mov   eax, [rbx + rcx*4 + 16]
```

通用形式为 `[基址 + 变址*比例 + 偏移]`，比例只能是 1、2、4、8

两个操作数不能同时为内存

### 指定操作数大小

```nasm
mov   byte  [rdi], 1
mov   word  [rdi], 1
mov   dword [rdi], 1
mov   qword [rdi], 1
```

立即数写入内存时必须指定大小

### 传送指令

指令 | 说明
:- | :-
`mov a, b` | 复制 b 到 a
`movzx eax, bl` | 零扩展
`movsx eax, bl` | 符号扩展
`movsxd rax, ebx` | 32 位符号扩展到 64 位
`xchg rax, rbx` | 交换
`lea rax, [rbx+8]` | 取地址，不访问内存
<!--rehype:className=left-align-->

### 条件传送

```nasm
; rax = max(rdi, rsi)，有符号
mov     rax, rdi
cmp     rsi, rax
cmovg   rax, rsi
```

### 栈操作

```nasm
push  rbx         ; rsp -= 8，写入
pop   rbx         ; 读出，rsp += 8

sub   rsp, 32     ; 分配 32 字节
mov   [rsp], rax
add   rsp, 32     ; 释放
```

栈向低地址增长

运算
---

### 加减与自增

```nasm
add   rax, rbx    ; rax += rbx
sub   rax, 5      ; rax -= 5
inc   rcx         ; rcx++
dec   rcx         ; rcx--
neg   rax         ; rax = -rax
```

### 乘法

```nasm
imul  rax, rbx        ; rax *= rbx
imul  rax, rbx, 10    ; rax = rbx * 10
mul   rbx             ; 无符号
                      ; rdx:rax = rax * rbx
```

### 除法

```nasm
; 无符号：rdx:rax / rcx
xor   edx, edx
div   rcx         ; 商 rax，余数 rdx

; 有符号
cqo               ; 符号扩展到 rdx:rax
idiv  rcx
```

除数为 0 或商放不下会触发异常（`SIGFPE`）

### 用 lea 计算

```nasm
lea   rax, [rdi + rsi]       ; 相加
lea   rax, [rdi + rdi*4]     ; 乘 5
lea   rax, [rdi*8]           ; 乘 8
```

不修改标志位

### 位运算

指令 | 说明
:- | :-
`and` / `or` / `xor` | 与 / 或 / 异或
`not rax` | 按位取反，不影响标志
`shl rax, 3` | 左移，乘 8
`shr rax, 3` | 逻辑右移，无符号除 8
`sar rax, 3` | 算术右移，保留符号
`rol` / `ror` | 循环左移 / 右移
`popcnt rax, rbx` | 统计 1 的个数
<!--rehype:className=left-align-->

移位位数可以是立即数或 `cl`

### 常用技巧

```nasm
xor   eax, eax    ; rax = 0
test  rax, rax    ; 是否为 0
test  al, 1       ; 是否为奇数
and   rax, -16    ; 向下对齐到 16
```

流程控制
---

### 比较与跳转
<!--rehype:wrap-class=row-span-2-->

指令 | 条件（`cmp a, b` 之后）
:- | :-
`je` / `jz` | a == b
`jne` / `jnz` | a != b
`jg` / `jge` | a > b / a >= b，有符号
`jl` / `jle` | a < b / a <= b，有符号
`ja` / `jae` | a > b / a >= b，无符号
`jb` / `jbe` | a < b / a <= b，无符号
`js` / `jns` | 结果为负 / 非负
`jo` / `jno` | 溢出 / 未溢出
`jc` / `jnc` | 进位 / 无进位
`jmp` | 无条件跳转
<!--rehype:className=left-align-->

`cmp` 做减法、`test` 做与运算，都只设置标志

### if / else

```nasm
    cmp   edi, 10
    jle   .else
    mov   eax, 1      ; edi > 10
    jmp   .end
.else:
    xor   eax, eax
.end:
```

以 `.` 开头的是局部标签，属于上一个普通标签

### for 循环

```nasm
    xor   eax, eax    ; sum = 0
    mov   ecx, 1      ; i = 1
.loop:
    add   eax, ecx
    inc   ecx
    cmp   ecx, 10
    jle   .loop       ; eax = 55
```

### while 循环

```nasm
.while:
    test  rdi, rdi
    jz    .done
    shr   rdi, 1
    jmp   .while
.done:
```

### 保存比较结果

```nasm
cmp     rdi, rsi
sete    al          ; 相等为 1，否则为 0
movzx   eax, al
```

函数
---

### System V 调用约定
<!--rehype:wrap-class=row-span-2-->

用途 | 寄存器
:- | :-
整数与指针参数 | `rdi` `rsi` `rdx` `rcx` `r8` `r9`
浮点参数 | `xmm0`~`xmm7`
更多参数 | 从右到左压栈
返回值 | `rax`（浮点为 `xmm0`）
被调用者保存 | `rbx` `rbp` `r12`~`r15`
调用者保存 | 其余通用寄存器与所有 `xmm`
<!--rehype:className=left-align-->

用于 Linux 和 macOS；执行 `call` 之前 `rsp` 必须按 16 字节对齐

### Windows x64 调用约定

用途 | 寄存器
:- | :-
前 4 个参数 | `rcx` `rdx` `r8` `r9`
浮点参数 | `xmm0`~`xmm3`
返回值 | `rax` 或 `xmm0`
影子空间 | 调用者预留 32 字节
<!--rehype:className=left-align-->

### 栈帧

```nasm
func:
    push  rbp
    mov   rbp, rsp
    sub   rsp, 16           ; 局部变量
    mov   [rbp - 8], rdi
    mov   rax, [rbp - 8]
    leave                   ; 恢复 rsp 和 rbp
    ret
```

### 递归：阶乘

```nasm
factorial:
    mov   eax, 1
    cmp   rdi, 1
    jle   .done
    push  rdi
    dec   rdi
    call  factorial
    pop   rdi
    imul  rax, rdi
.done:
    ret
```

系统调用
---

### 调用方式

用途 | 寄存器
:- | :-
调用号 | `rax`
参数 1~6 | `rdi` `rsi` `rdx` `r10` `r8` `r9`
返回值 | `rax`，-4095~-1 表示错误
会被破坏 | `rcx` `r11`
<!--rehype:className=left-align-->

第 4 个参数用 `r10`，与函数调用的 `rcx` 不同

### 常用调用号

号 | 名称 | 参数
:- | :- | :-
`0` | `read` | fd, buf, count
`1` | `write` | fd, buf, count
`2` | `open` | path, flags, mode
`3` | `close` | fd
`9` | `mmap` | addr, len, prot, flags, fd, off
`39` | `getpid` | 无
`57` | `fork` | 无
`59` | `execve` | path, argv, envp
`60` | `exit` | code
<!--rehype:className=left-align-->

### 读取输入并回显

```nasm
global _start

section .bss
buf:  resb 128

section .text
_start:
    xor   eax, eax        ; read
    xor   edi, edi        ; 标准输入
    lea   rsi, [rel buf]
    mov   edx, 128
    syscall

    mov   edx, eax        ; 实际读取的字节数
    mov   eax, 1          ; write
    mov   edi, 1
    lea   rsi, [rel buf]
    syscall

    mov   eax, 60
    xor   edi, edi
    syscall
```

与 C 语言交互
---

### 调用 printf

```nasm
global main
extern printf

section .rodata
fmt:  db  "%d + %d = %d", 10, 0

section .text
main:
    sub   rsp, 8          ; 对齐到 16 字节
    lea   rdi, [rel fmt]
    mov   esi, 2
    mov   edx, 3
    mov   ecx, 5
    xor   eax, eax        ; 没有浮点参数
    call  printf wrt ..plt
    xor   eax, eax
    add   rsp, 8
    ret

section .note.GNU-stack noalloc noexec nowrite progbits
```

调用可变参数函数时，`al` 为使用的 `xmm` 寄存器数量

### 供 C 调用的函数

```nasm
; int sum(const int *a, long n)
global sum
section .text
sum:
    xor   eax, eax
    xor   ecx, ecx
.next:
    cmp   rcx, rsi
    jge   .done
    add   eax, [rdi + rcx*4]
    inc   rcx
    jmp   .next
.done:
    ret

section .note.GNU-stack noalloc noexec nowrite progbits
```

### C 代码

```c
#include <stdio.h>

int sum(const int *a, long n);

int main(void) {
  int a[] = {1, 2, 3, 4};
  printf("%d\n", sum(a, 4));
}
```

```bash
$ nasm -f elf64 sum.asm -o sum.o
$ gcc main.c sum.o -o main
```

字符串与浮点
---

### 字符串指令

指令 | 说明
:- | :-
`rep movsb` | 从 `[rsi]` 复制 `rcx` 字节到 `[rdi]`
`rep stosb` | 用 `al` 填充 `[rdi]` 起 `rcx` 字节
`repe cmpsb` | 比较，直到不同或 `rcx` 为 0
`repne scasb` | 在 `[rdi]` 中查找 `al`
`cld` / `std` | 地址递增 / 递减
<!--rehype:className=left-align-->

### 字符串长度

```nasm
; rdi = 以 0 结尾的字符串
strlen:
    xor   eax, eax
.next:
    cmp   byte [rdi + rax], 0
    je    .done
    inc   rax
    jmp   .next
.done:
    ret
```

### 标量浮点

```nasm
movsd     xmm0, [rel f1]    ; 读取 double
addsd     xmm0, xmm1        ; 加
mulsd     xmm0, xmm1        ; 乘
sqrtsd    xmm0, xmm0        ; 平方根
cvtsi2sd  xmm1, rax         ; 整数转 double
cvttsd2si rax, xmm0         ; 截断为整数
ucomisd   xmm0, xmm1        ; 比较，用 ja / jb
```

单精度把后缀 `sd` 换成 `ss`

### SIMD 向量

```nasm
movups  xmm0, [rdi]         ; 4 个 float
movups  xmm1, [rsi]
addps   xmm0, xmm1          ; 同时相加
movups  [rdi], xmm0

vmovups ymm0, [rdi]         ; AVX，8 个 float
vaddps  ymm0, ymm0, [rsi]
vmovups [rdi], ymm0
vzeroupper
```

宏与结构体
---

### 宏

```nasm
%define SYS_EXIT 60

%macro exit 1               ; 1 个参数
    mov   eax, SYS_EXIT
    mov   edi, %1
    syscall
%endmacro

section .text
    exit 0
```

### 条件汇编与包含

```nasm
%ifdef DEBUG
    int3                    ; 断点
%endif

%assign i 0
%rep 4
    dd i
%assign i i+1
%endrep
```

用 `nasm -dDEBUG` 定义符号，用 `%include "io.inc"` 包含文件

### 结构体

```nasm
struc point
    .x: resd 1
    .y: resd 1
endstruc

section .data
p:  istruc point
    at point.x, dd 3
    at point.y, dd 4
    iend

section .text
    mov   eax, [rel p + point.y]
    mov   ecx, point_size   ; 8
```

调试与工具
---

### GDB

命令 | 说明
:- | :-
`break _start` | 设置断点
`run` | 运行
`stepi` / `nexti` | 单步执行 / 跳过调用
`info registers` | 查看寄存器
`p/x $rax` | 十六进制显示
`x/4xg $rsp` | 查看栈顶 4 个 8 字节
`x/5i $rip` | 查看后续 5 条指令
`layout asm` | 显示汇编窗口
<!--rehype:className=left-align-->

### 反汇编与查看

```bash
$ nasm -f elf64 -g -F dwarf a.asm   # 带调试信息
$ objdump -d -M intel a.out         # 反汇编
$ gcc -S -masm=intel -O2 main.c     # C 转汇编
$ readelf -S a.out                  # 查看段
$ strace ./a.out                    # 跟踪系统调用
```

### Intel 与 AT&T 语法

Intel（NASM） | AT&T（GAS）
:- | :-
`mov rax, rbx` | `movq %rbx, %rax`
`mov eax, 5` | `movl $5, %eax`
`mov eax, [rbx+4]` | `movl 4(%rbx), %eax`
`mov eax, [rbx+rcx*4]` | `movl (%rbx,%rcx,4), %eax`
`目标, 源` | `源, 目标`
<!--rehype:className=left-align-->

另见
---

- [NASM 官方文档](https://www.nasm.us/doc/) _(nasm.us)_
- [Intel 64 与 IA-32 架构软件开发者手册](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) _(intel.com)_
- [x86 指令参考](https://www.felixcloutier.com/x86/) _(felixcloutier.com)_
- [System V AMD64 ABI](https://gitlab.com/x86-psABIs/x86-64-ABI) _(gitlab.com)_
- [Compiler Explorer](https://godbolt.org/) _(godbolt.org)_
