 最重要的非空属性 “notice_channel”是个枚举类型，代表通知渠道：

``` 
SMS（短信）,MESSAGE（站内信）,WXWORK（企业微信）,WXPUBLIC（微信公众号消息模板）,EMAIL（email）,APP（app的推送）
``` 
 __一个模板，只能用一种渠道通知__ 

设置时候，前端要根据不同的渠道，切换不同的输入模型，对应数据库中相应字段



模板中内置了4个对象和一个时间字符串，方便使用，
act，entity，toUser，fromUser，time

``` 
这是一个模板例子，
动作名字：#{act.name} 
动作码： #{act.code} 
实体： #{entity.name} 
发送人给：#{toUser.username}
发送人：#{fromUser.username}
发送时间：#{time}
```
4个对象的属性可以任意选用，甚至可以属性的属性，例如可以 #{entity.createdBy.username} 


## 渠道对应的字段组
#### MESSAGE（站内信）
messageTemplate（同上文的模板例子）
#### WXWORK（企业微信消息）

wxworkAgentId（发送消息的应用id）
wxworkAgentSecret（应用秘钥）
wxworkTemplate（模板中可以加换行和a标签）
``` 
#{toUser.username}的快递已到，请携带工卡前往邮件中心领取。\n出发前可查看<a href="#{entity.url}">邮件中心视频实况</a>，聪明避开排队。
``` 
#### WXPUBLIC（微信公众号消息模板）
wxpublicTemplateId（模板id）
wxpublicTemplateContent（模板的content，由微信提供的样式）

``` 
{{result.DATA}}\n\n领奖金额:{{withdrawMoney.DATA}}\n领奖  时间:{{withdrawTime.DATA}}\n银行信息:{{cardInfo.DATA}}\n到账时间:  {{arrivedTime.DATA}}\n{{remark.DATA}}
``` 

wxpublicTemplateUrl（点击跳转的url，http://weixin.qq.com/123）
wxpublic_template_data（模板json数据，我们提供）

``` 
	{
                   "first": {
                       "value":"恭喜#{toUser.name}购买成功！",
                       "color":"#173177"
                   },
                   "keyword1":{
                       "value":"#{time}",
                       "color":"#173177"
                   },
                   "keyword2": {
                       "value":"#{entity.name}元",
                       "color":"#173177"
                   },
 		    "keyword3": {
                       "value":"#{entity.text}元",
                       "color":"#173177"
                   },
                   "remark":{
                       "value":"欢迎再次购买！",
                       "color":"#173177"
                   }
           }
``` 
#### SMS（阿里云短信模板）
aliSmsSignName（短信签名）
aliSmsTemplateCode（模板的code，与阿里云一致，SMS_116560802）
aliSmsTemplateContent
``` 
"名字:${name},代码：${code}"
``` 

aliSmsTemplateParam（模板的json参数）

``` 
	"{\"name\":\"#{entity.name}\", \"code\":\"#{act.code}\"}"
``` 