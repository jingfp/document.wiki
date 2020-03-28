### 简介
> Git是一个开元的分布式版本控制系统，可以有效、高速的处理从很小到很大的项目版本管理，Git是==linus Torvalds==为了帮助管理Linux内核开发而开发的一个开放源码的版本控制软件

### Git与SVN对比
1. #### SVN
SVN是集中式版本控制系统，版本库是集中放在中央服务器的，而干活的时候，用的都是自己的电脑，所以首先要从中央服务器哪里得到最新的版本，然后干活，干完后，需要把自己做完的活推送到中央服务器。集中式版本控制系统是必须联网才能工作，如果在局域网还可以，带宽够大，速度够快，如果在互联网下，如果网速慢的话，就郁闷了。

###### 下图就是标准的集中式版本控制工具管理方式
![SVN框架图](git/1.png)


集中管理方式在一定程度上看到其他开发人员在干什么，而管理员也可以很轻松掌握每个人的开发权限。但是相较于其优点而言，集中式版本控制工具缺点很明显

- 服务单点故障
- 容错性差

2. #### Git
Git是分布式版本控制系统，那么它就没有中央服务器的，每个人的电脑就是一个完整的版本库，这样，工作的时候就不需要联网了，因为版本都是在自己的电脑上。既然每个人的电脑都有一个完整的版本库，那多个人如何协作呢？比如说自己在电脑上改了文件A，其他人也在电脑上改了文件A，这时，你们两之间只需把各自的修改推送给对方，就可以互相看到对方的修改了。

###### 下图就是分布式版本控制工具管理方式
![git框架图](git/2.png)

### Git工作流程
1. 从远程仓库中克隆 Git 资源作为本地仓库
2. 从本地仓库中checkout代码然后进行代码修改
3. 在提交前先将代码提交到暂存区
4. 提交到本地仓库，并且本地仓库中保存修改的各个历史版本
5. 在修改完成后，需要和团队成员共享代码时，可以将代码push到远程仓库
![git工作流程.png](git/3.png)

### 工作区和暂存区
Git和其他版本控制系统如SVN的一个不同之处就是有暂存区的概念。
什么是工作区（Working Directory）？
工作区就是你在电脑里能看到的目录，比如我的reporstory文件夹就是一个工作区。
有的同学可能会说repository不是版本库吗怎么是工作区了？其实repository目录是工作区，在这个目录中的“.git”隐藏文件夹才是版本库。这回概念清晰了吧。
Git的版本库里存了很多东西，其中最重要的就是称为stage（或者叫index）的暂存区，还有Git为我们自动创建的第一个分支master，以及指向master的一个指针叫HEAD。
![工作区提交到暂存区](git/4.png)
分支和HEAD的概念我们稍后再讲。前面讲了我们把文件往Git版本库里添加的时候，是分两步执行的：
第一步是用git add把文件添加进去，实际上就是把文件修改添加到暂存区；
第二步是用git commit提交更改，实际上就是把暂存区的所有内容提交到当前分支。

因为我们创建Git版本库时，Git自动为我们创建了唯一一个master分支，所以，现在，git commit就是往master分支上提交更改。
你可以简单理解为，需要提交的文件修改通通放到暂存区，然后，一次性提交暂存区的所有修改。

### 搭建私有Git服务器
远程仓库实际上和本地仓库没啥不同，纯粹为了7x24小时开机并交换大家的修改。GitHub就是一个免费托管开源代码的远程仓库(目前可以个人创建私有仓库，但是协同者人数不能超过3人)。自己搭建一台Git服务器作为私有仓库使用。
搭建Git服务器需要准备一台运行Linux的机器，在此我们使用CentOS。以下为安装
1. 安装git服务环境准备

```
yum -y install curl curl-devel zlib-devel openssl-devel perl cpio expat-devel gettext-devel gcc cc
```
2. 下载 git压缩包(git-2.5.0.tar.gz)
    1. 解压缩
    2. ```cd git-2.5.0```
    3. ```autoconf```
    4. ```./configure```
    5. ```make````
    6. ```make install```
3. 添加用户

```
adduser -r -c 'git version control' -d /home/git -m git
```
此命令执行后会创建/home/git目录作为git用户的主目录
4. 设置密码

```
passwd git
```
输入两次密码
5. 切换git用户

```
su git
```
6. 创建git仓库

```
git --bare init /home/git/first
```
> 注意：如果不使用“--bare”参数，初始化仓库后，提交master分支时报错。这是由于git默认拒绝了push操作，需要.git/config添加如下代码：
[receive]
      denyCurrentBranch = ignore

### 操作命令

##### 配置名字和邮箱

```
git config --global user.name "bukas"
git config --global user.email "bukas@gmail.com"
```
##### 获取git配置信息

```
git config --list
```

##### 添加文件到版本库，多个文件空格分隔
```
git add hello.java
```

##### 提交文件到仓库

```
git commit -m "log"
```

##### 查看仓库状态

```
git status
```

##### 查看最近到最远的提交日志

```
git log --pretty=oneline
```

##### 回退版本（当前版本是HEAD,上一个版本是`HEAD^`，上上个版本`HEAD^^`，上N个版本`HEAD~N`）
```
git reset --hard HEAD^
或者
git reset --hard xxx(commit id)
```
##### 查看时光机

```
git reflog
```

##### 远程库克隆 （`-b 分支名称`）
```
git clone git@github.com:test/testgit.git
```

##### 创建并切换分支
```
git checkout -b dev（分支名称）
```

##### 切换分支
```
git checkout dev
```
##### 获取远程所有分支
```
git branch -r | grep -v '\->' | while read remote; do git branch --track "${remote#origin/}" "$remote"; done
git fetch --all
git pull --all
```

##### 查看当前分支
```
git branch
```

##### 合并指定分支到当前分支
```
git checkout master //
```
##### 切换分支至主分支
```
git merge dev // 合并dev分支
```
##### 丢弃一个没有被合并过的分支
```
git branch -D dev // 丢弃dev这个分支
```

##### 存储当前工作现场
```
git stash
```

##### 查看当前分支的工作现场
```
git stash list
```

##### 恢复并删除工作现场
```
git stash pop
```

##### 查看所有标签
```
git tag
```

##### 打标签
```
git tag -a <tagname> -m “xxx"
```

##### 删除标签
```
git tag -d <tagname>
```

##### 推送tag到远程
```
git push origin <tagname> // 推送某一个
git push origin —tags  // 推送所有未推送的本地标签
```
##### 删除标签
```
git tag -d <tagname> // 先本地删
git push origin :refs/tags/<tagname> // 删除远程
```
##### 切换远程仓库地址
```
git remote set-url origin https://github.com/jingfp/yunji-yunji-xd.git
```
##### 推送所有分支到远程仓库
```
git push --all
```
##### 推送所有tag到远程仓库
```
git push --tag
```
##### 查看当前远程仓库路径
```
git remote -v
```