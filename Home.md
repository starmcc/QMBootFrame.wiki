[TOC]

# 快速入门

## 框架基础配置

> 成功下载框架后，第一时间请更改自己的项目名称，并修改`pom.xml`

```xml
<!-- 包名,项目名,版本 -->
<groupId>com.qm</groupId>
<artifactId>QMBootFrame</artifactId>
<version>0.0.1-SNAPSHOT</version>
<packaging>war</packaging>
<!-- 项目名 -->
<name>QMBootFrame</name>
<description>Spring-Boot</description>
```

> 修改`application.yml`

> 修改`阿里Druid后台监控`的相关配置

```yaml
  #※※※阿里Druid后台监控※※※
  druid: 
    allow: localhost #白名单
    deny: #黑名单
    loginUsername: admin #账号
    loginPassword: 123 #密码
    resetEnable: false #是否可重置数据
```

> 修改Mybatis的扫描目录
>
> 注意这一条：
>
> `'classpath:com/qm/frame/mybatis/mapper/**Mapper.xml'`
>
> 上述路径用于扫描框架中的`QmBase`的所需支持，
>
> **请勿更改或删除**，更变会导致`QmBase`的`auto`系列方法全部**失效**。

```yaml
#※※※※※※※※※※※※Mybatis※※※※※※※※※※※※
mybatis:
  type-aliases-package: com.qm.code.entity
  mapper-locations: 
  - 'classpath:com/qm/frame/mybatis/mapper/**Mapper.xml'
  - 'classpath:com/qm/code/sql/**Mapper.xml'
```

> 配置完成后可直接运行项目即可。



# 项目配置文件

> 配置模板收录于V0.0.2版本（请留意最新版本是否有改动配置信息）

```yaml
#※※※※※※※※※※※※Server※※※※※※※※※※※※
server:
  port: 80
  tomcat: 
      url-encoding: UTF-8
  servlet: 
    session: 
      timeout: 60
#※※※※※※※※※※※※SpringBoot基础配置※※※※※※※※※※※※
spring: 
  datasource: #主数据源
    type: 'com.alibaba.druid.pool.DruidDataSource'
    driverClassName: 'com.mysql.cj.jdbc.Driver'
    url: 'jdbc:mysql://localhost:3306/test?useUnicode=true&characterEncoding=utf8&autoReconnect=true&useSSL=true'
    username: 'root'
    password: '123'
    #下面为连接池的补充设置，应用到上面所有数据源中
    #初始化大小，最小，最大
    initialSize: 5
    minIdle: 1
    maxActive: 50
    #配置获取连接等待超时的时间
    maxWait: 60000
    #配置间隔多久才进行一次检测，检测需要关闭的空闲连接，单位是毫秒
    timeBetweenEvictionRunsMillis: 60000
    #配置一个连接在池中最小生存的时间，单位是毫秒
    minEvictableIdleTimeMillis: 300000
    validationQuery: 'SELECT 1 FROM DUAL'
    testWhileIdle: true
    testOnBorrow: false
    testOnReturn: false
    poolPreparedStatements: false
    #打开PSCache，并且指定每个连接上PSCache的大小
    maxPoolPreparedStatementPerConnectionSize: 20
    #配置监控统计拦截的filters，去掉后监控界面sql无法统计，'wall'用于防火墙
    filters: 'stat,wall'
    #通过connectProperties属性来打开mergeSql功能；慢SQL记录
    connectionProperties: 'druid.stat.mergeSql=true;druid.stat.slowSqlMillis=5000'
    #合并多个DruidDataSource的监控数据
    useGlobalDataSourceStat: true
  mvc: 
    #出现错误时, 直接抛出异常
    throw-exception-if-no-handler-found: true
  resources: 
    #不要为我们工程中的资源文件建立映射
    add-mappings: false
  #※※※Ehcache缓存配置※※※
  cache: 
    #配置ehcache缓存名
    type: 'ehcache'
    ehcache: 
      #指定ehcache配置文件路径
      config: 'classpath:ehcache.xml'
  #※※※Redis缓存服务器※※※
  redis: 
    database: 0 #Redis数据库索引（默认为0）
    host: '211.149.208.43' #Redis服务器地址
    port: 6789 #Redis服务器连接端口 
    password: 'kkk888' #Redis服务器连接密码（默认为空）
    pool: 
      max-active: 200 #连接池最大连接数（使用负值表示没有限制）
      max-wait: -1 #连接池最大阻塞等待时间（使用负值表示没有限制）
      max-idle: 10 #连接池中的最大空闲连接
      min-idle: 0 #连接池中的最小空闲连接 
    timeout: 1000 #连接超时时间（毫秒）


#※※※※※※※※※※※※Mybatis※※※※※※※※※※※※
mybatis:
  type-aliases-package: com.qm.code.entity
  mapper-locations: 
  - 'classpath:com/qm/frame/mybatis/mapper/**Mapper.xml'
  - 'classpath:com/qm/code/sql/**Mapper.xml'
#※※※※※※※※※※※※Logger※※※※※※※※※※※※
logging:
  config: 'classpath:logback-spring.xml'

#※※※※※※※※※※※※QmFrame※※※※※※※※※※※※
qmframe: 
  #※※※QmSecurityManager※※※
  security: 
    start: false #是否开启权限框架
    secret: sahdwaohxicxzoc #Token秘钥
    requestHeaderTokenKey: token #请求数据时,请求头的tokenkey名
  #※※※请求数据设置※※※
  send: 
    requestDataKey: value #请求数据时，根据该key名解析数据(Rest风格)
    responseDataKey: value #返回数据时，使用的最外层key名(Rest风格)
  #※※※阿里Druid后台监控※※※
  druid: 
    allow: localhost #白名单
    deny: #黑名单
    loginUsername: admin #账号
    loginPassword: 123 #密码
    resetEnable: false #是否可重置数据
  #※※※3DES加密设置※※※
  des3: 
    start: false #是否启用3DES对称加密传输
    key: '2018PinganVitality015522628888ForShenZhenBelter075561869839' #3DES秘钥
    iv: 12101754 #向量  需要8位数字
    encoding: UTF-8 #统一使用的编码方式
  
  #※※※版本控制※※※
  version: 
    start: false #是否开启版本控制(ture时,每个请求需在header带上version参数,参数值version)
    version: '1.0.0' #系统目前版本编号
    permitVersions: #系统容忍请求版本编号(默认允许当前版本)
    - '1.0.1'
    - '1.0.2'
```



