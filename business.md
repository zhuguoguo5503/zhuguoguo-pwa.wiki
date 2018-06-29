## 创建商铺（未写完）
```
{
	"data": {
		"storeName": "",
		"image": [
			"",
			"",
			"",
			""
		],
		"phone": "",
		"address": "",
		"position": "",
		"intro": "xxx",
		"notice": "xxx",
		"sales": [
			"",
			"",
			"",
			""
		],
		"opening": "08:00",
		"closing": "17:00",
		"linkmanName":"",
		"linkmanPhone":"",
		"catalog": "",
		"subCatalog": ""
	},
	"position": "",

	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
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
		"msgCode": 201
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
		"msgCode": 202
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过


4.检测店铺名字是否为空——店铺名字为空
```
{
	"data": {
		"msg": "店铺名字不能为空!",
		"msgCode": 251
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
5.检测店铺地址是否为空——店铺地址为空
```
{
	"data": {
		"msg": "店铺地址不能为空!",
		"msgCode": 252
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
6.检测店铺位置信息——店铺位置信息未选择
```
{
	"data": {
		"msg": "请选择店铺位置信息",
		"msgCode": 253
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
7.



成功：
```
{
	"data": {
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

