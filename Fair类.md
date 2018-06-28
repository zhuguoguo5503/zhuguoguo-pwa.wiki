## 获取所有店铺
```
{
	"data": {},
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"sharer": {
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
		"msgCode": 101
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
		"msgCode": 102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检测是否有sharer。有则备份，无则跳过

成功：
```
//8个一页
{
	"data": [{
		"id": 1,
		"storeId": 1,
		"name": "",
		"ad": "",
		"sales": []
	}, {
		"id": 2,
		"storeId": 2,
		"name": "",
		"ad": "",
		"sales": []
	}, {
		"id": 3,
		"storeId": 4,
		"name": "",
		"ad": "",
		"sales": []
	}, {
		"id": 4,
		"storeId": 8,
		"name": "",
		"ad": "",
		"sales": []
	}, {
		"id": 5,
		"storeId": 3,
		"name": "",
		"ad": "",
		"sales": []
	}, {
		"id": 6,
		"storeId": 24,
		"name": "",
		"ad": "",
		"sales": []
	}, {
		"id": 7,
		"storeId": 65,
		"name": "",
		"ad": "",
		"sales": []
	}, {
		"id": 8,
		"storeId": 90,
		"name": "",
		"ad": "",
		"sales": []
	}],
	"url": {
		"self": "",
		"next": "",
		"pre": ""
	},
	"key": "timestamp + md5"
}
```