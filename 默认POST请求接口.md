##访问接口

``` 
POST  http://localhost/entity/{entity}/{act}/{mode}
POST  http://localhost/entity/{entity}/{act}
``` 
mode不写，默认为all

## 访问权限

- 集合动作：create 

 1. body中不允许id
 2. mode不填
 3. 使用角色权限控制

- 单体动作：update，delete，自定义动作


1. body中必须带id
2. all模式下，使用角色权限控制
3. 其他模式，根据mode控制权限
4. 例如：/entity/example/update/member,首先你要是这个实体的members，然后实体的update动作本身要允许member操作，两个条件都要符合
5. 对于实现了状态机接口的其他自定义动作，会根据当时的状态和该状态下是否允许操作该动作和你的访问模式，共同来决定是否可以操作


##提交格式

1. body数据结构要符合entity的结构
2. 实现了logEntity接口的实体，可以额外使用uploadFiles和note属性，java中用注解@Transient修饰，为可选项，如果填入会保存到对应的logs里和files里

## create

``` 
POST  http://localhost/entity/{entity}/create/{all}

{
	"text":"aaaaaaaaaaaaa",
	"score":77,
	"name":"aaaaaaaaaaaaa",
	"uploadFiles":[],
	"parent":{
		id: 2
	},
	"note":"", //操作备注
	......
}
```


 
## update（自定义动作同）

``` 
POST  http://localhost/entity/{entity}/update/{mode}

{
	"id":1,
	"text":"aaaaaaaaaaaaa",
	"score":77,
	"name":"aaaaaaaaaaaaa",
	"uploadFiles":[],
	"parent":{
		id: 2
	},
	"note":"", //操作备注
	......
}
```
## delete

``` 
POST  http://localhost/entity/{entity}/delete/{mode}

{
	"id":1
}
```

##状态转移


- 前提条件，实现了stateMachine接口
- 动作里面设置了targetState

##格式验证
- 使用hibernate的校验框架，用注解校验，与springmvc一种方式
- 直接注解在实体的字段上
- 格式校验错误，见[[返回的数据格式说明]]