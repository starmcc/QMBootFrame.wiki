# 异常捕获

> 自定义异常捕获，封装json原路返回。
>
> 该类异常捕获还不完善，如想精准捕获请参照该类进行异常捕获编写。

```java
package com.qm.frame.basic.exception;
/**
 * Copyright © 2018浅梦工作室. All rights reserved.
 * @author: 浅梦
 * @date: 2018年11月24日 上午1:30:20
 * @Description: 异常处理类、将程序中可能出现的错误进行捕获，然后返回JSON格式的错误信息
 */
@ControllerAdvice
@RestController
@RequestMapping( value = "/error")
public class QmExceptionHandler extends QmController{
 
    @ExceptionHandler(HttpRequestMethodNotSupportedException.class)
    public String httpRequestMethodNotSupportedException(HttpServletResponse response,
    		Exception e) {
    	response.setStatus(200);
    	 return super.sendJSON(QmCode._405);
    }
    
    @ExceptionHandler(IllegalArgumentException.class)
    public String IllegalArgumentException(HttpServletResponse response,
    		Exception e) {
    	response.setStatus(200);
    	 return super.sendJSON(QmCode._100);
    }
    
    @ExceptionHandler(InstantiationException.class)
    public String InstantiationException(HttpServletResponse response,
    		Exception e) {
    	response.setStatus(200);
    	 return super.sendJSON(QmCode._100);
    }
    @ExceptionHandler(HttpMediaTypeNotSupportedException.class)
    public String httpMediaTypeNotSupportedException(HttpServletResponse response,
    		Exception e) {
        response.setStatus(200);
        return super.sendJSON(QmCode._415);
    }

    @ExceptionHandler(NoHandlerFoundException.class)
    @ResponseStatus(value=HttpStatus.NOT_FOUND)
    public String notFoundPage404(HttpServletResponse response,
    		Exception e) {
        response.setStatus(200);
        return super.sendJSON(QmCode._404);
    }
    
    @ExceptionHandler(Exception.class)
    public String defaultException(HttpServletResponse response,Exception e) {
    	e.printStackTrace();
        response.setStatus(200);
        return super.sendJSON(QmCode._500);
    }

}
```