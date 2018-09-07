## 获取所有分类

```
{
	"data": {},
	"url": {
		"self": "route"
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
	"data": [
		"XXX"，
		"XXX"，
		"XXX"，
		"XXX"，
		"XXX"	
	],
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
		"XXX"，
		"XXX"，
		"XXX"	
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取所有店铺列表

```
{
	"data": {
		"position": "",
	},
	"url": {
		"self": "route"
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

4. 检测是否含有position。如果有则返回附近的店铺，没有则返回全国。

成功：

```
{
	"data": [{
		"ID": 1,
		"name": "",
		"image": "",
		"address": "",
		"position": "",
		"grade": 5.0,
		"sold": 10000,
		"price": 100¥,
		"sales":[
			"",
			"",
			"",
			""
		],
		"catalog": "",
		"subCatalog": ""
	}, {
		"ID": 2,
		"name": "",
		"image": "",
		"address": "",
		"position": "",
		"grade": 5.0,
		"sold": 10000,
		"price": 100¥,
		"sales":[
			"",
			"",
			"",
			""
		],
		"catalog": "",
		"subCatalog": ""
	}, {
		"ID": 3,
		"name": "",
		"image": "",
		"address": "",
		"position": "",
		"grade": 5.0,
		"sold": 10000,
		"price": 100¥,
		"sales":[
			"",
			"",
			"",
			""
		],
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

## 获取店铺相册列表

```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
	"data": [
		"XXX"，
		"XXX"，
		"XXX"	
		]，
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取相册中所有图片

```
{
	"data": {
	},
	"url": {
		"self": "route"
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
		"image": [
			"",
			"",
			""
			]}，
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
	},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 获取相册列表中所有图片

```
{
	"data": {
		"catalog": ""
	},
	"url": {
		"self": "route"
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
		"image": [
			"",
			"",
			""
			]}，
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 查看图片

```
{
	"data": {
		"imageID": ""
	},
	"url": {
		"self": "route"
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
	}，
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取店铺名字及简介

```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
		"name": ""，
		"description": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取店铺评分以及评分人数

```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
		"grade": 5.0，
		"num": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取店铺具体地址

```
{
	"data": {
		"id": 1,
		"position": ""
	},
	"url": {
		"self": "route"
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
		"address": ""，
		"position": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取店铺中商家信息（主要是营业时间）

```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
		"description": ""	
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取店铺销量信息

```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
		"sold": 10000
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取店铺优惠活动信息

```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
		"sales": [
			"",
			"",
			""
			]},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取店铺所有商品评论（进入店铺）
```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route",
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
		"name": "",
		"image": ["","",""...],
		"time": "11:11",
		"position": "",
		"grade": 5.0,
		"evaluation": "xxx",
		"reply": "xxx",
		"catalog": ""
	},{
		"name": "",
		"image": ["","",""...],
		"time": "12:12",
		"position": "",
		"grade": 4.0,
		"evaluation": "xxx",
		"reply": "xxx",
		"catalog": ""
	},{
		"name": "",
		"image": ["","",""...],
		"time": "13:13",
		"position": "",
		"grade": 3.0,
		"evaluation": "xxx",
		"reply": "xxx",
		"catalog": ""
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

## 获取商品所有评论（进入店铺）
```
{
	"data": {
		"storeID": 1，
		"goodsID": 1
	},
	"url": {
		"self": "route"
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
		"name": "",
		"image": ["","",""...],
		"time": "11:11",
		"position": "",
		"grade": 5.0,
		"evaluation": "xxx",
		"reply": "xxx",
		"catalog": ""
	},{
		"name": "",
		"image": ["","",""...],
		"time": "12:12",
		"position": "",
		"grade": 4.0,
		"evaluation": "xxx",
		"reply": "xxx",
		"catalog": ""
	},{
		"name": "",
		"image": ["","",""...],
		"time": "13:13",
		"position": "",
		"grade": 3.0,
		"evaluation": "xxx",
		"reply": "xxx",
		"catalog": ""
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

## 获取商品一级目录列表（进入店铺）
```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
	"data": [
		"XXX",
		"XXX",
		"XXX",
		"XXX",
		"XXX"	
	],
	"status": "success",
	"key": "timestamp + md5"
		
}
```

## 获取商品二级目录列表（进入店铺）
```
{
	"data": {
		"id": 1，
		"catalog": ""
	},
	"url": {
		"self": "route"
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
	"data": [
		"",
		"",
		"",
		"",
		""	
	],
	"status": "success",
	"key": "timestamp + md5"
		
}
```

## 获取所有商品列表（进入店铺）
```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
//8个一页
{
	"data": [{
		"name": "1",
		"image": "",
		"sold": "10000",
		"price": "100¥",
		"sum": "5000",
		"description": "xxx",
		"grade": 4.5,
		"sales":"",
		"catalog": "",
		"subCatalog": ""
	},{
		"name": "2",
		"image": "",
		"sold": "10000",
		"price": "100¥",
		"sum": "5000",
		"description": "xxx",
		"grade": 4.5,
		"sales":"",
		"catalog": "",
		"subCatalog": ""
	},{
		"name": "3",
		"image": "",
		"sold": "10000",
		"price": "100¥",
		"sum": "5000",
		"description": "xxx",
		"grade": 4.5,
		"sales":"",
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

## 获取目录里所有商品（进入店铺）
```
{
	"data": {
		"id": 1，
		"catalog": ""
		},
	"url": {
		"self": "route"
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
		"sold": "10000",
		"price": "100¥",
		"sum": "5000",
		"description": "xxx",
		"grade": 3.5,
		"sales":"",
		"catalog": "",
		"subCatalog": ""
	},{
		"ID": 2,
		"name": "",
		"image": "",
		"sold": "10000",
		"price": "100¥",
		"sum": "5000",
		"description": "xxx",
		"grade": 3.5,
		"sales":"",
		"catalog": "",
		"subCatalog": ""
	},{
		"ID": 3,
		"name": "",
		"image": "",
		"sold": "10000",
		"price": "100¥",
		"sum": "5000",
		"description": "xxx",
		"grade": 3.5,
		"sales":"",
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

## 获取商品相册列表

```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
	"data": [
		"XXX"，
		"XXX"，
		"XXX"	
		]，
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取商品相册中所有图片

```
{
	"data": {
		},
	"url": {
		"self": "route"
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
		"image": [
			"",
			"",
			""
			]}，
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
	},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 获取商品相册列表中所有图片

```
{
	"data": {
		"catalog": ""
	},
	"url": {
		"self": "route"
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
		"image": [
			"",
			"",
			""
			]}，
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
	},
	"status": "success",
	"key": "timestamp + md5"
}
```
## 获取商品名字简介和整体评分星数

```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
		"name": ""，
		"description": ""，
		"grade": 5.0
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取商品销量单价和剩余数量

```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
		"sold": 10000，
		"price": 100¥，
		"num": 5000
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取商品优惠信息
```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
		"sales": [
			""，
			""，
			"",
			""
		]},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 成长值上限检测
```
{
	"data": {},
	"url": {
		"self": "route"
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

4. 检测成长值是否到达上限，是——跳过，否——成长值+1

成功：
```
{
	"data": {},
	"status": "success",
	"key": "timestamp + md5"
}
```
失败：
```
{
	"data": {},
	"status": "fail",
	"key": "timestamp + md5"
}
```


## 加入购物车（点单、套餐）
```
{
	"data": {
		"id": 1,
		"count": 1
		}，
	"url": {
		"self": "route"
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
4. 检验是否已经登录，已经登录——跳过，未登录——显示登录-注册页面

成功：
```
{
	"data": {},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获得预约项目列表
```
{
	"data": {
		"storeID": 1,
		"time": []
		},
	"url": {
		"self": "route"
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
//8个一页
{
	"data": [
		{
		"id": "",
		"name": "",
		"time": "",
		"goodsStatus": "已被预定；可预约",
		"image": "",
		"price": "", 
		"sales": [
			"",
			"",
			"",
			""
			],
		"description": "xxx",
		"catalog": "",
		"subCatalog": ""
		},
		{
		"id": "",
		"name": "",
		"time": "",
		"goodsStatus": "已被预定；可预约",
		"image": "",
		"price": "",
		"sales": [
			"",
			"",
			"",
			""
			],
		"description": "xxx",
		"catalog": "",
		"subCatalog": ""
		},
		{
		"id": "",
		"name": "",
		"time": "",
		"goodsStatus": "已被预定；可预约",
		"image": "",
		"price": "",
		"sales": [
			"",
			"",
			"",
			""
			],
		"description": "xxx",
		"catalog": "",
		"subCatalog": "",
		}],
	"url": {
		"self": "route"，
		"next": "route"，
		"pre": "route"
		},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 获得预约项目名字和简介
```
{
	"data": {
		"goodsID": 1,
		"time": ""
		},
	"url": {
		"self": "route"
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
4. 检验是否已经登录，已经登录——跳过，未登录——显示登录-注册页面


成功：
```
{
	"data": {
		"name": "",
		"description": "xxx"
		},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 选择预约项目的时间，获得当日商品的可预约状态
```
{
	"data": {
		"goodsID": 1,
		"time": ""
		},
	"url": {
		"self": "route"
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
		"goodsStatus": "已被预定；可预约",
		},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获得预约项目的单价和优惠信息
```
{
	"data": {
		"goodsID": 1,
		"time": ""
		},
	"url": {
		"self": "route"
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
		"price": "",
		"sales": [
			"",
			"",
			"",
			""
			]
		},
	"status": "success",
	"key": "timestamp + md5"
}
```
## 获得预约项目的图片信息
```
{
	"data": {
		"goodsID": 1,
		"time": ""
		},
	"url": {
		"self": "route"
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
		"image": ""
		},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 预约——付订金
```
{
	"data": {
		"goodsID": 1,
		"time": ""，
		"otherPhone": ""
		},
	"url": {
		"self": "route"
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
		"order": 1，
		"time": ""，
		"storePhone": ""
		},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 预约——直接点单（不可取消）
```
{
	"data": {
		"goods": [{
			"id": 1,
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales": "",
			"descriptioin": "xxx",
			"catalog": "",
			"subCatalog": ""
		}, {
			"id": 1,
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales": "",
			"descriptioin": "xxx",
			"catalog": "",
			"subCatalog": ""
		}, {
			"id": 1,
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales": "",
			"descriptioin": "xxx",
			"catalog": "",
			"subCatalog": ""
		}],
		"priceSum": 1234，
		"time": ""，
		"otherPhone": ""
		},
	"url": {
		"self": "route"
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
		"id": 1,
		"order": 123，
		"storePhone": ""
		},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 分享
```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
4. 检验是否已经登录，已经登录——跳过，未登录——显示登录-注册页面
5. 生成二维码链接，并向手机请求打开用户想要分享的软件（微信、微博）

成功：
```
{
	"data": {},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 收藏
```
{
	"data": {
		"id": 1
	},
	"url": {
		"self": "route"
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
4. 检验是否已经登录，已经登录——跳过，未登录——显示登录-注册页面

成功：
```
{
	"data": {},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 直接购买(生成订单)
```
{
	"data": {
		"id": 1,
		"name": "",
		"image": "",
		"count": "",
		"price": "100¥",
		"express": "10¥",
		"sales":"",
		"totalPrice": "1000",
		"descriptions": "xxx",
		"catalog": "",
		"subCatalog": ""
		},
	"url": {
		"self": "route"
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
4. 检验是否已经登录，已经登录——跳过，未登录——显示登录-注册页面

成功：
```
{
	"data": {
		"id": 1，
		"order": 123，
		"storePhone": ""
		},
	"status": "success",
	"key": "timestamp + md5"
}
```
## 购物车购买(生成订单)
```
{
	"data": {
		"goods": [{
			"id": 1,
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales": "",
			"descriptioin": "xxx",
			"catalog": "",
			"subCatalog": ""
		}, {
			"id": 1,
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales": "",
			"descriptioin": "xxx",
			"catalog": "",
			"subCatalog": ""
		}, {
			"id": 1,
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales": "",
			"descriptioin": "xxx",
			"catalog": "",
			"subCatalog": ""
		}],
		"priceSum": 1234
		},
	"url": {
		"self": "route"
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
		"id": 1，
		"order": 123，
		"storePhone": ""
		},
	"status": "success",
	"key": "timestamp + md5"
}
```
## 付款
```
{
	"data": {
		"id": 1，
		"order": 123
		},
	"url": {
		"self": "route"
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

成功

```
{
	"data": {},
	"status": "success",
	"key": "timestamp + md5"
}
```


