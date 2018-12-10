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
    host: 'localhost' #Redis服务器地址
    port: 6789 #Redis服务器连接端口 
    password: '123' #Redis服务器连接密码（默认为空）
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
		return qmBase.selectList(NAMESCAPSE + "getUser", userName);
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



## Druid阿里连接池

> 框架中集成Druid连接池，该连接池是目前最好的连接池。

### 访问数据分析后台

> 访问`localhost/druid`即可访问。
>
> 账号密码等相关参数则在全局`application.yml`中可以设置。

# 安全管理器(该说明已不适用V0.2.0以上版本)

## QmSecurity如何使用？

### Step.1

> 继承QmSecurityService接口，并实现。

```Java
@Service
public class SecurityOnline implements QmSecurityService{

	@Override
	public boolean verifyInfo(QmSecInfo qmSecInfo) {
		//该方法在Security中校验Token时会调用一次,返回true则表示通过这个方法
		return true;
	}

	@Override
	public List<QmSecRole> getQmSecRoles() {
		// 系统启动缓存时调用该方法
		return null;
	}

}

```

### Step.2

> 在需要使用的Controller中利用Spring注入QmSecurityManager

```Java
@Autowired
private QmSecurityManager qmSecurityManager;
```

> 调用QmSecurityManager提供的login方法进行登录

```Java
	/**
	 * @Title: demo3
	 * @param value
	 * @return
	 * @Description: 利用QmSercurity进行登录操作
	 * 
	 */
	@GetMapping("/demo3")
	public String demo3 () {
		QmSecInfo qmSecInfo = new QmSecInfo();
		//用户唯一标识，可以是用户名，或者是id、或者是code
		qmSecInfo.setLoginCode("qmyule2018");
		//角色名,验证角色权限时会进行比对。
		qmSecInfo.setRoleName("admin");
		//附加信息
		Map<String,String> infoMap = new HashMap<String,String>();
		infoMap.put("nickName", "浅梦");
		qmSecInfo.setInfoMap(infoMap);
		try {
			//调用login方法，会自动生成对应的token，token会存放在QmSecInfo
			qmSecInfo = qmSecurityManager.login(qmSecInfo, 5, 111);
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
			return super.sendJSON(QmCode._500);
			
		}
		//返回token
		return super.sendJSON(QmCode._1,qmSecInfo.getToken());
	}
```

### Step.3

> 当用户登录成功时，我们可以在需要验证登录的接口上加上注解
>
> @QmSecurityApi




## QmSecurityManager 接口说明

### 登录

```Java
接口：login
方法：login(QmSecInfo qmSecInfo, int timeType, int time);
参数：
qmSecInfo：用户信息实体对象，登录时将该信息生成token令牌。
timeType：1~6 分别对应 年/月/日/星期/时/分/秒，如果填写其他数字默认为分钟
time：Token的有效时长，根据timeType进行填写。
返回值：QmSecInfo
说明：登录时调用该方法进行Token的创建。
```

> 建议对Token进行缓存（Session或Redis等..）
>
> 可在QmSecurityService中的verifyInfo方法验证缓存信息

### 获取用户信息

```
接口：getQmSecInfo
方法：getQmSecInfo(HttpServletRequest request);
参数：
HttpServletRequest request：request对象
返回值：QmSecInfo
说明：调用该方法进行获取已登录的用户对象，如果未登录返回null
```

### 添加角色

```
接口：addQmSecRole
方法：boolean addQmSecRole(QmSecRole qmSecRole);
参数：
QmSecRole qmSecRole：角色封装对象
返回值：boolean
说明：添加一个角色，缓存到系统中。
```

### 删除角色

```
接口：delQmSecRole
方法：boolean delQmSecRole(int id);
参数：
int id：角色id
返回值：boolean
说明：删除一个角色，缓存到系统中。
```

```
接口：delQmSecRoles
参数：
int[] ids 角色id数组
返回值：boolean
说明：批量删除角色，缓存到系统中。
```

