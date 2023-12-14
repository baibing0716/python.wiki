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

(1) Series: 一维数组； 与numpy的arrary相比，Series可以设置index（与List、np.array共同点： 都可以存储不同数据类型）

(2) Time-Series: 以时间为索引的Series（index = 时间）

(3) DataFrame: 二维的表格数据结构
```
## 1.2 Series
```
---------------------------------------Series创建------------------------------
（1） 根据python基础类型List创建Series
coutries = ['USA', 'Nigera', 'Finance', 'Ghanna']
mydata = [100, 200, 300, 400]

pd.Series(mydata, coutries)                    # pd.Series(['USA', 'Nigera', 'Finance', 'Ghanna'], [100, 200, 300, 400])    # 后边的List是index

（2） 根据python基础类型Dictionary创建Series
mydict = {'b': 1, 'a': 0, 'c': 2}
pd.Series(mydict)

（3） 根据numpy ndarray创建Series
np_arr = np.arrary(mydata)                     # 以List对象mydata作为参数 创建np.arrary
pd.Series(np_arr)                              # 以np.arrary对象作为参数 创建pandas.Series

（4） 从标量创建Series，数据是标量，则必须提供index
pd.Series(5., index=['a', 'b', 'c', 'd', 'e'])
---------------------------------------Series创建------------------------------
---------------------------------------Series访问------------------------------
s1 = pd.Series(['USA', 'Nigera', 'Finance', 'Ghanna'], [100, 200, 300, 400])

s2[100]                                        # 表示"USA"
---------------------------------------Series访问------------------------------
---------------------------------------Series运算------------------------------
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
mydf1 = pd.DataFrame(df1)
mydf2 = pd.DataFrame(df2)
---------------------------------------DataFrame创建------------------------------
---------------------------------------DataFrame访问------------------------------
（1）索引

（2）切片

（3）loc/iloc                                        # loc按标签值访问、iloc按数字索引访问 【都支持单值访问或切片查询】

（4）at/iat                                          # 单值访问 单标签访问

（5）isin/notin

（6）where()

（7）query()

（8）get()

（9）lookup()
---------------------------------------DataFrame访问------------------------------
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