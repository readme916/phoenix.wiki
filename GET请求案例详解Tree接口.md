
1. Tree接口，扩展了list接口的功能， 可使用排序
2. 返回一个多根树型列表
3. 每个node，会自动组装children，按层级返回
4. 实体必须实现TreeNode接口
5. 返回size最好定大一点，例如5000，否则默认只有20条
6. 如果使用筛选条件，可能会有中间层断开，最后不能形成连续树的情况，例如1->2->3，有层级关系，如果筛选出来只有1和3，那会认为是两个根，不会把3放到1的children里
``` 
http://localhost/entity/department/tree?size=5000&sort=id,asc
``` 
