# QmSecurity安全框架-Token校验机制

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
    public QmSercurityContent setQmSecurityContent(MyRealm myRealm) {
        // 创建一个QmSecurityContent初始配置
        QmSecurityContent qmSecurityContent = new QmSecurityContent();
        // 设置使用哪种校验机制 session or token 默认为 token
        qmSecurityContent.setSessionOrToken("token");
        // setTokenSecret 设置token加密秘钥
        qmSecurityContent.setTokenSecret("key2018s2312tarmcc");
        // setQmSecurityRealm 设置自定义的Realm
        qmSecurityContent.setQmSecurityRealm(myRealm);
        // 设置加密次数
        qmSecurityContent.setEncryptNumber(1);
        // 需要排除的静态资源路径
        qmSecurityContent.setExcludePathPatterns("/views/**");
        // 是否开启Redis管理权限 默认false
        qmSecurityContent.setStartRedis(false);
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

> 访问其他接口时，如果请求`header`中没有`token`，`token`校验失败，授权失败，都会直接被拦截，同时返回相应的`JSON`信息。

