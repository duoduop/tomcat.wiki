# 入口: Main 函数 org.apache.catalina.startup.Bootstrap
根据 static 代码块确定环境信息：
* catalina.home: D:\dev\workspace\tomcat85
* catalina.base: D:\dev\workspace\tomcat85   
接着从 conf/Catalina.properties 中分别得到：
<table>
  <tr>
    <td><pre>
common.loader="${catalina.base}/lib","${catalina.base}/lib/*.jar","${catalina.home}/lib","${catalina.home}/lib/*.jar"
server.loader=
shared.loader=</pre>
    </td>
  </tr>
</table>