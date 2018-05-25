
## 系统设置的核心模型，必须完全理解
详细解释act内部各种字段的用途

 1. actGroup ：动作分组。主要为了显示用
 2. listVisable：列表页可见
 3. detailVisable：详细页可见
 4. targetState：目标状态。当实体是statemachine的情况下，如果这个动作引起状态的迁移，需要设置目标状态。如果非状态机实体，本设置无效
 5. allCan，creatorCan，managerCan，memberCan，departmentCan，subscriberCan：对应url里的mode权限
 6. 通知是由动作触发的
 7. 查看系统里正在执行的通知，访问：/quartz
 8. cancelOtherNotice 是否取消其他正在等待执行的可取消通知
 9. actNotices 动作上设置的通知，一对多关系

预设七种动作（create，update，delete，detail，list，group，tree）
集合动作 （create，list，tree，group）
单体动作（其他动作）
集合动作的执行权限，由角色权限判断
单体动作的执行权限，由访问模式和实体是否状态机共同判断
关于动作的权限，详见[[权限和{mode}的详细解释]]