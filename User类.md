### 注册(请求短信验证码)
```
{
	"data": {
		"phone": "",
		"code": "",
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
		"msgCode": 1001,
		"code": "v-code"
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
		"msgCode": 1002,
		"code": "v-code"
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检验是否有sharer。如果有则备份，没有则跳过

4.检测手机号是否为空——手机号为空
```
{
	"data": {
		"msg": "手机号不能为空!",
		"msgCode": 1101,
		"code": "v-code"
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
5. 检测手机号格式——手机号格式错误
```
{
	"data": {
		"msg": "手机号格式格式错误!",
		"msgCode": 1102,
		"code": "v-code"
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
6. 检测手机号唯一性——手机号不唯一
```
{
	"data": {
		"msg": "手机号已被注册!",
		"msgCode": 1103,
		"code": "v-code"
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
7. 检测手机是否含有人机验证码，没有则跳过，有则判断是否一致——不一定
```
{
	"data": {
		"msg": "验证码错误!",
		"msgCode": 1003
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
成功
```
{
	"data": {
		"code": 123456
		},
	"status":"success",
	"key": "timestamp + md5"
}
```
### 注册(验证短信验证码)
```
{
	"data": {
		"phone": "",
		"code": "",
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
3. 检验手机号和短信验证码是否匹配:
1)为空
```
{
	"data": {
		"msg": "短信验证码为空",
		"msgCode": 1301
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
2)不匹配
```
{
	"data": {
		"msg": "短信验证码错误",
		"msgCode": 1302
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
成功:
```
{
	"data": {
		"data": {
		"id":"",
		"phone":"",
		"nickName":"",
		"image":"",
		"token":""
		},
	},
	"status": "success",
	"key": "timestamp + md5"
}
```
### 设置密码
```
{
	"data": {
		"id": 1,
		"password": "",
		"passwordConfirm": ""
	},
	"url": {
		"self": "route"
	},
	"key": "timestamp + md5"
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
3. 检验password是否为空——为空
```
{
	"data": {
		"msg": "密码不能为空",
		"msgCode": 1201
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
4. 检验password是否符合要求——不符合
```
{
	"data": {
		"msg": "密码不符合要求(至少8位，仅支持英文与数字)",
		"msgCode": 1202
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
5. 检验password和passwordConfirm是否相同——不相同
```
{
	"data": {
		"msg": "两次输入的密码不一致",
		"msgCode": 1203
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
成功: 
```
{
	"data": {},
	"status": "success",
	"key": "timestamp + md5"
}
```
### 密码登录

```
{
	"data": {
		"phone": "",
		"password": "",
		"code": ""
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
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检验是否有sharer。如果有则备份，没有则跳过

4. 检测手机号是否为空——手机号为空
```
{
	"data": {
		"msg": "手机号不能为空!",
		"msgCode": 0111
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

5. 检测手机号是否已注册——手机号未注册
```
{
	"data": {
		"msg": "手机号未注册!",
		"msgCode": 0114
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

6. 检测密码是否为空——密码为空
```
{
	"data": {
		"msg": "密码不能为空",
		"msgCode": 0121
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

7. 登录检测密码是否正确——密码错误
```
{
	"data": {
		"msg": "密码错误",
		"msgCode": 0124
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
8. 检测账号是否被禁止登陆——账号被禁止登陆
```
{
	"data": {
		"msg": "账号异常!",
		"msgCode": 0115
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
9. 检测验证码是否为空——不为空，验证码错误
```
{
	"data": {
		"msg": "验证码错误",
		"msgCode": 0103
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

成功
```
{
	"data": {
		"id": "",
		"token": "",
		"balance": "10000¥",
		"friendsNum": 50,
		"phone": "",
		"nickName": "",
		"image": ""
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```

### 短信验证码登录

```
{
	"data": {
		"phone": "",
		"code": ""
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

4. 检测手机号是否为空——手机号为空
```
{
	"data": {
		"msg": "手机号不能为空!",
		"msgCode": 1101
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

5. 检测手机号是否已注册——手机号未注册
```
{
	"data": {
		"msg": "手机号未注册!",
		"msgCode": 1104
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
6. 检测账号是否被禁止登陆——账号被禁止登陆
```
{
	"data": {
		"msg": "账号异常!",
		"msgCode": 0115
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
7. 检测验证码是否为空——不为空，验证码错误
```
{
	"data": {
		"msg": "验证码错误",
		"msgCode": 0103
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
8. 检测手机短信验证码是否为空——短信验证码为空
```
{
	"data": {
		"msg": "短信验证码为空",
		"msgCode": 0131
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
9. 检测手机短信验证码是否正确——不正确，短信验证码错误
```
{
	"data": {
		"msg": "短信验证码错误",
		"msgCode": 0132
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
成功
```
{
	"data": {
		"id":"",
		"token":"",
		"balance": "10000¥",
		"friendsNum": 50,
		"phone":"",
		"nickName":"",
		"image":""
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```


### 忘记密码（发送短信验证码）
```
{
	"data": {
		"phone":""	
		},
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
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
3.检测手机号是否为空——手机号为空
```
{
	"data": {
		"msg": "手机号不能为空!",
		"msgCode": 1101
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
4. 检测手机号格式——手机号格式错误
```
{
	"data": {
		"msg": "手机号格式错误!",
		"msgCode": 1102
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
	"status":"success",
	"key": "timestamp + md5"
	}
```


### 短信验证
```
{
	"data": {
		"phone": "",
		"code": ""
		}，
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
	},
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3. 检测手机短信验证码是否为空——短信验证码为空
```
{
	"data": {
		"msg": "短信验证码为空",
		"msgCode": 0131
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
4. 检测手机短信验证码是否正确——不正确，短信验证码错误
```
{
	"data": {
		"msg": "短信验证码错误",
		"msgCode": 0132
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

成功
```
{
	"data": {
		"id": "",
		"token": "",
		"balance": "10000¥",
		"friendsNum": 50,
		"phone": "",
		"nickName": "",
		"image": ""
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```

### 重置密码
```
{
	"data": {
		"password": "",
		"passwordConfirm": ""
		},
	"url": {
		"self": "route",
		"pre": "route"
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检测密码是否为空——密码为空
```
{
	"data": {
		"msg": "密码不能为空",
		"msgCode": 0121
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
4. 检测密码是否符合要求——密码不符合要求
```
{
	"data": {
		"msg": "密码不符合要求(至少8位，仅支持英文与数字)",
		"msgCode": 0122
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
5. 确认密码——两次输入的密码不一致
```
{
	"data": {
		"msg": "两次输入的密码不一致",
		"msgCode": 0123
	},
	"status": "error",
	"key": "timestamp + md5"
}
```


成功
```
{
	"data": {
		"id": "",
		"token": "",
		"phone": ""
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```
### 进入个人中心——显示余额
```

{
	"data": {
		},
	"url": {
		"self": "route",
		"pre": "route"
	},
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

成功
```
{
	"data": {
		"account":"￥10000"
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```


### 修改个人信息
```
{
	"data": {
		"nickname": "",
		"birthday": "",
		"image": "",
		"address": "",
		"sex": ""
		},
	"url": {
		"self": "route",
		"pre": "route"
	},
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0101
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
		"msgCode": 0102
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
	"status":"success",
	"key": "timestamp + md5"
	}
```

### 修改密码
```
{
	"data": {
		"Password":"",
		"passwordConfirm": "",
		"authCode":""
		},
	"url": {
		"self": "route",
		"pre": "route"
	},
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

3.检测密码是否为空——密码为空
```
{
	"data": {
		"msg": "密码不能为空",
		"msgCode": 0121
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
4.检测密码是否符合要求——密码不符合要求
```
{
	"data": {
		"msg": "密码不符合要求(至少8位，仅支持英文与数字)",
		"msgCode": 0122
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
5.确认密码——两次输入的密码不一致

```
{
	"data": {
		"msg": "两次输入的密码不一致",
		"msgCode": 0123
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

6.检测手机短信验证码是否为空——短信验证码为空
```
{
	"data": {
		"msg": "短信验证码为空",
		"msgCode": 0131
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
7.检测手机短信验证码是否正确——不正确，短信验证码错误
```
{
	"data": {
		"msg": "短信验证码错误",
		"msgCode": 0132
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
成功
```
{
	"data": {
		"id": "",
		"token": "",
		"phone": ""
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```


### 修改手机号（需短信验证）
```
{
	"data": {
		"authCode":""
		},
	"url": {
		"self": "route",
		"next": "route",
		"pre": "route"
	},
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3.检测手机短信验证码是否为空——短信验证码为空
```
{
	"data": {
		"msg": "短信验证码为空",
		"msgCode": 0131
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
4.检测手机短信验证码是否正确——不正确，短信验证码错误
```
{
	"data": {
		"msg": "短信验证码错误",
		"msgCode": 0132
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

成功
```
{
	"data": {
		"id": "",
		"token": "",
		"phone": ""
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```

### 新手机号码验证
```
{
	"data": {
		"phone": ""，
		"authCode": ""
		},
	"url": {
		"self": "route",
		"pre": "route"
	},
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3.检测手机号是否为空——手机号为空
```
{
	"data": {
		"msg": "手机号不能为空!",
		"msgCode": 0111
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
4.检测手机号格式——手机号格式错误
```
{
	"data": {
		"msg": "手机号格式格式错误!",
		"msgCode": 0112
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
5.检测手机号唯一性——手机号不唯一
```
{
	"data": {
		"msg": "手机号已被注册!",
		"msgCode": 0113
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

6.检测手机短信验证码是否为空——短信验证码为空
```
{
	"data": {
		"msg": "短信验证码为空",
		"msgCode": 0131
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
7.检测手机短信验证码是否正确——不正确，短信验证码错误
```
{
	"data": {
		"msg": "短信验证码错误",
		"msgCode": 0132
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

成功
```
{
	"data": {
		"id": "",
		"token": "",
		"phone": ""
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```




### 进入收藏夹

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
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检验是否有sharer。如果有则备份，没有则跳过

成功

```
//8个一页
{
	"data": {
		"goods":[{
			"ID": 1,
			"name": "",
			"image": "",
			"price": "100¥",
			"sales":"",
			"collections":500,
			"catalog": "",
			"subCatalog": ""
			},
			{
			"ID": 2,
			"name": "",
			"image": "",
			"price": "100¥",
			"sales":"",
			"collections":500,
			"catalog": "",
			"subCatalog": ""
			},
			{
			"ID": 3,
			"name": "",
			"image": "",
			"price": "100¥",
			"sales":"",
			"collections":500,
			"catalog": "",
			"subCatalog": ""
			}],
	"status":"success",
	"key": "timestamp + md5"
	}
```

### 查看收藏的商品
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
		"msgCode": 0101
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
		"msgCode": 0102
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
		"goods":{
			"ID": 1，
			"name": "",
			"image": "",
			"position": "",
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
	"status":"success",
	"key": "timestamp + md5"
	}
```

### 我的足迹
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
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检验是否有sharer。如果有则备份，没有则跳过

成功

```
//8个一页
{
	"data": {
		"goods":[{
			"ID": 1,
			"name": "",
			"image": "",
			"price": "100¥",
			"time": "未加密的时间戳"
			},
			{
			"ID": 2,
			"name": "",
			"image": "",
			"price": "100¥",
			"time": "未加密的时间戳"
			},
			{
			"ID": 3,
			"name": "",
			"image": "",
			"price": "100¥",
			"time": "未加密的时间戳"
			}],
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```

### 查看浏览过的商品
```
{
	"data": {
		"goodsID":1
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
		"msgCode": 0101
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
		"msgCode": 0102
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
		"goods":{
			"ID": 1，
			"name": "",
			"image": "",
			"position": "",
			"sold": 10000,
			"price": "100¥",
			"express": "10¥",
			"sum": 5000,
			"intro": "xxx",
			"sales":"",
			"catalog": "",
			"subCatalog": ""
			}
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```


### 绑定身份证
```
{
	"data": {
		"IDName":""，
		"IDNumber":""
		},
	"url": {
		"self": "route",
		"pre": "route"
	},
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检测身份证姓名是否为空——身份证姓名为空
```
{
	"data": {
		"msg": "身份证姓名不能为空!",
		"msgCode": 0141
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

4. 检测身份证号码是否为空——身份证号码为空
```
{
	"data": {
		"msg": "身份证号码不能为空!",
		"msgCode": 0142
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
5. 检测身份证姓名和号码是否相符——身份证姓名和号码不相符
```

{
	"data": {
		"msg": "身份证姓名和号码不相符!",
		"msgCode": 0143
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
6. 检测验证码是否为空——不为空，验证码错误
```
{
	"data": {
		"msg": "验证码错误",
		"msgCode": 0103
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

成功

```
{
	"data": {
		"IDname":"刘xx"，
		"IDNumber":"123456********1234"
		},
	"status":"success",
	"key": "timestamp + md5"
	}
```

### 绑定收货地址
```
{
	"data": {
		"address": ""
		},
	"url": {
		"self": "route",
		"pre": "route"
	},
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0101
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
		"msgCode": 0102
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
	"status":"success",
	"key": "timestamp + md5"
	}
```
### 待付款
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
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检验是否有sharer。如果有则备份，没有则跳过

成功

```
//8个一页
{
	"data": {
		"goods": [{
			"ID": 1,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "10",
			"price": "100",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000",
			"intro": "xxx",
			"status": "待付款"
		}, {
			"ID": 2
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "10",
			"price": "100",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000",
			"intro": "xxx",
			"status": "待付款"
		}, {
			"ID": 3,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "10",
			"price": "100",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000",
			"intro": "xxx",
			"status": "待付款"
		}]

	},
	"status": "success",
	"key": "timestamp + md5"
}
```
### 付款
```
//8个一页
{
	"data": {
		"goods":[{
			"ID": 1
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
			}],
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
		"msgCode": 0101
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
		"msgCode": 0102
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




### 待发货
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
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检验是否有sharer。如果有则备份，没有则跳过

成功

```
//8个一页
{
	"data": {
		"goods": [{
			"ID": 1,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"status": "待发货",
			"time": "未加密的时间戳"
		}, {
			"ID": 2,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"status": "待发货",
			"time": "未加密的时间戳"
		}, {
			"ID": 3,
			"name": "xxx",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"status": "待发货",
			"time": "未加密的时间戳"
		}]

	},
	"status": "success",
	"key": "timestamp + md5"
}
```



### 待收货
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
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检验是否有sharer。如果有则备份，没有则跳过

成功

```
//8个一页
{
	"data": {
		"goods": [{
			"ID": 1,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"intro": "xxx",
			"logistics": "",
			"status": "待收货",
			"time": "未加密的时间戳"
		}, {
			"ID": 2,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"intro": "xxx",
			"logistics": "",
			"status": "待收货",
			"time": "未加密的时间戳"
		}, {
			"ID": 3,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"intro": "xxx",
			"logistics": "",
			"status": "待收货",
			"time": "未加密的时间戳"
		}]

	},
	"status": "success",
	"key": "timestamp + md5"
}
```
### 联系店家客服

```
{
	"data": {
		"id": 1,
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
		"msgCode": 0101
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
		"msgCode": 0102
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

### 确认收货

```
{
	"data": {
		"goods":{
			"ID": 1，
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"intro": "xxx",
			"catalog": "",
			"subCatalog": ""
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
		"msgCode": 0101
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
		"msgCode": 0102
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

### 退货

```
{
	"data": {
		"goods":{
			"ID": 1，
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"intro": "xxx",
			"catalog": "",
			"subCatalog": ""，
			"reason": ""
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
		"msgCode": 0101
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
		"msgCode": 0102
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
		"msg": "请等待卖家确认"
		},
	"status": "success",
	"key": "timestamp + md5"
}
```

### 换货

```
{
	"data": {
		"goods":{
			"ID": 1，
			"name": "",
			"image": "",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"intro": "xxx",
			"catalog": "",
			"subCatalog": ""，
			"reason": ""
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
		"msgCode": 0101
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
		"msgCode": 0102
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
		"msg": "请等待卖家重新发货"
		},
	"status": "success",
	"key": "timestamp + md5"
}
```



### 待评价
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
		"msgCode": 0101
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
		"msgCode": 0102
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
		"goods": [{
			"ID": 1,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"intro": "xxx",
			"status": "待评价",
			"time": "未加密的时间戳"
		}, {
			"ID": 2,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"intro": "xxx",
			"status": "待评价",
			"time": "未加密的时间戳"
		}, {
			"ID": 3,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"intro": "xxx",
			"status": "待评价",
			"time": "未加密的时间戳"
		}]

	},
	"status": "success",
	"key": "timestamp + md5"
}
```


### 发表评价
```
{
	"data": {
		"goodsID": 1,
		"grade": "",
		"evaluation": ""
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
		"msgCode": 0101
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
		"msgCode": 0102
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

### 退换售后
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
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
3. 检验是否有sharer。如果有则备份，没有则跳过

成功

```
//8个一页
{
	"data": {
		"goods": [{
			"ID": 1,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"intro": "xxx",
			"status": "待退换",
			"time": "未加密的时间戳"，
			"reason": ""
		}, {
			"ID": 2,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"intro": "xxx",
			"status": "待退换",
			"time": "未加密的时间戳"，
			"reason": ""
		}, {
			"ID": 3,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"intro": "xxx",
			"status": "待退换",
			"time": "未加密的时间戳"，
			"reason": ""
		}]
	},
	"status": "success",
	"key": "timestamp + md5"
}
```

### 申请仲裁（联系果果客服）

```
{
	"data": {
		"id": 1,
		"position": "",
		"order": ""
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
		"msgCode": 0101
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
		"msgCode": 0102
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



### 所有订单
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
		"msgCode": 0101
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
		"msgCode": 0102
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
		"goods":[{
			"ID": 1,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"logistics": "",
			"intro": "xxx",
			"status": "待付款;待收货;待评价;待退换",
			"time": "未加密的时间戳"
			},
			{
			"ID": 2,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"logistics": "",
			"intro": "xxx",
			"status": "待付款;待收货;待评价;待退换",
			"time": "未加密的时间戳"
			},
			{
			"ID": 3,
			"name": "",
			"image": "",
			"catalog": "xxx",
			"subCatalog": "xxx",
			"count": "",
			"price": "100¥",
			"express": "10¥",
			"sales":"",
			"totalPrice": "1000¥",
			"logistics": "",
			"intro": "xxx",
			"status": "待付款;待收货;待评价;待退换",
			"time": "未加密的时间戳"
			}
		]},	
	"status": "success",
	"key": "timestamp + md5"
}
```

### 客服中心
```
{
	"data": {
		},
	"url": {
		"self": "route"
	},
	"key": "timestmap + md5"
}
```
1. 验证时间戳，误差不超过60s。如果超过60s，返回warning。
```
{
	"data": {
		"msg": "链接超时!",
		"msgCode": 0101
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
		"msgCode": 0102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```


成功

```
{
	"data": {
		"Q&A": [],
		"phone": ""
	},
	"status": "success",
	"key": "timestamp + md5"
}
```
