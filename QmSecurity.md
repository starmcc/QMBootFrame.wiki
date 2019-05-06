*   [QmSecurity安全框架(V0.7.1)](#qmsecurity安全框架v071)
    *   [描述](#描述)
        *   [Token校验机制](#token校验机制)
        *   [Session校验机制](#session校验机制)
        *   [内部协调](#内部协调)
    *   [@QmPass注解](#qmpass注解)
        *   [描述](#描述-1)
        *   [使用方法](#使用方法)
        *   [示例](#示例)
    *   [QmTokenInfo(Token机制)](#qmtokeninfotoken机制)
        *   [描述](#描述-2)
        *   [属性](#属性)
    *   [QmSessionInfo(Session机制)](#qmsessioninfosession机制)
        *   [描述](#描述-3)
        *   [属性](#属性-1)
    *   [QmPermissions(权限对象)](#qmpermissions权限对象)
        *   [描述](#描述-4)
        *   [属性](#属性-2)
    *   [主体对象Qmbject](#主体对象qmbject)
        *   [登录](#登录)
        *   [登录(Session机制)](#登录session机制)
        *   [更新/获取用户角色信息](#更新获取用户角色信息)
        *   [获取缓存中所有角色信息](#获取缓存中所有角色信息)
        *   [获取当前登录用户信息](#获取当前登录用户信息)
        *   [获取当前登录用户信息(Session机制)](#获取当前登录用户信息session机制)
        *   [设置当前登录用户信息(Session机制)](#设置当前登录用户信息session机制)


#  QmSecurity安全框架(V0.9.3)

> 现在的安全框架与QmBootFrame毫无干系，在以后的版本中可能会进行分离。这是一个独立的安全框架！

## 描述

> QmSecurity是利用拦截器进行一系列安全校验的权限框架，它兼容两种模式的校验机制。

### Token校验机制

利用JWT+AES进行token生成，建立自身拦截器并对请求进行登录认证和授权认证。如果不通过，则自动踢出请求并返回对应的JSON信息，从而达到无状态机制。

### Session校验机制

利用servlet容器提供的session制度进行用户信息储存和校验，在web项目开发，内置jsp等模板语言进行页面开发时使用的一种服务器有状态机制。

### 内部协调

框架内部提供接口，由调用者实现授权过程，不接管登录认证操作，只辅助生成密度较高的token字符串，专注于校验机制，所见即所得，这是一个轻量级的URL权限框架。

## @QmPass注解

### 描述

> 该注解适用于不需要登录，或需要登录但不需要授权的接口方法。

### 使用方法

> 在方法上标注了该注解后，则该方法不会经过登录认证和授权认证。

> 除此之外，注解中有一个属性`needLogin`。

> 该属性默认为`false`，表明不需要登录认证，忽略授权认证。

> 如果该属性设置为`true`，则表明需要登录认证，忽略授权认证。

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


## QmTokenInfo(Token机制)

### 描述

> 该对象相当于用户主体，使用token校验机制时用于签发登录token、保存登录用户预留信息。

### 属性

- [String]userName

    > 用户唯一识别，框架以此作为主要依仗进行整体校验基础。

- [Integer] roleId

    > 角色id，主要用于校验权限，在`myRealm`中回调便于进行一些权限授权处理。

- [Map<String,String>] infoMap

    > 用户信息，可用于储存用户相关信息，便于其他方法方便取出。(注意：勿将用户密码等重要信息储存在内)


## QmSessionInfo(Session机制)

### 描述

> 该对象相当于用户主体，使用`session`校验机制时使用，用于记录用户信息。

### 属性

- [Object] user

  > 用户主体信息对象存放变量，框架以此作为用户主体对象。

- [Integer] roleId

  > 角色id，主要用于校验权限，在`myRealm`中回调便于进行一些权限授权处理。

## QmPermissions(权限对象)

### 描述

> 该对象用于记录用户角色权限的摘要信息。

### 属性

- roleId(int)
  - 用户的角色`id`
- matchUrls(List)
  - 用户可以访问的`URL`模糊匹配路径(通俗为权限`List`)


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
  - `token` 有效时长(秒作单位)

> 返回值

- `String `
  - 返回一个`token`字符串，该字符串经过`AES` + `JWT` 双签加密。

> 说明

该接口提供给登录方法调用，在生成`token`前请校验用户名和密码正确后，在进行调用，生成的`token`经过双签加密，提高安全性。

### 登录(Session机制)

> 接口

```java
void loginForSession(QmSessionInfo qmSessionInfo, final int expireTime);
```

> 参数

- `QmSessionInfo`
  - 该对象用于`session`用户主体对象。
- `expireTime`
  - `session`有效时长(秒作单位)

> 说明

该接口提供给登录方法调用，有别于`login`接口方法，该接口主要运用于使用`session校验机制`时进行登录，同样需要先校验用户账号密码正确后进行调用，无返回值。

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

当头部带有`token`的字符串被校验成功并授权进入接口后，可以调用此接口获取当前用户的具体信息，这些信息都是在登录时保存的签名信息。

### 获取当前登录用户信息(Session机制)

> 接口

```java
QmSessionInfo getSessionInfo();
```

> 返回值

- `QmSessionInfo`
  - 用户session主体对象

> 说明

当用户进行过登录，并且内部使用`session`校验机制且授权成功进入接口后可调用此接口获取当前用户的主体对象。

### 设置当前登录用户信息(Session机制)

> 接口

```java
void setSessionInfo(QmSessionInfo qmSessionInfo);
```

> 说明

可更新用户的主体信息，当用户资料修改或者某些信息修改时可调用此接口修改用户主体信息，同时会更新到`session`容器中。