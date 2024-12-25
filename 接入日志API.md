日志调用体系如下
import logging //引用logging
logger = logging.getLogger(__name__) //定义logging

logger.info() //该级别为最低级别
logger.debug() //该级别供debug使用
logger.warning() //该级别为较严重
logger.error() //该级别为插件接近/已经处于无法使用