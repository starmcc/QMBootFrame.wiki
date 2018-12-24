#  QmSecurity安全框架（V0.3.0）

## 描述

​	QmSecurity是利用JWT+AES进行token生成，建立自身拦截器并对请求进行登录认证和授权认证，如果不通过，则自动踢出请求并返回对应的JSON信息。

​	而框架内部提供接口，由调用者实现授权过程，不接管登录认证操作，只辅助生成密度较高的token字符串，专注于校验机制，所见即所得，这是一个轻量级的URL权限框架。

## 如何使用？

### **Step.1**

> 创建配置类`SecurityConfig`

```Java
@Configuration
public class SecurityConfig {
    @Bean
    public QmSercurityContent setQmSecurityBasic() {
        // 创建一个QmSecurityContent初始配置
        QmSercurityContent qmSercurityContent = new QmSercurityContent();
        // setTokenSecret 设置token加密秘钥
        qmSercurityContent.setTokenSecret("key2018starmcc");
        // setQmSecurityRealm 设置自定义的Realm
        qmSercurityContent.setQmSecurityRealm(new MyRealm());
        // 设置加密次数
        qmSercurityContent.setEncryptNumber(1);
        // 返回该对象交由Spring容器
        return qmSercurityContent;
    }
}
```

### **Step.2**

> 创建自定义的`MyRealm`并实现`QmSecurityRealm`接口

```java
public class MyRealm implements QmSecurityRealm {
    @Override
    public List<String> authorizationPermissions(int roleId) {
        // 创建一个该角色的权限的集合
        List<String> permission = new ArrayList<>();
        // 添加该角色允许访问的URL匹配权限
        permission.add("/**");
        return permission;
    }
}
```

### **Step.3**

> 使用`@QmPass`注解标注登录接口

```java
@GetMapping("/login")
@ResponseBody
// 标注了`@QmPass`注解是忽略登录和授权
public @QmPass String login() {
    // 利用QmSecurityUtils获取qmbject实例。
    Qmbject qmbject = QmSecurityUtils.getQmbject();
    // 创建token签名信息QmTokenInfo，并配置该对象的信息
    QmTokenInfo qmTokenInfo = new QmTokenInfo();
    // userName为必须字段，用户唯一识别
    qmTokenInfo.setUserName("username");
    // 角色id为必须字段，用户角色唯一id
    qmTokenInfo.setRoleId(1);
    // 调用login方法，并设置他的过期时间，生成token
    String token = qmbject.login(qmTokenInfo, 100);
    // 将token返回给前端
    return super.sendJSON(QmCode._1, token);
}
```

### **Step.4**

> 访问其他接口时，如果请求header中没有token，token校验失败，授权失败，都会直接被拦截，同时返回相应的JSON信息。



## @QmPass注解

### 描述

> 该注解适用于不需要登录，或需要登录但不需要授权的接口方法。

### 使用方法

> 在方法上标注了该注解后，则该方法不会经过登录认证和授权认证。
>
> 除此之外，注解中有一个属性`needLogin`。
>
> 该属性默认为false，表明不需要登录认证。
>
> 如果该属性设置为true，则表明需要登录认证，但忽略授权认证。

### 示例

```Java
@GetMapping("/hello")
    public @QmPass(needLogin = true) String hello() {
    return super.sendJSON(QmCode._1, "hello");
}
```

> 上述标识该方法只会执行登录认证，而忽略授权认证。

## 签名对象QmTokenInfo

### 描述

> 该对象用于签发登录token、保存登录用户预留信息。

### 属性

- userName

## 权限对象QmPermissions

### 描述

> 该对象用于记录用户角色权限的摘要信息。

### 属性

- roleId（int）
  - 用户的角色id
- matchUrls（List）
  - 用户可以访问的URL模糊匹配路径（通俗为权限list）




## 主体对象Qmbject

> 主体对象相当于一个当前用户，该对象提供了对用户的一些行为操作的接口。

### 登录

> 接口

```java
String login(QmTokenInfo qmTokenInfo,long expireTime);
```

> 参数

- `QmTokenInfo `
  - 该对象用于`token`签名对象。
- `expireTime`
  - `token` 有效时长（秒作单位）

> 返回值

- `String `
  - 返回一个`token`字符串，该字符串经过`AES` + `JWT` 双签加密。

> 说明

该接口提供给登录方法调用，在生成token前请校验用户名和密码正确后，在进行调用，生成的token经过双签加密，提高安全性。

