

 1. 支持排序，所以group key是可以有序的
 2. 支持筛选和排序所有功能
 3. 参数中必须包含group


``` 
http://localhost/entity/state/group?rows=5000&sort=sortNumber,desc&group=code

http://localhost/entity/state/group?fields=entityManager&group=entityManager.name
``` 
group的key如果是个复合对象，第一个参数不能是list，只能是单个对象

 