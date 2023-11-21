# 一.time模块 类似C语言的time.h文件
```
import time
 
time.sleep(4)                                    # 暂停程序执行4秒

time.clock()                                     # 返回处理器时间

time.process_time()                              # 返回处理器时间

time.time()                                      # 返回当前系统时间戳 (Unix时间戳)

time.ctime()                                     # 当前系统时间,输出字符串格式化

time.ctime(time.time()-86640)                    # 将时间戳转为字符串格式

time.gmtime()                                    # 获取结构化时间

time.gmtime(time.time()-86640)                   # 将时间戳转换成结构化格式

time.localtime(time.time()-86640)                # 将时间戳转换成结构格式,但返回本地时间

time.mktime(time.localtime())                    # 与localtime()功能相反,将结构时间转换为时间戳

time.strftime("%Y-%m-%d %H:%M:%S",time.gmtime()) # 将struct_time格式转成指定的字符串格式

time.strptime("2019-09-20","%Y-%m-%d")           # 将字符串格式转换成struct_time格式
```
# 二、DateTime模块----支持日期和时间但侧重点输出格式化
```
import datetime
 
datetime.date.today()                             #格式化输出今天时间

datetime.datetime.now()                           #格式化输出当前的时间

datetime.datetime.now().timetuple()               #以struct_time格式输出当前时间

datetime.date.fromtimestamp(time.time()-864400)   #将时间戳转成日期格式
#-----------------------------------------------------------------------------------
temp = datetime.datetime.now()                    #输出当前时间,并赋值给变量

temp.replace(2019,10,10)                          #替换输出内容中的,年月日为2019-10-10
#-----------------------------------------------------------------------------------
#时间替换关键字:<[year,month,day,hour,minute,second,microsecond,tzinfo>
str_to_date = datetime.datetime.strptime("19/10/05 12:30", "%y/%m/%d %H:%M") #将字符串转换成日期格式

new_date = datetime.datetime.now() + datetime.timedelta(days=10)             #在当前基础上加10天

new_date = datetime.datetime.now() + datetime.timedelta(days=-10)            #在当前基础上减10天

new_date = datetime.datetime.now() + datetime.timedelta(hours=-10)           #在当前基础上减10小时

new_date = datetime.datetime.now() + datetime.timedelta(seconds=120)         #在当前基础上加120秒
```
# 三、范例
## 3.1 日期格式替换
```
In [24]: from datetime import datetime,time,date
 
In [25]: import pytz
#查看中国时区
In [26]: pytz.country_timezones('cn')
Out[26]: ['Asia/Shanghai', 'Asia/Urumqi']

#创建中国时区对象
In [28]: tz = pytz.timezone('Asia/Shanghai')
#创建时间对象时指定时区
In [29]: datetime.now(tz)
Out[29]: datetime.datetime(2018, 11, 16, 13, 32, 59, 744669, tzinfo=<DstTzInfo 'Asia/Shanghai' CST+8:00:00 STD>)

#指定时区创建日期对象
In [30]: datetime(2018,11,16,tzinfo=tz)
Out[30]: datetime.datetime(2018, 11, 16, 0, 0, tzinfo=<DstTzInfo 'Asia/Shanghai' LMT+8:06:00 STD>)

#指定时区创建时间对象
In [31]: time(13,33,00,tzinfo=tz)
Out[31]: datetime.time(13, 33, tzinfo=<DstTzInfo 'Asia/Shanghai' LMT+8:06:00 STD>)

#本地化时间对象
In [33]: tz.localize(datetime.now())
Out[33]: datetime.datetime(2018, 11, 16, 13, 41, 28, 395602, tzinfo=<DstTzInfo 'Asia/Shanghai' CST+8:00:00 STD>)

#创建本地化时间对象
In [34]: loc_d = tz.localize(datetime.now())
#通过本地化时间对象转化为其他时区时间
In [35]: loc_d.astimezone(pytz.timezone('America/New_York'))
Out[35]: datetime.datetime(2018, 11, 16, 0, 42, 43, 666067, tzinfo=<DstTzInfo 'America/New_York' EST-1 day, 19:00:00 STD>)

#转换为UTC时间对象
In [36]: loc_d.astimezone(pytz.utc)
Out[36]: datetime.datetime(2018, 11, 16, 5, 42, 43, 666067, tzinfo=<UTC>)
 
In [37]: loc_d
Out[37]: datetime.datetime(2018, 11, 16, 13, 42, 43, 666067, tzinfo=<DstTzInfo 'Asia/Shanghai' CST+8:00:00 STD>)
 
In [38]: utc_d = loc_d.astimezone(pytz.utc)
 
In [39]: print(utc_d)
2018-11-16 05:42:43.666067+00:00

#将UTC时间转换为合适的时区
In [40]: later_utc = utc_d + timedelta(minutes=30)
 
In [41]: print(later_utc.astimezone(tz))
2018-11-16 14:12:43.666067+08:00
```
## 3.2 日期互转
```
#encode=utf-8
from datetime import datetime,timedelta
 
weekdays = ['Monday','Tuesday','Wednesday','Thursday','Friday','Saturday','Sunday']
 
def get_previous_byday(dayname,start_date=None):
    if start_date is None:
        start_date = datetime.today()  #获取当前时间
 
    day_num = start_date.weekday() #获取时间的星期
    day_num_target = weekdays.index(dayname) #获取查询星期
    days_ago = (7 + day_num - day_num_target) % 7  #获取日期差的天数
    if days_ago == 0:
        days_ago = 7
    target_date = start_date - timedelta(days=days_ago) #计算时间差
    return target_date
 
 
print('现在时间：',datetime.today())
print(get_previous_byday('Monday'))
```