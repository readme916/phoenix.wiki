

1. detail的data中，自动注入一个属性currentUserCanDo，里面是当前用户可以操作的动作列表
2. 如果是logEntity，自动注入一个属性logs，所有历史操作记录
3. 如果是LogEntity，自动注入一个groupFiles，会把上传的文件按上传时的动作名分组返回
4. 如果是StateMachineEntity，自动注入一个stateActFlow，工作流的时光轴，stateActFlow中的state和act，如果已经完成，会自动注入一个done=true的属性，否则没有
5. 查询条件中必须包含id=