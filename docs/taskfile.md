Taskfile 备忘清单
===

[Task](https://taskfile.dev) 是用 Go 编写的任务运行器 / 构建工具，使用 YAML 格式的 `Taskfile.yml` 描述任务，可作为 `make` 的跨平台替代品。本清单基于 Task v3

入门
----

### 安装
<!--rehype:wrap-class=row-span-2-->

```bash
# macOS / Linux (Homebrew)
$ brew install go-task

# Windows
$ winget install Task.Task
$ scoop install task

# npm
$ npm install -g @go-task/cli

# Go
$ go install github.com/go-task/task/v3/cmd/task@latest
```

查看版本

```bash
$ task --version
```

### 第一个 Taskfile

```yaml
version: '3'

vars:
  GREETING: Hello, World!

tasks:
  default:
    desc: 打印问候语
    cmds:
      - echo "{{.GREETING}}"
    silent: true
```

`task --init` 可在当前目录生成 `Taskfile.yml`

### 运行任务

```bash
$ task            # 运行 default
$ task build      # 运行 build
$ task lint test  # 依次运行
$ task -p a b     # 并行运行
# 传入变量
$ task build ENV=prod
# 传入 CLI_ARGS
$ task test -- -v -race
```

### 任务的简写

```yaml
version: '3'

tasks:
  # 单条命令
  hello: echo "Hello"
  # 命令数组
  build:
    - go mod tidy
    - go build ./...
  # cmd 简写
  test:
    cmd: go test ./...
```

### 完整的任务
<!--rehype:wrap-class=col-span-2-->

```yaml
version: '3'

tasks:
  deploy:
    desc: 部署应用            # 显示在 task --list 中
    summary: |                # 显示在 task --summary deploy 中
      构建并部署到生产环境
    aliases: [d, ship]        # 别名
    dir: ./app                # 工作目录
    prompt: 确定要部署吗？    # 执行前确认，-y 跳过
    deps: [build]             # 先运行的依赖
    cmds:
      - ./deploy.sh

  build:
    internal: true            # 只能被其他任务调用
    cmds:
      - go build ./...
```

命令行选项
----

### 常用选项
<!--rehype:wrap-class=col-span-2-->

选项 | 说明
:-|:-
`-l`, `--list` | 列出带有 `desc` 的任务
`-a`, `--list-all` | 列出所有任务
`--summary` | 显示任务的详细说明
`-i`, `--init` | 创建新的 `Taskfile.yml`
`-t`, `--taskfile` | 指定要运行的 Taskfile
`-d`, `--dir` | 指定执行目录
`-g`, `--global` | 运行 `$HOME` 下的全局 Taskfile
`-f`, `--force` | 即使任务已是最新也强制执行
`-n`, `--dry` | 只打印将要执行的任务，不执行
`-w`, `--watch` | 监视文件变化并重新运行
<!--rehype:className=left-align-->

### 更多选项

选项 | 说明
:-|:-
`-p`, `--parallel` | 并行执行多个任务
`-C`, `--concurrency` | 限制并发数
`-F`, `--failfast` | 并行时一个失败即全部停止
`-s`, `--silent` | 不回显命令
`-v`, `--verbose` | 详细输出
`-o`, `--output` | 输出样式
`-x`, `--exit-code` | 透传命令的退出码
`-y`, `--yes` | 对所有提示回答 yes
`--status` | 任务不是最新时返回非零
<!--rehype:className=left-align-->

变量
----

### 定义变量
<!--rehype:wrap-class=row-span-2-->

```yaml
version: '3'

vars:
  APP: myapp
  PORT: 8080
  DEBUG: true
  FEATURES: [auth, logging]
  # 动态变量：取命令的输出
  COMMIT:
    sh: git rev-parse --short HEAD
  # 引用：保留原有类型
  ENABLED:
    ref: .FEATURES
  # 映射
  DB:
    map:
      host: localhost
      port: 5432

tasks:
  info:
    vars:
      NAME: '{{.APP}}-{{.COMMIT}}'
    cmds:
      - echo "{{.NAME}} {{.DB.host}}"
      - echo "{{index .ENABLED 0}}"
```

### 默认值与传参

```yaml
version: '3'

tasks:
  greet:
    vars:
      NAME: '{{.NAME | default "World"}}'
    cmds:
      - echo "Hello {{.NAME}}"
  greet-bob:
    cmds:
      - task: greet
        vars: { NAME: Bob }
```

`task greet NAME=Alice` 输出 `Hello Alice`

### 必需变量

```yaml
version: '3'

tasks:
  deploy:
    requires:
      vars:
        - VERSION
        - name: ENV
          enum: [dev, staging, prod]
    cmds:
      - ./deploy.sh {{.ENV}} {{.VERSION}}
```

缺少变量或取值不在 `enum` 中时任务会失败

### 环境变量

```yaml
version: '3'

# 排在前面的文件优先
dotenv: ['.env.local', '.env']

env:
  NODE_ENV: development

tasks:
  start:
    env:
      PORT: 3000
    cmds:
      - echo "$NODE_ENV $PORT"
```

### 转发命令行参数

```yaml
version: '3'

tasks:
  test:
    cmds:
      - go test {{.CLI_ARGS}} ./...
```

```bash
$ task test -- -v -race
# 执行 go test -v -race ./...
```

### 特殊变量

变量 | 说明
:-|:-
`CLI_ARGS` | `--` 之后的所有参数
`TASK` | 当前任务名
`ROOT_DIR` | 根 Taskfile 所在目录
`TASKFILE_DIR` | 当前 Taskfile 所在目录
`USER_WORKING_DIR` | 调用 `task` 时的目录
`ITEM` | `for` 循环的当前值
`EXIT_CODE` | 失败命令的退出码(仅 `defer`)
`CHECKSUM` | `sources` 的校验和(仅 `status`)
`TASK_VERSION` | Task 的版本
<!--rehype:className=left-align-->

依赖与调用
----

### 依赖任务

```yaml
version: '3'

tasks:
  build:
    deps: [js, css]
    cmds:
      - echo "构建完成"
  js: echo "js"
  css: echo "css"
```

`deps` 中的任务**并行**运行，彼此不应相互依赖

### 顺序调用任务

```yaml
version: '3'

tasks:
  release:
    cmds:
      - task: test
      - task: build
      - echo "发布"
  test: echo "test"
  build: echo "build"
```

需要保证顺序时，在 `cmds` 中使用 `task`

### 清理 defer

```yaml
version: '3'

tasks:
  work:
    cmds:
      - mkdir -p tmp
      - defer: rm -rf tmp
      - echo "使用 tmp 目录"
```

无论后续命令是否成功，`defer` 都会在任务结束时执行

### 包含其他 Taskfile
<!--rehype:wrap-class=col-span-2-->

```yaml
version: '3'

includes:
  docs: ./docs              # task docs:build
  api:
    taskfile: ./api/Taskfile.yml
    dir: ./api              # 被包含任务的工作目录
    aliases: [backend]      # 命名空间别名
    vars:
      PORT: 8080
  local:
    taskfile: ./Taskfile.local.yml
    optional: true          # 文件不存在时不报错
  common:
    taskfile: ./common.yml
    flatten: true           # 不使用命名空间前缀
    excludes: [internal]    # 排除的任务
```
<!--rehype:className=wrap-text-->

### 只运行一次

```yaml
version: '3'

tasks:
  all:
    deps: [a, b]
  a:
    deps: [setup]
  b:
    deps: [setup]
  setup:
    run: once
    cmds:
      - echo "只执行一次"
```

`run` 可选 `always`(默认)、`once`、`when_changed`

避免重复工作
----

### 根据源文件判断

```yaml
version: '3'

tasks:
  build:
    sources:
      - '**/*.go'
      - exclude: '**/*_test.go'
    generates:
      - ./app
    cmds:
      - go build -o app .
```

`sources` 未变化时跳过任务

### 比较方式 method

值 | 说明
:-|:-
`checksum` | 比较文件内容(默认)
`timestamp` | 比较修改时间
`none` | 不检查，始终运行
<!--rehype:className=left-align-->

校验和保存在 `.task` 目录，应加入 `.gitignore`

### 用命令判断 status

```yaml
version: '3'

tasks:
  install:
    status:
      - test -d node_modules
    cmds:
      - npm install
```

所有 `status` 命令都返回 0 时跳过任务

### 前置条件 preconditions

```yaml
version: '3'

tasks:
  deploy:
    preconditions:
      - test -f app
      - sh: test -n "$API_KEY"
        msg: 需要设置 API_KEY
    cmds:
      - ./deploy.sh
```

条件不满足时任务**失败**

### 条件执行 if

```yaml
version: '3'

tasks:
  build:
    cmds:
      - cmd: echo "仅在 CI 中"
        if: '[ "$CI" = "true" ]'
      - cmd: echo "生产环境"
        if: '{{eq .ENV "prod"}}'
```

条件不满足时**跳过**，不会失败

### 监视文件

```yaml
version: '3'

interval: 500ms

tasks:
  dev:
    watch: true
    sources: ['src/**/*']
    cmds:
      - npm run build
```

也可以使用 `task --watch build`

循环
----

### 遍历列表

```yaml
version: '3'

tasks:
  greet:
    cmds:
      - for: [alice, bob]
        cmd: echo "Hello {{.ITEM}}"
```

### 遍历变量

```yaml
version: '3'

tasks:
  each:
    vars:
      ITEMS: a,b,c
    cmds:
      - for: { var: ITEMS, split: ',', as: X }
        cmd: echo "{{.X}}"
```

省略 `split` 时按空白分割

### 遍历源文件

```yaml
version: '3'

tasks:
  count:
    sources: ['*.md']
    cmds:
      - for: sources
        cmd: wc -l {{.ITEM}}
```

### 矩阵

```yaml
version: '3'

tasks:
  matrix:
    cmds:
      - for:
          matrix:
            OS: [linux, darwin]
            ARCH: [amd64, arm64]
        cmd: echo "{{.ITEM.OS}}/{{.ITEM.ARCH}}"
```

### 循环调用任务

```yaml
version: '3'

tasks:
  all:
    deps:
      - for: [web, api]
        task: build
        vars: { NAME: '{{.ITEM}}' }
  build: echo "build {{.NAME}}"
```

### 通配符任务名

```yaml
version: '3'

tasks:
  start:*:
    vars:
      SERVICE: '{{index .MATCH 0}}'
    cmds:
      - echo "启动 {{.SERVICE}}"
```

`task start:web` 输出 `启动 web`

命令与输出
----

### 命令选项

```yaml
version: '3'

tasks:
  demo:
    cmds:
      - cmd: echo "不回显命令"
        silent: true
      - cmd: exit 1
        ignore_error: true
      - cmd: echo "仅 Linux 和 macOS"
        platforms: [linux, darwin]
```

### 多行命令

```yaml
version: '3'

tasks:
  multi:
    cmds:
      - |
        name=task
        echo "hello $name"
```

每条命令在独立的 shell 中运行，需要共享 shell 变量时写在同一条命令里

### 输出样式

```yaml
version: '3'

output: prefixed

tasks:
  print:
    prefix: 'print-{{.TEXT}}'
    cmds:
      - echo "{{.TEXT}}"
```

`output` 可选 `interleaved`(默认)、`group`、`prefixed`

### Shell 选项

```yaml
version: '3'

set: [errexit, nounset, pipefail]
shopt: [globstar]

tasks:
  list: ls **/*.go
```

### 模板语法
<!--rehype:wrap-class=col-span-2-->

```yaml
version: '3'

tasks:
  tpl:
    vars:
      NAME: task
      LIST: [a, b, c]
    cmds:
      - echo "{{.NAME | upper}}"              # TASK
      - echo "{{.LIST | join "-"}}"           # a-b-c
      - echo "{{len .LIST}}"                  # 3
      - echo "{{if eq OS "windows"}}win{{else}}unix{{end}}"
      - echo "{{OS}}/{{ARCH}}"                # 如 linux/amd64
      - echo "{{range .LIST}}[{{.}}]{{end}}"  # [a][b][c]
```

另见
----

- [Task 官网](https://taskfile.dev) _(taskfile.dev)_
- [Taskfile 结构参考](https://taskfile.dev/docs/reference/schema) _(taskfile.dev)_
- [Task 源码仓库](https://github.com/go-task/task) _(github.com)_
- [Make 备忘清单](./make.md)
- [Justfile 备忘清单](./justfile.md)