### 更新角色

```
接口：updateQmSecRole
方法：boolean updateQmSecRole(QmSecRole qmSecRole);
参数：
QmSecRole qmSecRole：角色封装对象
返回值：boolean
说明：更新一个角色的信息，根据对象中的id进行匹配。
```

```
接口：updateQmSecRoleAll
方法：boolean updateQmSecRoles(List<QmSecRole> qmSecRoles);
参数：
List<QmSecRole> qmSecRoles：角色封装对象List数组
返回值：void
说明：批量更新所有角色的信息，直接缓存该list角色数组。（慎用）
```



### 删除角色

```
接口：delQmSecRole
方法：boolean delQmSecRole(int id);
参数：
int id：角色id
返回值：boolean
说明：删除一个角色的信息，根据对象中的id进行匹配。
```



```
接口：delQmSecRoles
方法：boolean delQmSecRoles(int[] ids);
参数：
int[] ids：角色id数组
返回值：boolean
说明：批量删除角色的信息，根据数组对象中的id进行匹配。
```

### 获取角色信息

```
接口：getQmSecRole
方法：QmSecRole getQmSecRole(int id);
参数：
int id：角色id
返回值：QmSecRole
说明：获取一个角色的信息，根据数组对象中的id进行匹配。
```

```
接口：getQmSecRoles
方法：QmSecRole getQmSecRoles();
返回值：QmSecRole
说明：获取系统中缓存的所有角色。
```



## 实体作用对象

### QmSecInfo

> 描述一个用户的实体对象，在QmSecurity中看作用户对象。

```Java
String loginCode; //用户识别(唯一校验)
String roleName;//角色名
Map<String,String> infoMap; //附加信息
String token; //生成Token
```



### QmSecRole

> 描述一个角色的实体对象，该对象包括角色id，角色名，角色所拥有的权限。

```java
int id; //角色id
String roleName; //角色名
List<String> rolePowers; //角色权限列表
```



## 权限注解

### @QmSecurityApi 

> 该注解标注在Controller的接口方法上方。
>
> 可限制该接口的访问用户，鉴定权限。
>
> 如果该用户请求时，验证token失败或该用户没有指定的权限，则直接拦截。

**属性名**

**String** powerName > 指定的权限名

**示例：**

```Java
@GetMapping("/getuserinfo")
@QmSecurityApi(powerName="delActivity")
public String delActivity(){
    //省略代码
}
```

> 上述表示：
>
> 进入时，请求的token信息中包含的角色是否含有该“delActivity”权限，
>
> 如果有则放行，如果没有则直接拦截，不进入方法体。
>
> 当然，如果token校验失败，标注上该注解就肯定会被拦截。



## 追加验证

### QmSecurityService

#### 校验Token追加实现

> 实现`QmSecurityService`的`verifyInfo`方法。

该方法在验证`token`时，最后会调用一次，提供开发时的额外验证。

它有一个回调参数`QmSecInfo`。该对象包含`token`中的详细信息。

一般情况下，框架中的验证功能只是验证`token`是否正确和过期，你还可以加上缓存进行校验。

如果条件正确返回`true`，则内部自动通过验证过程，而如果返回`false`，则直接拦截。

#### 权限获取的实现

> 实现`QmSecurityService`的`getQmSecRoles`方法

该方法在项目第一次启动时会进行内部调用，缓存于`web`中的`application`当中。

当接口访问时监测到有`@QmSecurityApi`注解时，会进行鉴权操作，而鉴定权限的过程是需要调用缓存中的权限数据的。

所以如果需要使用`QmSecurityManager`则必须实现该方法。

如果不需要权限验证等操作，直接返回一个长度为`0`的`List`即可。

- QmSecRole

  该对象是权限的封装对象(对应解释如下)

  ```Java
  /**
   * 角色id
   */
  int id;
  /**
   * 角色名
   */
  String roleName;
  /**
   * 角色权限列表
   */
  List<String> rolePowers;
  ```


