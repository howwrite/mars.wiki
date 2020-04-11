+ mars提供了更加方便的API，帮助开发者快速实现微信公众号回复功能，我愿称它为高级功能。

## 高级功能
1. pom.xml中引入依赖
```java
<dependency>
    <groupId>com.github.howwrite</groupId>
    <artifactId>mars-integration</artifactId>
    <version>${mars.version}</version>
</dependency>
```
+ 此依赖会将mars模块传递依赖过来，所以可以移除mars模块的依赖
+ version填入最新的mars的版本号，当前最新的版本号是1.3.RELEASE

2. 创建springboot项目，并根据公众号信息创建application.yml，并将对应信息填入以下配置
```yaml
mars:
  path: /weixin
  weixin:
    app-id: ${WEIXIN_APP_ID:}
    encoding-aes-key: ${WEIXIN_AES_KEY:}
    token: ${WEIXIN_TOKEN:}
server:
  port: 80
```
3. 创建MarsMessageHandler子类
```java
@Component
public class OneHandler implements MarsMessageHandler {
    @Override
    public BaseMarsResponse doText(MarsTextRequest request) {
        return MarsResponseFactory.createTextResponse(request, "i am one");
    }

    @Override
    public BaseMarsResponse doVoice(MarsVoiceRequest request) {
        return MarsResponseFactory.createTextResponse(request, "你好");
    }
}
```
启动springboot的启动类。
至此，一个接收文字消息时回复『i am one』，接收语音消息回复『你好』的公众号已完成

[高级功能详细文档](https://github.com/howwrite/mars/wiki/integration-detail)
参考 mars-integration-demo 模块