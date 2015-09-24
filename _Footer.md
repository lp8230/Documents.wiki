# 以后要少用git pull.
多用git fetch,git merge,git rebase,git pull --rebase
http://blog.csdn.net/largetalk/article/details/7423015 
http://www.cnblogs.com/flying_bat/p/3408634.html 

即使使用git pull 也一定要加上参数，是pull的哪个远程分支。
比如：git pull origin 17Cy/release/WL_150902

最安全的一套流程：
流程一：
先：git fetch origin  更新远程仓库的提交代码和信息到本地
再:   git rebase origin 17Cy/release/WL_150902  把和本地分支关联的远程分支rebase过来
再：gitk查看
流程二：
或者:git pull origin 17Cy/release/WL_150902（尽量不要使用git pull，要学着使用流程一的方法）


1.最最基本的：
    git add XXX XXX
    git commit -m "comment"
    git push origin master:refs/for/master

2.追加提交：
    git add XXX XXX
    git commit --amend --no-edit
    git push origin master:refs/for/master

3.git checkout -b master origin/master 新建一个git分支
    加上参数 -f  的话，就是force，强制执行，放弃本地的修改。

4. repo start master --all 将所有分支指向master。
5.git branch 查看本地分支
6.git branch -r 查看远端分支
7.git checkout 切到某个分支
8.git pull origin 远端分支，更新远端分支。
git pull --rebase（每次提交之前做一下，和远程分支保持一致）(该命令待测试)
9.repo forall -c XXX 为所有的库执行XXX命令
10.git reset --hard 版本号 退回到知道版本
11.git checkout -b AAA BBB本地创建分支AAA和BBB同步
12.备份工作区：
        git stash
        git pull
        git stash list
        git stash pop XXX

        git stash clear

13.怎样撤销add?(命令后面可以加版本)
    git reset --mixed
    怎样撤销commit到add前状态？(命令后面可以加版本)
    git reset --mixed
    怎样撤销commit到add后状态？(命令后面可以加版本)
    git reset --soft

14. commit Log:
14.1
    如果提交的代码的task不在我们自己手上，
    例如：提交FC代码、提交为了debug用的临时画面，
    这种代码提交的时候，统一填下面TaskID：
    http://iredmine/issues/173963

14.2
下周开始，按下面的格式来写CommitLog：

Add ability to display the number zero  <- 主题（一句话描述本次提交的修改点）
                                                  <- 这里空一行
Cupcake ipsum dolor sit. Amet tart cheesecake tiramisu chocolate cake <- 该行及以下 为详细提交Log（可选，需要详细说明是填写详细log）
topping. Icing ice cream sweet roll. Biscuit dragée toffee wypas.
                                                  <- 这里空一行
Redmine/Any: http://iredmine/issues/164834 <- 这里我们填Task成果物所对应的redmine id就可以（提交代码，一般是Coding那个成果物的id）


另：Git Commit写多行LOG的方法：
================================
git commit -m '
1. this is the test
2. update file
'
================================

15.使用RabbitVCS Git工具进行diff的操作手顺：
选择文件有点击右键-》RabbitVCS Git-》Diff Menu-》compare with base

16.commit的一个参考：
git commit -m '
> add screen code for PointFavMenu
> 
> coding for MM_07_23_01 about PointFavMenu.qml PointFavMenu.h PointFavMenu.cpp
> 
> Redmine/Any: http://iredmine/issues/158284
> '

16 git clone命令：
git clone ssh://XXX@igerrit:29418/Doc/17Model/17Cy/21_UI
git clone ssh://igerrit.storm:29418/Src/14Model/iAutoPlatform/JA158/packages/Apps/Setting -b JA158/develop
相关问题：clone的时候哪里都没写错，怎么就是说权限不对呢？可能是远端仓库的ip地址变了..尝试把 @主机名 改为直接 @ip地址  试试。


17.删除untracked 文件。
# 删除 untracked files
git clean -f
 
# 连 untracked 的目录也一起删掉
git clean -fd
 
# 连 gitignore 的untrack 文件/目录也一起删掉 （慎用，一般这个是用来删掉编译出来的 .o之类的文件用的）
git clean -xfd
 
# 在用上述 git clean 前，墙裂建议加上 -n 参数来先看看会删掉哪些文件，防止重要文件被误删
git clean -nxfd
git clean -nf
git clean -nfd

18.  改名字(比如把之前提交的SCLR文件改名为STS文件)：
    git mv fileName newFileName

19.查看git clone时的url.
$ git remote -v

这个命令可以显示对应项目的远程克隆地址。

20.查看HEAD的指向：
git branch -v

21.tracked和untracked全部add:
git add --all

22.遇到非常大的一堆未跟踪的文件，git pull有冲突，git reset也不管用，git checkout单个文件 的话文件太多，怎么办？
先git add --all 进去，然后git commit,然后再git reset 回来，这样的话，这一堆文件就都没有了。


23. 本地修改和远程代码有冲突的场合，例如双方同时修改了工程的.pro文件
> 这个时候pull代码会提示失败，解决方法：
> 1. git add 修改文件
> 2. git commint -m "XXXX" 提交本地修改
> 3. 使用git pull --rebase获取远程代码，使用--rebase参数可以避免产生merge
> 4. 此时如果有文件冲突，手动修改冲突文件后git add 修改后的冲突文件
> 5. git rebase --continue完成pull操作。
> 6. git push origin master:refs/for/master 提交代码

24.从Add之后的状态，回到Add之前的状态：
24.1 从暂存区撤出所有Add过的文件：
git reset XXXX  （XXXX是版本号）
最常用：git reset HEAD （回到最新的提交之后的状态。）
24.2 从暂存区撤出指定的Add过的文件：
git reset XX  (XX是文件名)

25.git checkout -b 分支名 父分支名 和    git branch 分支名 父分支名 的区别：
git checkout -b 是直接检出新的分支到当前工作目录树。
git branch 只是创建分支，之前检出到工作目录树的分支保持不变。

26.(极好用的)交互式添加回滚到暂存区：
git add -i

27.直接进入补丁模式边diff边add.
git add -p

28.比较暂存区和版本库之间的区别。
        git diff --cached

          特别注意一个区别：

git diff 比较的是工作目录树和暂存区的区别, 而不是工作目录树和版本库之间的区别。
git diff --cached 比较的是暂存区和版本库之间的区别。

相关联一个正确的理解：
在做 git diff 时，版本库里的版本、工作目录树、暂存区三者， 都被当成版本“断面”来相互比较，比如，在提交了暂存的全部改动后，不是暂存区里没有内容了，而是暂存区与版本库中最新版本之间的差异完全没有了。

29.比较工作目录树(包括暂存和未暂存的修改)与版本库中的差别：

   git diff HEAD

30.



31.有的时候本地git pull 一下就会提交不上代码，这个时候可以尝试变基到远程master分支。
        命令： git rebase origin/master
        注意点：要本地仓库commit之后才能进行变基。

32.查看本地分支对应的远程分支。
git config --list

