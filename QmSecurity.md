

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

