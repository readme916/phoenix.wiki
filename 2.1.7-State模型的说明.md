1. 普通实体的state属性非必须
2. 状态机的state属性必须
3. 非状态机的state属性，只是一个普通的属性，显示用，无具体用途
4. 状态可以自己在数据库中添加
5. 状态机的state_act中间表，代表状态-动作组合
6. 每个实体，预设两种状态 ，FINISHED,CREATED
7. create动作后，默认模式为CREATED，可扩展create动作修改之