# 数据持久层QmBase

## 介绍

> 数据持久层在框架中已经封装成为`QmBase`，开发时直接使用`QmBase`提供的方法进行数据操作。
>
> 它是基于`Mybatis`进行的一系列封装，由框架内部实现了`QmBase`的接口。

- 实现过程

> Spring中获取`SqlSessionFactory`，进而使用`Mybatis`的`SqlSession`传递命名空间和参数列表进行一系列的封装。



## 使用方法

### *Step.1*

> 开发过程中，在Service中注入QmBase。

```java
@Service
public class UserServiceImpl implements UserService {

	@Resource
	private QmBase qmBase;
}
```

### *Step.2*

#### 使用通用方法

> 调用QmBase中提供的通用方法

```Java
@Override
public List<User> getList(User user) {
    return qmBase.autoSelectList(user, User.class);
}
```

#### 使用基础方法

##### 【1】创建对应业务的Mapper文件

> 请根据yml全局配置文件中的`mybatis`配置项`mapper-locations`的扫描路径存放`Mapper`。
>
> 注意：
>
> `'classpath:com/qm/frame/mybatis/mapper/**Mapper.xml'`是框架的扫描路径。
>
> **请勿修改或删除。请自行增加一条扫描路径。**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<!-- namespace是自定义的，但请规范它，规范在帮助文档中有所提及 -->
<mapper namespace="Info-UserServiceImpl-0-Mapper">
	<select id="getUser" resultType="hashmap">
		select * from `qm_user`
	</select>
</mapper>
```

> 这里说明namespace的约定规范
>
> Mybatis是自动扫描Mapper后，将该Mapper注册到Spring中。如果名字不进行规范，会有一些预料不到的错误发生，跟spring内管理的bean相互冲突是我们不想看到的。
>
> 如果不按照格式，则直接抛出异常。

```java
namespace="调用模块-调用类名-编号-Mapper"  //大驼峰 + 规范化
```

##### 【2】Service调用QmBase基础方法

```java
@Service
public class UserServiceImpl implements UserService {

	@Resource
	QmBase qmBase;

	private static final String NAMESCAPSE = "Info-UserServiceImpl-0-Mapper";

	@Override
	public List<User> getList(String userName) {
		return qmBase.selectList(NAMESCAPSE + "get", userName);
	}
}
```

### *Step.3*

> 实体类中使用JPA提供的注解`@Table`、`@Id`

```java
@Table(name="qm_user")
public class User {
	@Id
	private Integer id;
	private String userName;
	private String password;
	private Integer roleId;
	public Integer getId() {
		return id;
	}
	public void setId(Integer id) {
		this.id = id;
	}
	public String getUserName() {
		return userName;
	}
	public void setUserName(String userName) {
		this.userName = userName;
	}
	public String getPassword() {
		return password;
	}
	public void setPassword(String password) {
		this.password = password;
	}
	public Integer getRoleId() {
		return roleId;
	}
	public void setRoleId(Integer roleId) {
		this.roleId = roleId;
	}
	@Override
	public String toString() {
		return "User [id=" + id + ", userName=" + userName + ", password=" + password + ", roleId=" + roleId + "]";
	}
}
```

> 框架目前只提供2个注解，分别是`@Table`、`@Id`，表名通过Table的name值进行获取，主键通过id进行获取。

### *Step.4*

编写控制器接口，访问测试成功获取数据。



## JPA注解

> 目前支持的注解

### @Table

属性：name

说明：该属性标注实体类对应的表名，使用`QmBase`的`auto`方法必须提供该注解。标注在实体类的class上即可。



### @Id

属性：无

说明：使用`QmBase`的`autoUpdate`、`autoDelete`方法必须提供该注解，而这些方法是通过id进行对数据表的操作。标注在实体类中对应的属性上即可，请根据实际数据表中的主键字段进行标注。



# 未完待续