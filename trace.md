# 日志
日志是应用必不可少的一部分，尤其是运行在后台的服务器端应用。一旦应用部署在线，脱离了程序员的视线，但只有有日志，一切就还在其掌控中。目前，tern框架和应用的日志，默认都打印在WEB-INFO/tern.log中。
打印一行日志，可以按下面的方式调用com.tern.util.Trace类来实现(该样例代码来自于com.tern.web.TernWebApplication)：    

    Trace.write(Trace.Running,"Container: v%d.%d (%s),Context Path= %s",
        		context.getMajorVersion(),context.getMinorVersion(),
        		context.getClass().getName(),
        		rootPath);
                
第一个参数指定日志的级别，第二个参数指定了日志信息，这个字段可以如上通过Format格式化得到。如果在打印日志的同时要打印一场的错误堆栈，可以按下面的方式(来自于com.tern.dao.Record)，这时第二个参数指定异常对象(Throwable类型)：

    try
	{
	    ret = m.db.sql(enumSql,enumID).queryString();
	}
	catch(Exception e)
	{
		Trace.write(Trace.Error,e, "getEnumValue:");
		return null;
	}
    
建议日志打印都使用Trace类来完成，在线系统中，Trace可启用缓存来确保应用的性能不受日志打印的影响。也可以使用log4j来打印日志（在tern中并不推荐）。实际上，应用依赖的第三方库如果使用了log4j，其日志也会被定向输出到tern.log中。log4j的配置放在/WEB-INF/log4j.properties中(如果有的话)，否则默认情况下log4j打印的日志都会被输出到tern.log中(包括框架和应用所依赖的第三方库)。

应用的日志级别可以在app.yml中进行配置（详见[config配置](config)章节）。支持的日志级别如下：
* Trace.Fatal
* Trace.Error
* Trace.Running
* Trace.Warning
* Trace.Information