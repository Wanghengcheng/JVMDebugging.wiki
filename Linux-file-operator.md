**查找文件**

whereis locate find 命令

**文件操作命令：**

touch 创建一个新文件

cat 从第一行打开一个文件

tac 从最后一行打开一个文件

more 一页一页显示文件,/ 向下查询

less 此命令更好用,pageup 向上翻,pagedown 向下翻

/向下查询 ?向上查询 n重复向下查询 N重复反向查询

Tail -n 100显示最后100行内容

head -n 100显示上面100行内容

head -n 20 file | tail -n 10显示 10-20行内容

od 用来打开非文本文件

**关于目录**
cd 

pwd 显示当前目录

mkdir

rmdir

*  . 当前目录
*  .. 上一个目录
*  ~ 当前用户根目录
*  ~account account用户的根目录

**文件属性**
ls -al 显示文件以及所有属性 权限

可以通过info ls去看具体用法

**文件权限相关命令：**
chgrp: 改变文件所属用户组  charp -r 递归改变，包括目录下的子目录和文件

chown: 改变文件所有者

chmod: 改变文件的权限

su - vbird 切换身份为vbird
sudo 不需要输入切换身份的密码

用sudo 需要用root 用户 用visudo命令增加要有root权限的用户 修改的其实是/etc/sudoers文件

只需要在76行处加：username ALL=(ALL)  ALL 即可

netstate

ssh username@ip
如果远程里面可以ssh ip 表示当前用户链接。

sed 处理行

awk 处理列 处理文件

netstat -anp| grep 80

ctrl z

！mvn 表示最后一次执行的快捷键

云雀做笔记 阿里内部

sublime 

张荣华 阿里
周涛明 阿里


psp 看绑定IP 机器分组信息    etc/hosts  ihost hostplus etc下面的文件很重要  etc/profile     环境配置

vim 操作
0 所行行首
$ 所行行尾