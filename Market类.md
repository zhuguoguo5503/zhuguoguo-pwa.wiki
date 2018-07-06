## 获取果商店铺

```
{
	"data": {
		"position": "",
		"coordinates": ""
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
	},
	"key": "timestmap + md5"
}
```

1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 1001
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
		"msgCode": 1002
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过

成功：

```
{
	"data": [{
		"ID": 1,
		"name": "果商",
		"coordinates": "",
		"image": "",
		"opening": "08:00",
		"closing": "17:00",
		"recycle":"0.8¥"
	}, {
		"ID": 2,
		"name": "果商",
		"coordinates": "",
		"image": "",
		"opening": "08:00",
		"closing": "17:00",
		"recycle":"0.8¥"

	}, {
		"ID": 1,
		"name": "果商",
		"coordinates": "",
		"image": "",
		"opening": "08:00",
		"closing": "17:00",
		"recycle":"0.8¥"

	}],
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
	},
	"status": "success",
	"key": "timestamp + md5"
}
```



## 获取商家店铺

```
{
	"data": {
		"position": "",
		"coordinates": ""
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
	},
	"key": "timestmap + md5"
}
```

1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 1001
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
		"msgCode": 1002
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过

成功：

```
{
	"data": [{
		"ID": 1,
		"name": "",
		"image": "",
		"intro": "",
		"coordinates": "",	
		"advertising": ""
	}, {
		"ID": 1,
		"name": "",
		"image": "",
		"intro": "",
		"coordinates": "",	
		"advertising": ""
	}, {
		"ID": 1,
		"name": "",
		"image": "",
		"intro": "",
		"coordinates": "",	
		"advertising": ""
	}],
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
	},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 进入果商店铺

```
{
	"data": {
		"fruitererID": 1,
		"coordinates": ""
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
	},
	"key": "timestmap + md5"
}
```

1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 1001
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
		"msgCode": 1002
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过

成功：

```
{
	"data": {
		"ID": 1,
		"name": "果商",
		"coordinates": "",
		"image": "",
		"opening": "08:00",
		"closing": "17:00",
		"recycle":"0.8¥"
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


## 接入图灵机器人

```
{
	"data": {
		"fruitererID": 1，
		"ask": ""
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
	},
	"key": "timestmap + md5"
}
```

1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 1001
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
		"msgCode": 1002
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过

成功：

```
{
	"data": {
		"answer": ""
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


## 卖果子

```
{
	"data": {
		"fruitererID": 1，
		"sellFruit": 10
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
	},
	"key": "timestmap + md5"
}
```

1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 1001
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
		"msgCode": 1002
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过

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