### 更新/获取用户角色信息

> 接口

```java
QmPermissions extractQmPermissions(int roleId,boolean isNew);
```

> 参数

- `roleId`
  - 用户角色id
- `isNew`
  - 是否一定获取最新信息。
  - `false`：
    - 缓存中如果不存在的情况下，通过自定义的`realm`的`authorizationPermissions`方法获取最新信息。
    - 如果存在则直接获取该对象。
  - `true`：
    - 则无论如何都从自定义的`realm`的`authorizationPermissions`方法获取最新信息，并更新到缓存中。

> 返回值

- `QmPermissions`
  - 角色权限对象

> 说明

该接口提供给调用者当在需要更新角色权限信息时，可以直接调用此接口进行更新，默认调用自定义`realm`中的`authorizationPermissions`来进行获取，这是建立在`isNew`为`true`的前提下。

如果`isNew`为false，则默认从缓存中获取相应的角色信息，如果缓存中没有，才会去调用自定义`realm`中的`authorizationPermissions`来进行获取。



### 获取缓存中所有角色信息

> 接口

```java
List<QmPermissions> getAllQmPermissions();
```

> 返回值

- `List`
  - `QmPermissions`
    - 角色权限对象。

> 说明

提供给调用者获取系统中已存在的缓存角色权限信息。

### 获取当前登录用户信息

> 接口

```java
QmTokenInfo getTokenInfo();
```

> 返回值

- `QmTokenInfo`
  - 用户token签名对象

> 说明

当头部带有token的字符串被校验成功并授权进入接口后，可以调用此接口获取当前用户的具体信息，这些信息都是在登录时保存的签名信息。



> 2018年12月24日16:36:42 更新




# Qm权限安全框架(V0.2.0)

> 仅支持V0.2.0以上的版本。
>
> 旧版本将不适用该说明，请更替新版本的安全框架

## QmSecurity如何使用？

### Step.1

> 继承QmSecurityManager抽象类，并实现对应该抽象类的两个方法。
>
> 详细可见下文所述的【**追加验证**】

```Java
@Component
public class SecurityOnline implements QmSecurityManager{

	@Override
	public boolean verifyInfo(QmSecInfo qmSecInfo) {
		//该方法在Security中校验Token时会调用一次,返回true则表示通过这个方法
		return true;
	}

	@Override
	public QmSecRole getQmSecRole() {
		// 系统启动缓存时调用该方法
		return null;
	}

}

```

### Step.2

> 在需要使用的Controller中利用Spring注入QmSecurity

```Java
@Autowired
private QmSecurity qmSecurity;
```

> 调用QmSecurityManager提供的login方法进行登录

```Java
    /**
     * 登录方法
     * 利用权限框架登录
     * @param userName
     * @param password
     * @return
     */
    @PostMapping("/login")
    public String login(@QmBody String userName,
                        @QmBody String password){
        // 数据库登录操作
        User user = userService.login(userName,password);
        if (user == null) {
            return super.sendJSON(QmCode._104);
        }
        // 创建一个QmSecInfo用户对象
        QmSecInfo qmSecInfo = new QmSecInfo();
        // 用户登录成功的主要检索id
        qmSecInfo.setLoginCode(String.valueOf(user.getId()));
        // 用户登录成功后设置角色id，往后会通过角色id查找对应的权限。
        qmSecInfo.setRoleId(user.getRoleId());
        // 默认角色id为1的，是超级管理员角色
        if (user.getRoleId() == 1) {
            // 设置该用户为超级管理员 则该用户所有权限通过。
            qmSecInfo.setSuperUser(true);
        }else {
            // 需要权限校验用户则设为false
            qmSecInfo.setSuperUser(false);
        }
        // 如果需要在token中封装其他用户信息，则可以创建infoMap,将信息存放进去
        // 之后可以通过QmSecInfo对象获取到这个infoMap
        Map<String, String> infoMap = new HashMap<String, String>();
        infoMap.put("userName",user.getUserName());
        qmSecInfo.setInfoMap(infoMap);
        // 最后一步将设置好的QmSecInfo用户对象传递给qmSecurity的login方法。
        // 后面2个参数为时间类型和具体时间数。为token设置失效时间。
        qmSecInfo = qmSecurity.login(qmSecInfo,5,1);
        if (qmSecInfo == null) {
            // 如果token生成失败，则会返回null，或参数提供不足，或签名错误。
            return super.sendJSON(QmCode._500);
        }
        // 成功后可以直接返回token到前端。
        return super.sendJSON(QmCode._1,qmSecInfo.getToken());
    }
```

