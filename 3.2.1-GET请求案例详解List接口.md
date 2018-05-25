- fields不填默认为*，添加字段后会只返回添加的
- *代表所有的简单的属性，对象属性必须手动指定
``` 
http://localhost/entity/example/list?fields=*
http://localhost/entity/example/list?fields=id,score,createdAt
返回的内容不同
建议需要什么字段和属性，手动写fields，节约服务器和网络资源，加快load时间
``` 

- 排序不填方向默认是asc
- 排序可以多个，且有先后顺序

```
http://localhost/entity/example/list?fields=logs&sort=score&sort=logs.createdAt

//先按example的score 的asc排序，再按logs的createdAt的asc排 


http://localhost/entity/example/list?fields=logs&sort=logs.createdAt,asc&sort=score,desc

//先按logs的createdAt的asc排 ,再排本身的score的desc排

 两次返回结果不同
``` 

- fields可以是普通属性，可以是对象，可以是对象的对象

``` 
http://localhost/entity/entityManager/list?fields=*
http://localhost/entity/entityManager/list?fields=*,states,acts
http://localhost/entity/entityManager/list?fields=*,states.acts,acts

//逐级递进
``` 

- 筛选项（后面所有不在fields里面的参数，不包括sort，page，size）
-  __筛选条件可以任意组合__ 

等于
	
``` 
http://localhost/entity/example/list?score=77
http://localhost/entity/example/list?score=77&createdBy.id=1
//用户1创建的，成绩等于77的
``` 
不等于
	
``` 
http://localhost/entity/example/list?score!=77
http://localhost/entity/example/list?createdBy.id!=1

``` 
大于和小于

``` 
http://localhost/entity/example/list?score>=77
http://localhost/entity/example/list?score>=77&score<=100
http://localhost/entity/example/list?createdAt>=2000-12-11 12:00:00
http://localhost/entity/example/list?createdAt<=2000-12-11 12:00:00
http://localhost/entity/example/list?score>=77&id<=10
http://localhost/entity/example/list?fields=*,createdBy&score>=70&createdBy.id<=1
``` 

like查询

``` 
http://localhost/entity/example/list?name~=a
//name里面包括a的（数据库%a%）
http://localhost/entity/example/list?createdBy.username~=a
//创建人的名字里面有a的
``` 
in 查询
``` 
http://localhost/entity/example/list?id@=1,2,3
http://localhost/entity/example/list?createdBy.id@=1,2,3,4
``` 

补充查询，并集（不要单独使用，需要配合其他条件，否则会全查询）

``` 
http://localhost/entity/example/list?id$=1&name~=b（名字里面有b的，外加id=1的）
http://localhost/entity/example/list?id$=1,3&name~=b（名字里面有b的，外加id = 1或3的）
http://localhost/entity/example/list?id@=1,2,3&createdBy.id$=1,2&score$=77,88
 （id等于1,2,3的，外加创建人id为1或2，外加score为77或88）
``` 
