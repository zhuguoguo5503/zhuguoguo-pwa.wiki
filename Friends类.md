## 获取所有文章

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
		"msgCode": 101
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
		"msgCode": 102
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
		"article": [{
			"ID": 1,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"intro": "",
			"time": "未加密的时间戳"
		}, {
			"ID": 2,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"intro": "",
			"time": "未加密的时间戳"
		}, {
			"ID": 3,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"intro": "",
			"time": "未加密的时间戳"		
		}]

	},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 获取关注文章列表

```
{
	"data": {
		"id": 1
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
		"msgCode": 101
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
		"msgCode": 102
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
		"article": [{
			"ID": 1,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"intro": "",
			"time": "未加密的时间戳"
		}, {
			"ID": 2,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"intro": "",
			"time": "未加密的时间戳"
		}, {
			"ID": 3,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"intro": "",
			"time": "未加密的时间戳"		
		}]

	},
	"status": "success",
	"key": "timestamp + md5"
}
```

## 获取全国热门文章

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
		"msgCode": 101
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
		"msgCode": 102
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
		"article": [{
			"ID": 1,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"intro": "",
			"time": "未加密的时间戳"
		}, {
			"ID": 2,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"intro": "",
			"time": "未加密的时间戳"
		}, {
			"ID": 3,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"intro": "",
			"time": "未加密的时间戳"		
		}]

	},
	"status": "success",
	"key": "timestamp + md5"
}
```



## 获取附近热门文章

```
{
	"data": {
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
		"msgCode": 101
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
		"msgCode": 102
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
		"article": [{
			"ID": 1,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"intro": "",
			"time": "未加密的时间戳"
		}, {
			"ID": 2,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"intro": "",
			"time": "未加密的时间戳"
		}, {
			"ID": 3,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"intro": "",
			"time": "未加密的时间戳"		
		}]

	},
	"status": "success",
	"key": "timestamp + md5"
}
```



## 阅读文章

```
{
	"data": {
		"id": 1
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
		"msgCode": 101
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
		"msgCode": 102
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
		"article": {
			"ID": 1,
			"title": "xxx",
			"image": "",
			"author": "xxx",
			"forwarder": "",
			"forwardNum": 100,
			"praise": 100,
			"content": "",
			"evaluation": "",
			"time": "未加密的时间戳"
			}
		},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 点赞

```
{
	"data": {
		"articleID": 1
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
		"msgCode": 101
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
		"msgCode": 102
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
		},
	"status": "success",
	"key": "timestamp + md5"
}
```



## 关注作者

```
{
	"data": {
		"authorID": 1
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
		"msgCode": 101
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
		"msgCode": 102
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
		},
	"status": "success",
	"key": "timestamp + md5"
}
```



## 转发

```
{
	"data": {
		"articleID": 1,
		"feeling": ""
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
		"msgCode": 101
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
		"msgCode": 102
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
		},
	"status": "success",
	"key": "timestamp + md5"
}
```


## 获取文章所有评论

```
{
	"data": {
		"articleID": 1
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
		"msgCode": 101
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
		"msgCode": 102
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
		"evaluation": [
			{"name": "",
			"image": "",
			"time": "11:11",
			"position": "",
			"evaluation": "xxx",
			"reply": "xxx"
			},
			{"name": "",
			"image": "",
			"time": "11:11",
			"position": "",
			"evaluation": "xxx",
			"reply": "xxx"
			},
			{"name": "",
			"image": "",
			"time": "11:11",
			"position": "",
			"evaluation": "xxx",
			"reply": "xxx"
			}]
		},
	"status": "success",
	"key": "timestamp + md5"
}
```



## 发表文章

```
{
	"data": {
		"title": "",
		"content": ""
		"": "",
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
		"msgCode": 101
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
		"msgCode": 102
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
		"evaluation": [
			{"name": "",
			"image": "",
			"time": "11:11",
			"position": "",
			"evaluation": "xxx",
			"reply": "xxx"
			},
			{"name": "",
			"image": "",
			"time": "11:11",
			"position": "",
			"evaluation": "xxx",
			"reply": "xxx"
			},
			{"name": "",
			"image": "",
			"time": "11:11",
			"position": "",
			"evaluation": "xxx",
			"reply": "xxx"
			}]
		},
	"status": "success",
	"key": "timestamp + md5"
}
```





