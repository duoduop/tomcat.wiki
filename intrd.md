# 入口: Main 函数 org.apache.catalina.startup.Bootstrap
根据 static 代码块确定环境信息：
* catalina.home: D:\dev\workspace\tomcat85
* catalina.base: D:\dev\workspace\tomcat85   

接着从 conf/Catalina.properties 中分别得到：
```
common.loader="${catalina.base}/lib","${catalina.base}/lib/*.jar","${catalina.home}/lib","${catalina.home}/lib/*.jar"
server.loader=
shared.loader=
```
生成 commonloader，信息如下:
```
java.net.URLClassLoader@2a3046da
        sun.misc.Launcher$AppClassLoader@14dad5dc 
                _sun__.misc.Launcher$ExtClassLoader@3f102e87_
                         _**null**_
                _ucp.path= [file:/D:/dev/jdk/jre/lib/ext/access-bridge-64.jar,_
                              _……_
                            _file:/D:/dev/jdk/jre/lib/ext/zipfs.jar]_
        ucp.path= [file:/D:/dev/workspace/tomcat85/target/classes/,
          file:/C:/Users/Tianjie%20Qin/.m2/repository/org/apache/ant/ant/1.7.0/ant-1.7.0.jar,
……
file:/C:/Users/Tianjie%20Qin/.m2/repository/org/eclipse/jdt/core/compiler/ecj/4.6.1/ecj-4.6.1.jar]
ucp.path=[file:/D:/dev/workspace/tomcat85/lib/, 
file:/D:/dev/workspace/tomcat85/lib/annotations-api.jar, 
……
file:/D:/dev/workspace/tomcat85/lib/websocket-api.jar]

```
