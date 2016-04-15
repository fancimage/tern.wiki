#Model数据模型
com.tern.dao包下类在[db库](db)的基础上对数据库做了进一步的封装，可满足MVC结构中对Model的要求。Model库中核心的三个类分别是Model、Record和RecordSet，分别实现了对数据模型、记录和记录集的封装。

如下的的代码，实现了查询所有宠物的功能：

    Model model = Model.from("pet");
    RecordSet records = model.query();
    
RecordSet类是Record对象的集合，可以遍历以获取每一个宠物的信息(RecordSet有延迟加载的特性，实际上，在遍历RecordSet时，才真正去执行数据库访问动作)：    
    
    for(Record r:records)
	{
		long petId = r.getId();
		String petName = r.getString("name");
        //...
	}
## Model的定义
Model的定义包括其数据表的名称、所包含的列（列名、列的数据类型等）、和其他模型的关系等信息。com.tern.dao.ModelReader（抽象类）作为模型定义的读取器，目前有3个继承该类的具体实现：DefaultModelReader、YamlModelReader、DBModelReader,分别可从数据库元数据、yaml文件、存储于数据库中的定义三个来源来建立模型的定义实例。当然，开发者也可以提供自己的ModelReader实现，并通过ModelReaderFactory来让tern使用这个实现(调用Model类的setModelReaderFactory()方法)。
* DefaultModelReader:无特别定义，参照数据库中的元数据描述
  对于简单的数据表，没有外键、不用处理枚举值等，Model类会自动从数据库中读取该表的元数据，生成Model类的实例作为该表的模型。
* YamlModelReader:在yaml文件中描述    
    
        name:     t_pet        #对应的数据表的名称
        caption:  宠物信息      #模型的显示名称--在进行UI展示的时候有用
        repr:     name         #名称字段（columns中需存在该字段）

        columns:
            - {name : petID, type : id, auto : false, caption : 宠物ID}
            - {name : name, type : string , caption : 宠物名称, nullable : false, max : 8, min : 2}
            - {name : age,  type : numeric,caption : 年龄 , max : 100,min : 1}
            - {name : price,type : numeric,caption : 价格 , scale : 2}
            - {name : clsID,type : numeric,caption : 种类}
            - {name : birthday,type : datetime,caption : 出生日期,format: "yyyy-MM-dd"}
            - {name : isHealth,type : bool,caption : 是否健康}
            - {name : sex,type : enum,caption : 性别, ref : gender}
    
        relations:
            - name: petclass       #引用的其他模型
              #ref:  t_petclass
              mode: belong
              map:                 #与引用模型的字段映射关系
                  - [clsID,clsID]

* DBModelReader:存储于数据库中的定义
  参见tern/sql/schema.sql中，定义了iap_entities、iap_columns、iap_relations、iap_relation_map这几张表，可分别用来存储Model定义、Model的列/字段定义、Model之间的关系定义、关系中的字段映射关系。
  
从yaml格式定义或存储于数据库中的定义可以看到，Model和Column都有caption之类的定义，这已经超出了Model实际所需的信息。这些信息将主要用于UI的展现中，具体详见[View视图](View)中的说明。还有，字段的type、format、max、min等定义，可用于数据的校验。

## 枚举值
   上例中，yaml文件中定义sex字段，该列的类型是enum,即枚举值，枚举值的类型是gender。枚举值类型将限定这个字段的取值范围。
   各种枚举值的具体定义，来自于tern/sql/schema.sql中定义的tn_enums表。如gender类型的枚举值，在数据库中是这样初始化的：
   
       insert into tn_enumtypes values('gender','性别');

       insert into tn_enums(eid,etype,ecode,ecaption) values(1,'gender','01','男');
       insert into tn_enums(eid,etype,ecode,ecaption) values(2,'gender','02','女');
   
   从Record中获取的枚举值列，其值的类型为NamedValue：   
   
       NamedValue value = (NamedValue)record.get("sex");
       System.out.println("gender: " + value.getName()); //如果sex字段存储的值为1，则输出"男"；若sex字段存储值为2，输出"女"
       
  枚举值不仅可以限定字段的取值范围，在UI界面中显示字段的值时，显示为对应的name值，对用户也更为友好。
   
## 引用(外键)
  上例中，pet模型中定义了关系petclass，切且petclass.clsID对应到pet.clsID字段，表现在数据库中，就是一个外键引用关系。
  
      long clsId = petRecord.getLong("clsID"); //得到pet记录的clsID字段的值
      Record petClsRecord = (Record)petRecord.getLong("petclass");  //得到petclass关系引用的记录
      if(petClsRecord.getId() == clsId)
      {
          //...,以上的判断将会成立
      }

## repr定义
   repr定义了模型的“名称字段”，如果用记录中的某一个字段来描述、表现这条记录，那就是repr指向的字段的值。pet模型定义了repr字段为name列，因此如下的判断是成立的：
   
       if(petRecord.getString("name").equals( petRecord.toString() ) )
       {
           //...以上的判断将会成立
       }
   
## 数据校验
   模型中的列定义，可以定义type、max、min,这些，将可以作为字段赋值时的校验依据。format则定义了字段值的格式化方式。
   
       String birthday = petRecord.getString("birthday");  //按定义，得到的字符串结果将是yyyy-MM-dd格式的
       
       petRecord.set("age",200); //这个赋值将会抛出ValueException异常，因为违反了age字段min=1,max=100的约束

## Record的更新与持久化

* 新增记录

         Model model = Model.from("pet");
         Record newPet = model.create(); //创建一条记录
         newPet.set("name" ,"my cat");
         newPet.set("age" ,2);
         newPet.save();                  //持久化保存到数据库
       
* 修改记录
       
         Model model = Model.from("pet");
         Record pet = model.find(1);  //从数据库中得到petID=1的宠物记录
         pet.set("name" ,"the new name");
         pet.save();                  //持久化保存到数据库
       
* 删除记录

         Model model = Model.from("pet");
         model.delete(1);  //从数据库中删除
       
  或者：
  
        Record pet = model.find(1);  //从数据库中得到petID=1的宠物记录
        pet.delete();     //从数据库中删除
       
## 其他
   * RecordSet实现了Iterable接口
     可以方便地对RecordSet进行循环迭代，也可方便地在JSTL或FreeMarker等模板中迭代。
   * Record实现了Map接口
     通过Map接口可以方便地按名称检索或设置各个字段，也可方便地在JSTL或FreeMarker等模板中访问这些字段。
