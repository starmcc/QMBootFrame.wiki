# 快速入门

> 成功下载框架后，第一时间请更改自己的项目名称，并修改`pom.xml`

```xml
<!-- 包名,项目名,版本 -->
<groupId>com.qm</groupId>
<artifactId>QMBootFrame</artifactId>
<version>0.0.1-SNAPSHOT</version>
<packaging>war</packaging>
<!-- 项目名 -->
<name>QMBootFrame</name>
<description>Spring-Boot</description>
```

> 修改`application.yml`

> 修改`阿里Druid后台监控`的相关配置

```yaml
  #※※※阿里Druid后台监控※※※
  druid: 
    allow: localhost #白名单
    deny: #黑名单
    loginUsername: admin #账号
    loginPassword: 123 #密码
    resetEnable: false #是否可重置数据
```

> 修改Mybatis的扫描目录
>
> 注意这一条：
>
> `'classpath:com/qm/frame/mybatis/mapper/**Mapper.xml'`
>
> 上述路径用于扫描框架中的`QmBase`的所需支持，
>
> **请勿更改或删除**，更变会导致`QmBase`的`auto`系列方法全部**失效**。

```yaml
#※※※※※※※※※※※※Mybatis※※※※※※※※※※※※
mybatis:
  type-aliases-package: com.qm.code.entity
  mapper-locations: 
  - 'classpath:com/qm/frame/mybatis/mapper/**Mapper.xml'
  - 'classpath:com/qm/code/sql/**Mapper.xml'
```

> 配置完成后可直接运行项目即可。

