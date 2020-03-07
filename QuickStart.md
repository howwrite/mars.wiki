# 引入依赖
```xml
<dependency>
    <groupId>com.github.howwrite</groupId>
    <artifactId>mars</artifactId>
    <version>1.1.RELEASE</version>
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
            return BaseMarsResponse.createTextResponse(request, "hello " + ((MarsTextRequest) request).getContent());
        }
        return BaseMarsResponse.createTextResponse(request, "hello world");
    }
}
```
至此一个能回复 'hello+『用户发送的消息』' 的公众号已经实现