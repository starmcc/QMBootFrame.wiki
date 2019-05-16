# 开始使用

## **Step.1**

> 创建配置类`SecurityConfig`

```Java
/**
 * Copyright © 2018浅梦工作室}. All rights reserved.
 *
 * @author 浅梦
 * @date 2018/12/23 3:40
 * @Description 实现配置QmSecurity示例
 */
@Configuration
public class SecurityConfig implements WebMvcConfigurer {

    @Autowired
    private MyRealm myRealm;

    @Bean
    public MyRealm settingRealm() {
        return new MyRealm();
    }

    // 初始化QmSecurity安全框架
    // 重写WebMvcConfigurer的addInterceptors方法
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        // setTokenSecret 设置token加密秘钥
        QmSecurityContent.tokenSecret = "key2018s2312tarmcc";
        // 设置加密次数
        QmSecurityContent.encryptNumber = 1;
        // 设置自定义的realm
        // (这里需要注意的是,自定义的realm如果需要spring注入内容的话最好在上方用Bean注入后，在Spring中拿出来放进去)
        QmSecurityContent.realm = myRealm;
        // 设置redis缓存 注意如果不设置，则默认使用mapcache进行缓存。建议设置为redis缓存。
        QmSecurityContent.qmSecurityCache = new SecurityRedisCache();
        // 把框架添加到拦截器队列中,设置接管所有访问路径。
        QmSecurityInterceptor qmSecurityInterceptor = new QmSecurityInterceptor();
        // 添加拦截器
        InterceptorRegistration interceptor = registry.addInterceptor(qmSecurityInterceptor);
        // 添加拦截路径
        interceptor.addPathPatterns("/**");
        // 设置拦截器的优先级
        interceptor.order(2);
        // 添加静态路径排除
        interceptor.excludePathPatterns("/views/**");
    }

}

```

## **Step.2**

> 创建自定义的`MyRealm`并实现`QmSecurityRealm`接口

```java
/**
 * Copyright © 2018浅梦工作室}. All rights reserved.
 *
 * @author 浅梦
 * @date 2018/12/23 2:20
 * @Description 自定义realm
 */
public class MyRealm implements QmSecurityRealm {

    @Override
    public List<String> authorizationMatchingURI(QmUserInfo qmUserInfo) {
        // 相关业务处理，并获取该用户的授权URI
        List<String> list = new ArrayList<>();
        list.add("/**");
        return list;
    }

    @Override
    public QmUserInfo authorizationUserInfo(QmUserInfo qmUserInfo, HttpServletRequest request, HttpServletResponse response) {
        // 对该用户进行认证处理，如果返回空，则表示拦截该用户。
        return qmUserInfo;
    }

    @Override
    public void noPassCallBack(int type, HttpServletRequest request, HttpServletResponse response) throws Exception {
        response.getWriter().print("安全检测不通过!");
    }
}

```

## **Step.3**

> 为`QmSecurity`框架配置自定义缓存容器。(这里使用`Redis`作为缓存容器)
>
> 下面示例调用`QmFrame`框架封装好的`Redis`工具类。

```java
/**
 * Copyright © 2019浅梦工作室. All rights reserved.
 *
 * @author 浅梦
 * @date 2019/5/7 9:50
 * @Description QmSecurity安全框架缓存接口实现
 */
public class SecurityRedisCache implements QmSecurityCache {

    @Override
    public void put(String k, Object v) {
        QmRedisClient.set(k, v);
    }

    @Override
    public void put(String k, Object v, long exp) {
        QmRedisClient.set(k, v, exp);
    }

    @Override
    public Object get(String k) {
        return QmRedisClient.get(k);
    }

    @Override
    public boolean remove(String key) {
        return QmRedisClient.del(key);
    }
}

```

## **Step.4**

> 使用`@QmPass`注解标注登录接口

```java
/**
 * 登录示例
 *
 * @param username
 * @param password
 * @return
 */
@QmPass // 增加该注解表示该方法不校验登录和权限。
@PostMapping("/login")
public String login(@QmBody String username, @QmBody String password) {
    User user = userService.login(username, password);
    if (user == null) {
        // 登录失败
        return super.sendJSON(QmCode._2, "登录失败！", null);
    }
    // 利用QmSecurityManager获取qmbject实例。
    Qmbject qmbject = QmSecurityManager.getQmbject();
    // 创建token签名信息QmUserInfo，并配置该对象的信息
    QmUserInfo qmUserInfo = new QmUserInfo();
    // identify为必须字段，用户唯一识别
    qmUserInfo.setIdentify(user.getUserName());
    // 设置用户缓存对象
    qmUserInfo.setUser(user);
    // 设置多久会失效 (秒) 1小时活跃登录失效
    qmUserInfo.setLoginExpireTime(60 * 60);
    // 设置token失效时间 (秒) 10分钟token失效
    qmUserInfo.setTokenExpireTime(60 * 10);
    // 调用login方法，并设置他的过期时间，生成token
    String token = null;
    try {
        token = qmbject.login(qmUserInfo);
    } catch (QmSecurityQmUserInfoException e) {
        // qmUserInfo参数异常
        e.printStackTrace();
        return super.sendJSON(QmCode._3, "qmUserInfo参数异常!", null);
    } catch (QmSecurityCacheException e) {
        // 缓存异常!
        e.printStackTrace();
        return super.sendJSON(QmCode._4, "缓存异常!", null);
    } catch (QmSecurityCreateTokenException e) {
        // 签发token时发生了异常
        e.printStackTrace();
        return super.sendJSON(QmCode._3, "签名时发生了异常!", null);
    }
    // 将token返回给前端
    return super.sendJSON(QmCode._1, token);
}
```

## **Step.5**

> 访问其他接口时，如果请求`header`中没有`token`，`token`校验失败，授权失败，都会直接被拦截，同时回调`MyRealm`的`noPassCallBack`。
