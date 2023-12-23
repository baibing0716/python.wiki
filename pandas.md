# 1. 遇见的问题
```
(1) 将文件名命名为pandas.py ---------------不能命名为pandas.py否则导入import pandas as pd就会报错
Traceback (most recent call last):
  File "D:/baibing/work/Learning/Python/dataAnalysisi/panadsLearning/pandas.py", line 2, in <module>
    import pandas as pd
(2) pycharm对函数提示按住ctrl，鼠标移动到函数上可显示函数提示

(3) pandas与numpy区别： （a）numpy的index仅支持数字，pandas同时支持数字索引和标签索引

                       （b）numpy主要用于number类型，内部集成大量矩阵模块（矩阵运算、线性代数、fft、生成随机数、支持灵活广播机制）

                       （c）pandas主要用于数据处理与分析，支持数据读写、数值计算、数据处理和数据可视化、支持广播机制
```
# 一、pandas库介绍
## 1.1 pandas核心数据结构
```
import numpy as np
import pandas as pd

(1) Series: 一维数组； 与np.arary相比，Series可以设置自定义index（与List、np.array共同点： 都可以存储不同数据类型）

            Series可以看成是一个定长的有序的字典

(2) Time-Series: 以时间为索引的Series（index = 时间）

(3) DataFrame: 二维的表格数据结构
```
## 1.2 Series
```
---------------------------------------Series创建------------------------------
（1） 根据python基础类型List创建Series
coutries = ['USA', 'Nigera', 'Finance', 'Ghanna']
mydata = [100, 200, 300, 400]

pd.Series(data=mydata, key=coutries)                    # pd.Series(['USA', 'Nigera', 'Finance', 'Ghanna'], [100, 200, 300, 400])    # 后边的List是index
                          
                                                        # 可以简写为pd.Series(mydata, coutries)
（2） 根据python基础类型Dictionary创建Series
mydict = {'b': 1, 'a': 0, 'c': 2}
pd.Series(data=mydict)

（3） 根据numpy ndarray创建Series
np_arr = np.arrary(mydata)                     # 以List对象mydata作为参数 创建np.arrary
pd.Series(np_arr)                              # 以np.arrary对象作为参数 创建pandas.Series

（4） 从标量创建Series，数据是标量，则必须提供index
pd.Series(5., index=['a', 'b', 'c', 'd', 'e'])
---------------------------------------Series创建------------------------------
---------------------------------------Series访问------------------------------
s1 = pd.Series(['USA', 'Nigera', 'Finance', 'Ghanna'], [100, 200, 300, 400])

索引方法：
     （1） 显示索引： 使用自定义key作为index，推荐使用 .loc[]     【闭区间】

     （2） 隐式索引： 使用int作为Index，      推荐使用 .iloc[]    【闭区间】
================================================================================================
从numpy.array的索引访问引出pd.Series的索引方法
arr = np.array([85, 59, 6, 5, 17])

arr[0]                                     访问单个元素

arr[[0,0,1,1]]                             使用list的方式访问 或者重新生成新的np.array

arr[[True, True, False, False, True]]      使用bool_list的方式访问 或者重新生成新的np.array

得pd.Series的访问方式完全兼容numpy.array
s = pd.Series(data=arr, key=["tom", "jerry", "jack", "sherry", "mk"]);

s[0]                                       输出 85

s[[0,0,1,1]]                               输出 tom 85
                                                tom 85
                                                jerry 59
                                                jerry 59

s[[True, True, False, False, True]]        输出 tom 85
                                                jerry 59
                                                mk 17

****************************************************************
pd.Series特有访问
s["tom"]                                   通过key

s["tom", "jerry"]                          通过key list

s["tom", "jerry", "tom", "jerry"]          通过重复key list

s.loc["tom"]                               同上 显示索引（key）访问 

s.loc["tom", "jerry"]                      同上

s.loc["tom", "jerry", "tom", "jerry"]      同上

s.iloc[0]                                  iloc只支持int 隐式索引

s.iloc[[0,0,1,1]]  

s_bool = pd.Series([True, True, False, False, True])
n_bool = np.array([True, True, False, False, True])
l_bool = np.array([True, True, False, False, True])

s[s_bool]                                 XXXXXX   用pd.Series方法构造的s_bool访问 pd.Series的时候，要注意【索引对齐】，索引内容必须要求一致
s[n_bool]                                 OK
s[l_bool]                                 OK

解决方式：用Series的构建的bool_list访问Series必须指定key
s_bool = pd.Series([True, True, False, False, True], key=["tom", "jerry", "jack", "sherry", "mk"])
****************************************************************
================================================================================================
切片方法：
（1） 数组切片   s[1:3]                            # 【数字切片是 [ )】
  
（2） 字典切片   s["jerry":"sherry"]               # 【字符串切片区间 []】

（3） loc切片    s.loc["jerry":"sherry"]           # 同(2)一样 区间

（4） iloc切片   s.iloc[1:3]                       # 同(1)一样 区间 
---------------------------------------Series访问------------------------------
---------------------------------------Series属性------------------------------
s = pd.Series(data=[150, 150, 150, 300], key=["语文", "数学", "英语", "理综"])

s.shape          #输出 (4,) 表示一维的 shape输出类型是元组

s.size           #输出 4 

s.index          #输出Index(["语文", "数学", "英语", "理综"], dtype='object') 本质其实是np.array

s.name           # 通常构造series对象时指定，表示的是列的属性  如：s = pd.Series(data=[150, 150, 150, 300], name="成绩")

s.values         #输出array([150, 150, 150, 300], dtype=int64)  本质其实是np.array

s.head()         # 不写数字 默认显示前5行 s.head(2) 显示前2行  本质其实是Series的切片操作 应用：查看数据结构

s.tail()         # 不写数字 默认显示尾5行 s.tail(2) 显示后2行  本质其实是Series的切片操作 应用：查看数据内容

s.sort_values()  # 默认升序 按值排序  属性ascending=True 升序   ascending=False 降序

s.sort_index()   # 默认升序 按key排序 属性ascending=True 升序   ascending=False 降序

s.value_counts() # 统计每个值出现的次数

s.unique()       # 对Series去重
============================空值============================
dic = {
    "name": "tom",
    "address": "北京"
}
s = pd.Series(data=dic, key=["name", "address", "email"])

输出s
name    tom
address 北京
email   NaN                           # NaN(空值)

空值处理函数：
（1） s.isnull()                     # series对象中是否存在空值, 返回bool_list;        结合s.isnull().any() 查看大数据集下是否有空值

（2） s.notnull()                    # series对象是否全都不为空，返回bool_list;        结合s.notnull().all()查看大数据集下是否有空值
============================空值============================ 
---------------------------------------Series属性------------------------------
---------------------------------------Series运算------------------------------
(a) 适用所有numpy.array的两种运算机制  （I）聚合运算  （II）广播机制  

(b) Series和Series运算本质其实遵守了广播机制

    numpy 和 Series直接运算是XXXXXX,  需要将numpy转化为Series即可

(c) Series 和 Series运算 | Series 和 数字直接运算 | Series的聚合运算

支持的算法运算： + - * /
s1 = pd.Series([1, 2, 3, 4], ['London', 'HongKong', 'Lagos', 'Humbi'])
s2 = pd.Series([1, 3, 6, 4], ['London', 'Accra', 'Lagos', 'Delhi'])

(1) s1 - s2 输出如下：
Accra    NaN
Delhi    NaN
HongKong NaN
Lagos    -3.0
London   0.0
Humbi    Nan
dtype: float64

(2) s1 + s2 输出如下：
Accra    NaN
Delhi    NaN
HongKong NaN
Lagos    9.0
London   2.0
Humbi    Nan
dtype: float64

(3) s1 * s2 输出如下:
Accra    NaN
Delhi    NaN
HongKong NaN
Lagos    18.0
London   1.0
Humbi    Nan
dtype: float64

s1.add(s2, fill_value=0);              # s1 + s2之后空值用0填充
s1.sub(s2, fill_value=0);              # s1 - s2之后空值用0填充
s1.mul(s2, fill_value=0);              # s1 * s2之后空值用0填充
s1.div(s2, fill_value=0);              # s1 / s2之后空值用0填充
---------------------------------------Series运算------------------------------
```
## 1.3 DataFrame
```
---------------------------------------DataFrame属性------------------------------
（1） df.types            列数据类型

（2） df.ndim             数据维度

（3） df.shape            形状

（4） df.size             元素个数

（5） df.T                转置结果

（6） df.keys()           keys      

（7） df.items()          键值对

（8） df.index            行标签

（9） df.column           列标签

（10）df.values           数据

（11）df.describe()       描述
---------------------------------------DataFrame属性------------------------------
---------------------------------------DataFrame创建------------------------------
(1)  一维的np.array、list、dict或Series
df1 = {'Name': pd.Series(['Jon', 'Aaron', 'Todd'], index=['a', 'b', 'c']),
      'Age': pd.Series(['39', '34', '32', '33'], index=['a', 'b', 'c', 'd']),
      'Nationality': pd.Series(['UK', 'China', 'USA'], index=['a', 'b', 'c'])
      }

df2 = {'Name': ['George', 'Ann', 'Tino', 'Charles', 'Phil'],
       'Age': [40, 24, 31, 21, 37],
       'year': [2012, 2012, 2013, 2014, 2014]
      }

mydf1 = pd.DataFrame(df1, index=list("ABC"))                                                                  # index 行索引 列索引： Name Age Nationality

mydf2 = pd.DataFrame(df2, index=list("ABCDE"))                                                                # index 行索引 列索引： Name Age year

mydf3 = pd.DataFrame(data=np.random.randint(0,100, size(3,5)), index=list("abc"), column=list("ABCDE"))       # index 行索引 column列索引

mydf4 = pd.read_csv()                                                                                         # 读csv文件保存成dataframe

mydf5 = pd.read_table()                                                                                       # 读普通文件保存成dataframe

=================================================================================
# header     设置那几行作为行标签  默认第一行 0
# index_col  设置那几行作为列标签  默认第一行 0
# sheet_name 设置读取哪个工作表 （1）可以设置sheet_name (2) 可以设置index sheet的起始index=0
# mydf6.to_excel("新文件名") 将mydf6保存成新的excel文件

mydf6 = pd.read_excel("路径文件名", header=0, index_col=0, sheet_name="名字")                                 
=================================================================================
s = pd.Series(data=np.random.randint(0,100, size=5), index='abcde', name='Python')                            # s.shape 输出 (5,)
df7 = pd.DataFrame(data=s)                                                                                    # df7.shape 输出(5,1)
---------------------------------------DataFrame创建------------------------------
---------------------------------------DataFrame访问------------------------------
    A   B   C   D   E
a  39  89  15  93   6 
b  65  98  97  33   17
c  52  23  71  70   72

（1）索引      字典方式 df["A"]                    访问第一列
              属性方式 df.A                        访问第一列
              列表方式访问df[["A","B"]]            访问第一、二列
           
              行索引方法 df.loc['a']               访问第一行数据
              行索引列表方法df.loc[['a','b']]      访问第一、二行数据 
              行隐式索引 df.iloc[0]
              行列表隐式索引 df.iloc[[0,2]]        访问第一、二、三行数据

              dataframe元素的访问逻辑：与numpy元素访问逻辑一致（先行后列） 比如访问89元素 
              df.loc['a', 'B']                    比较推荐 直接访问
              df.iloc[0, 1]
              df["B"].loc["a"]                    间接访问(赋值时会有风险)
              df["B"].iloc[0]                     间接访问(赋值时会有风险)
              df["B"]["a"]                        间接访问(赋值时会有风险)
              df["B"].values[0]                   间接访问(赋值时会有风险)

（2）切片      直接用【】时，索引表示的是列索引，切片时表示的行切片

              df["a":"b"]                         取的是前两行的数据 行切片
              df.loc["a":"b"]                     同上 行切片
              bool_l = [True, False, True]
              df.loc[bool_l]                      取的是第一行、三行

              df.loc[:, "A":"B"]                  取的是前两列    列切片
              df.iloc[:, 0:2]                     取的是前两列    列切片
              bool_l = [True, False, True, False, False]
              df.loc[:, bool_l]                   取的是第一列、三列
            

（3）at/iat                                       # 单值访问 单标签访问

（4）isin/notin

（5）where()

（6）query()

（7）get()

（8）lookup()
---------------------------------------DataFrame访问------------------------------
---------------------------------------DataFrame运算------------------------------
（1） dataframe与 数字运算        广播

     dataframe与 List运算        广播运算  沿着行的方向会用已有的数据填充 进行各个数字相加

     dataframe与 numpy.array运算 广播运算  沿着行的方向会用已有的数据填充 进行各个数字相加

     dataframe与 Series运算      默认沿着列的方向相加（****详见示例） axis = 0 行索引对齐  axis = 1 列索引对齐
  
     dataframe与 dataframe运算   必须满足索引对齐

(2)  dataframe的聚合运算

     df.mean(axis='columns')            # 默认是按列求 每列均值      df.mean(axis=0) 

     df.mean(axis='index')              # 求每行的均值               df.mean(axis=1) 

示例：
s1 = pd.Series(data=[1,2,3,4], index=["a","b","c","d"])
df = pd.DataFrame(data=np.random.randint(0, 10, size=(4,4)), index=["a","b","c","d"], columns=["A", "B", "C","D"])

df + s1  结果如下：
    A   B   C   D   a   b   c   d
a NaN NaN NaN NaN NaN NaN NaN NaN
b NaN NaN NaN NaN NaN NaN NaN NaN
c NaN NaN NaN NaN NaN NaN NaN NaN
d NaN NaN NaN NaN NaN NaN NaN NaN

df.add(s1, axis = 0) 结果如下：           df.add(s1, axis = 1) 结果同上 

    A   B   C   D
a   8   4  10   9
b   9  11   2   2
c  10   9  12  12
d   8   8   7   5                  
---------------------------------------DataFrame运算------------------------------
```
# 二、数据处理
## 2.1 数据处理分类
```
（1） 数据清洗------空值去除(isna/isnull/notma/notnull、fillna、dropna)、重复值去除(duplicate、drop_duplicates)、删除(drop)、替换(replace)

（2） 数值运算------通函数、广播机制、字符串向量化、时间类型向量化

（3） map -------字典、函数

     apply-------对series逐元素转化、对dataframe逐series转化

     applymap----对dataframe逐元素转换

（4） pipe--------流水线函数处理

（5） 合并与拼接---concat、merge、join、append

```
## 2.2 空置的处理
```
Python的空值 None         type(None)       类型 NoneType 对象类型

Pandas的空值 Nan(显示符)  type(np.nan)     类型 float        

（1）Pandas的Nan不能参与运算，Nan仅仅是一个展示符号，表达空值使用的是np.nan

（2）np.nan和任何数运算的结果都是nan

（3）Pandas会将Python的None优化为np.none
------------------------------------------------------------------------------
isnull()            判断dataframe中是否存在nan     

  df.isnull().any()         查看哪些列存在空值

  df.isnull().any(axis=1)   查看哪些行存在空值

notnull()           判断dataframe中全部都不是nan

  df.notnull().all()        查看哪些列存在空值  (上面的逆向操作)

  df.notnull().all(axis=1)  查看哪些列存在空值  (上面的逆向操作)

dropna()           按行删除空值

  df.dropna(axis=1, how="all") axis 空值删除的方向 how 什么情况下删除  all 整行全为空删除  any 有一个Nan就删除整行          

fillna()
  df.fillna(value=20)               按固定值填充np.nan
  
  df.fillna(value=df.mean())        按每列的均值填充np.nan
  
  df.fillna(axis=1, method="ffill") 按已有值在列方向上填充np.ffill      

                                    method方法： backfill、bfill 向后填充   pad、ffill 向前填充
------------------------------------------------------------------------------
```
## 2.3 多层级索引的构造
```
--------------------------------------------------------------
            2022年                      2023年
       收入    成本     费用     收入   成本     费用
#90    5474   3841      533     8300   5300     765

#92    3692   1987      872     9860   6890     832

#95    8652   6300      987     7800   5610     654
--------------------------------------------------------------
列索引的多层级构造方式
（1）columns = pd.MultiIndex.from_product([["2022年", "2023年"], ["收入", "成本", "费用"]])           # 多层级列索引  MultiIndex多层级索引类 from_product方法

（2）columns = pd.MultiIndex.from_array([["2022年", "2022年", "2022年", "2023年", "2023年", "2023年"],# 二维List  from_array构造多层级列索引
                                         ["收入", "成本", "费用", "收入", "成本", "费用"]])

（3）columns = pd.MultiIndex.from_tuple(("2022年", "收入"), ("2022年", "成本"), ("2022年", "费用"),   # 元组的方式 from_tuple构造多层级列索引
                                        ("2023年", "收入"), ("2023年", "成本"), ("2023年", "费用"))

index = np.array(["#90", "#92", "#95"])                                                       # 单层级行索引

data = np.random.randint(1000, 10000, size=(3, 6))                                            # 最终数据格式 3 行 6列

df = pd.DataFrame(data = data, index = index, columns=columns)
--------------------------------------------------------------
行索引的多层级构造方式

index = pd.MultiIndex.from_product([["张三", "李四"], ["期中", "期末"]])

columns = np.array(["Python", "Java", "C"])

data = np.random.randint(0, 100, size=(4, 3));

df = pd.DataFrame(data = data, index = index, columns=columns)

                 Python      Java       C
        期中      61          37        51
张三
        期末      26          85        26

        期中      76          87        47
李四
        期末      34          12        1
```