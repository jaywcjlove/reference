Common Lisp 备忘清单
===

[Common Lisp](https://common-lisp.net/) 是一种通用的多范式编程语言，以宏系统、交互式开发和 CLOS 对象系统著称。本清单的示例基于 [SBCL](https://www.sbcl.org/)

入门
----

### 安装与运行

```bash
# macOS
$ brew install sbcl
# Debian / Ubuntu
$ sudo apt install sbcl

# 启动 REPL
$ sbcl
# 运行脚本
$ sbcl --script hello.lisp
```

在 REPL 中输入 `(quit)` 退出

### Hello World

```lisp
(defun hello (name)
  "向 NAME 问好"
  (format t "Hello, ~a!~%" name))

(hello "World")
; 输出 Hello, World!
```

### 语法基础

```lisp
(+ 1 2 3)       ; => 6
(* 2 (+ 1 2))   ; => 6
'(1 2 3)        ; => (1 2 3)
(list 1 2 3)    ; => (1 2 3)
```

- 所有表达式都是 `(操作符 参数...)`
- `'` 即 `quote`，阻止求值
- 符号不区分大小写，默认转为大写

### 注释

```lisp
;;;; 文件头说明
;;; 一段代码的说明
;; 代码块内的说明
(+ 1 2) ; 行尾说明
#| 多行
   注释 |#
```

### 真与假

```lisp
(if nil 'yes 'no)  ; => NO
(if '() 'yes 'no)  ; => NO
(if 0 'yes 'no)    ; => YES
(eq nil '())       ; => T
```

只有 `nil`（即空列表 `()`）为假，其余都为真

### 加载文件与库

```lisp
(load "utils.lisp")
;; 使用 Quicklisp 安装并加载库
(ql:quickload "alexandria")
;; 使用 ASDF 加载系统
(asdf:load-system "my-app")
```

[Quicklisp](https://www.quicklisp.org/) 需要单独安装

变量
----

### 全局变量

```lisp
;; 已有值时不会重新赋值
(defvar *count* 0)
;; 每次都会重新赋值
(defparameter *debug* t)
;; 常量
(defconstant +max-size+ 100)
```

约定：全局变量用 `*` 包围，常量用 `+` 包围

### 局部变量

```lisp
(let ((x 1)
      (y 2))
  (+ x y))       ; => 3

;; let* 可以引用前面的变量
(let* ((x 1)
       (y (+ x 1)))
  (list x y))    ; => (1 2)
```

### 赋值

```lisp
(let ((x 1)
      (lst (list 1 2 3)))
  (setf x 10)
  (incf x)             ; x = 11
  (decf x 2)           ; x = 9
  (setf (first lst) 0) ; 修改列表元素
  (list x lst))        ; => (9 (0 2 3))
```

`setf` 可以给任意“位置”赋值

### 动态作用域

```lisp
(defvar *level* 1)
(defun show-level () *level*)

(let ((*level* 2))
  (show-level))   ; => 2
(show-level)      ; => 1
```

用 `defvar` / `defparameter` 定义的变量具有动态作用域

数据类型
----

### 数字

```lisp
(/ 7 2)            ; => 7/2
(/ 7 2.0)          ; => 3.5
(floor 7 2)        ; => 3
(mod -7 2)         ; => 1
(rem -7 2)         ; => -1
(expt 2 100)
; => 1267650600228229401496703205376
(sqrt 16)          ; => 4.0
(max 1 5 3)        ; => 5
(parse-integer "42") ; => 42
```

### 字符串
<!--rehype:wrap-class=row-span-2-->

```lisp
(length "hello")          ; => 5
(char "hello" 0)          ; => #\h
(string-upcase "hello")   ; => "HELLO"
(subseq "hello" 1 3)      ; => "el"
(reverse "hello")         ; => "olleh"
(search "lo" "hello")     ; => 3
(string= "a" "a")         ; => T
(string-trim " " " hi ")  ; => "hi"
;; 拼接
(concatenate 'string "foo" "bar")
; => "foobar"
;; 转换为字符串
(princ-to-string 42)      ; => "42"
(format nil "~a-~a" 1 2)  ; => "1-2"
```

### 符号与关键字

```lisp
'foo             ; => FOO
:name            ; => :NAME
(symbol-name :a) ; => "A"
(keywordp :a)    ; => T
```

关键字以 `:` 开头，求值为自身

### 相等比较

| 函数 | 用途 |
| :- | :- |
| `=` | 数字 |
| `eq` | 同一对象，常用于符号 |
| `eql` | 同 `eq`，也比较同类型的数字和字符 |
| `equal` | 列表与字符串的内容 |
| `equalp` | 同 `equal`，忽略大小写与数字类型 |
| `string=` | 字符串 |
<!--rehype:className=show-header-->

### 类型判断

```lisp
(numberp 1)        ; => T
(stringp "a")      ; => T
(symbolp 'a)       ; => T
(listp '(1))       ; => T
(null nil)         ; => T
(typep 1 'integer) ; => T
```

列表
----

### 创建与访问
<!--rehype:wrap-class=row-span-2-->

```lisp
(cons 1 '(2 3))        ; => (1 2 3)
(cons 1 2)             ; => (1 . 2)
(first '(1 2 3))       ; => 1
(rest '(1 2 3))        ; => (2 3)
(second '(1 2 3))      ; => 2
(nth 2 '(1 2 3))       ; => 3
(last '(1 2 3))        ; => (3)
(length '(1 2 3))      ; => 3
(append '(1) '(2 3))   ; => (1 2 3)
(reverse '(1 2 3))     ; => (3 2 1)
(member 2 '(1 2 3))    ; => (2 3)
```

`first` / `rest` 等同于传统的 `car` / `cdr`

### push 与 pop

```lisp
(let ((stack '()))
  (push 1 stack)
  (push 2 stack)
  (list (pop stack) stack))
; => (2 (1))
```

### 解构

```lisp
(destructuring-bind (a (b c) &rest d)
    '(1 (2 3) 4 5)
  (list a b c d))
; => (1 2 3 (4 5))
```

### 高阶函数
<!--rehype:wrap-class=row-span-2-->

```lisp
(mapcar #'1+ '(1 2 3))        ; => (2 3 4)
(mapcar #'+ '(1 2) '(10 20))  ; => (11 22)
(remove-if #'evenp '(1 2 3))  ; => (1 3)
(remove-if-not #'evenp '(1 2 3))
; => (2)
(reduce #'+ '(1 2 3 4))       ; => 10
(find-if #'evenp '(1 2 3))    ; => 2
(count-if #'oddp '(1 2 3))    ; => 2
(position 3 '(1 2 3))         ; => 2
(every #'numberp '(1 2))      ; => T
(some #'evenp '(1 3))         ; => NIL
```

### 排序与去重

```lisp
;; sort 会破坏原列表，先复制
(sort (copy-list '(3 1 2)) #'<)
; => (1 2 3)
(sort (list "bb" "a") #'< :key #'length)
; => ("a" "bb")
(remove-duplicates '(1 2 1 3))
; => (2 1 3)
```

### 关联列表与属性列表

```lisp
;; 关联列表 (alist)
(cdr (assoc 'b '((a . 1) (b . 2))))
; => 2
;; 字符串键需要指定 :test
(cdr (assoc "b" '(("b" . 2))
            :test #'string=))
; => 2
;; 属性列表 (plist)
(getf '(:x 1 :y 2) :y)
; => 2
```

数组与哈希表
----

### 数组

```lisp
(let ((v (vector 1 2 3)))
  (setf (aref v 0) 10)
  v)            ; => #(10 2 3)

;; 二维数组
(let ((m (make-array '(2 3)
                     :initial-element 0)))
  (setf (aref m 1 2) 5)
  (array-dimensions m)) ; => (2 3)
```

### 可变长数组

```lisp
(let ((v (make-array 0 :adjustable t
                       :fill-pointer 0)))
  (vector-push-extend 'a v)
  (vector-push-extend 'b v)
  (length v))   ; => 2
```

### 哈希表
<!--rehype:wrap-class=row-span-2-->

```lisp
;; 字符串键需要使用 equal
(defvar *ages*
  (make-hash-table :test #'equal))

(setf (gethash "Tom" *ages*) 20)
(gethash "Tom" *ages*)     ; => 20
;; 默认值
(gethash "Bob" *ages* 0)   ; => 0
(hash-table-count *ages*)  ; => 1

;; 遍历
(maphash (lambda (k v)
           (format t "~a: ~a~%" k v))
         *ages*)
; 输出 Tom: 20

(remhash "Tom" *ages*)     ; => T
```

### 结构体

```lisp
(defstruct point (x 0) (y 0))

(defvar *p* (make-point :x 1 :y 2))
(point-x *p*)            ; => 1
(setf (point-y *p*) 5)
*p*                      ; => #S(POINT :X 1 :Y 5)
(point-p *p*)            ; => T
```

函数
----

### 参数类型
<!--rehype:wrap-class=row-span-2-->

```lisp
;; 可选参数
(defun greet (name &optional (msg "Hi"))
  (format nil "~a, ~a" msg name))
(greet "Tom")            ; => "Hi, Tom"
(greet "Tom" "Hey")      ; => "Hey, Tom"

;; 关键字参数
(defun area (&key (w 1) (h 1))
  (* w h))
(area :w 2 :h 3)         ; => 6

;; 剩余参数
(defun total (&rest nums)
  (apply #'+ nums))
(total 1 2 3)            ; => 6
```

### 匿名函数与调用

```lisp
(funcall (lambda (x) (* x x)) 3) ; => 9
(funcall #'+ 1 2)                ; => 3
(apply #'+ 1 '(2 3))             ; => 6
```

`#'f` 即 `(function f)`，函数和变量的命名空间相互独立

### 闭包

```lisp
(defun make-counter ()
  (let ((n 0))
    (lambda () (incf n))))

(defvar *c* (make-counter))
(funcall *c*)   ; => 1
(funcall *c*)   ; => 2
```

### 多返回值

```lisp
(multiple-value-bind (q r) (floor 7 2)
  (list q r))                     ; => (3 1)
(multiple-value-list (floor 7 2)) ; => (3 1)
(nth-value 1 (floor 7 2))         ; => 1

(defun min-max (lst)
  (values (reduce #'min lst)
          (reduce #'max lst)))
```

### 局部函数

```lisp
(flet ((sq (x) (* x x)))
  (sq 4))                   ; => 16

;; labels 支持递归
(labels ((fact (n)
           (if (<= n 1)
               1
               (* n (fact (1- n))))))
  (fact 5))                 ; => 120
```

流程控制
----

### 条件
<!--rehype:wrap-class=row-span-2-->

```lisp
(if (> 3 2) 'yes 'no)       ; => YES

(when (> 3 2)
  (print "可以有多个表达式")
  'done)                    ; => DONE

(unless nil 'ok)            ; => OK

(let ((n 0))
  (cond ((plusp n) 'positive)
        ((zerop n) 'zero)
        (t 'negative)))     ; => ZERO

(case 2
  (1 'one)
  ((2 3) 'few)
  (otherwise 'many))        ; => FEW

(or nil 5)                  ; => 5
(and 1 2)                   ; => 2
```

### 简单循环

```lisp
(dotimes (i 3)
  (format t "~a " i))
; 输出 0 1 2

(dolist (x '(a b))
  (format t "~a " x))
; 输出 A B
```

### 提前返回

```lisp
(defun find-even (lst)
  (dolist (x lst)
    (when (evenp x)
      (return-from find-even x))))
(find-even '(1 4 6))   ; => 4
```

### loop
<!--rehype:wrap-class=col-span-2 row-span-2-->

```lisp
(loop for i from 1 to 5 collect (* i i))
; => (1 4 9 16 25)
(loop for i from 0 below 10 by 3 collect i)
; => (0 3 6 9)
(loop for i downfrom 3 to 1 collect i)
; => (3 2 1)
(loop for x in '(1 2 3 4) when (evenp x) sum x)
; => 6
(loop for x in '(a b) for i from 0 collect (list i x))
; => ((0 A) (1 B))
(loop for c across "abc" collect c)
; => (#\a #\b #\c)
(loop for x in '(3 9 5) maximize x)
; => 9
(loop for (k . v) in '((a . 1) (b . 2)) collect v)
; => (1 2)
(let ((n 100))
  (loop while (> n 10) do (setf n (floor n 2)))
  n)
; => 6
```

### 遍历哈希表

```lisp
(let ((h (make-hash-table)))
  (setf (gethash :a h) 1)
  (loop for k being the hash-keys of h
          using (hash-value v)
        collect (list k v)))
; => ((:A 1))
```

输入与输出
----

### format 指令

| 指令 | 说明 | 示例结果 |
| :- | :- | :- |
| `~a` | 便于阅读的形式 | `hi` |
| `~s` | 可被读取的形式 | `"hi"` |
| `~d` | 十进制整数 | `42` |
| `~5d` | 宽度为 5，左侧补空格 | `42` |
| `~5,'0d` | 用 0 填充 | `00042` |
| `~,2f` | 两位小数 | `3.14` |
| `~x` `~b` | 十六进制、二进制 | `2A` `101010` |
| `~%` | 换行 | |
| `~~` | 波浪号 | `~` |
<!--rehype:className=show-header-->

### format 用法

```lisp
(format nil "~{~a~^, ~}" '(1 2 3))
; => "1, 2, 3"
(format nil "~5,'0d" 42)
; => "00042"
(format nil "~,2f" 3.14159)
; => "3.14"
(format nil "~:d" 1234567)
; => "1,234,567"
```

第一个参数为 `t` 时输出到标准输出，为 `nil` 时返回字符串

### 读写文件

```lisp
(with-open-file (out "demo.txt"
                     :direction :output
                     :if-exists :supersede)
  (format out "line 1~%line 2~%"))

(with-open-file (in "demo.txt")
  (loop for line = (read-line in nil)
        while line
        collect line))
; => ("line 1" "line 2")
```

`with-open-file` 会自动关闭文件

宏
----

### 定义宏
<!--rehype:wrap-class=row-span-2-->

```lisp
(defmacro my-unless (test &body body)
  `(if ,test nil (progn ,@body)))

(my-unless nil 1 2)       ; => 2

;; 查看展开结果
(macroexpand-1 '(my-unless a b))
; => (IF A NIL (PROGN B))
```

| 语法 | 说明 |
| :- | :- |
| `` ` `` | 模板，默认不求值 |
| `,x` | 插入 `x` 的值 |
| `,@x` | 将列表 `x` 展开插入 |
<!--rehype:className=show-header-->

### 避免变量捕获

```lisp
(defmacro swap (a b)
  (let ((tmp (gensym)))
    `(let ((,tmp ,a))
       (setf ,a ,b
             ,b ,tmp))))