### Step.3

> 当用户登录成功时，我们可以在需要验证登录的接口上加上注解
>
> **@QmSecurityApi**



## 权限注解

### @QmSecurityApi

> 该注解标注在`Controller`的接口方法上方。
>
> 可限制该接口的访问用户，鉴定权限。
>
> 如果该用户请求时，验证`token`失败或该用户没有指定的权限，则直接拦截。

**属性名**

**String** key

> 指定的权限名，默认为空。如果为空则允许所有登录对象进行访问。

**示例：**

```java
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



## 实体作用对象

### QmSecInfo

> 描述一个用户的实体对象，在QmSecurity中看作用户对象。

```java
String loginCode; //用户识别(唯一校验)
String roleId;//角色id
boolean superUser; // 是否为超级管理员
Map<String,String> infoMap; //附加信息
String token; //生成Token
```



### QmSecRole

> 描述一个角色的实体对象，该对象包括角色id，角色名，角色所拥有的权限。

```java
int roleId; //角色id
Object roleInfo; // 附加角色信息对象
List<String> rolePowers; // 角色权限列表
```



## 追加验证

### QmSecurityManager

> 使用权限框架则必须创建一个类，并继承`QmSecurityManager`。

#### 校验Token追加实现

> 实现`QmSecurityManager`的`verifyInfo`方法。

该方法在验证`token`时，最后会调用一次，提供开发时的额外验证。

它有一个回调参数`QmSecInfo`。该对象包含`token`中的详细信息。

一般情况下，框架中的验证功能只是验证`token`是否正确和过期，你还可以加上缓存进行校验。

如果条件正确返回`true`，则内部自动通过验证过程，而如果返回`false`，则直接拦截。

#### 权限获取的实现

> 实现`QmSecurityManager`的`getQmSecRole`方法

**流程：**

当接口访问时监测到有`@QmSecurityApi`注解时，会进行鉴权操作，通过`token`中的`roleId`进行匹配，匹配成功后寻找该角色下的权限列表与注解中的`key`进行匹配，如果匹配成功则通过权限验证。

### 示例类

```java
/**
 * Copyright © 2018浅梦工作室. All rights reserved.
 * @author: 浅梦
 * @date: 2018年11月26日 上午1:31:48
 * @Description: 实现权限框架的QmSecurityManager
 * 使用权限框架必须继承该抽象类。
 * 该类提供的两个方法在权限框架鉴权过程会直接调用。
 */
@Component
public class SecurityOnline extends QmSecurityManager {

    @Autowired
    private RoleService roleService;

    @Override
    public boolean verifyInfo(QmSecInfo qmSecInfo) {
        return true;
    }

    @Override
    public QmSecRole getQmSecRole(int roleId) {
        // 此处因为是示例，所以很只关注结果，并不关注过程。
        // 实际开发中应将这复杂的查询过程运用SQL语句实现。可有效提高接口访问速度。
        QmSecRole qmSecRole = new QmSecRole();
        Role role = roleService.getRole(roleId);
        if (role == null) {
            return null;
        }
        qmSecRole.setRoleId(role.getRoleId());
        qmSecRole.setRoleInfo(role);
        List<String> powers = roleService.getPowers(roleId);
        if (powers == null) {
            powers = new ArrayList<>();
        }
        qmSecRole.setRolePowers(powers);
        return qmSecRole;
    }
}

```



## QmSecurity接口说明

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

### 获取角色信息

```
接口：extractQmSecRole
方法：QmSecRole extractQmSecRole(int id，boolean isNewInfo);
参数：
int id：角色id
boolean isNewInfo：查找时是否更新缓存信息
返回值：QmSecRole
说明：在缓存中获取对应的角色信息，如果缓存没有直接从抽象出的QmSecurityManager的getQmSecRole方法进行获取。注意：如果isNewInfo为true时，无论缓存中是否存在该角色信息，都会直接更新缓存信息。
```

```
接口：getQmSecRoles
方法：List<QmSecRole> extractAllQmSecRole();
返回值：List<QmSecRole>
说明：获取所有缓存中的角色信息集合
```

### 校验token是否合法

```
接口：verifyInfo
方法：boolean verifyInfo(QmSecInfo qmSecInfo);
返回值：boolean
说明：校验该用户对象是否合法,该方法既调用token校验也调用QmSecurityManager抽象的verifyInfo方法
```



