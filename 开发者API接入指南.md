# 调用日志
<li>import logging //引用logging库</li>
<li>logger = logging.getLogger(name) //定义logging</li>

<li>logger.info() //该级别为最低级别</li>
<li>logger.debug() //该级别供debug使用</li>
<li>logger.warning() //该级别为较严重</li>
<li>logger.error() //该级别为插件接近/已经处于无法使用</li>

# "_init_.py"文件
该文件须存在于每个插件的主文件夹下，旨在介绍插件的作者、版本、初始化等各项信息
本部分以HASC家庭控制中心插件为例

``# plugins/p_HASC/__init__.py
``# __version__ = "1.0.0"
``# __name__ = "家庭控制中心"

``import logging

``logger = logging.getLogger(__name__)

``__version__ = "1.0.0"
``__author__ = "SakuraGu"

``logger.info("\033[34m[ HASC ]\033[0m Home Assistant Stats Center 家庭控制中心正在初始化...")