# API说明
## MarsResponseFactory
此工具用于创建返回值，例如:
1. `return MarsResponseFactory.createTextResponse(request, "hello world");` 表示返回一个文字类型，内容为hello world的消息
2. `return MarsResponseFactory.createVoiceResponse(request, "xxxx");` 表示返回一个语音消息，消息的媒体id为xxx。媒体id如何获取请参考微信公众号[文档相关概述](https://developers.weixin.qq.com/doc/offiaccount/Message_Management/Passive_user_reply_message.html)。
更多消息类型请参考源码 `com.github.howwrite.mars.sdk.facade.MarsResponseFactory`