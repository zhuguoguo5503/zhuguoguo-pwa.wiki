## 获取所有粉丝及果友
```
{
	"data": {},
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
		"msgCode": 1001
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
		"msgCode": 1002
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

## 进入粉丝或果友果园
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
		"msgCode": 1001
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
		"msgCode": 1002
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
		"id": 1,
		"name": "",
		"fruitSum": 100,
		"fruitSurplus": 10,
		"treeLevel": 1,
		"relation": "friend；follower"
	},
	"status": "success",
	"key": "timestamp + md5"
}
```
## 获取果子数量
```
{
	"data": {},
	"url": {
		"self": ""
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
		"msgCode": 1001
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
		"msgCode": 1002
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
		"fruitUnripe": 10,
		"treeEXP": 111,
		"fruitEXP": 4
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取果树状态
```
{
	"data": {},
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
		"msgCode": 1001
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
		"msgCode": 1002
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
		"treeStatus": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 放虫
```
{
	"data": {
		"addBugs": ""
	},
	"url": {
		"self": ""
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
		"msgCode": 1001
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
		"msgCode": 1002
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
		"treeExp": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 除虫
```
{
	"data": {
		"killBugs": ""
	},
	"url": {
		"self": ""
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
		"msgCode": 1001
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
		"msgCode": 1002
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
		"treeExp": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 锄草
```
{
	"data": {
		"weeding": ""
	},
	"url": {
		"self": ""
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
		"msgCode": 1001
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
		"msgCode": 1002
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
		"treeExp": ""，
		"fruitExp": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 浇水
```
{
	"data": {
		"watering": ""
	},
	"url": {
		"self": ""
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
		"msgCode": 1001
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
		"msgCode": 1002
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检测是否有sharer。有则备份，无则跳过1



成功：
```
{
	"data": {
		"treeExp": ""，
		"fruitExp": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 支棚
```
{
	"data": {
		"tent": ""
	},
	"url": {
		"self": ""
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
		"msgCode": 1001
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
		"msgCode": 1002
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
		"treeExp": ""，
		"fruitExp": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 通渠
```
{
	"data": {
		"channel": ""
	},
	"url": {
		"self": ""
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
		"msgCode": 1001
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
		"msgCode": 1002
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
		"treeExp": ""，
		"fruitExp": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```