### 示例类

```Java
/**
 * Copyright © 2018浅梦工作室. All rights reserved.
 * @author: 浅梦
 * @date: 2018年11月26日 上午1:31:48
 * @Description: 实现权限框架的QmSecurityService
 * 使用权限框架必须实现该类，否则启动报错。
 * 该类提供的两个接口在系统启动时调用。实现缓存鉴权的过程。
 */
@Service
public class SecurityOnline implements QmSecurityService{

	@Override
	public boolean verifyInfo(QmSecInfo qmSecInfo) {
		//该方法在Security中校验Token时会调用一次,返回true则表示通过这个方法
		return true;
	}

	
	//// 系统启动缓存时调用该方法
	@Override
	public List<QmSecRole> getQmSecRoles() {
		//创建一个角色集合
		List<QmSecRole> roles = new ArrayList<>();
		//模拟数据库中有一个叫做admin的角色，该角色有一个demoPower的权限。
		QmSecRole qmSecRole = new QmSecRole();
		qmSecRole.setId(1);
		qmSecRole.setRoleName("admin");
		List<String> powers = new ArrayList<>();
		powers.add("demoPower");
		qmSecRole.setRolePowers(powers);
		//添加到角色集合
		roles.add(qmSecRole);
		return roles;
	}
}
```



## 接口控制层-封装

> 全面贯彻使用Restful风格

### 请求注解@QmBody

> 该注解为前端传递`body`的`json`数据时进行截获，并对类型进行自动转换。
>
> 注解和`RequestBody`的特性相似，而@QmBody则是默认参数是必须传递的。

现在我们的`Controller`是这样的。

```java
@PostMapping("/demo2")
public String demo2 (@QmBody String testParams) {
    return super.sendJSON(QmCode._1,testParams);
}
```

前端传递参数示例

```json
{
    "value":{
        "testParms":"内容"
    }
}
```

> 注解属性

```Java
/**
* 是否必须传递的参数
*/
boolean required() default true;

/**
* 当value的值或者参数名不匹配时，是否允许解析最外层属性到该对象
*/
boolean parseAllFields() default true;

/**
* 参数json中的别名key
*/
String value() default "";
```



### 继承QmController

> 一般我们返回给前端数据时，需要固定的`json`格式。而这些`QmController`已经帮助实现了。

> 该类提供了以下共同使用的属性和方法

- request
- response
- session
- qmConstant
  - 该对象为系统预设配置信息
- sendJSON(.....);
  - 该方法提供了三个重载方法，方便调用。

> 封装QmController类

