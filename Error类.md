# 总类错误

### 错误 101
检测时间戳——误差超过60s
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

### 错误 102
检测self与API是否相符——不相符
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


### 错误 103
检测验证码是否为空——不为空，验证码错误
```
{
	"data": {
		"msg": "验证码错误",
		"msgCode": 103
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

# phone类错误

### 错误 111
检测手机号是否为空——手机号为空
```
{
	"data": {
		"msg": "手机号不能为空!",
		"msgCode": 111
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

### 错误 112
检测手机号格式——手机号格式错误
```
{
	"data": {
		"msg": "手机号格式格式错误!",
		"msgCode": 112
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

### 错误 113
检测手机号唯一性——手机号不唯一
```
{
	"data": {
		"msg": "手机号已被注册!",
		"msgCode": 113
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

### 错误 114
检测手机号是否已注册——手机号未注册
```
{
	"data": {
		"msg": "手机号未注册!",
		"msgCode": 114
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

### 错误 115
检测账号是否被禁止登陆——账号被禁止登陆
```
{
	"data": {
		"msg": "账号异常!",
		"msgCode": 115
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

# password类错误

### 错误 121
检测密码是否为空——密码为空
```
{
	"data": {
		"msg": "密码不能为空",
		"msgCode": 121
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

### 错误 122
检测密码是否符合要求——密码不符合要求
```
{
	"data": {
		"msg": "密码不符合要求(至少8位，仅支持英文与数字)",
		"msgCode": 122
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

### 错误 123
确认密码——两次输入的密码不一致
```
{
	"data": {
		"msg": "两次输入的密码不一致",
		"msgCode": 123
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

### 错误 124
登录检测密码是否正确——密码错误
```
{
	"data": {
		"msg": "密码错误",
		"msgCode": 124
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

# message类错误

### 错误 131
检测手机短信验证码是否为空——短信验证码为空
```
{
	"data": {
		"msg": "短信验证码为空",
		"msgCode": 131
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

### 错误 132
检测手机短信验证码是否正确——不正确，短信验证码错误
```
{
	"data": {
		"msg": "短信验证码错误",
		"msgCode": 132
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

# 身份证类错误
### 错误 141
检测身份证姓名是否为空——身份证姓名为空
```
{
	"data": {
		"msg": "身份证姓名不能为空!",
		"msgCode": 141
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误 142
检测身份证号码是否为空——身份证号码为空
```
{
	"data": {
		"msg": "身份证号码不能为空!",
		"msgCode": 142
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误143
检测身份证姓名和号码是否相符——身份证姓名和号码不相符
```
{
	"data": {
		"msg": "身份证姓名和号码不相符!",
		"msgCode": 143
	},
	"status": "error",
	"key": "timestamp + md5"
}
```