# 一、入口：org.apache.catalina.startup.Bootstrap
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
                   file:/C:/Users/jack/.m2/repository/org/apache/ant/ant/1.7.0/ant-1.7.0.jar,
                    ……
                   file:/C:/Users/jack/.m2/repository/org/eclipse/jdt/core/compiler/ecj/4.6.1/ecj-4.6.1.jar]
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

# 二、 Catalina 处理
## 2.1 load() 处理
通过 Digester digester = createStartDigester(); 创建 xml 解析对象 digester，主要处理下述 class
```
className=org.apache.catalina.core.StandardServer,
className=org.apache.catalina.deploy.NamingResourcesImpl,
className=org.apache.catalina.core.StandardService,
className=org.apache.catalina.core.StandardThreadExecutor,
className=org.apache.tomcat.util.net.SSLHostConfig,
className=org.apache.tomcat.util.descriptor.web.ContextEjb,
className=org.apache.tomcat.util.descriptor.web.ContextEnvironment,
className=org.apache.tomcat.util.descriptor.web.ContextLocalEjb,
className=org.apache.tomcat.util.descriptor.web.ContextResource,
className=org.apache.tomcat.util.descriptor.web.ContextResourceEnvRef,
className=org.apache.tomcat.util.descriptor.web.ContextService,
className=org.apache.tomcat.util.descriptor.web.ContextTransaction,
className=org.apache.catalina.core.StandardEngine,
className=org.apache.catalina.startup.EngineConfig
className=org.apache.catalina.core.StandardHost,
className=org.apache.catalina.startup.HostConfig : hostConfigClass
className=org.apache.catalina.core.StandardContext,
className=org.apache.catalina.startup.ContextConfig: configClass: 
className=org.apache.catalina.loader.WebappLoader,
className=org.apache.catalina.session.StandardManager,
className=org.apache.catalina.util.StandardSessionIdGenerator,
className=org.apache.tomcat.util.descriptor.web.ApplicationParameter,
className=org.apache.catalina.webresources.StandardRoot,
className=org.apache.tomcat.util.descriptor.web.ContextResourceLink,
className=org.apache.tomcat.util.scan.StandardJarScanner,
className=org.apache.tomcat.util.scan.StandardJarScanFilter,
className=org.apache.tomcat.util.http.Rfc6265CookieProcessor,
className=org.apache.catalina.util.StandardSessionIdGenerator,
className=org.apache.tomcat.util.descriptor.web.ContextEjb,
className=org.apache.tomcat.util.descriptor.web.ContextEnvironment,
className=org.apache.tomcat.util.descriptor.web.ContextLocalEjb,
className=org.apache.tomcat.util.descriptor.web.ContextResource,
className=org.apache.tomcat.util.descriptor.web.ContextResourceEnvRef,
className=org.apache.tomcat.util.descriptor.web.ContextService,
className=org.apache.tomcat.util.descriptor.web.ContextTransaction,
className=org.apache.catalina.util.StandardSessionIdGenerator,
```
Tips: 如下修改源码，可得到上述数据.   
通过在 LifecycleListenerRule 增加 toString() 方法   
```
public String toString() {
    	return "className=" + listenerClass + " : " + attributeName + " : " + super.toString();
    }
```
在 Catalina.createStartDigester()  return 前添加
```
        List<Rule> rules = digester.getRules().rules();
        for (Rule rule : rules) {
        	System.out.println(rule.toString());
        }
```
digester 要处理的配置文件为`catalinaBaseFile + "conf/server.xml`"，即:` D:\dev\workspace-neno3\tomcat85\conf\server.xml`   
一个典型的 server.xml 配置如下：
![](https://github.com/duoduop/tomcat/blob/master/docs/pic/server_xml.png)

### 2.1.1 digester 处理相关 class
* **StandardServer**
```
public StandardServer() {
        super();
        globalNamingResources = new NamingResourcesImpl();
        globalNamingResources.setContainer(this);
        if (isUseNaming()) {
            namingContextListener = new NamingContextListener();
            addLifecycleListener(namingContextListener);
        } else {
            namingContextListener = null;
        }
    }

    private Service services[] = new Service[0];
    // 设置 parentClassloader 为 
    @Override
    public void setParentClassLoader(ClassLoader parent) {
        ClassLoader oldParentClassLoader = this.parentClassLoader;
        this.parentClassLoader = parent;
        support.firePropertyChange("parentClassLoader", oldParentClassLoader, this.parentClassLoader);
    }

    /**
     * Return the parent class loader for this component.
     */
    @Override
    public ClassLoader getParentClassLoader() {
        if (parentClassLoader != null)
            return (parentClassLoader);
        if (catalina != null) {
            return (catalina.getParentClassLoader());
        }
        return (ClassLoader.getSystemClassLoader());
    }
```
* **Connector 具体处理流程见 2.2**
```
public Connector(String protocol) {
        setProtocol(protocol); // HTTP/1.1
        // Instantiate protocol handler
        ProtocolHandler p = null;
        try {
            Class<?> clazz = Class.forName(protocolHandlerClassName);
            p = (ProtocolHandler) clazz.newInstance(); // org.apache.coyote.http11.Http11NioProtocol
        } catch (Exception e) {
            log.error(sm.getString("coyoteConnector.protocolHandlerInstantiationFailed"), e);
        } finally {
            this.protocolHandler = p;
        }

        if (!Globals.STRICT_SERVLET_COMPLIANCE) {
            URIEncoding = "UTF-8";
            URIEncodingLower = URIEncoding.toLowerCase(Locale.ENGLISH);
        }
    }
```
* **ContainerBase**
```
protected final HashMap<String, Container> children = new HashMap<>();
protected final List<ContainerListener> listeners = new CopyOnWriteArrayList<>();
protected Container parent = null;
protected ClassLoader parentClassLoader = null;
protected final Pipeline pipeline = new StandardPipeline(this);
private volatile Realm realm = null;
protected static final StringManager sm = StringManager.getManager(Constants.Package);
protected ThreadPoolExecutor startStopExecutor;

@Override
    public void addChild(Container child) {
        if (Globals.IS_SECURITY_ENABLED) {
            PrivilegedAction<Void> dp =
                new PrivilegedAddChild(child);
            AccessController.doPrivileged(dp);
        } else {
            addChildInternal(child);
        }
    }

@Override
    public void addContainerListener(ContainerListener listener) {
        listeners.add(listener);
    }

 @Override
    public void backgroundProcess() {
      ....
    }
```
* **StandardEngine extends ContainerBase**
```
/**
     * Create a new StandardEngine component with the default basic Valve.
     */
    public StandardEngine() {
        super();
        pipeline.setBasic(new StandardEngineValve());
        /* Set the jmvRoute using the system property jvmRoute */
        try {
            setJvmRoute(System.getProperty("jvmRoute"));
        } catch(Exception ex) {
            log.warn(sm.getString("standardEngine.jvmRouteFail"));
        }
        // By default, the engine will hold the reloading thread
        backgroundProcessorDelay = 10;
    }

private Service service = null;

@Override
    public ClassLoader getParentClassLoader() {
        if (parentClassLoader != null)
            return (parentClassLoader);
        if (service != null) {
            return (service.getParentClassLoader());
        }
        return (ClassLoader.getSystemClassLoader());
    }
```
* **StandardHost extends ContainerBase**
```
public StandardHost() {

        super();
        pipeline.setBasic(new StandardHostValve());

    }

/**
     * The application root for this Host.
     */
    private String appBase = "webapps";
    private volatile File appBaseFile = null;

/**
     * The Java class name of the default context configuration class for deployed web applications.
     */
    private String configClass = "org.apache.catalina.startup.ContextConfig";


    /**
     * The Java class name of the default Context implementation class for deployed web applications.
     */
    private String contextClass = "org.apache.catalina.core.StandardContext";
```
即： 上述实例化了 `StandardServer、StandardService、StandardEngine、StandardHost`，并set/add 了相关关系。
### 2.1.2 初始化 Server 相关属性
```
getServer().setCatalina(this);
getServer().setCatalinaHome(Bootstrap.getCatalinaHomeFile());
getServer().setCatalinaBase(Bootstrap.getCatalinaBaseFile());
```
### 2.1.3 getServer().init();
init 都是通过父类 LifeCycleBase 的 init() 方法实现
```
    @Override
    public final synchronized void init() throws LifecycleException {
        if (!state.equals(LifecycleState.NEW)) {
            invalidTransition(Lifecycle.BEFORE_INIT_EVENT);
        }

        try {
            setStateInternal(LifecycleState.INITIALIZING, null, false);
            initInternal();
            setStateInternal(LifecycleState.INITIALIZED, null, false);
        } catch (Throwable t) {
            ExceptionUtils.handleThrowable(t);
            setStateInternal(LifecycleState.FAILED, null, false);
            throw new LifecycleException(
                    sm.getString("lifecycleBase.initFail",toString()), t);
        }
    }
```
各自实现具体的 initInternal() 方法，以 StandardServer 为例，其 init 调用关系如下：

![](https://github.com/duoduop/tomcat/blob/master/docs/pic/server_init_01.png)

重点看一下 StandardService 的 initInternal 方法，其代码如下：
```
protected void initInternal() throws LifecycleException {

        super.initInternal();
        // container 即 engine 先 init
        if (engine != null) {
            engine.init();
        }

        // Initialize any Executors 如果定义了 executor，则 init 之
        for (Executor executor : findExecutors()) {
            if (executor instanceof JmxEnabled) {
                ((JmxEnabled) executor).setDomain(getDomain());
            }
            executor.init();
        }

        // Initialize mapper listener
        mapperListener.init();

        // 对应 connector init，也就是这里最终对调用 endpoint 的 bind() 方法
        // Initialize our defined Connectors 
        synchronized (connectorsLock) {
            for (Connector connector : connectors) {
                try {
                    connector.init();
                } catch (Exception e) {
                    String message = sm.getString(
                            "standardService.connector.initFailed", connector);
                    log.error(message, e);

                    if (Boolean.getBoolean("org.apache.catalina.startup.EXIT_ON_INIT_FAILURE"))
                        throw new LifecycleException(message);
                }
            }
        }
    }
```
## 2.2 Connector 实例化处理
server init 时，根据 server.xml 配置， 找到对应 protocol，如： "HTTP/1.1" 对应 `org.apache.coyote.http11.Http11NioProtocol`，因此对 connector 的实例化，即对该 protocol 实例化
```
public Http11NioProtocol() {
        super(new NioEndpoint());
    }
```
因此首先看看 NioEndPoint 实现的功能  
 
![](https://github.com/duoduop/tomcat/blob/master/docs/pic/NioEndpoint.png)

看起来，这是一个典型的 socket server，用来处理 socket 请求。其中：  
bind() 代码如下：   
```
    public void bind() throws Exception {
        serverSock = ServerSocketChannel.open();
        socketProperties.setProperties(serverSock.socket());
        InetSocketAddress addr = (getAddress()!=null?new InetSocketAddress(getAddress(),getPort()):new InetSocketAddress(getPort()));
        serverSock.socket().bind(addr,getBacklog());
        serverSock.configureBlocking(true); //mimic APR behavior
        // Initialize thread count defaults for acceptor, poller
        if (acceptorThreadCount == 0) {
            // FIXME: Doesn't seem to work that well with multiple accept threads
            acceptorThreadCount = 1;
        }
        if (pollerThreadCount <= 0) {
            //minimum one poller thread
            pollerThreadCount = 1;
        }
        setStopLatch(new CountDownLatch(pollerThreadCount));
        // Initialize SSL if needed
        initialiseSsl();
        selectorPool.open();
    }
```
startInternal 代码如下：
```
/**
     * Start the NIO endpoint, creating acceptor, poller threads.
     */
    @Override
    public void startInternal() throws Exception {
        if (!running) {
            running = true;
            paused = false;

            processorCache = new SynchronizedStack<>(SynchronizedStack.DEFAULT_SIZE, socketProperties.getProcessorCache());
            eventCache = new SynchronizedStack<>(SynchronizedStack.DEFAULT_SIZE, socketProperties.getEventCache());
            nioChannels = new SynchronizedStack<>(SynchronizedStack.DEFAULT_SIZE, socketProperties.getBufferPool());

            // Create worker collection
            if ( getExecutor() == null ) {
                createExecutor();
            }
            initializeConnectionLatch();

            // Start poller threads
            pollers = new Poller[getPollerThreadCount()];
            for (int i=0; i<pollers.length; i++) {
                pollers[i] = new Poller();
                Thread pollerThread = new Thread(pollers[i], getName() + "-ClientPoller-"+i);
                pollerThread.setPriority(threadPriority);
                pollerThread.setDaemon(true);
                pollerThread.start();
            }
            startAcceptorThreads();
        }
    }

    protected final void startAcceptorThreads() {
        int count = getAcceptorThreadCount();
        acceptors = new Acceptor[count];

        for (int i = 0; i < count; i++) {
            acceptors[i] = createAcceptor();  // new Acceptor();
            String threadName = getName() + "-Acceptor-" + i;
            acceptors[i].setThreadName(threadName);
            Thread t = new Thread(acceptors[i], threadName);
            t.setPriority(getAcceptorThreadPriority());
            t.setDaemon(getDaemon());
            t.start();
        }
    }
```
总结一下： NioEndpoint 通过 bind 来初始化 server 配置，通过 startInternal 方法创建 Poller & Acceptor 对象，用于监听 socket 请求并处理对应 SelectedKey.  在 `AbstractEndpoint `中，定义了 connect 的各种参数及 set/get 方法,如: address、backlog、keepAliveTimeout 等。

回到 Http11NioProtocol， 其构造函数为 super(new NioEndpoint())，可以看出主要是对 endpoint 对象进行处理。典型过程如：
1. 解析XML时有如下代码：
```
Executor ex = null;
if ( attributes.getValue("executor")!=null ) {
       ex = svc.getExecutor(attributes.getValue("executor"));
}
Connector con = new Connector(attributes.getValue("protocol"));
if (ex != null) {
    setExecutor(con, ex);
}
```
2.  也就是在XML处理时做
```
private static void setExecutor(Connector con, Executor ex) throws Exception {
        Method m = IntrospectionUtils.findMethod(con.getProtocolHandler().getClass(),"setExecutor",new Class[] {java.util.concurrent.Executor.class});
        if (m!=null) {
            m.invoke(con.getProtocolHandler(), new Object[] {ex});
        }else {
            log.warn(sm.getString("connector.noSetExecutor", con));
        }
    }
```
3.  上述 con.getProtocolHandler() 即 Http11NioProtocol,其处理代码：
```
@Override
    public Executor getExecutor() { return endpoint.getExecutor(); }
    public void setExecutor(Executor executor) {
        endpoint.setExecutor(executor);
    }
```
4.  最终也就是 NioEndpoint 设置方法
```
public void setExecutor(Executor executor) {
        this.executor = executor;
        this.internalExecutor = (executor == null);
    }
```
总结，Connector 对象实例化比较简单，大概步骤如下：
* Digester 处理时， 根据XML配置，创建 Http11NioProtocol
* 首先创建 NioEndpoint 对象，主要用来完成：
   1. 初始化网络连接
   2. 创建 Poller & Acceptor 对象，在其 run 方法中，通过 while(true) 循环，监听网络请求
* Http11NioProtocol 包装 NioEndpoint 对象，主要通过 get/set 方法，设置其参数
* Digester 处理XML时，根据配置信息，调用 Http11NioProtocol, 设置其相关属性，也就是对 endpoint 相关属性进行设置

## 2.3 start() 处理
Catalin init 之后，紧接着可以对其进行 start 处理。

![](https://github.com/duoduop/tomcat/blob/master/docs/pic/server_start_child_start.png)
* **StandardServer**
```
StandardServer 处理比较简单，主要代码为：  services[i].start();
```
* **StandardService**   
与init类似，会依次对 `engine、executors[]、mapperListener、connectors[]`进行 start

* **ContainerBase**
```
protected synchronized void startInternal() throws LifecycleException {

        // Start our subordinate components, if any
        logger = null;
        getLogger();

        // 处理 Cluster 逻辑
        Cluster cluster = getClusterInternal();
        if (cluster instanceof Lifecycle) {
            ((Lifecycle) cluster).start();
        }
        // 处理 Realm 逻辑
        Realm realm = getRealmInternal();
        if (realm instanceof Lifecycle) {
            ((Lifecycle) realm).start();
        }
         
        // 处理 child 逻辑，在新线程打开
        // Start our child containers, if any
        Container children[] = findChildren();
        List<Future<Void>> results = new ArrayList<>();
        // 对子元素，在新的线程，调用 StartChild(child).call 方法来 start 所有 child 对象
        for (int i = 0; i < children.length; i++) {
            results.add(startStopExecutor.submit(new StartChild(children[i])));
        }

        boolean fail = false;
        for (Future<Void> result : results) {
            try {
                result.get();
            } catch (Exception e) {
                log.error(sm.getString("containerBase.threadedStartFailed"), e);
                fail = true;
            }

        }
        if (fail) {
            throw new LifecycleException(
                    sm.getString("containerBase.threadedStartFailed"));
        }
        
        // 处理 pipeline 逻辑，即 Valve 链
        // Start the Valves in our pipeline (including the basic), if any
        if (pipeline instanceof Lifecycle)
            ((Lifecycle) pipeline).start();


        setState(LifecycleState.STARTING);

        // Start our thread
        threadStart();

    }
```
* **StandardEngine**   
StandardEngine 继承了 ContainerBase,其 start 方法，主要调用父类 startInternal  
对 StandardEngine ，其 start 方法主要在新的线程里对 StandardHost 进行 start 处理  

* **StandardHost**   
由前术所知， StandardHost 是在新的线程打开，因此其 state = LifecycleState.NEW, 需要走 init、start 流程, init 流程比较简单，调用父类 ContainerBase.initInteral 初始化线程池，供以后处理 child 用   
startInternal 代码如下：
```
@Override
    protected synchronized void startInternal() throws LifecycleException {
        // Set error report valve
        // 获取 ErrorReportValveClass 名
        String errorValve = getErrorReportValveClass();
        // 如配置了 errorValve，则查看 pipeline 是否设置该 valve，如果没有，则实例化一个对象，并放到 pipeline 中去
        if ((errorValve != null) && (!errorValve.equals(""))) {
            try {
                boolean found = false;
                Valve[] valves = getPipeline().getValves();
                for (Valve valve : valves) {
                    if (errorValve.equals(valve.getClass().getName())) {
                        found = true;
                        break;
                    }
                }
                if(!found) {
                    Valve valve = (Valve) Class.forName(errorValve).newInstance();
                    getPipeline().addValve(valve);
                }
            } catch (Throwable t) {
                ExceptionUtils.handleThrowable(t);
                log.error(sm.getString("standardHost.invalidErrorReportValveClass",errorValve), t);
            }
        }
        // 调用 ContainerBase 的 startInternal 统一处理逻辑
        super.startInternal();
    }
```   
在 parent.startInternal 中，处理逻辑与 engine 相同，当前处理的逻辑包括：  
* `pipeline.start()` 即对 `AccessLogValve`、`ErrorReportValve`、`StandardHostValve`  进行处理
* setState(LifecycleState.STARTING); 触发 Hostconfig 处理，这里**当 state=START时，处理见 2.4**
* threadStart(); 启动后台处理线程

## 2.4 Hostconfig 真正部署一个 project 流程
当 state=START 时， hostconfig 进入 Hostconfig.start() 进行具project部署处理，该方法主要代码为：
```
if (host.getDeployOnStartup())
            deployApps();
```
查看 deployApps()
```
/**
     * Deploy applications for any directories or WAR files that are found
     * in our "application root" directory.
     */
    protected void deployApps() {

        File appBase = host.getAppBaseFile();
        File configBase = host.getConfigBaseFile();
        String[] filteredAppPaths = filterAppPaths(appBase.list());
        // Deploy XML descriptors from configBase
        deployDescriptors(configBase, configBase.list());
        // Deploy WARs 首先部署 wars
        deployWARs(appBase, filteredAppPaths);
        // Deploy expanded folders, 再部署文件夹格式
        deployDirectories(appBase, filteredAppPaths);
    }
```
对于以文件夹方式部署，调用最后一个方法  `deployDirectories(appBase, filteredAppPaths);`，其核心代码如下：
```
ExecutorService es = host.getStartStopExecutor();
        List<Future<?>> results = new ArrayList<>();
        for (int i = 0; i < files.length; i++) {
            if (files[i].equalsIgnoreCase("META-INF"))
                continue;
            if (files[i].equalsIgnoreCase("WEB-INF"))
                continue;
            File dir = new File(appBase, files[i]);
            if (dir.isDirectory()) {
                // 这里处理 ROOT目录，处理context 重名，处理已部署等各种case
                ContextName cn = new ContextName(files[i], false);
                if (isServiced(cn.getName()) || deploymentExists(cn.getName()))
                    continue;
                // 对新部署的项目，在新线程中通过 DeployDirectory 对象来处理
                results.add(es.submit(new DeployDirectory(this, cn, dir)));
            }
        }
```

DeployDirectory(Hostconfig, cn, dir) 是一个Runnable，其 run() 方法即： hostconfig.deployDirecotry(cn, dir)   

### 2.4.1 hostconfig.deployDirectory(cn, dir) 处理逻辑
#### 1、取两个 xml 文件
```
xml = new File(dir, Constants.ApplicationContextXml); // "META-INF/context.xml"
    --> D:\dev\workspace-neno3\tomcat85\webapps\jack\META-INF\context.xml
xmlCopy = xmlCopy = new File(host.getConfigBaseFile(), cn.getBaseName() + ".xml");  // cn.getBaseName = /jack
    --> D:\dev\workspace-neno3\tomcat85\conf\Catalina\localhost\jack.xml
```
#### 2. 实例化 StandardContext
根据这两个文件是否存在进行业务逻辑处理，其目的是实例化 StandardContext, 当前考虑没有上述两个文件。 HostConfig代码会进入   
```
 protected String contextClass = "org.apache.catalina.core.StandardContext";
 context = (Context) Class.forName(contextClass).newInstance();
```
其中 StandardContext extend ContainerBase, 代表 Host 下一个 project，定义的属性包括：
```
/**
     * The ordered set of ServletContainerInitializers for this web application.
     */
    private Map<ServletContainerInitializer,Set<Class<?>>> initializers =
        new LinkedHashMap<>();

/**
     * The ServletContext implementation associated with this Context.
     */
    protected ApplicationContext context = null;

    @Override
    public ServletContext getServletContext() {

        if (context == null) {
            context = new ApplicationContext(this);
            if (altDDName != null)
                context.setAttribute(Globals.ALT_DD_ATTR,altDDName);
        }
        return (context.getFacade());

    }

/**
     * Unencoded path for this web application.
     */
    private String path = null;

/**
     * The distributable flag for this web application.
     */
    private boolean distributable = false;


    /**
     * The document root for this web application.
     */
    private String docBase = null;

/**
     * The set of filter configurations (and associated filter instances) we
     * have initialized, keyed by filter name.
     */
    private HashMap<String, ApplicationFilterConfig> filterConfigs = new HashMap<>();
    private HashMap<String, FilterDef> filterDefs = new HashMap<>();
    private final ContextFilterMaps filterMaps = new ContextFilterMaps();
/**
     * The servlet mappings for this web application, keyed by
     * matching pattern.
     */
    private HashMap<String, String> servletMappings = new HashMap<>();
    
    private String welcomeFiles[] = new String[0];

/**
     * 表示一个真实的 servlet
     * Java class name of the Wrapper class implementation we use.
     */
    private String wrapperClassName = StandardWrapper.class.getName();
    private Class<?> wrapperClass = null;

    private WebResourceRoot resources;
/**
     * The Jar scanner to use to search for Jars that might contain
     * configuration information such as TLDs or web-fragment.xml files.
     */
    private JarScanner jarScanner = null;
/**
     * The J2EE Server ObjectName this module is deployed on.
     */
    private String server = null;
```
可以看到，上述很多属性跟 web.xml 对应上
#### 3. 实例化 ContextConfig  implements LifecycleListener
```
/**
     * The Java class name of the default context configuration class
     * for deployed web applications.
     */
    private String configClass = "org.apache.catalina.startup.ContextConfig"; 

    Class<?> clazz = Class.forName(host.getConfigClass());
    LifecycleListener listener = (LifecycleListener) clazz.newInstance();
```
也就是对 `ContextConfig implements LifecycleListener`  实例化的过程
* 根据 org/apache/catalina/startup/Authenticators.properties 加载 authenticators
* 相关属性包括
   ```
      protected Context context = null;  // 关联的 Context
      protected String defaultWebXml = null;
  
    // Map of ServletContainerInitializer to classes they expressed interest in.
    protected final Map<ServletContainerInitializer, Set<Class<?>>> initializerClassMap = new LinkedHashMap<>();

    // Map of Types to ServletContainerInitializer that are interested in those types.
    protected final Map<Class<?>, Set<ServletContainerInitializer>> typeInitializerMap = new HashMap<>();
   ```
#### 4. 设置 StandardContext
```
    context.addLifecycleListener(listener);  // 加入 ContextConfig linstener

    context.setName(cn.getName());  // /jack
    context.setPath(cn.getPath());  // /jack
    context.setWebappVersion(cn.getVersion()); // ""
    context.setDocBase(cn.getBaseName()); // jack
    host.addChild(context);  // 在 StandardHost 中加入 StandardContext， 新开线程对 StandardContext 处理
```
上述， StandardContext 里有 ContextConfig linstener，因此每次 context 状态变化，都会触发 ContextConfig 做出响应处理
```
// Process the event that has occurred
        if (event.getType().equals(Lifecycle.CONFIGURE_START_EVENT)) {
            configureStart();
        } else if (event.getType().equals(Lifecycle.BEFORE_START_EVENT)) {
            beforeStart();
        } else if (event.getType().equals(Lifecycle.AFTER_START_EVENT)) {
            // Restore docBase for management tools
            if (originalDocBase != null) {
                context.setDocBase(originalDocBase);
            }
        } else if (event.getType().equals(Lifecycle.CONFIGURE_STOP_EVENT)) {
            configureStop();
        } else if (event.getType().equals(Lifecycle.AFTER_INIT_EVENT)) {
            init();
        } else if (event.getType().equals(Lifecycle.AFTER_DESTROY_EVENT)) {
            destroy();
        }
```

### 2.4.2 hostconfig.deployDirectory(cn, dir) 之 ContextConfig 处理    
经过 2.4.1 处理后， deploy 进入对 StandardContext & ContextConfig 处理流程   
因为是在新的线程进行，因此 StandardContext 还是需要 init、start 等流程处理     
StandardContext 类代码逻辑比较简单，主要通过 ContainerBase & ContextConfig 类来进行复杂业务逻辑处理,当然 startInternal核心逻辑还是挺复杂的   
####  ContextConfig init() 处理
setStateInternal(LifecycleState.INITIALIZED, null, false); 
StandardContext 在 init 后，通过上述逻辑，通知 ContextConfig 做其自身的 init() 处理   
* **对 defaultContextFile 进行处理**
``` 
defaultContextXml = Constants.DefaultContextXml // conf/context.xml
defaultContextFile = context.getCatalinaBase()+defaultContextXml // D:\dev\workspace-neno3\tomcat85\conf\context.xml
```
默认情况下 conf/context.xml 内容为：
```
<Context>
    <WatchedResource>WEB-INF/web.xml</WatchedResource>
    <WatchedResource>${catalina.base}/conf/web.xml</WatchedResource>
</Context>
```
对其进行处理
```
1. Digester contextDigester = createContextDigester();
2. contextConfig(contextDigester);
3. processContextConfig(digester, defaultContextUrl);
4. digester.setClassLoader(this.getClass().getClassLoader());
   digester.setUseContextClassLoader(false);
5. digester.parse(source);
```
* **对hostContextFile进行处理**
```
File hostContextFile = new File(getHostConfigBase(), Constants.HostContextXml); // D:\dev\workspace-neno3\tomcat85\conf\Catalina\localhost\context.xml.default
```
如存在，则通过 digester 解析处理之

如果有 context.configFile， 则同样处理
####  ContextConfig beforeStart() 处理
setStateInternal(LifecycleState.STARTING_PREP, null, false); 
StandardContext 开始 start 时，通过上述逻辑，通知 ContextConfig 做其自身的 beforeStart() 处理 
其所做逻辑比较简单，即：
```
fixDocBase();
antiLocking();
```
fixDocBase处理： 这里获取
```
File appBase = host.getAppBaseFile();   // D:\dev\workspace-neno3\tomcat85\webapps
String docBase = context.getDocBase();  // jack
```
然后处理 war, dir 等逻辑，最终  context.setDocBase(docBase); // jack

### 2.4.3 hostconfig.deployDirectory(cn, dir) 之 StandardContext.start 处理  
进入 StandardContext，其处理步骤如下：
```
startInternal() {
  setResources(new StandardRoot(this)); // 见 步骤1  
  resourcesStart();  // 步骤2
  WebappLoader webappLoader = new WebappLoader(getParentClassLoader());  // 步骤3
  standardContext.loader = webappLoader; 
  postWorkDirectory(); // 步骤4
  ((Lifecycle) loader).start(); // 步骤5
  fireLifecycleEvent(Lifecycle.CONFIGURE_START_EVENT, null); // 步骤6，触发 ContextConfig.configureStart()处理
}
```
#### 步骤1、 setResources(new StandardRoot(this));
这里 StandardRoot，其代表对 [Resource](https://tomcat.apache.org/tomcat-8.5-doc/config/resources.html) 的组织。包括：
```
// Resources defined by the <PreResource> element in the web application's context.xml. Resources will be searched in the order they were specified.
allResources.add(preResources);
// The main resources for the web application - i.e. the WAR or the directory containing the expanded WAR
allResources.add(mainResources);
allResources.add(classResources);
// Resource JARs as defined by the Servlet specification. JARs will be searched in the order they were added to the ResourceRoot.
allResources.add(jarResources);
// Resources defined by the <PostResource> element in the web application's context.xml. Resources will be searched in the order they were specified.
allResources.add(postResources);
```
这些 resources 类型可以为: `WebResourceSet`，`JarWarResourceSet`，`WarWarResourceSet`，`JarResourceSet`，`FileResourceSet`，`DirResourceSet`等，其中 WebResourceSet继续关系如下：

![](https://github.com/duoduop/tomcat/blob/master/docs/pic/webresourceset.png)

一般用默认 resources 就够了，如WEB项目会找 WEB-INF/classes， WEB-INF/lib 等。

一般情况，得到的 resource 会跟一个 cache 关联，缓存起来。如Catalina:type=WebResourceRoot,host=localhost,context=/jack,name=Cache 


#### 步骤2 StandardRoot 对  allResources 处理
* **创建mainResources**  
默认情况下 mainResources 资源位置
```
protected WebResourceSet createMainResourceSet() {
        String docBase = context.getDocBase();

        WebResourceSet mainResourceSet;
        if (docBase == null) {
            mainResourceSet = new EmptyResourceSet(this);
        } else {
            File f = new File(docBase);
            if (!f.isAbsolute()) {
                f = new File(((Host)context.getParent()).getAppBaseFile(), f.getPath());
            }
            if (f.isDirectory()) {
                // base = D:\dev\workspace-neno3\tomcat85\webapps\jack
                // webAppMount = ""
                mainResourceSet = new DirResourceSet(this, "/", f.getAbsolutePath(), "/");
            } else if(f.isFile() && docBase.endsWith(".war")) {
                mainResourceSet = new WarResourceSet(this, "/", f.getAbsolutePath());
            } else {
                throw new IllegalArgumentException(
                        sm.getString("standardRoot.startInvalidMain",
                                f.getAbsolutePath()));
            }
        }

        return mainResourceSet;
    }
```
* **设置Manifest**  
```
if not classResources {
   if (getWebAppMount().equals("")) {
            // Look for a manifest --> D:\dev\workspace-neno3\tomcat85\webapps\jack\META-INF\MANIFEST.MF
            File mf = file("META-INF/MANIFEST.MF", true);
            if (mf != null && mf.isFile()) {
                try (FileInputStream fis = new FileInputStream(mf)) {
                    setManifest(new Manifest(fis));
                } catch (IOException e) {
                    log.warn(sm.getString("dirResourceSet.manifestFail", mf.getAbsolutePath()), e);
                }
            }
        }
}
```
* **processWebInfLib**
```
private void processWebInfLib() {
        // 列出 /WEB-INF/lib下所有 jars
        WebResource[] possibleJars = listResources("/WEB-INF/lib", false);

        for (WebResource possibleJar : possibleJars) {
            if (possibleJar.isFile() && possibleJar.getName().endsWith(".jar")) {
                //例如：base = D:\dev\workspace-neno3\tomcat85\webapps\jack\WEB-INF\lib\hibernate-validator-5.3.4.Final.jar
                //webAppMount = /WEB-INF/classes
                createWebResourceSet(ResourceSetType.CLASSES_JAR, "/WEB-INF/classes", possibleJar.getURL(), "/");
            }
        }
    }
```

**针对 servlet 3.0+ 还要考虑根据是否配置对 /WEB-INF/classes/META-INF/resources 处理**

#### 步骤3、 实例化 WebappLoader (sharedLoader)
WebappLoader 用于加载每个 project 的资源，其类定义如下：
```
    //The class loader being managed by this Loader component.
    private WebappClassLoaderBase classLoader = null;

    // The Context with which this Loader has been associated. 
    private Context context = null;

    //The "follow standard delegation model" flag that will be used to configure our ClassLoader.
    private boolean delegate = false;

    /**
     * The Java class name of the ClassLoader implementation to be used.
     * This class should extend WebappClassLoaderBase, otherwise, a different
     * loader implementation must be used.
     */
    private String loaderClass = ParallelWebappClassLoader.class.getName();

    // The parent class loader of the class loader we will create.
    private ClassLoader parentClassLoader = null;

    public WebappLoader(ClassLoader parent) {
        super();
        this.parentClassLoader = parent;
    }
```
#### 步骤4 postWorkDirectory(); 
```
  StandardContext.workDir = work\Catalina\localhost\jack

    /**
     * The ServletContext implementation associated with this Context.
     */
    protected ApplicationContext context = null;
    
    StandardContext.context = new ApplicationContext(this);
```
这里 `ApplicationContext ... implements javax.servlet.ServletContext` 类图如下：

![](https://github.com/duoduop/tomcat/blob/master/docs/pic/applicationcontext.png)

可以看出`ApplicationContext`与我们常见的 web.xml 里 servlet、filter、linstener 结合在一起了。   
`ApplicationContext` 构造函数为：
```
 public ApplicationContext(StandardContext context) {
        super();
        this.context = context;
        this.service = ((Engine) context.getParent().getParent()).getService();
        this.sessionCookieConfig = new ApplicationSessionCookieConfig(context);

        // Populate session tracking modes
        populateSessionTrackingModes();
    }
```
有了 ApplicationContext context 后， 做如下设置：
```
StandardcContext.context = context;
StandardcContext.setAttribute(ServletContext.TEMPDIR, dir);
StandardcContext.setAttributeReadOnly(ServletContext.TEMPDIR);
```
#### 步骤5 ((Lifecycle) loader).start(); 即: WebappLoader.startInternal()
首先，创建 `classloader = createClassLoader();`
```
private WebappClassLoaderBase createClassLoader() throws Exception {
        // private String loaderClass = ParallelWebappClassLoader.class.getName();
        Class<?> clazz = Class.forName(loaderClass);
        WebappClassLoaderBase classLoader = null;

        if (parentClassLoader == null) {
            parentClassLoader = context.getParentClassLoader();
        }
        Class<?>[] argTypes = { ClassLoader.class };
        Object[] args = { parentClassLoader };
        Constructor<?> constr = clazz.getConstructor(argTypes);
        classLoader = (WebappClassLoaderBase) constr.newInstance(args);

        return classLoader;
    }
```
这里，classloader ParallelWebappClassLoader 继承关系图如下：

![](https://github.com/duoduop/tomcat/blob/master/docs/pic/parallelwebappclassloader.png)

调用关系：
```
    public ParallelWebappClassLoader(ClassLoader parent) {
        super(parent);  // parent = sharedLoader
    }
====> 
    protected WebappClassLoaderBase(ClassLoader parent) {

        super(new URL[0], parent);

        ClassLoader p = getParent();
        if (p == null) {
            p = getSystemClassLoader();
        }
        this.parent = p;  // sharedLoader，即 java.net.URLClassLoader@3419866c

        ClassLoader j = String.class.getClassLoader();
        if (j == null) {
            j = getSystemClassLoader();
            while (j.getParent() != null) {
                j = j.getParent();
            }
        }
        this.javaseClassLoader = j;  // sun.misc.Launcher$ExtClassLoader@17d0685f

        securityManager = System.getSecurityManager();
        if (securityManager != null) {
            refreshPolicy();
        }
    }
===> 
public URLClassLoader(URL[] urls, ClassLoader parent) {
        super(parent);
        // this is to make the stack depth consistent with 1.1
        SecurityManager security = System.getSecurityManager();
        if (security != null) {
            security.checkCreateClassLoader();
        }
        ucp = new URLClassPath(urls);
        this.acc = AccessController.getContext();
    }
===> 
protected SecureClassLoader(ClassLoader parent) {
        super(parent);
        // this is to make the stack depth consistent with 1.1
        SecurityManager security = System.getSecurityManager();
        if (security != null) {
            security.checkCreateClassLoader();
        }
        initialized = true;
    }
===>
protected ClassLoader(ClassLoader parent) {
        this(checkCreateClassLoader(), parent);
    }
===> 
private ClassLoader(Void unused, ClassLoader parent) {
        this.parent = parent;
        if (ParallelLoaders.isRegistered(this.getClass())) {
            parallelLockMap = new ConcurrentHashMap<>();
            package2certs = new ConcurrentHashMap<>();
            domains =
                Collections.synchronizedSet(new HashSet<ProtectionDomain>());
            assertionLock = new Object();
        } else {
            // no finer-grained lock; lock on the classloader instance
            parallelLockMap = null;
            package2certs = new Hashtable<>();
            domains = new HashSet<>();
            assertionLock = this;
        }
    }
```
接着，设置 classLoader 即 servletContext 属性值
classLoader.setResources(context.getResources());
classLoader.setDelegate(this.delegate);

// Configure our repositories
setClassPath(); // 设置 context attribute 的 org.apache.catalina.jsp_classpath 属性值为 `sharedLoader + appLoader + extLoader` 的字符串拼接

然后， 执行 `((Lifecycle) classLoader).start();` ，主要用于设置
```
WebResource classes = resources.getResource("/WEB-INF/classes");
localRepositories.add(classes.getURL());

WebResource[] jars = resources.listResources("/WEB-INF/lib");
for (WebResource jar : jars) {
  localRepositories.add(jar.getURL());
}
```

最终，得到 WebappLoader 信息如下: 
  
![](https://github.com/duoduop/tomcat/blob/master/docs/pic/WebappLoader.png)
![](https://github.com/duoduop/tomcat/blob/master/docs/pic/ParallelWebappClassLoader2.png)  

其中 
```
ParallelWebappClassLoader.ucp.path=[]
ParallelWebappClassLoader.localRepositories=[file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/classes/, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/classmate-1.3.3.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/hibernate-validator-5.3.4.Final.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/jackson-annotations-2.8.0.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/jackson-core-2.8.7.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/jackson-databind-2.8.7.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/jboss-logging-3.3.0.Final.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/jcl-over-slf4j-1.7.24.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/jul-to-slf4j-1.7.24.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/log4j-over-slf4j-1.7.24.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/logback-classic-1.1.11.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/logback-core-1.1.11.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/slf4j-api-1.7.24.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/snakeyaml-1.17.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-aop-4.3.7.RELEASE.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-beans-4.3.7.RELEASE.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-boot-1.5.2.RELEASE.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-boot-autoconfigure-1.5.2.RELEASE.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-boot-starter-1.5.2.RELEASE.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-boot-starter-logging-1.5.2.RELEASE.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-boot-starter-web-1.5.2.RELEASE.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-context-4.3.7.RELEASE.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-core-4.3.7.RELEASE.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-expression-4.3.7.RELEASE.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-web-4.3.7.RELEASE.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-webmvc-4.3.7.RELEASE.jar, file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/validation-api-1.1.0.Final.jar]
```

#### 步骤6 fireLifecycleEvent(Lifecycle.CONFIGURE_START_EVENT, null);   
这步通过 state=CONFIGURE_START_EVENT 触发 ContextConfig.configureStart()处理
```
protected synchronized void configureStart() {
   webConfig();
}
```

其中 webConfig 代码处理逻辑如下：
```
// 扫描适用于Web应用程序的web.xml文件，并使用规范中定义的规则进行合并。 对于全局web.xml文件，其中存在重复的配置，最具体的级别获胜。 即应用程序的web.xml优先于主机级别或全局web.xml文件。
protected void webConfig() {
    WebXmlParser webXmlParser = new WebXmlParser(context.getXmlNamespaceAware(), context.getXmlValidation(), context.getXmlBlockExternal());
    Set<WebXml> defaults = new HashSet<>();

    // 通过 digester 对象，将 D:/dev/workspace-neno3/tomcat85/conf/web.xml 解析成 WebXml() 对象
    defaults.add(getDefaultWebXmlFragment(webXmlParser));

    // Parse context level web.xml
    // 处理 /dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/web.xml，将其转换为 WebXml()对象
    InputSource contextWebXml = getContextWebXmlSource();
    if (!webXmlParser.parseWebXml(contextWebXml, webXml, false)) {
       ok = false;
    }
    // 步骤1.识别应用程序和容器提供的所有JAR。 如果任何应用程序JAR具有一个web-fragment.xml，那么它将在此处被解析。 对于容器提供的JAR，web-fragment.xml文件将被忽略。
    Map<String,WebXml> fragments = processJarsForWebFragments(webXml, webXmlParser);

    // Step 2. Order the fragments.
    Set<WebXml> orderedFragments = null;
    orderedFragments = WebXml.orderWebFragments(webXml, fragments, sContext);

    // Step 3. Look for ServletContainerInitializer implementations
    processServletContainerInitializers(); // 见步骤 6.1

    // step 4. 对 `/WEB-INF/classes` 的 class， 处理 `@WebServlet, @WebFilter, @WebListener`
    WebResource[] webResources = context.getResources().listResources("/WEB-INF/classes");
    for (WebResource webResource : webResources) {
      processAnnotationsWebResource(webResource, webXml, webXml.isMetadataComplete(), javaClassCache);
    }

    // step 5. 对所有 jars， 处理
    processAnnotations(orderedFragments, webXml.isMetadataComplete(), javaClassCache);

    // step 6. Merge web-fragment.xml files into the main web.xml
    ok = webXml.merge(orderedFragments);

    // Step 7. Apply global defaults
            // Have to merge defaults before JSP conversion since defaults
            // provide JSP servlet definition.
            webXml.merge(defaults);

            // Step 8. Convert explicitly mentioned jsps to servlets
            if (ok) {
                convertJsps(webXml);
            }

            // Step 9. Apply merged web.xml to Context
            if (ok) {
                configureContext(webXml);
            } 
｝
```
* 步骤6.1: processServletContainerInitializers()
```
WebappServiceLoader<ServletContainerInitializer> loader = new WebappServiceLoader<>(context);
// 查找所有包含文件 META-INF/services/javax.servlet.ServletContainerInitializer 的 jars，其类型为： ServletContainerInitializer.class
// 找到的例子： 
// jar:file:/D:/dev/workspace-neno3/tomcat85/lib/jasper.jar!/META-INF/services/javax.servlet.ServletContainerInitializer 
      --> org.apache.jasper.servlet.JasperInitializer
// jar:file:/D:/dev/workspace-neno3/tomcat85/lib/tomcat-websocket.jar!/META-INF/services/javax.servlet.ServletContainerInitializer 
      --> org.apache.tomcat.websocket.server.WsSci
// jar:file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/logback-classic-1.1.11.jar!/META-INF/services/javax.servlet.ServletContainerInitializer 
      --> ch.qos.logback.classic.servlet.LogbackServletContainerInitializer
// jar:file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/lib/spring-web-4.3.7.RELEASE.jar!/META-INF/services/javax.servlet.ServletContainerInitializer 
      --> org.springframework.web.SpringServletContainerInitializer
detectedScis = loader.load(ServletContainerInitializer.class);
```
以 `ServletContainerInitializer`为例，其代码如下：
```
@HandlesTypes(WebApplicationInitializer.class)
public class SpringServletContainerInitializer implements ServletContainerInitializer {
   public void onStartup(Set<Class<?>> webAppInitializerClasses, ServletContext servletContext) throws ServletException {
	List<WebApplicationInitializer> initializers = new LinkedList<WebApplicationInitializer>();
        if (webAppInitializerClasses != null) {
		for (Class<?> waiClass : webAppInitializerClasses) {
			// Be defensive: Some servlet containers provide us with invalid classes, no matter what @HandlesTypes says...
			if (!waiClass.isInterface() && !Modifier.isAbstract(waiClass.getModifiers()) &&
						WebApplicationInitializer.class.isAssignableFrom(waiClass)) {
				try {
					initializers.add((WebApplicationInitializer) waiClass.newInstance());
				} catch (Throwable ex) {
					throw new ServletException("Failed to instantiate WebApplicationInitializer class", ex);
				}
			}
		}
	}

	if (initializers.isEmpty()) {
		servletContext.log("No Spring WebApplicationInitializer types detected on classpath");
		return;
	}

	servletContext.log(initializers.size() + " Spring WebApplicationInitializers detected on classpath");
	AnnotationAwareOrderComparator.sort(initializers);
	for (WebApplicationInitializer initializer : initializers) {
		initializer.onStartup(servletContext);
	}
    }
}
```
WebApplicationInitializer 子类有

![](https://github.com/duoduop/tomcat/blob/master/docs/pic/webapplicationinitializer.png)

其中，`SpringBootServletInitializer` 正是 SpringBoot 的扩展点

**以 SpringBoot 为例，看看 Tomcat 怎么加载一个 project 的 class**
1. 定义 `public class ServletInitializer extends SpringBootServletInitializer `
2. 加载代码 `clazz = Introspection.loadClass(context, className);`
3.  loadClass 代码即
```
public static Class<?> loadClass(Context context, String className) {
        ClassLoader cl = context.getLoader().getClassLoader();
        Log log = context.getLogger();
        Class<?> clazz = null;
        try {
            clazz = cl.loadClass(className);
        } catch (ClassNotFoundException | NoClassDefFoundError | ClassFormatError e) {
            log.debug(sm.getString("introspection.classLoadFailed", className), e);
        } catch (Throwable t) {
            ExceptionUtils.handleThrowable(t);
            log.debug(sm.getString("introspection.classLoadFailed", className), t);
        }
        return clazz;
    }
```
这里 cl 即自定义的 ParallelWebappClassLoader
4. 上述 clazz=cl.loadClass(className)  即   
```
WebappClassLoaderBase ==>
@Override
    public Class<?> loadClass(String name) throws ClassNotFoundException {
        return (loadClass(name, false));
    }
```
这里首先会查找是否已经实例化，如果已实例化，则直接返回，如果未实例化，则：  
根据 `WebappClassLoaderBase.javaseClassLoader(即 extClassload)`先加载 className，如可以，则说明是JVM自身的class，返回。如不可以加载，即找不到，则：   
`clazz = findClass(name);`
即查看 `/WEB-INF/classes` 下的 resource: `/WEB-INF/classes/com/saysayduo/sample/ServletInitializer.class`,如果存在，则：
```
// packageName: com.saysayduo.sample
// manifest: 
// codeBase: file:/D:/dev/workspace-neno3/tomcat85/webapps/jack/WEB-INF/classes/
definePackage(packageName, manifest, codeBase);
```
最终看到真正加载 class 的地方：
```
// byte[] binaryContent = resource.getContent();
clazz = defineClass(name, binaryContent, 0, binaryContent.length, new CodeSource(codeBase, certificates));
```
其调用关系如图：

![](https://github.com/duoduop/tomcat/blob/master/docs/pic/loadaclass.png)
