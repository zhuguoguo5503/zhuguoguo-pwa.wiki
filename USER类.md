## 注册（未写完）
```
{
	"data": {
		"phone": "12345678912",
		"password": "123456",
		"passwordConfirm": "123456",
		"code": "654321",
		"authCode": "12345"
	},
	"url": {
		"self": "route"
	},
	"sharer": {
		"angel": "",
		"first": "",
		"second": ""
	},
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 101
	},
	"status": warning
	"key": "timestamp + md5"
}
```
2. 验证url.self是否相同。如果不同。
```
{
	"data": {
		"msg": "请求失败!",
		"msgCode": 102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检验是否有sharer。如果有则备份，没有则跳过

4.

















成功：
```
{
	"data":{
		"id":"456789456",
		"token":"",
		"phone":"12345678912"
		},
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
	},
	"status": "success",
	"key": "timestamp + md5"
}
```
