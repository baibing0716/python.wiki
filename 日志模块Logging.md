# 一、Logging模块
## 1.1 Logging模块简介
```
>>> import logging
>>>
>>> logging.debug("hello debug")
>>> logging.warning("hello warning")
>>> logging.critical("hello critical")
 
#---输出结果-------------------------------
DEBUG:root:hello debug
WARNING:root:hello warning
CRITICAL:root:hello critical
``` 
## 1.2 Logging模块的日志等级
```
以上可看到logging.后面跟3个不同参数,其实除了以上三种日志等级以外,logging还支持如下几种等级:

日志等级	日志数字	日志信息说明
DEBUG	    10	        详细信息,通常仅在调试阶段时才有意义

INFO	    20	        确认事情按预期工作,正常工作时发送

WARNING	    30	        警告等级,表示发生了不可预料的意外

ERROR	    40	        错误,比警告等级更加严重,软件无法运行

CRITICAL	50	        严重错误,表明程序本身可能无法继续运行

```
## 1.3 将日志写入文件
```
import logging
 
logging.basicConfig(level=logging.DEBUG,
                    format='%(asctime)s %(filename)s[line:%(lineno)d] %(levelname)s %(message)s',
                    datefmt='%Y-%m-%d %H:%M:%S %p',
                    filename='test.log',
                    filemode='w')
 
#---参数调用-------------------------------
logging.debug('debug message')
logging.info('info message')
logging.warning('warning message')
logging.error('error message')
logging.critical('critical message')
```
## 1.4 Logging模块自带的格式化参数
```
%(name)s	    Logger的名字

%(levelno)s	    数字形式的日志级别

%(levelname)s	文本形式的日志级别

%(pathname)s	调用日志输出函数的模块的完整路径名

%(filename)s	调用日志输出函数的模块的文件名

%(module)s	    调用日志输出函数的模块名

%(funcName)s	调用日志输出函数的函数名

%(lineno)d	    调用日志输出函数的语句所在的代码行

%(created)f	    当前时间,用UNIX标准的表示时间

%(asctime)s	    字符串形式的当前时间

%(thread)d	    线程ID,可能没有

%(threadName)s	线程名,可能没有

%(process)d	    进程ID,可能没有

%(message)s	    用户输出的消息
```