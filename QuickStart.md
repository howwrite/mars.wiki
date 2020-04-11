# 引入依赖
```xml
<dependency>
    <groupId>com.github.howwrite</groupId>
    <artifactId>mars</artifactId>
    <version>1.3.RELEASE</version>
</dependency>
```
# 配置
配置一个spring boot风格的application.yml文件，把他放到资源目录中
```yml
mars:
  path: /mars
  weixin:
    app-id: ${WEIXIN_APP_ID:}
    encoding-aes-key: ${WEIXIN_AES_KEY:}
    token: ${WEIXIN_TOKEN:}
```
[所有配置项说明](https://github.com/howwrite/mars/wiki/config)
# 编写Controller
```java
@Controller
public class MarsController {
    @PostMapping("/mars")
    public BaseMarsResponse helloMars(BaseMarsRequest request) {
        if (request instanceof MarsTextRequest) {
            return MarsResponseFactory.createTextResponse(request, "hello " + ((MarsTextRequest) request).getContent());
        }
        return MarsResponseFactory.createTextResponse(request, "hello world");
    }
}
```
至此一个收到文本消息能回复 'hello+『用户发送的消息』' ，收到别的消息回复'hello world'的公众号已经实现

参考 mars-demo 模块