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

成功：

```
{
	"data": [{
		"ID": "",
		"name": "",
		"image": "",
		"address": "",
		"position": "",
		"opening": "08:00",
		"closing": "17:00",
		"grade": 5.0,
		"sales":[
			"",
			"",
			"",
			""
		]
		"catalog": "",
		"subCatalog": ""
	}, {
		"ID": "",
		"name": "",
		"image": "",
		"address": "",
		"position": "",
		"opening": "08:00",
		"closing": "17:00",
		"grade": 5.0,
		"sales":[
			"",
			"",
			"",
			""
		]
		"catalog": "",
		"subCatalog": ""
	}, {
		"ID": "",
		"name": "",
		"image": "",
		"address": "",
		"position": "",
		"opening": "08:00",
		"closing": "17:00",
		"grade": 5.0,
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
		"storeID": "1",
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
			"sold": "10000",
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

## 获取店铺所有商品评论（进入店铺）
```
{
	"data": {
		"storeID": "1",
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

## 获取商品所有评论（进入店铺）
```
{
	"data": {
		"goodsID": "1"，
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
		"storeID": "1"，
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

## 获取商品信息（进入店铺）

```
{
	"data": {
		"goodsID": "1"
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

成功：
```
{
	"data":{
	"goods":{
		"name": "1",
		"image": "",
		"sold": "10000",
		"price": "100¥",
		"sum": "5000",
		"particular": "xxx",
		"sales":"",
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

## 加入购物车
```
{
	"data": {
		"goodsID":""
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
			"ID":"1"
			},
			{
			"ID":"2"
			},
			{
			"ID":"3"
			}],
		"position":""
		}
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

