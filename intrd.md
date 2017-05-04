# 一、入口: Main 函数 org.apache.catalina.startup.Bootstrap
根据 static 代码块确定环境信息：
* catalina.home: D:\dev\workspace\tomcat85
* catalina.base: D:\dev\workspace\tomcat85    

在 Bootstrap 的 main 函数中，首先进行 init 操作，包括  
## 1.1 classloader 初始化
```
initClassLoaders();
```
从 conf/Catalina.properties 中分别得到：
```
common.loader="${catalina.base}/lib","${catalina.base}/lib/*.jar","${catalina.home}/lib","${catalina.home}/lib/*.jar"
server.loader=
shared.loader=
```
生成 commonloader，信息如下:
```
java.net.URLClassLoader@2a3046da
        sun.misc.Launcher$AppClassLoader@14dad5dc 
                sun.misc.Launcher$ExtClassLoader@3f102e87
                         null
                ucp.path= [file:/D:/dev/jdk/jre/lib/ext/access-bridge-64.jar,
                              ……
                            file:/D:/dev/jdk/jre/lib/ext/zipfs.jar]
        ucp.path= [file:/D:/dev/workspace/tomcat85/target/classes/,
                   file:/C:/Users/Tianjie%20Qin/.m2/repository/org/apache/ant/ant/1.7.0/ant-1.7.0.jar,
                    ……
                   file:/C:/Users/Tianjie%20Qin/.m2/repository/org/eclipse/jdt/core/compiler/ecj/4.6.1/ecj-4.6.1.jar]
ucp.path=[file:/D:/dev/workspace/tomcat85/lib/, 
          file:/D:/dev/workspace/tomcat85/lib/annotations-api.jar, 
             ……
          file:/D:/dev/workspace/tomcat85/lib/websocket-api.jar]
```
上述代码也可以看到，每个 classload 加载的资源路径：
* CommonClassloader(自定义) 加载 D:/dev/workspace/tomcat85/lib/ 
* AppClassLoader 加载 D:/dev/workspace/tomcat85/target/classes 及 C:/Users/Tianjie%20Qin/.m2 下对应 jar 包
* ExtClassLoader 加载 /D:/dev/jdk/jre/lib/ext 
* 启动类加载器(null代表) 加载JVM启动所需 java class   

根据配置，同时设置`catalinaLoader、sharedLoader`，默认与 `commonclassloader` 相同  

## 1.2 设置 classloader
* 在 `Bootstrap` 中  Thread.currentThread().setContextClassLoader(**catalinaLoader**);
* 通过 bootstrap 实例化一个 `Catalina `对象，并 setParentClassLoader(**sharedLoader**)
