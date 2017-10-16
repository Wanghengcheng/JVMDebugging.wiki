ssh username@ip连到远程部署电脑

把代码放在/home/admin/work 目录下 cd /home/admin/work

删除原来的旧代码分支 sudo -u admin rm -rf 代码folder/*
sudo -u admin rm -rf 代码folder/

把svn上新分支代码拉到此目录上sudo -u admin svn checkout 代码路径

杀死当前部署的应用进程：
ps -ef|grep "java"
sudo -u admin kill -9 30888

编译部署新应用
sudo -u admin -H ./build.sh


BCP脚本实时监控

强弱依赖 EOS

限流降级

给类环境介绍
https://www.atatech.org/articles/81541

学习aone 和 gitlab ，还有远程调试