```java
/**
 * Copyright © 2018浅梦工作室. All rights reserved.
 * @author: 浅梦
 * @date: 2018年11月24日 上午1:42:26
 * @Description: 父类Controller,编写Controller请继承该类。
 */
public @Component class QmController {
	
	private static final Logger LOG = LoggerFactory.getLogger(QmController.class);
	
	@Autowired
	protected HttpServletRequest request;
	@Autowired
	protected HttpServletResponse response;
	@Autowired
	protected HttpSession session;
	@Autowired
	protected QmConstant qmConstant;
	
	/**
	 * 接口回调方法
	 * @param code QmCode
	 * @return
	 */
	public String sendJSON(QmCode code) {
		QmResponse qmResponse = new QmResponse();
		qmResponse.setCode(code.getCode());
		qmResponse.setMsg(QmCode.getMsg(code));
		qmResponse.setData(null);
		qmResponse.setResponseTime(new Date());
		//SerializerFeature.WriteMapNullValue设置后,返回Bean时字段为空时默认返回null
		String value = JSON.toJSONString(qmResponse,SerializerFeature.WriteMapNullValue);
		try {
			if(qmConstant.getDes3Constant().isStart()) {
				value = Des3Util.encode(value);
			}
		} catch (Exception e) {
			e.printStackTrace();
			LOG.debug("加密失败");
		}
		Map<String,Object> responseMap = new HashMap<String,Object>();
		responseMap.put(qmConstant.getSendConstant().getResponseDataKey(), value);
		return JSON.toJSONString(responseMap);
	}

	/**
	 * 接口回调方法
	 * @param code QmCode
	 * @param data 传递数据
	 * @return
	 */
	public String sendJSON(QmCode code,Object data) {
		QmResponse qmResponse = new QmResponse();
		qmResponse.setCode(code.getCode());
		qmResponse.setMsg(QmCode.getMsg(code));
		qmResponse.setData(data);
		qmResponse.setResponseTime(new Date());
		//SerializerFeature.WriteMapNullValue设置后,返回Bean时字段为空时默认返回null
		String value = JSON.toJSONString(qmResponse,SerializerFeature.WriteMapNullValue);
		try {
			if(qmConstant.getDes3Constant().isStart()) {
				value = Des3Util.encode(value);
			}
		} catch (Exception e) {
			e.printStackTrace();
			LOG.debug("加密失败");
		}
		Map<String,Object> responseMap = new HashMap<String,Object>();
		responseMap.put(qmConstant.getSendConstant().getResponseDataKey(), value);
		return JSON.toJSONString(responseMap);
	}
	
	/**
	 * 接口回调方法
	 * @param code QmCode
	 * @param msg 自定义消息
	 * @param data 传递数据
	 * @return
	 */
	public String sendJSON(QmCode code,String msg,Object data) {
		QmResponse qmResponse = new QmResponse();
		qmResponse.setCode(code.getCode());
		qmResponse.setMsg(msg);
		qmResponse.setData(data);
		qmResponse.setResponseTime(new Date());
		//SerializerFeature.WriteMapNullValue设置后,返回Bean时字段为空时默认返回null
		String value = JSON.toJSONString(qmResponse,SerializerFeature.WriteMapNullValue);
		try {
			if(qmConstant.getDes3Constant().isStart()) {
				value = Des3Util.encode(value);
			}
		} catch (Exception e) {
			e.printStackTrace();
			LOG.debug("加密失败");
		}
		Map<String,Object> responseMap = new HashMap<String,Object>();
		responseMap.put(qmConstant.getSendConstant().getResponseDataKey(), value);
		return JSON.toJSONString(responseMap);
	}
	
}
```



## 封装日志信息

> 使用logback作为框架的日志工具。

### 日志模板

