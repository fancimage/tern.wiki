#View 视图
* tern默认采用freemarker模板，Controller寻找模板的规则可参见[Controoler控制器](Controller)中的说明
* freemarker模板文件需存放在WEB-INF/views目录下
* 在模板页面中，可以访问的数据/变量如下  

| 模板中的变量引用  | 得到的结果                 |  
| --------------  |---------------------------|    
| ${val}           | == request.getAttribute("val") |  
| ${session.val}   | == session.getAttribute("val") |
| ${params.val}    | == request.getParameter("val") | 
| ${app.val}       | == application.getAttribute("val") |
| ${HOME}          | 结果为web app的根目录路径        |
| ${URL}           | 结果为当前HTTP请求的URL路径      |  

# tern-ui库中提供的freemaker指令
在模板中访问的以下指令，都是在名为tern的名称空间下；如block指令完整访问名称为@tern.block。
* @block与@override
  常用于模板之间的继承，假设模板B继承了模板A，则A中使用@block定义的块，可以在B中使用@override进行重写。具体示例可参见tern-iap工程中WEB-INF/view/model/index.html，该模板#include了WEB-INF/view/layout/list.html。这两个指令方便了模板之间的复用。    
  在list.html中定义了下面的块：
  
        <@tern.block name="grid-detail">
	       <p>列表的各行数据。</p>
        </@>
  
  在index.html对其进行了重写：
  
        <@tern.override name="grid-title">
            <tr class="info">
               <th><input name="cb_all" id="cb_all" type="checkbox"/></th>
               <#foreach col in columns>
                  <#if !col.id>
                      <th>${col.caption}</th><#assign colcount=colcount+1>
                  </#if>
               </#foreach>
               <th>操作</th>
            </tr>
       </@>
       <#include "/layout/list.html">
  
* @query与@search
  这两个指令以RecordSet类型数据为数据源，可以在页面中使用@query定义对RecordSet的分页、排序，使用@search定义对RecordSet的搜索界面和条件，如下的示例：
  
        <@tern.query name="query" source=records pagesize=2 class="form-inline">
            <@tern.search name="clsID" caption="种类" operator="="/>
            <@tern.search name="name"/></li>
            <@tern.search name="age" options=[["3岁以下","age<3"],["3岁到5岁","age>=3 and age<=5"],["5岁之上","age>5"] ] />
            <button class="btn" id="btnSearch">查询</button>
        </@>
    
  在[Model模型](Model)章节我们给出的pet模型定义，clsID字段属于petclass这一relations的映射字段，因此上例中的第一个@search会展示出一个下拉选择框，用户可选择宠物的种类来搜索；第三个@search的options字段限定了用户的选择范围，因此也会展示出一个下拉选择框。
* @field
  该指令以Record类型数据为数据源，用于在页面中显示一个字段：    
  
        <@tern.field name="clsID" data=record readonly=false/>   <!--会显示为一个下拉框-->
        <@tern.field name="birthday" data=record />              <!--会显示成为一个日期/时间的选择器-->
        
  @field指令的最大作用就是能够依据Model中字段的定义，提供不同的HTML控件用以字段的编辑；当然，如果readonly字段指示为true，则只会在页面中显示出该字段的值。
  
* @form
  该标签也是以Record类型数据为数据源，可以单独使用，也可与@field指令配合使用（@field作为@form的子指令存在）。
  如下是最简易的使用方式：
  
        <@tern.form id="editFrm" record=record/>
        
  仍以record为pet类型模型为例，上面的指令可以生成一张完整的可编辑表单，在模型中定义的所有字段都会显示出来，并且按照数据类型的不同显示出不同的编辑控件。@form指令也支持readonly属性，指定为true，则只是生成一个只读的界面。
  
  为了显示更为个性化的表单，也可自定义表单：
  
        <@tern.form id="editFrm" record=record auto=false>
            <fieldset>
                <div class="control-group">
                    <label class="control-label">种类</label>
                    <div class="controls">          	
                        <@tern.field name="clsID" />
                    </div>
                </div>
                <div class="control-group">
                    <label class="control-label">名字</label>
                    <div class="controls">          	
                        <input name="name" type="text" placeholder="名字…" value="${(record.name)!}">
                    </div>
                </div>
                <div class="control-group">
                    <label class="control-label">年龄</label>
                    <div class="controls">    
                        <@tern.field name="age" readonly=true />
                    </div>
                </div>
            </fieldset>
        </@>
  
