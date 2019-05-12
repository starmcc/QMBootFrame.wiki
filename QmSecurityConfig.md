# 配置类介绍

## 描述

框架主要使用拦截器作为核心，依赖拦截器接口，本文使用`spring`提供接口`WebMvcConfigurer`配置该框架。

## 配置对象

> **QmSecurityContent**  - 静态配置对象

> 该对象提供了相对的属性提供配置

|        参数        | 说明                                                         |
| :----------------: | :----------------------------------------------------------- |
|    tokenSecret     | 加密秘钥                                                     |
| headerTokenKeyName | 请求头中携带token的字段名                                    |
|   encryptNumber    | 加密次数                                                     |
|       realm        | realm实现类。注意,自定义的realm如果需要spring注入内容的话最好在上方用Bean注入后，在Spring中拿出来放进去 |
|  qmSecurityCache   | 设置redis缓存 注意如果不设置，则默认使用mapcache进行缓存。建议设置为redis缓存。 |



## 示例

```java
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
        // tokenSecret 设置token加密秘钥
        QmSecurityContent.tokenSecret = "key2018s2312tarmcc";
        // 设置请求头中携带token的字段名
        QmSecurityContent.headerTokenKeyName = "token";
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

