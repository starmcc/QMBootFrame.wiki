# QmSecurity安全框架-Token校验机制

## 如何使用？

### **Step.1**

> 创建配置类`SecurityConfig`

```Java
package com.qm.code.sercurity;

import com.qm.frame.qmsecurity.basic.QmSecurityInterceptor;
import com.qm.frame.qmsecurity.config.QmSecurityContent;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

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
        // 设置使用哪种校验机制 session or token
        QmSecurityContent.sessionOrToken = "token";
        // setTokenSecret 设置token加密秘钥
        QmSecurityContent.tokenSecret = "key2018s2312tarmcc";
        // setQmSecurityRealm 设置自定义的Realm
        QmSecurityContent.realm = myRealm;
        // 设置加密次数
        QmSecurityContent.encryptNumber = 1;
        // 设置自定义的realm
        // (这里需要注意的是,自定义的realm如果需要spring注入内容的话最好在上方用Bean注入后，在Spring中拿出来放进去)
        QmSecurityContent.realm = myRealm;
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

### **Step.2**

> 创建自定义的`MyRealm`并实现`QmSecurityRealm`接口

```java
package com.qm.code.sercurity;

import com.qm.code.service.auth.AuthService;
import com.qm.frame.basic.controller.QmCode;
import com.qm.frame.basic.controller.QmController;
import com.qm.frame.qmsecurity.manager.QmSecurityRealm;
import org.springframework.beans.factory.annotation.Autowired;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

/**
 * Copyright © 2018浅梦工作室}. All rights reserved.
 *
 * @author 浅梦
 * @date 2018/12/23 2:20
 * @Description 自定义realm
 */
public class MyRealm extends QmController implements QmSecurityRealm {

    @Override
    public List<String> authorizationPermissions(int roleId) {
        // 把权限拆箱出来，返回给框架
        List<String> matchUrls = new ArrayList<>();
        matchUrls.add("/**");
        return matchUrls;
    }

    @Override
    public void noPassCallBack(HttpServletRequest request, HttpServletResponse response, int type) {
        try {
            if (type > 0 && type < 4) {
                response.getWriter().print(super.sendJSON(QmCode._103));
            }
            if (type == 4) {
                response.getWriter().print(super.sendJSON(QmCode._104));
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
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

> 访问其他接口时，如果请求`header`中没有`token`，`token`校验失败，授权失败，都会直接被拦截，同时回调`MyRealm`的`noPassCallBack`。
