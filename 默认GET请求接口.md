
## GET请求的URL解释

``` 
GET http://localhost/entity/{entity}/{act}/{mode}?page=0&size=20&sort=sortNumber,asc&fields=*
GET http://localhost/entity/{entity}/{act}
``` 
 __不写mode参数， mode = all__ 

### URL中的保留关键字
page，size，fields，sort，group，order有特殊用途，无法作为字段属性

- page：页码，默认从0开始
- size：每页显示的行数
- fields：返回的字段和对象，*表示这个对象的所有普通字段，不同的字段用,分隔
- sort：可以有多个排序，格式为sort=name,asc&sort=number,desc&sort=userInfo.address,asc
- group：分组显示的时候，group=key 或者group=domain.key，表示按什么分组，只能有一个group，不支持多group

### URL中{}变量的解释

 1. 固定的部分：http://domain/entity/ 
 2. {entity} ： 实体的名字，与数据库中entity_manger中的name对应，里面的实体都是可以通过这个接口访问到的
 3. {act}：接口返回的模型视图
 
- 单体动作 detail

			- detail，返回一个对象
		
- 集合动作 list，tree，group 

			- group，返回一个Map，key为group列的值，value为一个list
			- list，最通用的访问，以列表方式返回
			- tree，返回多根树，实体必须实现TreeNode接口
	
 4. {mode}：访问模式：all，creator，department，member，manager，subscriber

		- all，所有实体，需要权限
		- creator，我创建的实体
		- department，我部门的实体
		- member，我是成员的实体
		- manager，我管理的实体
		- subscriber，我订阅的实体


 ### 权限控制


- 集合动作 list tree group


1. 使用角色权限控制，后面的mode是集合的范围
2. 例如：entity/example/list/department，会判断你的角色是否有example的list权限，如果通过，会根据筛选项，把你部门的example列出来


- 单体动作 detail

1. 使用mode控制权限
2. 不填或者all，会用你的角色权限来判断是否能访问这个实体
3. 例如：/entity/example/update/creator,首先你要是这个实体的creator，然后本实体的update动作本身要允许creator操作，两个条件都要符合
4. 同理其他mode



	
 

 