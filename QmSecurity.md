
#  QmSecurity安全框架(V0.9.7)

## 描述

> `QmSecurity`是利用拦截器进行一系列安全校验的权限框架。
>
> 现在的安全框架与`QmBootFrame`毫无干系，这是一个独立的安全框架！

利用`AES`进行`token`多重加密生成，使用`md5`对`token`进行签名，建立自身拦截器并对请求进行登录认证和授权认证。如果不通过，则自动踢出请求并返回对应的`JSON`信息。

```
1、登录成功后将用户的唯一id作为k存储到缓存里面并把用户对象缓存到v中。
2、当该用户在次请求时，通过安全框架层层校验。
3、当该用户这次请求token对应用户信息还在缓存内，则会通过重新PUT的方式储存到缓存中，刷新失效时间。
4、当该用户这次请求的token值已经过期，但该token对应的缓存信息存在，则表示该用户一直在操作只是token失效了，程序会重新签发token，更新用户信息。
5、当该用户这次请求的token值已经过期，并在缓存中对应的用户信息失效，则直接拦截，判断为登录失效。
6、当用户请求接口时遇到第四种情况时，会给Response的Header中设置token字段，该token映射的v为新的有效token。
7、注：当前端检测到Response的Header中有token字段时需替换旧的token内容，该次签发[60]秒后旧token将失效。
```

### 内部协调

框架内部提供接口，由调用者实现授权过程，不接管登录认证操作，只辅助生成密度较高的`token`字符串，专注于校验机制，所见即所得，这是一个轻量级的`URL`权限框架。

## 用户对象

> **QmUserInfo**

### 描述

> 该对象相当于用户主体，使用`token`校验机制时用于签发登录`token`、保存登录用户预留信息。

### 属性

- [String]identify

    > 用户唯一识别，框架以此作为主要依仗进行整体校验基础。请保证必须唯一。

- [Object] user

    > 用户缓存对象，登录成功后可随时获取。

- [Date] signTime

    > 签名时间，token签发时间。内部用于记录登录时间使用。

- [long]loginExpireTime

    > 用户登录后多久会失效，默认0，单位(秒)  如果为0，则表示永不失效。

- [long]tokenExpireTime

    > token多久会失效，默认为20，单位(秒)。如果为0，则表示永不失效。

- [String]token

    > 签发成功后，token会储存到本对象中。


## 主体接口(Qmbject)

> 主体对象相当于一个当前用户，该对象提供了对用户的一些行为操作的方法。

### 登录

> 方法

```java
String login(QmUserInfo qmUserInfo);
```

> 参数

- `QmTokenInfo `
  - 该对象用于`token`签名对象。

> 返回值

- `String `
  - 返回一个`token`字符串，该字符串经过`AES`双签加密。

> 说明

该接口提供给登录方法调用，在生成`token`前请校验用户名和密码正确后，在进行调用，生成的`token`经过双签加密，提高安全性。

### 更新/获取用户权限信息

> 方法

```java
List<String> extractMatchingURI(boolean isNew);
```

> 参数

- `isNew`
  - 是否一定获取最新信息。

> 返回值

- `List<String>`
  - URI权限集合

> 说明

该接口提供给调用者当在需要更新当前用户URI权限集合时，可以直接调用此接口进行更新，默认调用自定义`realm`中的`authorizationMatchingURI`来进行获取，这是建立在`isNew`为`true`的前提下。

如果`isNew`为`false`，则默认从缓存中获取当前用户URI权限集合，如果缓存中没有，才会去调用自定义`realm`中的`authorizationMatchingURI`来进行获取。



### 获取当前登录用户对象

> 方法

```java
QmUserInfo getUserInfo();
```

> 返回值

- `QmUserInfo`

> 说明

当头部带有`token`的字符串被校验成功并授权进入接口后，可以调用此接口获取当前用户的具体信息，这些信息都是在登录时保存的签名信息。



### 更新当前登录用户对象

> 方法

```java
void setUserInfo(QmUserInfo qmUserInfo);
```

> 参数

- `qmUserInfo`

> 说明

调用此方法可动态设置当前登录对象，并实时放置到缓存中。



### 注销用户

> 方法

```java
boolean logout(String identify);
```

> 参数

- `identify`
  - 用户唯一识别`id`

> 说明

调用此方法可注销用户登录状态。对应缓存中的对象删除。