# 调用日志
```
import logging //引用logging库
logger = logging.getLogger(name) //定义logging

logger.info() // 该级别为 消息 级别
logger.debug() // 该级别供 debug 使用
logger.warning() // 该级别为 警告 级别
logger.error() // 该级别一般在处理错误时使用
```

# `__init__.py` 文件
该文件须存在于每个插件的主文件夹下，旨在介绍插件的作者、版本、初始化等各项信息
本部分以 HASC 家庭控制中心插件为例

```
# plugins/p_HASC/__init__.py //_init_.py在插件的位置
# __version__ = "1.0.0" //版本号
# __name__ = "家庭控制中心" //插件名称

import logging
logger = logging.getLogger(__name__)

__version__ = "1.0.0" //版本号
__author__ = "SakuraGu" //作者

logger.info("[ HASC ] Home Assistant Stats Center 家庭控制中心正在初始化...") //自定义初始化信息

```

# 