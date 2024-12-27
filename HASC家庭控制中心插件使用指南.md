# 插件介绍
全名：HASC家庭控制中心

英文名：Home Assistant Stats Center

该插件旨在让用户可以接入Home Assistant服务，从而实现在Sensus面板中控制自己的智能家居体系


# 用户指南
在您安装HASC家庭控制中心插件并初次运行后后，文件夹中将会产生以下内容

1.i18n 多语言支持文件夹

2.config.py 该文件位于面板./config/HASC文件夹内

config.py文件中目前存在以下内容
```

# 配置Home Assistant的信息
ha_url = "Your_url"  # Home Assistant实例URL
api_token = "Your_token"  # 从Home Assistant获取的长期访问令牌

# 刷新智能家居列表与状态的间隔时长，单位为秒，默认为10秒
fresh_time = "10"

```

其中，ha_url为你连接Home Assistant在线服务的url，api_token可按以下步骤获取
![image](https://github.com/user-attachments/assets/746467d8-6e06-4884-901b-2b0e1043038f)
第一步 点击左下角自己的头像/名称

第二步 点击导航栏中的 安全 选项

第三步 向下滑，找到创建令牌，点击获取后即可获得，需要注意的是该令牌只会显示一次

fresh_time则为你选择的刷新家庭间隔时长，间隔时间越短，对总线的压力越大，对电脑性能要求和服务器要求越高，建议不要低于5秒，以免出现性能问题

# 开发者指南
该插件提供了常见的部分API接口，以便开发者调用开发相关拓展

1.获取主人名称 get_person

2.获取全部设备未经处理过的总状态 get_status

其他API陆续提供中