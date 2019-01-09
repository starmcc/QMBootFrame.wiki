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
@QmTable(name="qm_user")
public class User {
	@QmId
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



## Qm数据层注解

> 目前支持的注解

### @QmTable

属性：name

说明：该属性标注实体类对应的表名，使用`QmBase`的`auto`方法必须提供该注解。标注在实体类的class上即可。

### @QmId

属性：name、uuid

说明：使用`QmBase`的`autoUpdate`、`autoDelete`方法必须提供该注解，而这些方法是通过id进行对数据表的操作。标注在实体类中对应的属性上即可，请根据实际数据表中的主键字段进行标注。

### @QmParams

属性：name、except

说明：使用`QmBase`时，如果在实体类中需要排除某些字段识别，则给`except`设置为`true`即可。


## Druid阿里连接池

> 框架中集成Druid连接池，该连接池是目前最好的连接池。

### 访问数据分析后台

> 访问`localhost/druid`即可访问。
>
> 账号密码等相关参数则在全局`application.yml`中可以设置。