> 注意：该名字必须为`logback-spring.xml`且放置在`resources`目录下

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<!-- 包名,项目名,版本 -->
	<groupId>com.qm</groupId>
	<artifactId>ZYtransCompany</artifactId>
	<version>0.1.3</version>
	<packaging>jar</packaging>
	<!-- 项目名 -->
	<name>ZYtransCompany</name>
	<description>Spring-Boot</description>
	<!-- springBoot父类依赖 -->
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>2.1.0.RELEASE</version>
		<relativePath />
	</parent>
	<!-- 环境配置 -->
	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
		<!-- JDK版本 -->
		<java.version>1.8</java.version>
	</properties>

	<dependencies>
		<!-- SpringBoot-Web依赖相关 -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
		<!-- SpringBoot-Web依赖相关 -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-tomcat</artifactId>
			<scope>provided</scope>
		</dependency>
		<!-- SpringBoot-热部署 -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-devtools</artifactId>
			<optional>true</optional>
			<scope>true</scope>
		</dependency>
        <!-- AOP -->
		<dependency>
		    <groupId>org.springframework.boot</groupId>
		    <artifactId>spring-boot-starter-aop</artifactId>
		</dependency>
		<!-- Ehcache缓存 -->
        <dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-cache</artifactId>
		</dependency>
		<dependency>
            <groupId>net.sf.ehcache</groupId>
            <artifactId>ehcache</artifactId>
        </dependency>

		<!-- springboot-redis依赖 -->
	    <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-redis</artifactId>
        </dependency>
		<!-- SpringBoot-MyBatis依赖 -->
		<dependency>
			<groupId>org.mybatis.spring.boot</groupId>
			<artifactId>mybatis-spring-boot-starter</artifactId>
			<version>1.3.2</version>
		</dependency>
		<!-- SpringBoot-PageHelper -->
		<dependency>
		    <groupId>com.github.pagehelper</groupId>
		    <artifactId>pagehelper-spring-boot-starter</artifactId>
		    <version>1.2.10</version>
		</dependency>
		<!-- SpringBoot-MySQL-JDBC/druid连接池 依赖 -->
		<dependency>
			<groupId>mysql</groupId>
			<artifactId>mysql-connector-java</artifactId>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-jdbc</artifactId>
		</dependency>
		<!-- Druid -->
		<dependency>
			<groupId>com.alibaba</groupId>
			<artifactId>druid</artifactId>
			<version>1.0.26</version>
		</dependency>
		<!-- @ConfigurationProperties的支持 -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-configuration-processor</artifactId>
			<optional>true</optional>
		</dependency>
		<!-- JPA注解依赖 -->
		<dependency>
			<groupId>org.hibernate.javax.persistence</groupId>
			<artifactId>hibernate-jpa-2.0-api</artifactId>
			<version>1.0.1.Final</version>
		</dependency>
		<!-- 阿里fastJSON -->
		<dependency>
			<groupId>com.alibaba</groupId>
			<artifactId>fastjson</artifactId>
			<version>1.2.47</version>
		</dependency>
		<dependency>
			<groupId>org.apache.commons</groupId>
			<artifactId>commons-lang3</artifactId>
		</dependency>
		<!-- HTTPclient依赖 -->
		<dependency>
			<groupId>org.apache.httpcomponents</groupId>
			<artifactId>httpclient</artifactId>
		</dependency>
		<!-- JWT TOKEN 验证 -->
		<dependency>
            <groupId>com.auth0</groupId>
            <artifactId>java-jwt</artifactId>
            <version>3.3.0</version>
        </dependency>
        <!-- 谷歌工具支持 -->
		<dependency>
		    <groupId>com.google.code.google-collections</groupId>
		    <artifactId>google-collect</artifactId>
		    <version>snapshot-20080530</version>
		</dependency>
		<!-- https://mvnrepository.com/artifact/commons-io/commons-io -->
		<dependency>
		    <groupId>commons-io</groupId>
		    <artifactId>commons-io</artifactId>
		    <version>2.6</version>
		</dependency>
	</dependencies>



	<build>
		<plugins>
			<!-- 这是spring boot devtool plugin -->
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
				<configuration>
					<!--fork : 如果没有该项配置，该devTools不会起作用，即应用不会restart -->
					<fork>true</fork>
				</configuration>
			</plugin>
		</plugins>
	</build>

</project>
```

### 封装基本接口进出信息

> 接口参数打印
>
> 接口定位
>
> 接口出口参数
>
> 接口响应时间

```java
/**
 * Copyright © 2018浅梦工作室. All rights reserved.
 * @author: 浅梦
 * @date: 2018年11月24日 上午1:34:28
 * @Description: 接口日志，返回请求时间，参数，返回值等信息。
 */
