使用前，需要初始化，建议放到Application中做：  

```java
Router.initialize(new Configuration.Builder()
         .setDebuggable(BuildConfig.DEBUG)
         .registerModules("module1", "module2", "app")
         .build());
```

所有可用API参考[`IRouter`](https://github.com/chenenyu/Router/blob/master/router/src/main/java/com/chenenyu/router/IRouter.java).

`Router.build(uri)`是路由的入口，一切页面跳转皆是从此开始。  

1. `Router.build(uri).callback(callback)`。为当前路由添加回调，不管成功失败都会通知，参见[RouteCallback](https://github.com/chenenyu/Router/blob/master/router/src/main/java/com/chenenyu/router/RouteCallback.java)，也可以在`go`中传入callback。
2. `Router.build(uri).requestCode(int)`。添加了requestCode即表示要调用`startActivityForResult`，requestCode >= 0。
3. `Router.build(uri).with(...)`。为路由添加参数，即`Intent`携带`Bundle`。
4. `Router.build(uri).addFlags(flags)`。添加标记，类似`intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)`。
5. `Router.build(uri).anim(enter, exit)`。添加基础跳转动画。
6. `Router.build(uri).skipInterceptors()`。跳过所有拦截器，即绿色通道。
6. `Router.build(uri).skipInterceptors(String...)`。临时添加拦截器。
6. `Router.build(uri).skipInterceptors(String...)`。临时跳过拦截器。
7. `Router.build(uri).activityOptions(options)`。添加转场动画。
8. `Router.build(uri).getFragment(context)`。获取注解对应的fragment。
9. `Router.build(uri).getIntent(context)`。获取注解对应的Intent。
10. `Router.injectParams(this)`。自动将Bundle中的数据注入到`@InjectParam`注解的成员变量。
11. ...

最后调用`Router.build(uri).go(context/fragment)`即可完成路由动作。注意，如果是在Activity中调用，最好传入当前的Activity，如果是在Fragment中调用，就传入当前的fragment。
