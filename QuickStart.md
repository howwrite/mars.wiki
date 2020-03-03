# 引入依赖
```xml
<dependency>
    <groupId>com.github.howwrite</groupId>
    <artifactId>mars</artifactId>
    <version>1.0.RELEASE</version>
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
@RestController
public class MarsController {
    @PostMapping("/mars")
    public BaseMarsWxResponse helloMars(MarsWxRequest request) {
        return BaseMarsWxResponse.createTextResponse(request, "hello " + request.getContent());
    }
}
```
至此一个能回复 'hello+『用户发送的消息』' 的公众号已经实现