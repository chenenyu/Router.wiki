Q：接入项目编译失败？  
A：请参阅主页接入指南，Android Gradle Plugin的版本要在2.2.0及以上，Gradle的版本最好是最新的(3.3以上)。

Q：如何混淆？  
A：
```
# Router
-keep class com.chenenyu.router.** {*;}
-keep class * implements com.chenenyu.router.ParamInjector {*;}
```  

Q：是否支持Instant Run？  
A：Router未对Instant Run做任何处理（Instant Run本身也有bug）。在实际开发中，修改注解的频率较低，对Instant Run的影响很小。当修改了注解后，`rebuild`即可。

Q：依赖的是aar，而不是project，怎么初始化？  
A：可以通过`AptHub.registerModules(String... modules)`来初始化aar的路由信息。

Q：调用后无法完成跳转。  
A：请加入qq群，截图咨询。