(let ((x 1) (y 2))
  (swap x y)
  (list x y))     ; => (2 1)
```

用 `gensym` 生成唯一的符号

### 求值与引用

```lisp
(let ((x 5))
  `(x ,x ,(+ x 1)))  ; => (X 5 6)
(eval '(+ 1 2))      ; => 3
```

CLOS 面向对象
----

### 类
<!--rehype:wrap-class=row-span-2-->

```lisp
(defclass animal ()
  ((name :initarg :name
         :accessor name)
   (legs :initarg :legs
         :initform 4
         :reader legs)))

(defvar *cat*
  (make-instance 'animal :name "Kitty"))

(name *cat*)               ; => "Kitty"
(legs *cat*)               ; => 4
(setf (name *cat*) "Tom")
(slot-value *cat* 'name)   ; => "Tom"
```

| 选项 | 说明 |
| :- | :- |
| `:initarg` | 创建时使用的关键字 |
| `:initform` | 默认值 |
| `:accessor` | 生成读写方法 |
| `:reader` | 只生成读方法 |
<!--rehype:className=show-header-->

### 泛型函数与方法

```lisp
(defclass dog (animal) ())

(defgeneric speak (x))
(defmethod speak ((x animal))
  (format nil "~a" (name x)))
(defmethod speak ((x dog))
  (format nil "~a: 汪" (call-next-method)))

(speak (make-instance 'dog :name "Rex"))
; => "Rex: 汪"
```

方法属于泛型函数，而不是类

### 多重派发

```lisp
(defmethod combine ((a number) (b number))
  (+ a b))
(defmethod combine ((a string) (b string))
  (concatenate 'string a b))

(combine 1 2)       ; => 3
(combine "a" "b")   ; => "ab"
```

### 初始化与环绕方法
<!--rehype:wrap-class=col-span-2-->

```lisp
(defclass account ()
  ((balance :initarg :balance :accessor balance)))

(defmethod initialize-instance :after ((a account) &key)
  (when (minusp (balance a)) (setf (balance a) 0)))

(balance (make-instance 'account :balance -5))  ; => 0

(defmethod balance :around ((a account))
  (* 2 (call-next-method)))

(balance (make-instance 'account :balance 10))  ; => 20
```

还可以使用 `:before` 方法

错误处理
----

### 捕获错误

```lisp
(handler-case (/ 1 0)
  (division-by-zero () 'div-zero)
  (error (e) (princ-to-string e)))
; => DIV-ZERO

;; 忽略错误，返回 NIL
(ignore-errors (error "oops")) ; => NIL
```

### 自定义条件

```lisp
(define-condition my-error (error)
  ((code :initarg :code :reader code)))

(handler-case (error 'my-error :code 42)
  (my-error (e) (code e)))
; => 42
```

### 清理资源

```lisp
(unwind-protect
     (print "执行操作")
  (print "总会执行"))
```

类似其他语言的 `finally`

### 重启 (restart)
<!--rehype:wrap-class=col-span-2-->

```lisp
(defun parse-item (s)
  (restart-case (parse-integer s)
    (use-value (v) v)))

(handler-bind ((error (lambda (e)
                        (declare (ignore e))
                        (invoke-restart 'use-value 0))))
  (mapcar #'parse-item '("1" "x" "3")))
; => (1 0 3)
```

`handler-bind` 不展开调用栈，可以从出错的位置继续执行

包与项目
----

### 定义包

```lisp
(defpackage :my-app
  (:use :cl)
  (:export #:main))

(in-package :my-app)

(defun main () (print "started"))
```

### 访问符号

| 写法 | 说明 |
| :- | :- |
| `my-app:main` | 已导出的符号 |
| `my-app::helper` | 内部符号 |
| `:main` | 关键字 |
| `#:main` | 不属于任何包的符号 |
<!--rehype:className=show-header-->

### ASDF 系统定义

```lisp
;; my-app.asd
(asdf:defsystem "my-app"
  :depends-on ("alexandria")
  :serial t
  :components ((:file "package")
               (:file "main")))
```

### 生成可执行文件

```lisp
(sb-ext:save-lisp-and-die "my-app"
  :toplevel #'my-app:main
  :executable t)
```

仅适用于 SBCL

### 调试与查询

| 表达式 | 说明 |
| :- | :- |
| `(describe 'car)` | 查看符号的说明 |
| `(documentation 'car 'function)` | 文档字符串 |
| `(apropos "string-")` | 搜索符号 |
| `(inspect obj)` | 交互式查看对象 |
| `(trace fn)` `(untrace fn)` | 开启、关闭调用跟踪 |
| `(time (fn))` | 测量运行时间与内存 |
<!--rehype:className=show-header-->

另见
----

- [Common Lisp 官方社区](https://common-lisp.net/) _(common-lisp.net)_
- [Common Lisp Cookbook](https://lispcookbook.github.io/cl-cookbook/) _(lispcookbook.github.io)_
- [Common Lisp HyperSpec](https://www.lispworks.com/documentation/HyperSpec/Front/) _(lispworks.com)_
- [Practical Common Lisp](https://gigamonkeys.com/book/) _(gigamonkeys.com)_
- [SBCL 手册](https://www.sbcl.org/manual/) _(sbcl.org)_
