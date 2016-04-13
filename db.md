# 数据库db
tern中进行的数据库操作，连接来自于app.yml中database的配置。通常情况下，应用只会配置一个数据库，这时，可以直接使用com.tern.db.db类中提供的一系列方法来进行数据库的操作，如下样例：    

    DataTable dt = db.table("OS_PROPERTYENTRY")
                     .select("ITEM_KEY")
	                 .where("GLOBAL_KEY=? AND ITEM_KEY LIKE ? AND (?=0 or ITEM_TYPE=?)" , globalKey , prefix+"%",type,type)
                     .query();
                     
db类对jdbc进行了封装，简化了数据库的访问。不仅如此，db提供的接口是一种“链式”的风格，接近于描述式的方式，能让人更容易地理解。如上，db.table()意为去检索一张数据表，本例中是“OS_PROPERTYENTRY”,select()指明了检索的具体字段（如果不指定的话，就默认检索全部字段），where()则限定了过滤条件，同时支持jdbc式的以?占位的参数;query()则指最终要求是返回一个DataTable的对象，其后通过访问DataTable对象就可得到检索的结果。tern会将以上的调用转换成具体的SQL并执行，调用者并不用关系具体的数据库类型。
检索结果除了能返回为DataTable对象，还支持以下的方式(详见com.tern.db.AbstractQuery中的定义)：
* List<T> query(RowMapper<T> mapper)；如：    
      
        List<String> list = db.table("OS_PROPERTYENTRY").select("ITEM_KEY")
			  .where("GLOBAL_KEY=? AND ITEM_KEY LIKE ? AND (?=0 or ITEM_TYPE=?)" , globalKey , prefix+"%",type,type)
			  .query(new com.tern.db.RowMapper<String>(){
				         @Override
				         public String map(ResultSet rs, int rowNum) throws SQLException 
				         {
					         return rs.getString(1);
				         }				  
			  });
* Set<T> querySet();
* DataRow queryOne();  //只返回第一行数据
* T queryOne(RowMapper<T> mapper); //只返回第一行数据
* Object queryObject()； //返回第一行第一列的数据，类似的接口还有queryInt()、queryString()...

开发者也可以选择直接指定SQL来执行，例如：

    DataTable dt = db.sql("select ITEM_KEY from OS_PROPERTYENTRY where GLOBAL_KEY=? and ITEM_TYPE=?" , globalKey,type).query();    
    
或者，对于参数的指定方式有所不同：
    
    DataTable dt = db.sql("select ITEM_KEY from OS_PROPERTYENTRY where GLOBAL_KEY=? and ITEM_TYPE=?")
                     .param(0, globalKey)
                     .param(1, type)
                     .query();