# 一、 os模块------处理文件和目录
```
（1） 目录设置

os.getcwd()                                                   # 获取当前的工作目录

os.chdir("新路径")                                            # 切换当前的工作目录到新路径

os.pardir()                                                  # 获取当前目录的上一级目录

os.listdir("./tmp/home/monthly/")                            # 查看指定文件夹下【文件或文件夹列表】不包括. 和 .. 

os.mkdir("./tmp", 0777)                                      # 只能创建单级目录

os.makedirs("./tmp/home/monthly/", 0777, exist_ok=Fasle)     # 创建多级目录 如果目录存在，exist_ok=Fasle触发异常，exist_ok=True什么也不产生

os.removedir("./tmp/home/monthly/")                          # 删除当前目录下的某个目录

os.removedirs("./tmp/home/monthly/")                         # 递归删除多级目录

os.rename(src, dst)                                          # 【重命名文件或目录】 os.rename("test","test2")

os.renames(old, new)                                         # 【递归重命名目录或文件】 os.renames("aa1.txt","newdir/aanew.txt")

os.replace(src, dst, *, src_dir_fd=None, dst_dir_fd=None)    # 【重命名文件或目录】 通常用法

（2） 文件设置
----------------------------------------------------------------------------------------------------------------
// os.walk() 以传入的参数path为起点，得到这个起点路径（root），这个起点下的所有的文件夹list（dirs），这个起点下的所有的文件list（files）
os.walk(top[, topdown=True[, onerror=None[, followlinks=False]]])

top -- 是你所要遍历的目录的地址, 返回的是一个三元组(root,dirs,files)。

   （1）root 所指的是当前正在遍历的这个文件夹的本身的地址

   （2）dirs 是一个 list ，内容是该文件夹中所有的目录的名字(不包括子目录)

   （3）files 同样是 list , 内容是该文件夹中所有的文件(不包括子目录)

topdown --可选，为 True，则优先遍历 top 目录，否则优先遍历 top 的子目录(默认为开启)。如果 topdown 参数为 True，walk 会遍历top文件夹，与top 文件夹中每一个子目录。

onerror -- 可选，需要一个 callable 对象，当 walk 需要异常时，会调用。

followlinks -- 可选，如果为 True，则会遍历目录下的快捷方式(linux 下是软连接 symbolic link )实际所指的目录(默认关闭)，如果为 False，则优先遍历 top 的子目录。

for root, dirs, files in os.walk(".", topdown=False):
    for name in files:
        print(os.path.join(root, name))
    for name in dirs:
        print(os.path.join(root, name))
----------------------------------------------------------------------------------------------------------------
```
# 二、 sys模块