有时候只想获取`Intent`，比如通过`Intent`发送通知。

`Intent intent = Router.build(uri).getIntent(context);`即可获取一个符合路由规则`Intent`对象。