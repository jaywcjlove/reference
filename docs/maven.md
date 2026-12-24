Maven 备忘清单
===

[Maven](https://maven.apache.org) 是 Apache 的项目构建与依赖管理工具，主要用于 Java 项目，通过 `pom.xml` 描述项目。本清单基于 Maven 3

入门
----

### 安装

```bash
# macOS / Linux (Homebrew)
$ brew install maven
# Debian / Ubuntu
$ sudo apt install maven
# SDKMAN
$ sdk install maven
```

查看版本与所用的 JDK

```bash
$ mvn -v
```

### 创建项目

```bash
$ mvn archetype:generate \
  -DgroupId=com.example \
  -DartifactId=my-app \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false
```
<!--rehype:className=wrap-text-->

### 标准目录结构
<!--rehype:wrap-class=row-span-2-->

```bash
my-app
├── pom.xml
├── src
│   ├── main
│   │   ├── java       # 源代码
│   │   ├── resources  # 资源文件
│   │   └── webapp     # Web 应用文件
│   └── test
│       ├── java       # 测试代码
│       └── resources  # 测试资源
└── target             # 构建输出
```

位置 | 说明
:-|:-
`~/.m2/repository` | 本地仓库
`~/.m2/settings.xml` | 用户配置
`.mvn/maven.config` | 项目默认命令行参数
`.mvn/jvm.config` | 项目默认 JVM 参数
<!--rehype:className=left-align-->

### 常用命令

```bash
$ mvn clean         # 删除 target 目录
$ mvn compile       # 编译源代码
$ mvn test          # 运行单元测试
$ mvn package       # 打包 (jar / war)
$ mvn verify        # 运行集成测试检查
$ mvn install       # 安装到本地仓库
$ mvn deploy        # 发布到远程仓库
$ mvn clean package # 清理后重新打包
```

### Maven Wrapper

```bash
# 为项目生成 mvnw 脚本
$ mvn wrapper:wrapper
# 指定 Maven 版本
$ mvn wrapper:wrapper -Dmaven=3.10.3
# 使用项目指定的 Maven 版本构建
$ ./mvnw clean verify
```

使用 `mvnw` 时无需预先安装 Maven

pom.xml
----

### 最小的 pom.xml
<!--rehype:wrap-class=col-span-2-->

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.example</groupId>
  <artifactId>my-app</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>jar</packaging>

  <properties>
    <maven.compiler.release>21</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
</project>
```

### 坐标

元素 | 说明
:-|:-
`groupId` | 组织或项目组，如 `com.example`
`artifactId` | 项目名
`version` | 版本，`-SNAPSHOT` 为开发版本
`packaging` | `jar`(默认)、`war`、`pom` 等
`classifier` | 附加构件，如 `sources`
<!--rehype:className=left-align-->

### 属性

```xml
<properties>
  <junit.version>6.1.3</junit.version>
</properties>
```

引用 | 说明
:-|:-
`${junit.version}` | 自定义属性
`${project.version}` | 项目版本
`${project.basedir}` | `pom.xml` 所在目录
`${env.HOME}` | 环境变量
`${java.version}` | Java 系统属性
<!--rehype:className=left-align-->

### 依赖

```xml
<dependencies>
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>6.1.3</version>
    <scope>test</scope>
  </dependency>
</dependencies>
```

### 资源过滤

```xml
<build>
  <resources>
    <resource>
      <directory>src/main/resources</directory>
      <filtering>true</filtering>
    </resource>
  </resources>
</build>
```

启用后，资源文件中的 `${...}` 会被替换为属性值

依赖管理
----

### 依赖范围 scope
<!--rehype:wrap-class=col-span-2-->

范围 | 编译 | 测试 | 运行 | 说明
:-|:-|:-|:-|:-
`compile` | ✓ | ✓ | ✓ | 默认范围
`provided` | ✓ | ✓ | - | 由 JDK 或容器提供，如 Servlet API
`runtime` | - | ✓ | ✓ | 编译时不需要，如 JDBC 驱动
`test` | - | ✓ | - | 仅用于测试，如 JUnit
`system` | ✓ | ✓ | - | 使用本地文件路径，不推荐
`import` | - | - | - | 仅用于 `dependencyManagement` 中的 `pom`
<!--rehype:className=show-header left-align-->

### 查看依赖

```bash
# 依赖树
$ mvn dependency:tree
# 只看某个依赖的来源
$ mvn dependency:tree \
    -Dincludes=org.slf4j
# 查找未声明或未使用的依赖
$ mvn dependency:analyze
# 预先下载依赖
$ mvn dependency:go-offline
```

### 统一管理版本
<!--rehype:wrap-class=row-span-2-->

```xml
<dependencyManagement>
  <dependencies>
    <!-- 导入 BOM -->
    <dependency>
      <groupId>org.junit</groupId>
      <artifactId>junit-bom</artifactId>
      <version>6.1.3</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <!-- 无需再写版本 -->
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```

`dependencyManagement` 只声明版本，不会引入依赖

### 排除传递依赖

```xml
<dependency>
  <groupId>com.example</groupId>
  <artifactId>lib</artifactId>
  <version>1.0</version>
  <exclusions>
    <exclusion>
      <groupId>commons-logging</groupId>
      <artifactId>commons-logging</artifactId>
    </exclusion>
  </exclusions>
</dependency>
```

### 检查更新

```bash
# 依赖的新版本
$ mvn versions:display-dependency-updates
# 插件的新版本
$ mvn versions:display-plugin-updates
# 修改项目版本
$ mvn versions:set -DnewVersion=1.1.0
```
<!--rehype:className=wrap-text-->

### 版本冲突规则

- **最近者优先**：依赖树中层级最浅的版本生效
- **先声明者优先**：层级相同时，先声明的生效
- 在 `pom.xml` 中直接声明的版本优先于传递依赖
- `dependencyManagement` 中的版本优先于传递依赖的版本

生命周期
----

### default 生命周期
<!--rehype:wrap-class=row-span-2-->

阶段 | 说明
:-|:-
`validate` | 校验项目信息
`compile` | 编译源代码
`test` | 运行单元测试
`package` | 打包，如生成 JAR
`integration-test` | 运行集成测试
`verify` | 检查集成测试结果
`install` | 安装到本地仓库
`deploy` | 发布到远程仓库
<!--rehype:className=left-align-->

执行某个阶段时，会依次执行它**之前的所有阶段**

### clean 与 site 生命周期

阶段 | 说明
:-|:-
`clean` | 删除上次构建的输出
`site` | 生成项目站点文档
`site-deploy` | 发布站点文档
<!--rehype:className=left-align-->

三个生命周期相互独立，可组合使用：`mvn clean install`

### 阶段与插件目标

```bash
# 执行阶段
$ mvn package
# 执行插件目标 (插件前缀:目标)
$ mvn dependency:tree
# 同时执行
$ mvn clean dependency:copy-dependencies package
```
<!--rehype:className=wrap-text-->

### jar 打包的默认绑定
<!--rehype:wrap-class=col-span-2-->

阶段 | 插件目标
:-|:-
`process-resources` | `resources:resources`
`compile` | `compiler:compile`
`process-test-resources` | `resources:testResources`
`test-compile` | `compiler:testCompile`
`test` | `surefire:test`
`package` | `jar:jar`
`install` | `install:install`
`deploy` | `deploy:deploy`
<!--rehype:className=left-align-->

命令行选项
----

### 常用选项
<!--rehype:wrap-class=row-span-2-->

选项 | 说明
:-|:-
`-D key=value` | 定义用户属性
`-P <id>` | 激活 profile
`-f <file>` | 指定 POM 文件或目录
`-s <file>` | 指定用户 `settings.xml`
`-o` | 离线模式
`-U` | 强制检查快照更新
`-B` | 非交互(批处理)模式
`-q` | 只输出错误
`-X` | 输出调试信息
`-e` | 输出错误堆栈
`-ntp` | 不显示下载进度
`-T 4` / `-T 1C` | 4 个线程 / 每核 1 个线程
<!--rehype:className=left-align-->

### 多模块选项

选项 | 说明
:-|:-
`-pl <模块>` | 只构建指定模块
`-am` | 同时构建其依赖的模块
`-amd` | 同时构建依赖它的模块
`-rf <模块>` | 从指定模块继续构建
`-N` | 不构建子模块
`-ff` | 遇到失败立即停止(默认)
`-fae` | 最后才报告失败
`-fn` | 忽略所有失败
<!--rehype:className=left-align-->

### 测试相关

```bash
# 运行单个测试类
$ mvn test -Dtest=UserTest
# 运行单个测试方法
$ mvn test -Dtest=UserTest#login
# 使用通配符
$ mvn test -Dtest='User*Test'
# 不运行测试，但仍编译测试代码
$ mvn package -DskipTests
# 不编译也不运行测试
$ mvn package -Dmaven.test.skip=true
```

### 排查问题

```bash
# 合并父 POM 后的完整 POM
$ mvn help:effective-pom
# 实际生效的 settings.xml
$ mvn help:effective-settings
# 当前激活的 profile
$ mvn help:active-profiles
# 查看插件的用法
$ mvn help:describe -Dplugin=compiler -Ddetail
```
<!--rehype:className=wrap-text-->

插件
----

### 编译器版本

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-compiler-plugin</artifactId>
  <version>3.16.0</version>
  <configuration>
    <release>21</release>
  </configuration>
</plugin>
```

等同于设置属性 `maven.compiler.release`

### 可执行 jar

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-jar-plugin</artifactId>
  <version>3.5.1</version>
  <configuration>
    <archive>
      <manifest>
        <mainClass>com.example.App</mainClass>
      </manifest>
    </archive>
  </configuration>
</plugin>
```

### 包含依赖的 jar
<!--rehype:wrap-class=row-span-2-->

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-shade-plugin</artifactId>
  <version>3.6.2</version>
  <executions>
    <execution>
      <phase>package</phase>
      <goals>
        <goal>shade</goal>
      </goals>
      <configuration>
        <transformers>
          <transformer implementation=
"org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
            <mainClass>com.example.App</mainClass>
          </transformer>
        </transformers>
      </configuration>
    </execution>
  </executions>
</plugin>
```
<!--rehype:className=wrap-text-->

以上插件写在 `<build><plugins>` 中

### 运行主类

```bash
$ mvn compile exec:java \
    -Dexec.mainClass=com.example.App \
    -Dexec.args="a b"
```

### 安装本地 jar

```bash
$ mvn install:install-file \
    -Dfile=lib.jar \
    -DgroupId=com.example \
    -DartifactId=lib \
    -Dversion=1.0 \
    -Dpackaging=jar
```

多模块与 Profile
----

### 父 POM

```xml
<groupId>com.example</groupId>
<artifactId>parent</artifactId>
<version>1.0</version>
<packaging>pom</packaging>

<modules>
  <module>core</module>
  <module>web</module>
</modules>
```

父 POM 的 `packaging` 必须是 `pom`

### 子模块

```xml
<parent>
  <groupId>com.example</groupId>
  <artifactId>parent</artifactId>
  <version>1.0</version>
</parent>

<artifactId>web</artifactId>
```

`groupId` 和 `version` 继承自父 POM

### 构建部分模块

```bash
# 构建 web 及其依赖的模块
$ mvn -pl web -am package
# 构建 core 及依赖它的模块
$ mvn -pl core -amd package
# 从 web 模块继续失败的构建
$ mvn install -rf :web
```

### 定义 Profile
<!--rehype:wrap-class=col-span-2-->

```xml
<profiles>
  <profile>
    <id>dev</id>
    <activation>
      <activeByDefault>true</activeByDefault>
    </activation>
    <properties>
      <db.url>jdbc:h2:mem:dev</db.url>
    </properties>
  </profile>
  <profile>
    <id>ci</id>
    <activation>
      <property>
        <name>env.CI</name>
      </property>
    </activation>
  </profile>
</profiles>
```

### 激活 Profile

```bash
# 激活
$ mvn package -P prod
# 激活多个
$ mvn package -P prod,docker
# 停用
$ mvn package -P '!dev'
```

还可以按 JDK 版本、操作系统、属性或文件是否存在自动激活

仓库与 settings.xml
----

### 配置镜像

```xml
<settings>
  <mirrors>
    <mirror>
      <id>aliyun</id>
      <mirrorOf>central</mirrorOf>
      <url>https://maven.aliyun.com/repository/public</url>
    </mirror>
  </mirrors>
</settings>
```
<!--rehype:className=wrap-text-->

写在 `~/.m2/settings.xml` 中

### 仓库认证

```xml
<settings>
  <servers>
    <server>
      <id>company</id>
      <username>${env.MAVEN_USER}</username>
      <password>${env.MAVEN_PASS}</password>
    </server>
  </servers>
</settings>
```

`id` 需与 `pom.xml` 中仓库的 `id` 一致

### 代理

```xml
<settings>
  <proxies>
    <proxy>
      <active>true</active>
      <protocol>http</protocol>
      <host>127.0.0.1</host>
      <port>7890</port>
      <nonProxyHosts>localhost</nonProxyHosts>
    </proxy>
  </proxies>
</settings>
```

### 额外的仓库

```xml
<repositories>
  <repository>
    <id>company</id>
    <url>https://repo.example.com/maven</url>
    <snapshots>
      <enabled>true</enabled>
    </snapshots>
  </repository>
</repositories>
```

### 发布到仓库

```xml
<distributionManagement>
  <repository>
    <id>company</id>
    <url>https://repo.example.com/releases</url>
  </repository>
  <snapshotRepository>
    <id>company</id>
    <url>https://repo.example.com/snapshots</url>
  </snapshotRepository>
</distributionManagement>
```

配置后执行 `mvn deploy`

另见
----

- [Maven 官网](https://maven.apache.org) _(maven.apache.org)_
- [POM 参考](https://maven.apache.org/pom.html) _(maven.apache.org)_
- [settings.xml 参考](https://maven.apache.org/settings.html) _(maven.apache.org)_
- [Maven 插件列表](https://maven.apache.org/plugins/) _(maven.apache.org)_
- [Maven 中央仓库](https://central.sonatype.com) _(central.sonatype.com)_
