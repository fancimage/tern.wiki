#Controller:控制器
tern实现的是restful风格的url路由，应用要实现自己的控制器，只需继续com.tern.web.Controller类。tern框架在启动时，会自动扫描${application.src}.controllers包下的所有继承了com.tern.web.Controller的类，并建立该应用的url路由映射，因此应用再运行时的路由查找性能是有保证的。关于Controller的基本约定如下：
* controller的类名须是XxxController这样的格式，类名首字母大写
* controller的包名+类名默认作为路由路径  
  如下面的示例（源码来自于tern/testiap工程的controllers.TestController.java）    
      
      public class TestController extends Controller
      {
          public void index()
          {
    	      HttpStream out = getStream();
    	
    	      out.append("Hello")
    	         .append(" ")
    	         .append("World!");
          }
    
          public void page1()
          {
    	      int i=10;
    	      i++;
    	      Trace.write(Trace.Information, "page1--result:%d", i);
    	
    	      session.setAttribute("val", "很高兴！");
    	      request.setAttribute("val", "greate!");
          }
      }  
  这样，/test这个http请求路径将被路由到上面的index方法来处理(index方法是Controller的默认方法)；而/test/page1则会触发调用page1()方法。
* 可以对contoller类使用@Route修饰来指定路由路径  
  例如下面的代码片段：
      
      @Route("/service/%sid/process/*")
      public class ProcessController extends Controller
      {	
	      private int sid;
	
	      public String index()
	      {
		      Service service = Service.getService(sid);
		      if(null == service)
		      {
			      throw new ActionException( String.format("Service(%d) does not exists.", sid));
		      }
	      ...
   这样，类似于/service/1/process这样的请求将被分配到上述index()方法来处理。
* 名为HomeController的控制器类是应用或包下的默认控制器；
