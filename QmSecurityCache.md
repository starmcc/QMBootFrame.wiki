# 缓存容器接口

> **QmSecurityCache**

## 描述

框架中提供`QmSecurityCache`缓存接口，用于装载其他缓存容器，如目前最流行的`redis`。
该接口提供了相应的基础方法，框架内部会调用该接口进行缓存。如果您想使用自己的缓存容器，请实现它，并在配置中加入实现它的实例。



## 使用方法

> 创建自定义的缓存容器，并实现`QmSecurityCache`。

```java
package com.qm.code.sercurity;

import com.qm.frame.basic.util.QmRedisClient;
import com.qm.frame.qmsecurity.cache.QmSecurityCache;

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
        
    }

    @Override
    public void put(String k, Object v, long exp) {
        
    }

    @Override
    public Object get(String k) {
        reeturn null;
    }

    @Override
    public boolean remove(String key) {
        return true;
    }
}

```

> 配置中设置把实现类实例赐予`QmSecurity`框架，在您配置`QmSecurity`时可以进行这个操作哦。

```java
QmSecurityContent.qmSecurityCache = new SecurityRedisCache();
```