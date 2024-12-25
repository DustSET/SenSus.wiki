# 该wiki为开发者阅读指南

# 日志调用体系如下
<li>import logging //引用logging库</li>
<li>logger = logging.getLogger(name) //定义logging</li>

<li>logger.info() //该级别为最低级别</li>
<li>logger.debug() //该级别供debug使用</li>
<li>logger.warning() //该级别为较严重</li>
<li>logger.error() //该级别为插件接近/已经处于无法使用</li>