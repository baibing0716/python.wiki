# 一、 os模块------处理文件和目录
```
（1） 目录设置

os.getcwd()                                                   # 获取当前的工作目录

os.chdir("新路径")                                            # 切换当前的工作目录到新路径

os.pardir()                                                  # 获取当前目录的上一级目录

os.mkdir("./tmp", 0777)                                      # 只能创建单级目录

os.makedirs("./tmp/home/monthly/", 0777, exist_ok=Fasle)     # 创建多级目录 如果目录存在，exist_ok=Fasle触发异常，exist_ok=True什么也不产生

os.replace(src, dst, *, src_dir_fd=None, dst_dir_fd=None)    # 【重命名文件或目录】 通常用法

（2） 文件设置

（3） 权限设置
```
# 二、 sys模块