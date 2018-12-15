## 接口控制层-封装

> 全面贯彻使用Restful风格

### 请求注解@QmBody

> 该注解为前端传递`body`的`json`数据时进行截获，并对类型进行自动转换。
>
> 注解和`RequestBody`的特性相似，而@`QmBody`则是默认参数是必须传递的。

现在我们的`Controller`是这样的。

```java
@PostMapping("/demo2")
public String demo2 (@QmBody String testParams) {
    return super.sendJSON(QmCode._1,testParams);
}
```

前端传递参数示例

```json
{
    "value":{
        "testParms":"内容"
    }
}
```

> 注解属性

```Java
/**
* 是否必须传递的参数
*/
boolean required() default true;

/**
* 当value的值或者参数名不匹配时，是否允许解析最外层属性到该对象
*/
boolean parseAllFields() default true;

/**
* 参数json中的别名key
*/
String value() default "";
```



### 继承QmController

> 一般我们返回给前端数据时，需要固定的`json`格式。而这些`QmController`已经帮助实现了。

> 该类提供了以下共同使用的属性和方法

- request
- response
- session
- qmConstant
  - 该对象为系统预设配置信息
- sendJSON(.....);
  - 该方法提供了三个重载方法，方便调用。

> 封装QmController类

```java
/**
 * Copyright © 2018浅梦工作室. All rights reserved.
 * @author: 浅梦
 * @date: 2018年11月24日 上午1:42:26
 * @Description: 父类Controller,编写Controller请继承该类。
 */
public @Component class QmController {
	
	private static final Logger LOG = LoggerFactory.getLogger(QmController.class);
	
	@Autowired
	protected HttpServletRequest request;
	@Autowired
	protected HttpServletResponse response;
	@Autowired
	protected HttpSession session;
	@Autowired
	protected QmConstant qmConstant;
	
	/**
	 * 接口回调方法
	 * @param code QmCode
	 * @return
	 */
	public String sendJSON(QmCode code) {
		QmResponse qmResponse = new QmResponse();
		qmResponse.setCode(code.getCode());
		qmResponse.setMsg(QmCode.getMsg(code));
		qmResponse.setData(null);
		qmResponse.setResponseTime(new Date());
		//SerializerFeature.WriteMapNullValue设置后,返回Bean时字段为空时默认返回null
		String value = JSON.toJSONString(qmResponse,SerializerFeature.WriteMapNullValue);
		try {
			if(qmConstant.getDes3Constant().isStart()) {
				value = Des3Util.encode(value);
			}
		} catch (Exception e) {
			e.printStackTrace();
			LOG.debug("加密失败");
		}
		Map<String,Object> responseMap = new HashMap<String,Object>();
		responseMap.put(qmConstant.getSendConstant().getResponseDataKey(), value);
		return JSON.toJSONString(responseMap);
	}

	/**
	 * 接口回调方法
	 * @param code QmCode
	 * @param data 传递数据
	 * @return
	 */
	public String sendJSON(QmCode code,Object data) {
		QmResponse qmResponse = new QmResponse();
		qmResponse.setCode(code.getCode());
		qmResponse.setMsg(QmCode.getMsg(code));
		qmResponse.setData(data);
		qmResponse.setResponseTime(new Date());
		//SerializerFeature.WriteMapNullValue设置后,返回Bean时字段为空时默认返回null
		String value = JSON.toJSONString(qmResponse,SerializerFeature.WriteMapNullValue);
		try {
			if(qmConstant.getDes3Constant().isStart()) {
				value = Des3Util.encode(value);
			}
		} catch (Exception e) {
			e.printStackTrace();
			LOG.debug("加密失败");
		}
		Map<String,Object> responseMap = new HashMap<String,Object>();
		responseMap.put(qmConstant.getSendConstant().getResponseDataKey(), value);
		return JSON.toJSONString(responseMap);
	}
	
	/**
	 * 接口回调方法
	 * @param code QmCode
	 * @param msg 自定义消息
	 * @param data 传递数据
	 * @return
	 */
	public String sendJSON(QmCode code,String msg,Object data) {
		QmResponse qmResponse = new QmResponse();
		qmResponse.setCode(code.getCode());
		qmResponse.setMsg(msg);
		qmResponse.setData(data);
		qmResponse.setResponseTime(new Date());
		//SerializerFeature.WriteMapNullValue设置后,返回Bean时字段为空时默认返回null
		String value = JSON.toJSONString(qmResponse,SerializerFeature.WriteMapNullValue);
		try {
			if(qmConstant.getDes3Constant().isStart()) {
				value = Des3Util.encode(value);
			}
		} catch (Exception e) {
			e.printStackTrace();
			LOG.debug("加密失败");
		}
		Map<String,Object> responseMap = new HashMap<String,Object>();
		responseMap.put(qmConstant.getSendConstant().getResponseDataKey(), value);
		return JSON.toJSONString(responseMap);
	}
	
}
```