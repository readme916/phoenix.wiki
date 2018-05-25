HTTP的Header：
``` 
GET /entity/example/list/developer HTTP/1.1
Host: localhost
Content-Type: application/json
terminal: API
imei:
longitude:
latitude:

``` 


1. 所有post请求中，terminal必填，不能为空，枚举型
2. 其他的可选
3. terminal的种类包括

``` 
public enum Terminal{
	ANDROID,IOS,WXWORK_DESK,WXWORK_MOBILE,WXPUBLIC,BROWSER,ELECTRON,API
	}
``` 
