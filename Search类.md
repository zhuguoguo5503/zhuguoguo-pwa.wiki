### 搜索历史
```
{
	"data": {
		"userID": 1
		},
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
	},
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0701
	},
	"status": "warning",
	"key": "timestamp + md5"
}
```
2. 验证url.self是否相同。如果不同。
```
{
	"data": {
		"msg": "请求失败!",
		"msgCode": 0702
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检测用户是否已经登录，没有登录则提示登录




成功
```
{
	"data": {
		"history": [
			""，
			""，
			""，
			""
			]
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```
