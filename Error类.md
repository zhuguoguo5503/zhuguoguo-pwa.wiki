# 总类错误

### 错误 1001
检测时间戳——误差超过60s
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

### 错误 1002
检测self与API是否相符——不相符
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


### 错误 1003
检测验证码是否为空——不为空，验证码错误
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
### 错误 1004
检测验证码是否为空——为空
```
{
	"data": {
		"msg": "请填写验证码!",
		"msgCode": 1004
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

# phone类错误

### 错误 1101
检测手机号是否为空——手机号为空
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

### 错误 1102
检测手机号格式——手机号格式错误
```
{
	"data": {
		"msg": "手机号格式格式错误!",
		"msgCode": 1102
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

### 错误 1103
检测手机号唯一性——手机号不唯一
```
{
	"data": {
		"msg": "手机号已被注册!",
		"msgCode": 1103
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

### 错误 1104
检测手机号是否已注册——手机号未注册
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

### 错误 1105
检测账号是否被禁止登陆——账号被禁止登陆
```
{
	"data": {
		"msg": "账号异常!",
		"msgCode": 1105
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

# password类错误

### 错误 1201
检测密码是否为空——密码为空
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

### 错误 1202
检测密码是否符合要求——密码不符合要求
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

### 错误 1203
确认密码——两次输入的密码不一致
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

### 错误 1204
登录检测密码是否正确——密码错误
```
{
	"data": {
		"msg": "密码错误",
		"msgCode": 1204
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

# message类错误

### 错误 1301
检测手机短信验证码是否为空——短信验证码为空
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

### 错误 1302
检测手机短信验证码是否正确——不正确，短信验证码错误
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

# 身份证类错误
### 错误 1401
检测身份证姓名是否为空——身份证姓名为空
```
{
	"data": {
		"msg": "身份证姓名不能为空!",
		"msgCode": 1401
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误 1402
检测身份证号码是否为空——身份证号码为空
```
{
	"data": {
		"msg": "身份证号码不能为空!",
		"msgCode": 1402
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误1403
检测身份证姓名和号码是否相符——身份证姓名和号码不相符
```
{
	"data": {
		"msg": "身份证姓名和号码不相符!",
		"msgCode": 1403
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

# 商家端类错误

### 错误1501
检验分类填入字符长度是否符合要求——不符合要求（最长8个汉字，允许英文）
```
{
	"data": {
		"msg": "输入字符长度不符合要求（最长8个汉字，允许英文）!",
		"msgCode": 1501
	},
	"status": "error",
	"key": "timestamp + md5"
}

```
### 错误1502
检验商品图片是否符合要求——不符合要求
```

{
	"data": {
		"msg": "图片规格不符合要求，请重新上传!",
		"msgCode": 1502
	},
	"status": "error",
	"key": "timestamp + md5"
}

```
### 错误1503
检验商品名字是否符合要求——不符合要求
```

{
	"data": {
		"msg": "商品名称不合法，请重新输入!",
		"msgCode": 1503
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误1504
检验商品是否加入分类——未加入分类
```

{
	"data": {
		"msg": "请给商品添加类别!",
		"msgCode": 1504
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误1505
检测店铺类型是否已经选择——未选择
```
{
	"data": {
		"msg": "请选择您的店铺类型!",
		"msgCode": 1505
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误1506
检测店铺名字是否为空——为空
```
{
	"data": {
		"msg": "请填写您的店铺名字!",
		"msgCode": 1506
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误1507
检测店铺地址是否为空——为空
```
{
	"data": {
		"msg": "请填写您的店铺地址!",
		"msgCode": 1507
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误1508
检测店铺照片是否上传——未上传
```
{
	"data": {
		"msg": "请上传您的店铺照片!",
		"msgCode": 1508
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误1509
检测店铺是否已经被其他商户占据——已被其他商户占据
```
{
	"data": {
		"msg": "抱歉，您晚来一步",
		"msgCode": 1509
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误1510
检测广告语长度是否超出规定——超出规定长度
```
{
	"data": {
		"msg": "请将字数限定在**字内",
		"msgCode": 1510
	},
	"status": "error",
	"key": "timestamp + md5"
}
```


# 动态朋友圈文章评论类错误

### 错误1601
检测标题是否为空——标题为空
```
{
	"data": {
		"msg": "标题不能为空",
		"msgCode": 1601
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

### 错误1602
检测内容是否为空——内容为空
```
{
	"data": {
		"msg": "内容不能为空",
		"msgCode": 1602
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

### 错误1603
```
检测内容是否含有违禁成分——含有违禁成分
{
	"data": {
		"msg": "文章内容有违禁成分",
		"msgCode": 1603
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
# 收货地址类错误

### 错误1701
检测收件人姓名是否为空——为空
```
{
	"data": {
		"msg": "收件人姓名不能为空!",
		"msgCode": 1701
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误1702
检测所在地区是否已经选择——未选择
```
{
	"data": {
		"msg": "请选择所在地区!",
		"msgCode": 1702
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误1703
检测详细收货地址是否已经填写——未填写
```
{
	"data": {
		"msg": "请填写详细收货地址!",
		"msgCode": 1703
	},
	"status": "error",
	"key": "timestamp + md5"
}
```

# 邮箱类错误

### 错误1801
检测邮箱是否为空——邮箱为空
```
{
	"data": {
		"msg": "请填写您的邮箱地址!",
		"msgCode": 1801
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误1802
检测邮箱格式——邮箱格式错误
```
{
	"data": {
		"msg": "请填写正确的邮箱地址!",
		"msgCode": 1802
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
### 错误1803
检测邮箱唯一性——邮箱不唯一
```
{
	"data": {
		"msg": "邮箱已被注册!",
		"msgCode": 1803
	},
	"status": "error",
	"key": "timestamp + md5"
}
```
