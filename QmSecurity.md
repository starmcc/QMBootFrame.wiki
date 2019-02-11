#  QmSecurity安全框架（V0.7.0）

> 正在修正文档ing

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
    public MyRealm settingMyRealm(){
        // 将自己实现的Realm注入Spring容器中。
        return new MyRealm();
    }

    @Bean
    public QmSercurityContent setQmSecurityBasic(MyRealm myRealm) {
        // 创建一个QmSecurityContent初始配置
        QmSecurityContent qmSecurityContent = new QmSecurityContent();
        // 设置使用哪种校验机制 session or token 默认为 token
        qmSecurityContent.setSessionOrToken("session");
        // setTokenSecret 设置token加密秘钥
        qmSecurityContent.setTokenSecret("key2018s2312tarmcc");
        // setQmSecurityRealm 设置自定义的Realm
        qmSecurityContent.setQmSecurityRealm(myRealm);
        // 设置加密次数
        qmSecurityContent.setEncryptNumber(1);

        // ========下列为选择性设置==========
        // 设置是否使用重定向返回
        qmSecurityContent.setUseRedirect(true);
        // 如果设置了重定向返回则需设置重定向路径
        QmErrorRedirectUrl qmErrorRedirectUrl = new QmErrorRedirectUrl();
        // 当登录超时重定向的路径
        qmErrorRedirectUrl.setNotLoginRedirectUrl("/mvc/index");
        // 当访问权限不足时重定向返回的路径
        qmErrorRedirectUrl.setPermissionDeniedRedirectUrl("/mvc/index");
        // 把对象设置到配置中
        qmSecurityContent.setQmErrorRedirectUrl(qmErrorRedirectUrl);
        // ========End======================
        // 返回该对象交由Spring容器
        return qmSecurityContent;
    }
}
```

### **Step.2**

> 创建自定义的`MyRealm`并实现`QmSecurityRealm`接口

```java
public class MyRealm implements QmSecurityRealm {

    @Autowired
    private RoleService roleService;


    @Override
    public List<String> authorizationPermissions(int roleId) {
        // 获取该角色的权限集合
        List<Permissions> permissionsList = roleService.getPermissions(roleId);
        // 把权限拆箱出来，返回给框架
        List<String> matchUrls = new ArrayList<>();
        for (Permissions permission : permissionsList) {
            matchUrls.add(permission.getMatchUrl());
        }
        return matchUrls;
    }
}
```

### **Step.3**

> 使用`@QmPass`注解标注登录接口

```java
@QmPass
@GetMapping("/login")
public String login() {
    User user = userService.login("admin","123");
    if (user == null) {
        // 登录失败
        return super.sendJSON(QmCode._2);
    }
    // 利用QmSecurityManager获取qmbject实例。
    Qmbject qmbject = QmSecurityManager.getQmbject();
    // 创建token签名信息QmTokenInfo，并配置该对象的信息
    QmTokenInfo qmTokenInfo = new QmTokenInfo();
    // userName为必须字段，用户唯一识别
    qmTokenInfo.setUserName(user.getUserCode());
    // 角色id为必须字段，用户角色唯一id
    qmTokenInfo.setRoleId(user.getRoleId());
    // 设置其他信息，这里直接把整个user转json储存起来，实际开发中请勿这样操作。
    Map<String,String> infoMap = new HashMap<>();
    infoMap.put("userJson", JSON.toJSONString(user));
    qmTokenInfo.setInfoMap(infoMap);
    // 调用login方法，并设置他的过期时间，生成token
    String token = qmbject.login(qmTokenInfo, 60 * 60);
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
/**
 * 如果只需要登录，不需要授权，
 * 则可以在此设置QmPass的属性needLogin = true
 * @return
 */
@QmPass(needLogin = true)
@GetMapping("/hello")
public String hello() {
    return super.sendJSON(QmCode._1, "helloWorld");
}
```


> 上述标识该方法只会执行登录认证，而忽略授权认证。

## 签名对象QmTokenInfo

### 描述

> 该对象用于签发登录token、保存登录用户预留信息。

### 属性

- userName
    > 用户唯一识别，框架以此作为主要依仗进行整体校验基础。

- roleId
    > 角色id，主要用于校验权限，在`myRealm`中回调便于进行一些权限授权处理。

- infoMap
    > 用户信息，可用于储存用户相关信息，便于其他方法方便取出。(注意：勿将用户密码等重要信息储存在内)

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