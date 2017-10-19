从远程库克隆：git clone git@github.com:michaelliao/gitskills.git
已经commit版本回退：git reset --hard head~Number 要回退到前几个版本

git reset --hard 3628164 回退到的版本号

加到暂存区$ git add readme.txt
提交到版本库$ git commit -m "append GPL"

查看工作区和版本库里面最新版本的区别：git diff HEAD -- readme.txt

丢弃工作去的修改git checkout -- file

确实要从版本库中删除该文件，那就用命令git rm删掉，并且git commit提交到版本库

如果误删那么git checkout -- file


把dev分支的工作成果合并到master分支上:$ git merge dev

删除dev分支$ git branch -d dev

查看分支$ git branch

从master创建dev分支，然后切换到dev分支：$ git checkout -b dev master

查看分支：git branch

创建分支：git branch <name>

切换分支：git checkout <name>

创建+切换分支：git checkout -b <name>

合并某分支到当前分支：git merge <name>

删除分支：git branch -d <name>

 git log --oneline --before={3.weeks.ago} --after={2010-04-18} --no-merges

准备合并dev分支，请注意--no-ff参数，表示禁用Fast forward:$ git merge --no-ff -m "merge with no-ff" dev

修复bug时，我们会通过创建新的bug分支进行修复，然后合并，最后删除；

当手头工作没有完成时，先把工作现场git stash一下，然后去修复bug，修复后，再git stash pop，回到工作现场

•查看远程库信息，使用git remote -v；


•本地新建的分支如果不推送到远程，对其他人就是不可见的；


•从本地推送分支，使用git push origin branch-name，如果推送失败，先用git pull抓取远程的新提交；


•在本地创建和远程分支对应的分支，使用git checkout -b branch-name origin/branch-name，本地和远程分支的名称最好一致；


•建立本地分支和远程分支的关联，使用git branch --set-upstream branch-name origin/branch-name；


•从远程抓取分支，使用git pull，如果有冲突，要先处理冲突。



