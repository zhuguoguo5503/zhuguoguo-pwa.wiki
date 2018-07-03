## 获取所有粉丝及果友
```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": ""
	},
	"sharer": {
		"angle": "",
		"first": "",
		"second": ""
	},
	"key": "timestamp + md5"
}
```

1. 检测时间戳——误差超过60s
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0401
	},
	"status": "warning",
	"key": "timestamp + md5"
}
```

2. 检测self与url是否相符
```
{
	"data": {
		"msg": "请求失败!",
		"msgCode": 0402
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检测是否有sharer。有则备份，无则跳过

成功：
```
//10个一页
{
	"data": [{
		"id": 1,
		"name": "",
		"treeExp": 777,
		"fruitSum": 100,
		"fruitSurplus": 10,
		"relation": "friend",
	}, {
		"id": 1,
		"name": "",
		"treeExp": 777,
		"fruitSum": 100,
		"fruitSurplus": 10
		"relation": "follower",
	}, {
		"id": 1,
		"name": "",
		"treeExp": 777,
		"fruitSum": 100,
		"fruitSurplus": 10
		"relation": "follower",
	}],
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取果子数量
```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"sharer": {
		"angel": "",
		"first": "",
		"second": ""
	},
	"key": "timestamp + md5"
}
```

1. 检测时间戳——误差超过60s
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0401
	},
	"status": "warning",
	"key": "timestamp + md5"
}
```

2. 检测self与url是否相符
```
{
	"data": {
		"msg": "请求失败!",
		"msgCode": 0402
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检测是否有sharer。有则备份，无则跳过

成功：
```
{
	"data": {
		"fruitSum": 777,
		"fruitSurplus": 10,
		"fruitRipe": 10,
		"fruitUnripe": 10
	},
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```



## 获取天气
```
{
	"data": {
		"position": ""
	},
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"key": "timestamp + md5"
}
```

1. 检测时间戳——误差超过60s
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0401
	},
	"status": "warning",
	"key": "timestamp + md5"
}
```

2. 检测self与url是否相符
```
{
	"data": {
		"msg": "请求失败!",
		"msgCode": 0402
	},
	"status": "error",
	"key": "timestamp + md5"
}
```


成功：
```
{
	"data": {
		"weather": ""
	},
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```



## 获取果树成长值
```
{
	"data": {
		"ID": "1"
	},
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"key": "timestamp + md5"
}
```

1. 检测时间戳——误差超过60s
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0401
	},
	"status": "warning",
	"key": "timestamp + md5"
}
```

2. 检测self与url是否相符
```
{
	"data": {
		"msg": "请求失败!",
		"msgCode": 0402
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检测是否有sharer。有则备份，无则跳过

成功：
```
{
	"data": {
		"treeExp": 777
	},
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"sharer": {
		"angel": "",
		"first": "",
		"second": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 获取果子成长值
```
{
	"data": {
		"ID": "1"
	},
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"key": "timestamp + md5"
}
```

1. 检测时间戳——误差超过60s
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0401
	},
	"status": "warning",
	"key": "timestamp + md5"
}
```

2. 检测self与url是否相符
```
{
	"data": {
		"msg": "请求失败!",
		"msgCode": 0402
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检测是否有sharer。有则备份，无则跳过

成功：
```
{
	"data": {
		"fruitExp": ""
	},
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"sharer": {
		"angel": "",
		"first": "",
		"second": ""
	},
	"status": "success", 
	"key": "timestamp + md5"
}
```

## 获取果树状态
```
{
	"data": {
		"ID": "1"
	},
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"key": "timestamp + md5"
}
```

1. 检测时间戳——误差超过60s
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0401
	},
	"status": "warning",
	"key": "timestamp + md5"
}
```

2. 检测self与url是否相符
```
{
	"data": {
		"msg": "请求失败!",
		"msgCode": 0402
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检测是否有sharer。有则备份，无则跳过

成功：
```
{
	"data": {
		"treeExp": "",
		"treeStatus": ""
	},
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"sharer": {
		"angel": "",
		"first": "",
		"second": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```