- user的department和role都是多对多关联，一个用户多部门，多角色
- user_info，OnoToOne 仅作为框架功能测试使用，无实际意义


source属性，是个枚举类型，代表用户的来源
	
``` 
	APP,WXPUBLIC,WXWORK,WEB,API
``` 

username + source 构成唯一索引