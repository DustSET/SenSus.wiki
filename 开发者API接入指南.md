# 该wiki为开发者阅读指南

# 日志调用体系如下
<a>import logging //引用logging库</a>
<a>logger = logging.getLogger(name) //定义logging</a>

<a>logger.info() //该级别为最低级别</a>
<a>logger.debug() //该级别供debug使用</a>
<a>logger.warning() //该级别为较严重</a>
<a>logger.error() //该级别为插件接近/已经处于无法使用</a>