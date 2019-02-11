# QmSecurity安全框架-Session校验机制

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
        // setQmSecurityRealm 设置自定义的Realm
        qmSecurityContent.setQmSecurityRealm(myRealm);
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
    QmSessionInfo qmSessionInfo = new QmSessionInfo();
    qmSessionInfo.setUser("admin");
    qmSessionInfo.setRoleId(1);
    qmbject.loginForSession(qmSessionInfo,100);
    return super.sendJSON(QmCode._1);
}
```

### **Step.4**

> 访问其他接口时，如果session过期或从未进行登录则校验失败，授权失败，都会直接被拦截，同时返回相应的JSON信息。