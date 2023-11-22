# 一、正则表达式的简介
## 1. 单个字符---通配符
```
语法	        通配符匹配作用解析

.	            默认匹配除\n之外的任意一个字符,若指定flag=DOTALL则匹配任意字符,包括换行【除\n外任意单个字符】

\	            转义字符,通常情况下使后一个字符改变原来的意思,也就是脱意字符

[x..y]	        字符集(字符类),此参数用来指定一个字符查找范围                              【指定字符查找范围】

\A	            只从字符开头匹配,如果使用·re.search("\Aabc","alexabc")则匹配不到的结果 【指定匹配原则：从pattern开始匹配】

\Z	            只匹配字符结尾,匹配字符结尾是指定数据的字符串,同$符号作用相同                  

\d	            匹配数字,范围是[0-9],匹配0-9中的任意数字                               【匹配数字】

\D	            匹配非数字,范围是[^\d],匹配除了数字以外的其他字符

\w	            匹配数字或字符,匹配范围[A-Za-z0-9]                                     【匹配数字或字母】

\W	            匹配非字符或数字,匹配范围非[A-Za-z0-9]

s	            匹配空白字符,例如匹配re.search("\s+","ab\tc1\n3").group()结果为'\t'    【匹配空白字符】
```
## 1.2 单个字符通配符的示例
```
// 正则符号(.): 匹配除了换行符以外的任意一个字符,一个点只代表一个字符.

>>> import re
 
>>> re.search("he.o","helo hello helllo hellllo").group()                            # search(pattern, "src1 src2 ...").group 返回第一个匹配
'helo'
>>> re.search("he...o","helo hello helllo hellllo").group()
'helllo'
>>> re.findall("he.o","helo heao hello helllo hellllo")                              # findall(pattern, "src1 src2 ...")      返回所有的匹配项
['helo', 'heao']

// 转义符号(\): 匹配数据时,需要转义的使用会用到,这个转义字符.
>>> re.search("..\\t","hello\t lyshark\n").group()
'lo\t'
>>> re.search("\\t","hello\t lyshark\n").group()
'\t'
>>> re.search("\t","hello\t lyshark\n").group()
'\t'
>>> re.search(r"\\","hello\\lyshark").group()
'\\'

// 范围符号([]): 匹配查找指定的数据范围,通常使用[0-9] [a-z] [A-Z]这几个匹配格式.
>>> re.search("[0-9]","hello 1,2,3,4,5").group()
'1'
>>> re.findall("[0-9]","hello 1,2,3,4,5")
['1', '2', '3', '4', '5']
>>> re.search("[^0-9]","hello 1,2,3,4,5").group()
'h'
>>> re.search("[a-z]","hello 1,2,3,4,5").group()
'h'
>>> re.search("^[a-z]","hello 1,2,3,4,5").group()
'h'
>>> re.search("[^a-z]","hello 1,2,3,4,5").group()
' '
>>> re.search("[^A-Z]","hello 1,2,3,4,5").group()
'h'
```
# 二、匹配次数的通配符
## 2.1 匹配次数通配符
```
语法	            通配符匹配作用解析

.	                默认匹配除\n之外的任意一个字符,若指定flag=DOTALL则匹配任意字符,包括换行

^	                匹配以指定字符开头的数据,search(r"^a","\nabc\neee",flags=re.MULTILINE)             【匹配指定以xxx开头】 【字符串】

$	                匹配以指定字符结尾的数据,search("foo$","bfoo\nsdfsf",flags=re.MULTILINE).group()   【匹配指定以xxx结尾】 【字符串】

竖线	                匹配选择竖线左边或右边的字符,search("abc竖线ABC","ABCBabcCD").group() 结果['ABC']  【匹配可选】          【字符串】

*	                匹配*号前的字符0次或多次,findall("ab*","cabb3abcbbac") 结果['abb', 'ab', 'a']      【出现0次、多次】     ## 单个字符 ##

+	                匹配前一个字符1次或多次,findall("ab+","ab+cd+abb+bba") 结果['ab', 'abb']           【出现1次、多次】      ## 单个字符 ##

?	                匹配前一个字符1次或0次,findall("ab?","ab,a,abc,abcde") 结果['ab', 'a', 'ab', 'ab'] 【出现0次、1次】       ## 单个字符 ##

{m}	                匹配前一个字符出现过m次,search("hello{2}","hello,helloo).group() 结果['helloo']    【匹配出现次数m】      ## 单个字符 ##

{n,m}	                匹配前一个字符,最少出现过n次,最多出现过m次                                         【匹配出现次数范围n <= range <= m】 ## 单个字符 ##

(?P...)	                分组匹配,search("(?P[a-zA-Z]+)(?P[0-9]+)","lyshark22").groupdict("temp")       "(?P[a-zA-Z]+)(?P[0-9]+)" 为pattern  lyshark22为src

```
## 2.1 匹配边界的示例
```
// 开头结尾符号(^$): ^匹配指定字符开头的数据,$匹配指定字符结尾的数字
>>> re.search(r"^h","hello world")
<re.Match object; span=(0, 1), match='h'>
>>> re.search(r"^h","hello world").group()
'h'
 
>>> re.search(r"world$","hello\nworld")
<re.Match object; span=(6, 11), match='world'>
>>> re.search(r"world$","hello\nworld").group()
'world'

// 匹配次数(* + ?): * 任意次 + 至少1次 ? 0次或1次 （针对通配符前的单个字符）
>>> re.findall("ab*","abccba23acbcabb")
['ab', 'a', 'a', 'abb']

>>> re.findall("ab+","abccba23acbcabb")
['ab', 'abb']

>>> re.findall("ab?","ab,abc,abb,abcd,a,acd,abc")
['ab', 'ab', 'ab', 'ab', 'a', 'a', 'ab']
 
>>> re.findall("ab?","ab,a,abc,abcde")
['ab', 'a', 'ab', 'ab']


// 匹配可选(|)：匹配选择竖线左边,或者右边的任意一种情况
>>> re.search("abc|ABC","ABCBabcCD").group()
'ABC'
 
>>> re.findall("abc|ABC","ABCBabcCD")
['ABC', 'abc']

// 匹配单个字符出现的次数(x{m}): 匹配前一个字符x,出现过m次的行.
>>> re.search("hello{2}","hello,helloo,hellooo,helloooo").group()
'helloo'
 
>>> re.search("hello{3}","hello,helloo,hellooo,helloooo").group()
'hellooo'

// 匹配单个字符出现的次数(x{n,m}): 匹配前一个字符x,最少出现过n次,最多出现过m次.
>>> re.search("hello{1,2}","hello,helloo,hellooo,helloooo").group()
'hello'
 
>>> re.findall("hello{1,2}","hello,helloo,hellooo,helloooo")
['hello', 'helloo', 'helloo', 'helloo']

=======================分组匹配=======================
// 分组匹配((?P<name>...)): 匹配相关条件并自动分组,并打印出结果,其中?P<..>是固定写法,后面紧跟正则规则.
>>> number = "371481199306143242"
>>> re.search("(?P<province>[0-9]{4})(?P<city>[0-9]{2})(?P<birthday>[0-9]{4})",number).groupdict()
{'province': '3714', 'city': '81', 'birthday': '1993'}
 
>>> re.search("(?P<name>[a-zA-Z]+)(?P<age>[0-9]+)","lyshark22").groupdict("temp")
{'name': 'lyshark', 'age': '22'}
```