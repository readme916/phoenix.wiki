
- delayType    IMMEDIATELY,DELAY 枚举类型
- delayTime  延时通知的时间，单位秒
- canBeCancelled  是否能被取消，只有delay类型的通知才能取消，所以只有delay类型才生效，如果是immediately通知设置了也没用
- roleCode 通知角色
- noticeTemplate 通知所用的模板


 
- 通知分为两大类，一种是即时通知，一种是延时通知（动作执行的一段时间后再通知，单位s）
- 延时通知又分两小类：可取消的通知，不可取消的通知（canBeCancelled，默认是false，不可取消）
- 是否取消实体上已经存在的所有可取消的未发送通知，由动作的cancelOtherNotice字段决定，默认为false，如果设置为true，执行这个动作，会把实体上已经存在的所有可取消的未发通知都删除
- 通知的角色roleCode，可以是角色的code，如果实体是project类型的，也可以是"MEMBER","MANAGER","SUBSCRIBER","DEPARTMENT","CREATOR"，可以通知到项目里的成员
- 通知的内容和渠道由通知模板决定，具体请查看[[noticeTemplate模型]]
- 因为一个通知可能有多个接受者，如果某个接收者不能由这个渠道接收到消息，或者通知失败，在通知log中会把这次通知的success设置为false
