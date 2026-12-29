MyBatis 备忘清单
===

[MyBatis](https://mybatis.org/mybatis-3/zh_CN/) 是支持自定义 SQL、存储过程和高级映射的 Java 持久层框架，本清单列出常用配置与映射写法
<!--rehype:style=padding-top: 12px;-->

入门
---

### 添加依赖

```xml
<dependency>
  <groupId>org.mybatis</groupId>
  <artifactId>mybatis</artifactId>
  <version>3.6.0</version>
</dependency>
```

3.6 需要 Java 11，3.5 支持 Java 8；还需要添加数据库驱动

### 核心对象

对象 | 说明
:- | :-
`SqlSessionFactoryBuilder` | 创建工厂，用完即可丢弃
`SqlSessionFactory` | 整个应用只需一个
`SqlSession` | 非线程安全，每次请求新建并关闭
`Mapper` | 映射器接口，从 `SqlSession` 获取
<!--rehype:className=left-align-->

### 映射器接口

```java
public interface UserMapper {
  User findById(long id);
  List<User> findByName(String name);
  int insert(User user);
  int update(User user);
  int delete(long id);
}
```

### 映射文件
<!--rehype:wrap-class=col-span-2-->

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.UserMapper">
  <select id="findById" resultType="com.example.User">
    SELECT id, name, email FROM users WHERE id = #{id}
  </select>
</mapper>
```

`namespace` 为接口全限定名，`id` 与方法名一致

### 执行查询

```java
SqlSessionFactory factory =
  new SqlSessionFactoryBuilder().build(
    Resources.getResourceAsStream(
      "mybatis-config.xml"));

try (SqlSession s = factory.openSession()) {
  UserMapper mapper =
    s.getMapper(UserMapper.class);
  User user = mapper.findById(1L);
}
```

配置
---

### mybatis-config.xml
<!--rehype:wrap-class=col-span-2 row-span-2-->

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
  <properties resource="db.properties"/>
  <settings>
    <setting name="mapUnderscoreToCamelCase" value="true"/>
  </settings>
  <typeAliases>
    <package name="com.example.model"/>
  </typeAliases>
  <environments default="dev">
    <environment id="dev">
      <transactionManager type="JDBC"/>
      <dataSource type="POOLED">
        <property name="driver" value="${db.driver}"/>
        <property name="url" value="${db.url}"/>
        <property name="username" value="${db.username}"/>
        <property name="password" value="${db.password}"/>
      </dataSource>
    </environment>
  </environments>
  <mappers>
    <mapper resource="mapper/UserMapper.xml"/>
  </mappers>
</configuration>
```

`<configuration>` 的子元素必须按 DTD 规定的顺序书写

### 注册映射器

```xml
<mappers>
  <!-- 类路径资源 -->
  <mapper resource="mapper/UserMapper.xml"/>
  <!-- 接口 -->
  <mapper class="com.example.UserMapper"/>
  <!-- 整个包 -->
  <package name="com.example.mapper"/>
</mappers>
```

后两种方式要求 XML 与接口同包同名

### 常用设置

设置 | 默认值
:- | :-
`mapUnderscoreToCamelCase` | `false`
`cacheEnabled` | `true`
`lazyLoadingEnabled` | `false`
`useGeneratedKeys` | `false`
`defaultExecutorType` | `SIMPLE`
`localCacheScope` | `SESSION`
`jdbcTypeForNull` | `OTHER`
<!--rehype:className=left-align-->

增删改查
---

### 查询

```xml
<select id="findByName" resultType="User">
  SELECT * FROM users
  WHERE name LIKE CONCAT('%', #{name}, '%')
</select>
```

返回 `List` 时，`resultType` 写元素类型

### 插入并返回主键

```xml
<insert id="insert" useGeneratedKeys="true"
        keyProperty="id">
  INSERT INTO users (name, email)
  VALUES (#{name}, #{email})
</insert>
```

主键会写回参数对象的 `id` 属性，方法返回值是影响的行数

### 更新与删除

```xml
<update id="update">
  UPDATE users SET name = #{name}
  WHERE id = #{id}
</update>

<delete id="delete">
  DELETE FROM users WHERE id = #{id}
</delete>
```

### 事务

```java
try (SqlSession s = factory.openSession()) {
  UserMapper m = s.getMapper(UserMapper.class);
  m.insert(user);
  s.commit();  // 未提交则关闭时回滚
}

// 自动提交
factory.openSession(true);
```

### #{} 与 ${}
<!--rehype:wrap-class=col-span-2-->

写法 | 处理方式 | 用途
:- | :- | :-
`#{name}` | 预编译参数 `?`，可防止 SQL 注入 | 传值，优先使用
`${column}` | 直接拼接字符串，有注入风险 | 表名、列名等无法用参数的位置
<!--rehype:className=left-align-->

```xml
<select id="list" resultType="User">
  SELECT * FROM users ORDER BY ${column}
</select>
```

使用 `${}` 时，应在代码中用白名单校验取值

### 多个参数

```java
List<User> search(
  @Param("name") String name,
  @Param("status") int status);
```

```xml
<select id="search" resultType="User">
  SELECT * FROM users
  WHERE name = #{name} AND status = #{status}
</select>
```

### 返回 Map

```java
// 单行：列名 -> 值
Map<String, Object> findRow(long id);

// 多行：以 id 为键
@MapKey("id")
Map<Long, User> findAllAsMap();
```

### 复用 SQL 片段

```xml
<sql id="columns">id, name, email</sql>

<select id="findAll" resultType="User">
  SELECT <include refid="columns"/>
  FROM users
</select>
```

动态 SQL
---

### if 与 where

```xml
<select id="search" resultType="User">
  SELECT * FROM users
  <where>
    <if test="name != null and name != ''">
      AND name = #{name}
    </if>
    <if test="status != null">
      AND status = #{status}
    </if>
  </where>
</select>
```

`<where>` 会去掉开头多余的 `AND` 或 `OR`

### set

```xml
<update id="updateSelective">
  UPDATE users
  <set>
    <if test="name != null">name = #{name},</if>
    <if test="email != null">email = #{email},</if>
  </set>
  WHERE id = #{id}
</update>
```

`<set>` 会去掉末尾多余的逗号

### choose

```xml
<choose>
  <when test="id != null">
    AND id = #{id}
  </when>
  <when test="name != null">
    AND name = #{name}
  </when>
  <otherwise>
    AND status = 1
  </otherwise>
</choose>
```

### foreach：IN 查询

```java
List<User> findByIds(
  @Param("ids") List<Long> ids);
```

```xml
<select id="findByIds" resultType="User">
  SELECT * FROM users WHERE id IN
  <foreach collection="ids" item="id"
           open="(" separator="," close=")">
    #{id}
  </foreach>
</select>
```

集合为空会生成错误的 SQL，应先判断

### foreach：批量插入

```xml
<insert id="insertAll">
  INSERT INTO users (name, email) VALUES
  <foreach collection="list" item="u"
           separator=",">
    (#{u.name}, #{u.email})
  </foreach>
</insert>
```

### bind 与 trim

```xml
<bind name="p" value="'%' + name + '%'"/>
SELECT * FROM users WHERE name LIKE #{p}
```

```xml
<!-- 等价于 <where> -->
<trim prefix="WHERE" prefixOverrides="AND |OR ">
  ...
</trim>
```

### 特殊字符

```xml
<if test="maxAge != null">
  AND age &lt;= #{maxAge}
</if>

<![CDATA[ AND age <= #{maxAge} ]]>
```

结果映射
---

### resultMap

```xml
<resultMap id="userMap" type="User">
  <id property="id" column="user_id"/>
  <result property="name" column="user_name"/>
</resultMap>

<select id="findAll" resultMap="userMap">
  SELECT user_id, user_name FROM users
</select>
```

`resultType` 与 `resultMap` 只能使用其中一个

### 一对一

```xml
<resultMap id="orderMap" type="Order">
  <id property="id" column="id"/>
  <association property="user" javaType="User">
    <id property="id" column="user_id"/>
    <result property="name" column="user_name"/>
  </association>
</resultMap>
```

### 一对多

```xml
<resultMap id="userOrders" type="User">
  <id property="id" column="id"/>
  <result property="name" column="name"/>
  <collection property="orders" ofType="Order">
    <id property="id" column="order_id"/>
    <result property="total" column="total"/>
  </collection>
</resultMap>
```

务必写上 `<id>`，MyBatis 用它合并重复的行

### 联表查询
<!--rehype:wrap-class=col-span-2-->

```xml
<select id="findWithOrders" resultMap="userOrders">
  SELECT u.id, u.name, o.id AS order_id, o.total
  FROM users u
  LEFT JOIN orders o ON o.user_id = u.id
  WHERE u.id = #{id}
</select>
```

两张表的同名列需要取别名

### 嵌套查询

```xml
<collection property="orders" column="id"
  select="com.example.OrderMapper.findByUserId"
  fetchType="lazy"/>
```

每行都会多执行一次查询（N+1 问题），数据较多时用联表查询

注解与缓存
---

### 注解方式

```java
@Select("SELECT * FROM users WHERE id = #{id}")
User findById(long id);

@Insert("INSERT INTO users(name) VALUES(#{name})")
@Options(useGeneratedKeys = true,
         keyProperty = "id")
int insert(User user);

@Delete("DELETE FROM users WHERE id = #{id}")
int delete(long id);
```

### 注解结果映射

```java
@Results(id = "userMap", value = {
  @Result(property = "id",
          column = "user_id", id = true),
  @Result(property = "name",
          column = "user_name")
})
@Select("SELECT user_id, user_name FROM users")
List<User> findAll();
```

其它方法用 `@ResultMap("userMap")` 引用

### 缓存

缓存 | 范围
:- | :-
一级缓存 | `SqlSession` 内，默认开启
二级缓存 | `namespace` 内，需添加 `<cache/>`
<!--rehype:className=left-align-->

```xml
<cache eviction="LRU" flushInterval="60000"
       size="512" readOnly="true"/>
```

执行增删改会清空缓存；单条语句可用 `useCache="false"` 关闭二级缓存

### 批量执行

```java
try (SqlSession s =
    factory.openSession(ExecutorType.BATCH)) {
  UserMapper m = s.getMapper(UserMapper.class);
  for (User u : users) {
    m.insert(u);
  }
  s.commit();
}
```

### 类型处理器

```java
@MappedTypes(Status.class)
public class StatusHandler
    extends BaseTypeHandler<Status> {
  // 实现 setNonNullParameter
  // 与三个 getNullableResult 方法
}
```

```xml
<result property="status" column="status"
  typeHandler="com.example.StatusHandler"/>
```

Spring Boot
---

### 依赖

```xml
<dependency>
  <groupId>org.mybatis.spring.boot</groupId>
  <artifactId>mybatis-spring-boot-starter</artifactId>
  <version>4.1.0</version>
</dependency>
```

starter | Spring Boot | Java
:- | :- | :-
`4.1.x` | 4.1 | 17+
`4.0.x` | 4.0 | 17+
`3.0.x` | 3.2 - 3.5 | 17+
`2.3.x` | 2.7 | 8+
<!--rehype:className=left-align-->

### application.yml

```yaml
mybatis:
  mapper-locations: classpath:mapper/*.xml
  type-aliases-package: com.example.model
  configuration:
    map-underscore-to-camel-case: true
logging:
  level:
    com.example.mapper: debug  # 打印 SQL
```

### 使用

```java
@Mapper
public interface UserMapper { }

// 或在启动类上统一扫描
@MapperScan("com.example.mapper")
@SpringBootApplication
public class App { }
```

事务由 Spring 的 `@Transactional` 管理，无需手动提交

另见
---

- [MyBatis 官方中文文档](https://mybatis.org/mybatis-3/zh_CN/) _(mybatis.org)_
- [MyBatis-Spring-Boot-Starter](https://mybatis.org/spring-boot-starter/) _(mybatis.org)_
- [Spring Boot 备忘清单](./springboot.md)
