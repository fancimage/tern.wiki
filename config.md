# 配置
com.tern.util.config类提供了配置读取的功能，配置文件要求为yaml格式，为了配置的简单，config类要求全局只有一个yaml配置文件。    
tern web框架提供了com.tern.web.TernFilter过滤器,该过滤器不仅可处理http请求，也是web应用的启动器。TernFilter会初始化config实例，从WEB-INF/app.yml中读取配置。下面是web.xml中TernFilter的配置样例：    
    
    <filter>
		<filter-name>TernFilter</filter-name>
		<filter-class>
			com.tern.web.TernFilter
		</filter-class>
		<init-param>
		    <param-name>encoding</param-name>
			<param-value>gbk</param-value>
		</init-param>
    </filter>
    
其中encoding参数是可选的，指定了基于tern的web应用所使用的编码类型（默认是utf-8），其中app.yml也须符合该编码的要求。下面是app.yml的配置样例：    

    debug : true            #应用是否处于调试模式，在正式上线系统中，建议将其置为false;开发阶段则置为true
    encoding : utf-8        #应用的编码格式，优先级高于web.xml中TernFilter过滤器的encoding参数
    lang: zh-CN             #语言类型，用于国际化/本地相关的功能
    application:
      src : [com.tern.iap]  #web应用代码所处的package路径

    log:
      force: true           #日志是否强制打印，在生产系统中建议配置为false
      level: info           #日志的打印级别，由高到底依次为：fatal、error、running、warning、info  (不区分大小写)
      #maxFileCount: 20     #最大的日志文件个数(每个日志文件固定为最大为5M)
  
    ui:
      pagesize: 18          #ui页面中默认分页的大小
  
    server:
      maxUploadSize: 3072   #文件上传的最大大小（单位K）

    database:               #数据库连接配置，可以配置多个数据库连接，其中第一个为默认连接
      #pool: dbcp           #默认使用tern内置的数据库连接实现。在生产系统中，建议配置为dbcp(则在tomcat中会使用容器提供的BasicDataSource实现)
    
      all:      
        - dbn : oracle         #数据库类型，支持：oracle,mysql,mssql,sqlite
          ip  : 10.116.40.67   #数据库服务器地址
          db  : zxin           #数据库名称
          encoding: utf8       #数据库编码
          user: estate360      #登陆用户名
          pw  : es123          #登陆密码
          
以上也是tern webapp的典型配置，其中指定了应用的编码类型、日志、数据库连接等配置信息。具体配置的含义，见上面配置文件的注释。

通过config类的静态方法，可以获取配置项的值,如上面的pagesize配置项，代码中可以这样获取其值：
    
    config.getInt("ui.pagesize"，0);  //第二个参数为默认值
    
类似地，获取字符串类型的配置项：    

    config.getString("database.pool");
    
config类的以下几个方法，可以获取编码类型、web context根路径等：
* getEncoding()  :  获取编码类型
* getRoot()  :  获取web context根路径
* isDebug()  :  是否处于调试模式