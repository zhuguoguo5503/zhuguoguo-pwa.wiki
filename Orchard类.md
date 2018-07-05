## 获取所有粉丝及果友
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

## 进入粉丝和果友果园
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
{
	"data": {
		"id": 1,
		"name": "",
		"fruitSum": 100,
		"fruitSurplus": 10,
		"treeLevel": 1,
		"relation": "friend；follower"
	}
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
		"ID": 1,			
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
3. 检测当前天气情况，如果连续三天下雨且没有通渠，则果树成长值-1；如果连续三天晴天且没有浇水，则果树成长值-1；如果连续两天下雪且没有支棚，则果树成长值-1；如果下冰雹且没有支棚，则果树成长值-1



成功：
```
{
	"data": {
		"weather": ""，
		"treeExp": ""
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
		"treeExp": 777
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
		"fruitExp": ""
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
		"treeStatus": ""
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


## 检测果树是否有草有虫
```
{
	"data": {
		"ID": "1",
		"treeExp": ""，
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
4. 检测是否有草有虫，没有则跳过，有则在每天特定时间减少果树成长值


成功：
```
{
	"data": {
		"treeExp": ""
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


## 放虫
```
{
	"data": {
		"ID": "1",
		"addBugs": "",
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
		"treeExp": ""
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


## 除虫
```
{
	"data": {
		"ID": "1",
		"killBugs": ""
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
		"treeExp": ""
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

## 锄草
```
{
	"data": {
		"ID": "1",
		"weeding": ""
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
		"treeExp": ""，
		"fruitExp": ""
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


## 浇水
```
{
	"data": {
		"ID": "1",
		"watering": ""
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
4. 检测过去三天内天气情况，如果都是晴天，浇水成功，果树成长值+1；如果下雨，果树成长值-1



成功：
```
{
	"data": {
		"treeExp": ""，
		"fruitExp": ""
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


## 支棚
```
{
	"data": {
		"ID": "1",
		"tent": ""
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
4. 检测当前天气情况，如果下雪，支棚成功，果树成长值恢复正常；如果不下雪，果树成长值下降



成功：
```
{
	"data": {
		"treeExp": ""，
		"fruitExp": ""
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


## 通渠
```
{
	"data": {
		"ID": "1",
		"channel": ""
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
4. 检测当前天气情况，如果连续三天下雨，通渠成功，果树成长值恢复正常；如果不下雨，无变化



成功：
```
{
	"data": {
		"treeExp": ""，
		"treeExp": ""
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


