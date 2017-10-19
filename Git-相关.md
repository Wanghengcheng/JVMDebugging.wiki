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


