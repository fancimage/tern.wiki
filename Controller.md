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
* @Route修饰中指定的路径中$s指代字符串类型，%s指代数字类型；类似[doing|active|complete|suspend]则指代可枚举的值类型(此例限定取值必须为doing、active、complete、suspend中的其中之一)。类型标识后可跟数字，如%1，表示路径的这一部分匹配到方法的第一个参数，且该参数类型为数字。类型后可跟字符串，如%Id，表示匹配到名称为id的数字型参数。参数后跟?表示是可选的参数。
* 控制器对支持的resultful方法约定如下  

| Controller方法  | 映射路径    | 默认http方法  | 意义         |  
| ----------------|:-----------|:------------:| -------------|  
| index           | /          | GET          | 请求所有数据  |
| _new            | /new       | GET          | 请求建立(新增)数据|
| create          | /create    | POST         | 提交建立(新增)的数据|
| edit            | /%1/edit   | GET          | 请求编辑数据  |
| update          | /%1/update | POST         | 提交/更新数据 |
| delete          | /%1/delete | POST         | 删除数据      |
| show            | /%1        | GET          | 请求数据的明细信息|
* 控制器方法若返回字符串，则该字符串须是指定模板的路径，否则如上面TestController.index()方法中向HttpStream对象中写入了内容，则该内容直接会成为向客户端的输出内容，如果以上两种情况都不是，则以路由路径去寻找该请求的模板。如TestController.page1()方法，对应的模板路径就是test/page1.html(模板的物理根路径在WEB-INF/views目录下)。
* tern默认采用freemarker模板，在模板页面中，可以访问的数据/变量如下  

| 模板中的变量引用  | 得到的结果                 |  
| --------------  |---------------------------|    
| ${val}           | == request.getAttribute("val") |  
| ${session.val}   | == session.getAttribute("val") |
| ${params.val}    | == request.getParameter("val") | 
| ${app.val}       | == application.getAttribute("val") |
| ${HOME}          | 结果为web app的根目录路径        |
| ${URL}           | 结果为当前HTTP请求的URL路径      |    
