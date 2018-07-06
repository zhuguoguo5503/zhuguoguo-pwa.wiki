### 历史记录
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
	"sharer": {
		"angel": "",
		"first": "",
		"second": ""
		}，
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 7001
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
		"msgCode": 7002
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检测用户是否已经登录，没有登录则提示登录

4. 检验是否有sharer。如果有则备份，没有则跳过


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


### 搜索
```
{
	"data": {
		"search": ""
		},
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
	},
	"sharer": {
		"angel": "",
		"first": "",
		"second": ""
		}，
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 7001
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
		"msgCode": 7002
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检验是否有sharer。如果有则备份，没有则跳过




成功
```
{
	"data": {
		"preview": [
			"",
			"",
			"",
			""
			]
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```