@Aspect // 等同于<aop:aspect ref="loggerWhole">
public @Component class LoggerWholeAOP {

	private static final Logger LOG = LoggerFactory.getLogger(LoggerWholeAOP.class);
	
	/**
	 * 记录请求时间
	 */
	private Long starTime;
	
	/**
	 * 切入点范围 execution(* com.qm..*.controller..*.*(..))
	 */
	@Pointcut("execution(* com.qm..*.controller..*.*(..))")
	public void qmPointcut() {
	}

	/**
	 * 环绕增强(最强版)
	 * @param pjp
	 * @return
	 * @throws Throwable
	 */
	@Around("qmPointcut()")
	public Object around(ProceedingJoinPoint pjp) throws Throwable {
		System.out.println("※※※※※※※※※※※※※※※※※※");
		return pjp.proceed();
	}
	
	/**
	 * 前置增强
	 * @param jp
	 */
	@Before("qmPointcut()")
	public void before(JoinPoint jp) {
		starTime = System.currentTimeMillis();
		StringBuffer logStr = new StringBuffer();
		// getTarget得到被代理的目标对象(要切入的目标对象)
		logStr.append("\n※※※※※※※※※※※※※※※※※※\n");
		logStr.append("请求定位:" + jp.getTarget().getClass().getName() + "\n");
		// getSignature得到被代理的目标对象的方法名(返回被切入的目标方法名)
		logStr.append("请求方法:【" + jp.getSignature().getName() + "】\n");
		// Arrays.toString(jp.getArgs())获得目标方法的参数列表
		logStr.append("参数列表:【" + Arrays.toString(jp.getArgs()) + "】\n");
		logStr.append("※※※※※※※※※※※※※※※※※※\n");
		LOG.info(logStr.toString());
	}

	/**
	 * 后置增强
	 * @param jp
	 * @param result 方法返回的结果
	 */
	@AfterReturning(pointcut = "qmPointcut()", returning = "result")
	public void afterReturning(JoinPoint jp, Object result) {
		LOG.debug("\n※※※※※※※※※返回结果:【" + result + "】※※※※※※※※※\n");
		Long endTime = System.currentTimeMillis();
		Long time = endTime - starTime;
		LOG.info("\n※※※※※※※※※请求响应耗时：" + time + "/ms※※※※※※※※※");
	}	
}
```



## 异常捕获

> 自定义异常捕获，封装json原路返回。
>
> 该类异常捕获还不完善，如想精准捕获请参照进行异常捕获编写。

```java
package com.qm.frame.basic.exception;
/**
 * Copyright © 2018浅梦工作室. All rights reserved.
 * @author: 浅梦
 * @date: 2018年11月24日 上午1:30:20
 * @Description: 异常处理类、将程序中可能出现的错误进行捕获，然后返回JSON格式的错误信息
 */
@ControllerAdvice
@RestController
@RequestMapping( value = "/error")
public class QmExceptionHandler extends QmController{
 
    @ExceptionHandler(HttpRequestMethodNotSupportedException.class)
    public String httpRequestMethodNotSupportedException(HttpServletResponse response,
    		Exception e) {
    	response.setStatus(200);
    	 return super.sendJSON(QmCode._405);
    }
    
    @ExceptionHandler(IllegalArgumentException.class)
    public String IllegalArgumentException(HttpServletResponse response,
    		Exception e) {
    	response.setStatus(200);
    	 return super.sendJSON(QmCode._100);
    }
    
    @ExceptionHandler(InstantiationException.class)
    public String InstantiationException(HttpServletResponse response,
    		Exception e) {
    	response.setStatus(200);
    	 return super.sendJSON(QmCode._100);
    }
    @ExceptionHandler(HttpMediaTypeNotSupportedException.class)
    public String httpMediaTypeNotSupportedException(HttpServletResponse response,
    		Exception e) {
        response.setStatus(200);
        return super.sendJSON(QmCode._415);
    }

    @ExceptionHandler(NoHandlerFoundException.class)
    @ResponseStatus(value=HttpStatus.NOT_FOUND)
    public String notFoundPage404(HttpServletResponse response,
    		Exception e) {
        response.setStatus(200);
        return super.sendJSON(QmCode._404);
    }
    
    @ExceptionHandler(Exception.class)
    public String defaultException(HttpServletResponse response,Exception e) {
    	e.printStackTrace();
        response.setStatus(200);
        return super.sendJSON(QmCode._500);
    }

}
```