## 获取所有分类

```
{
	"data": {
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
		"msgCode": 0201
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
		"msgCode": 0202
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
		""，
		""，
		""，
		""，
		""	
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

## 获取所有子分类

```
{
	"data": {
		"catalog": ""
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
		"msgCode": 0201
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
		"msgCode": 0202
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
		"小吃快餐"，
		"甜点饮品"，
		"火锅烧烤"	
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

## 获取所有店铺

```
{
	"data": {
		"position": "",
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
		"msgCode": 0201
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
		"msgCode": 0202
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
		"address": "",
		"position": "",
		"opening": "08:00",
		"closing": "17:00",
		"grade": 5.0,
		"sold": 10000,
		"sales":[
			"",
			"",
			"",
			""
		]
		"catalog": "",
		"subCatalog": ""
	}, {
		"ID": 1,
		"name": "",
		"image": "",
		"address": "",
		"position": "",
		"opening": "08:00",
		"closing": "17:00",
		"grade": 5.0,
		"sold": 10000,
		"sales":[
			"",
			"",
			"",
			""
		]
		"catalog": "",
		"subCatalog": ""
	}, {
		"ID": 1,
		"name": "",
		"image": "",
		"address": "",
		"position": "",
		"opening": "08:00",
		"closing": "17:00",
		"grade": 5.0,
		"sold": 10000,
		"sales":[
			"",
			"",
			"",
			""
		]
		"catalog": "",
		"subCatalog": ""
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

## 获取店铺信息（进入店铺）

```
{
	"data": {
		"storeID": 1,
		"position": ""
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
		"msgCode": 0201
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
		"msgCode": 0202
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
		"store": {
			"name": "",
			"image": "",
			"phone": "",
			"address": "",
			"position": "",
			"opening": "08:00",
			"closing": "17:00",
			"sold": 10000,
			"intro": "",
			"grade": 5.0,
			"sales": [
				"",
				"",
				"",
				""
			],
			"catalog": "",
			"subCatalog": ""
		},
		"url": {
			"self": "route",
			"next": "route",
			"pre": "route"
		},
		"status": "success",
		"key": "timestamp + md5"
	}
}
```

### 联系店家客服

```
{
	"data": {
		"storeID": 1,
		"userID": 1,
		"position": ""
			},
	"url": {
		"next": "route"
	},
	"key": "timestmap + md5"
		}
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0201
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
		"msgCode": 0202
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
成功
```
{
	"data": {
		},
	"status": "success",
	"key": "timestamp + md5"
}
```



## 获取店铺所有商品评论（进入店铺）
```
{
	"data": {
		"storeID": 1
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
		"msgCode": 0201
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
		"msgCode": 0202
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
	"evaluation": [
			{
			"name": "",
			"image": "",
			"time": "11:11",
			"position": "",
			"grade": 5.0,
			"evaluation": "xxx",
			"reply": "xxx",
			"catalog": ""
			},
			{
			"name": "",
			"image": "",
			"time": "12:12",
			"position": "",
			"grade": 4.0,
			"evaluation": "xxx",
			"reply": "xxx",
			"catalog": ""
			},
			{
			"name": "",
			"image": "",
			"time": "13:13",
			"position": "",
			"grade": 3.0,
			"evaluation": "xxx",
			"reply": "xxx",
			"catalog": ""
			}
		]},
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
		},
	"status": "success",
	"key": "timestamp + md5"
		}
}
```

## 获取商品所有评论（进入店铺）
```
{
	"data": {
		"goodsID": 1，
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
		"msgCode": 0201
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
		"msgCode": 0202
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
	"evaluation": [
			{"name": "111",
			"image": "",
			"time": "11:11",
			"position": "",
			"grade": "5.0",
			"evaluation": "xxx",
			"reply": "xxx",
			"catalog": ""},
			{"name": "222",
			"image": "",
			"time": "12:12",
			"position": "",
			"grade": "4.0",
			"evaluation": "xxx",
			"reply": "xxx",
			"catalog": ""},
			{"name": "333",
			"image": "",
			"time": "13:13",
			"position": "",
			"grade": "3.0",
			"evaluation": "xxx",
			"reply": "xxx",
			"catalog": ""}
		],
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
		},
	"status": "success",
	"key": "timestamp + md5"
		}
}
```

## 获取商品一级目录列表（进入店铺）
```
{
	"data": {
		"storeID": "1"，
		"position": ""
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
		"msgCode": 0201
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
		"msgCode": 0202
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过

成功：
```
{
	"data": [
		"",
		"",
		"",
		"",
		""	
		],
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
		},
	"status": "success",
	"key": "timestamp + md5"
		
}
```

## 获取商品二级目录列表（进入店铺）
```
{
	"data": {
		"storeID": 1，
		"position": "",
		"catalogLevelOne": ""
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
		"msgCode": 0201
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
		"msgCode": 0202
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过

成功：
```
{
	"data": [
		"红",
		"黄",
		"蓝",
		"绿",
		"紫"	
		],
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
		},
	"status": "success",
	"key": "timestamp + md5"
		
}
```

## 获取所有商品列表（进入店铺）
```
{
	"data": {
		"storeID": "1"，
		"position": ""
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
		"msgCode": 0201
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
		"msgCode": 0202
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
		"goods":[{
			"name": "1",
			"image": "",
			"sold": "10000",
			"price": "100¥",
			"sum": "5000",
			"intro": "xxx",
			"sales":"",
			"catalog": "",
			"subCatalog": ""
			},
			{
			"name": "2",
			"image": "",
			"sold": "10000",
			"price": "100¥",
			"sum": "5000",
			"intro": "xxx",
			"sales":"",
			"catalog": "",
			"subCatalog": ""
			},
			{
			"name": "3",
			"image": "",
			"sold": "10000",
			"price": "100¥",
			"sum": "5000",
			"intro": "xxx",
			"sales":"",
			"catalog": "",
			"subCatalog": ""
			}
		}],
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
		},
	"status": "success",
	"key": "timestamp + md5"	
		}
}
```

## 获取目录里所有商品（进入店铺）
```
{
	"data": {
		"storeID": "1"，
		"catalog": ""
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
		"msgCode": 0201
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
		"msgCode": 0202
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
		"goods":[{
			"ID": "1",
			"name": "1",
			"image": "",
			"sold": "10000",
			"price": "100¥",
			"sum": "5000",
			"intro": "xxx",
			"sales":"",
			"catalog": "",
			"subCatalog": ""
			},
			{
			"ID": "2",
			"name": "2",
			"image": "",
			"sold": "10000",
			"price": "100¥",
			"sum": "5000",
			"intro": "xxx",
			"sales":"",
			"catalog": "",
			"subCatalog": ""
			},
			{
			"ID": "3",
			"name": "3",
			"image": "",
			"sold": "10000",
			"price": "100¥",
			"sum": "5000",
			"intro": "xxx",
			"sales":"",
			"catalog": "",
			"subCatalog": ""
			}
		}],
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
		},
	"status": "success",
	"key": "timestamp + md5"	
		}
}
```

## 成长值上限检测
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
	},
	"key": "timestmap + md5"
}
```

1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0201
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
		"msgCode": 0202
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过


4.检测成长值是否到达上限，是——跳过，否——成长值+1

成功：
```
{
	"data": {
		"fruitExp": "+1"
		}，
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
		},
	"status": "success",
	"key": "timestamp + md5"	
		}
}
```








## 获取商品信息（进入店铺）

```
{
	"data": {
		"goodsID": 1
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
		"msgCode": 0201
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
		"msgCode": 0202
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过

成功：
```
{
	"data":{
	"goods":{
		"name": "",
		"image": "",
		"sold": 10000,
		"price": "100¥",
		"express": "10¥",
		"sales":"",
		"sum": "5000",
		"intro": "xxx",
		"catalog": "",
		"subCatalog": ""
		},
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
	},
	"status": "success",
	"key": "timestamp + md5"
	}
}
```

## 验证登录状态

```
{
	"data": {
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
		"msgCode": 0201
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
		"msgCode": 0202
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过
4. 检测是否已经登录，已经登录，跳过，没有登录——弹出登录界面

成功：
```
{
	"data":{
		},
	"url": {
		"self": "route"
	},
	"status": "success",
	"key": "timestamp + md5"
	}
}
```


## 加入购物车
```
{
	"data": {
		"userID": 1,
		"goods"：{
			"ID": 1，
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000",
			"intro": "xxx",
			"catalog": "",
			"subCatalog": """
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
		"msgCode": 0201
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
		"msgCode": 0202
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过
4. 检验登录状态，没有登录弹出登录页面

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

## 分享
```
{
	"data": {
		"goods":{
			"ID": 1，
			"name": "",
			"image": "",
			"sold": "10000",
			"price": "100¥",
			"express": "10¥",
			"sum": "5000",
			"intro": "xxx",
			"sales":"",
			"catalog": "",
			"subCatalog": ""
			}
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
		"msgCode": 0201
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
		"msgCode": 0202
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检验登录状态，已经登录跳转生成订单，没有登录则弹出登录页面
4. 检验是否有sharer。如果有则备份，没有则跳过
5. 生成二维码链接，并向手机请求打开用户想要分享的软件（微信、微博）

成功：
```
{
	"data": {
		"image": "",
		"QRCode": ""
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

## 收藏
```
{
	"data": {
		"goods":{
			"ID": 1,
			"name": "1",
			"image": "",
			"sold": 10000,
			"price": "100¥",
			"express": "10¥",
			"intro": "xxx",
			"sales":"",
			"catalog": "",
			"subCatalog": ""
			}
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
		"msgCode": 0201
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
		"msgCode": 0202
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过
4. 检验登录状态，没有登录弹出登录页面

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

## 购买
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
	},
	"key": "timestmap + md5"
}
```

1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0201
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
		"msgCode": 0202
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检验是否有sharer。如果有则备份，没有则跳过
4. 检验登录状态，已经登录跳转生成订单，没有登录则弹出登录页面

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



## 生成订单
```
{
	"data": {
		"goods":[{
			"ID": 1,
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000",
			"intro": "xxx",
			"catalog": "",
			"subCatalog": ""
			},
			{
			"ID": 2,
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000",
			"intro": "xxx",
			"catalog": "",
			"subCatalog": ""
			},
			{
			"ID": 3,
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000",
			"intro": "xxx",
			"catalog": "",
			"subCatalog": ""
			}]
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
		"msgCode": 0201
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
		"msgCode": 0202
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
		"order": ""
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

### 付款
```
{
	"data": {
		"userID": 1,
		"order": ""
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
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0201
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
		"msgCode": 0202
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
		"msg": "付款成功"
		},
	"status": "success",
	"key": "timestamp + md5"
}
```


