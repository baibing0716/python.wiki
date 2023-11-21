# 一、 shutil模块
## 1.1 shutil模块支持文件目录的操作
```
（1） 文件拷贝--文件内容的拷贝

（2） 递归拷贝--某个目录下【包括子目录下】的所有文件

（3） 递归删除--类似rm -rf 

（4） 文件重命名或移动

（5） 文件的打包、压缩
```
## 1.2 文件拷贝
```
>>> import shutil
>>>
>>> shutil.copyfileobj(open("/etc/passwd","r"),open("/tmp/passwd","w"))                      # 将/etc/passwd文件中的内容,拷贝到/tmp/passwd文件中去，tmp目录下的passwd文件必须存在，否则会报错


>>> shutil.copyfile("/etc/passwd","/tmp/passwd")                                             # 将/etc/passwd文件中的内容,拷贝到/tmp/passwd文件中去,且目标文件无需存在.

```
## 1.3 递归拷贝
```
>>> import shutil
>>>
>>> shutil.copytree("/etc","/tmp", ignore=shutil.ignore_patterns('*.conf', 'tmp*'))          # 递归拷贝/etc目录下的所有文件,拷贝到/tmp目录下,目标目录不能存在,ignore的意思是排除.
```
## 1.4 递归删除
```
>>> import shutil
>>>
>>> shutil.rmtree("/etc")                                                                    # 递归删除/etc文件夹中的所有内容.
```
## 1.5 文件重命名或移动
```
>>> import shutil
>>>
>>> shutil.move("file1","file2")
```
## 1.6 文件或目录的压缩、解压
```
---------------------------------压缩--------------------------------
>>> import shutil
>>>
>>> ret = shutil.make_archive("/etc/","gztar",root_dir='/home/')                             # 将/etc/下的文件打包放置到/home/目录下 格式为gztar
---------------------------------压缩--------------------------------

--------------------------------解压缩-------------------------------
# (1) 通过zipfile模块进行文件的解压缩
>>> import zipfile
>>>
# 压缩
>>> z = zipfile.ZipFile('lyshark.zip', 'w')
>>> z.write('lyshark.log')
>>> z.write('data.data')
>>> z.close()
 
# 解压
>>> z = zipfile.ZipFile('lyshark.zip', 'r')
>>> z.extractall()
>>> z.close()

# (2) 通过tarfile模块进行文件的解压缩
>>> import tarfile
>>>
# 压缩
>>> tar = tarfile.open('your.tar','w')
>>> tar.add('/bbs2.log', arcname='bbs2.log')
>>> tar.add('/cmdb.log', arcname='cmdb.log')
>>> tar.close()
 
# 解压
>>> tar = tarfile.open('your.tar','r')
>>> tar.extractall()  # 可设置解压地址
--------------------------------解压缩-------------------------------
```