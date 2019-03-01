### Unix 文件系统
#### Unix 文件系统的历史
在最初开发 Unix 系统时，由于操作系统（根目录）变得越来越大，一块盘已经装不下，加上了第二块盘，并规定第一块盘专门放系统程序，第二块盘专门放用户自己的程序，因此挂载的目录点取名为`/usr`。也就是说，根目录`/`挂载在第一块盘，`/usr`目录挂载在第二快盘。除此之外，两块盘的目录结构完全相同，第一块盘的目录（`/bin, /sbin/, /lib, /tmp...`），都在`/usr`目录下重现一次。后来第二块盘也满了，只好又加了第三块盘，挂载的目录点取名为`/home`，并规定`/usr`用于存放用户的程序，`/home`用于存放用户的数据。这种目录结构就延续了下来。
* `/`: 存放系统程序，也就是 At&t 开发的 Unix 程序
* `/usr`： 存放 Unix 系统商（比如 IBM 和 HP）开发的程序
* `/usr/local`: 存放用户自己安装的程序
* `/opt`： 在某些系统，用于存放第三方厂商开发的程序
#### Python 安装目录
系统自带
```
/usr/bin/python2.7
/usr/bin/python2.7-config
/usr/lib/python2.7
/usr/include/python2.7
/usr/share/python
```

如果使用源码包安装 Python 到指定文件夹内（如 `~/.local/python2`）
```
---- python2
    |---- bin
    |---- include
         |---- python2.7 (里面是所有的 .h 头文件)
    |---- lib
         |---- libpython2.7.a
         |---- pkgconfig
         |---- python2.7 (自带的库和第三方的库)
              |---- site-packages (第三方的库： numpy ...)
              |---- unittest
              |---- multiprocessing
              ...
    |---- share
         |---- man
```

There are three types of modules in Python.
1. pure Python modules - modules contained in a single .py file
2. extension modules - modules written in low-level languages like C and have extensions such as .so, .pyd
3. packages - a directory in file system having a special file __init__.py (that makes it recognizable as a package by Python interpreter), containing Python modules or packages
### SSH
#### 连接到远程服务器
```
# log in rem80ofL1note server
$ ssh tao@robin.arts.kuleuven.be
# password: T80ofL1n
```
可能会出现无法将该远程地址加入到 ssh 的 hosts 中，检查 known_hosts 文件的权限  
解决：`$ chmod 0600 ~/.ssh/known_hosts`  
ssh 可以直接用命令 exit 退出  

#### 远程复制文件
在本地电脑运行  
`$ scp your_username@remotehost:/some/remote/directory/ /some/local/directorys`

### git
[连接](https://git-scm.com/book/zh/v1/Git-%E5%88%86%E6%94%AF-%E5%88%86%E6%94%AF%E7%9A%84%E6%96%B0%E5%BB%BA%E4%B8%8E%E5%90%88%E5%B9%B6)  
现在，假如你要开始开发一个新的功能，但是在功能完全实现之前不想 master 分支的用户使用。那么，你可以新建一个分支，在完成之后再将其合并到 master 分支中去。
```
# 新建并切换到分支
$ git checkout -b storage
# 相当于执行下面两条命令
$ git branch storage
$ git checkout storage
```
在几次提交之后，storage 分支的 HEAD 指针会超前于 master 分支的指针。此时你有另一个问题要解决，需要切换回 master 分支。不过在此之前，留心你的暂存区或者工作目录里，那些还没有提交的修改，它会和你即将检出的分支产生冲突从而阻止 Git 为你切换分支。切换分支的时候最好保持一个清洁的工作区域。
```
$ git checkout master
Switched to branch 'master'
```
此时工作目录中的内容和你在解决问题 #53 之前一模一样。接下来创建一个紧急修补分支 hotfix 来展开工作，直到搞定
```
$ git checkout -b hotfix
Switched to a new branch 'hotfix'
$ vim index.html
$ git commit -a -m 'fixed the broken email address'
[hotfix 3a0874c] fixed the broken email address
 1 files changed, 1 deletion(-)
```
有必要作些测试，确保修补是成功的，然后回到 master 分支并把它合并进来，然后发布到生产服务器。用 git merge 命令来进行合并：
```
$ git checkout master
$ git merge hotfix
Updating f42c576..3a0874c
Fast-forward
 README | 1 -
 1 file changed, 1 deletion(-)
```
合并时出现了`Fast forward`的提示。由于当前 master 分支所在的提交对象是要并入的 hotfix 分支的直接上游，Git 只需把 master 分支指针直接右移。由于当前 hotfix 分支和 master 都指向相同的提交对象，所以 hotfix 已经完成了历史使命，可以删掉了。
```
$ git branch -d hotfix
Deleted branch hotfix (was 3a0874c).
```
现在回到 storage 分支继续工作。值得注意的是之前 hotfix 分支的修改内容尚未包含到 storage 中来。如果需要纳入此次修补，可以用 git merge master 把 master 分支合并到 storage；或者等 iss53 完成之后，再将 iss53 分支中的更新并入 master。  

`git add`命令错误添加了某文件，如果想在 commit 前 undo 对该文件的 add, You can undo git add before commit with  
`$ git reset <file>`  

### Linux 常用命令
系统后台执行命令，执行命令后可以继续使用终端  
`$ python snippets.py &`

#### 进程性能分析  
top 命令是 linux 下常用的性能分析工具，能够实时显示系统中各个进程的资源占用情况  
可以直接使用 top 命令后，查看 %MEM 的内容，可以选择按进程查看或者按用户查看  
`$ top -u tao`  
按数字键 1，可以查看每个 cpu 的使用情况  
```
PID（进程ID）, USER（进程所有者）, PR（进程的优先级别，越小越优先被执行）,
NI（Ninice值）, VIRT（进程占用的虚拟内存）, RES（进程占用的物理内存）,
SHR（进程使用的共享内存）, S（进程状态： S uspend，R unning, Z ombie, N egative,
%CPU（进程占用CPU的使用率）, %MEM（进程使用的物理内存和总内存的百分比）,
TIME+（该进程启动后占用的总 CPU 时间， 即占用 CPU 使用时间的累加值, COMMAND（进程启动命令）
常用命令：
P：按 %CPU 使用率排行
T：按 TIME+ 排行
M：按 %MEM 排行
```

可以根据进程查看进程相关信息占用内存的情况，进程号可以通过 ps 查看  
`$ pmap -d 14596`

总核数 = 物理 CPU 个数 X 每颗物理 CPU 的核数  
总逻辑 CPU 数 = 物理 CPU 个数 X 每颗物理 CPU 的核数 X 超线程数 ？？？  
查看物理 CPU 个数  
```
$ cat /proc/cpuinfo | grep "physical id" | sort -u
physical id   : 0
# 查看每个物理 CPU 中 core 的个数（即核数）
$ cat /proc/cpuinfo | grep "cpu cores" | uniq
cpu cores     : 2
# 查看逻辑 CPU 的个数
$ cat /proc/cpuinfo | grep "processor" | wc -l
4
# 4/2=2, 可见该 CPU 支持并已打开超线程
```

#### ln 链接
```
$ ln -s source_file dest_file
```
软链接： -s 建立的是软链接
1. 软链接，以路径的形式存在。类似于Windows操作系统中的快捷方式
2. 软链接可以 跨文件系统 ，硬链接不可以
3. 软链接可以对一个不存在的文件名进行链接
4. 软链接可以对目录进行链接
硬链接:
1. 硬链接，以文件副本的形式存在。但不占用实际空间。
2. 不允许给目录创建硬链接
3. 硬链接只有在同一个文件系统中才能创建

#### ps
ps 命令是 process status 的缩写  
ps 与 grep 常用组合用法，查找特定进程  
```
$ ps -ef | grep nginx
UID        PID  PPID  C STIME TTY          TIME CMD
enzocxt   4534  2877  0 15:22 pts/18   00:00:00 grep --color=auto nginx
```
#### dpkg
查看安装包的相关文件
```shell
$ dpkg -S nginx
nginx-common: /etc/logrrotate.d/ngnx
nginx-common: /etc/nginx/snippets
...
nginx-common: /etc/init.d/nginx
...
```

#### screen
只要Screen本身没有终止，在其内部运行的会话都可以恢复。这一点对于远程登录的用户特别有用——即使网络连接中断，用户也不会失去对已经打开的命令行会话的控制。只要再次登录到主机上执行screen -r就可以恢复会话的运行。同样在暂时离开的时候，也可以执行分离命令detach，在保证里面的程序正常运行的情况下让Screen挂起（切换到后台）。

**创建一个新的窗口**  
直接启动screen的会话没有名字,推荐为每个screen会话取一个名字：
```shell
$ screen -S first
```
在screen命令之后加入参数，直接打开指定程序，如：
```shell
$ screen vi some.txt
```
screen创建一个执行vi some.txt的单窗口会话，退出vi 将退出该窗口/会话。  
如果要暂时断开会话，而在之后重新链接的话，可以使用`Ctrl+a d`，screen 会给出detached提示。

**查看窗口和窗口名称**  
```shell
$ screen -ls  // 显示已经创建的screen终端
There are screens on:
2433.pts-3.linux    (2013年10月20日 16时48分59秒)    (Detached)
2428.pts-3.linux    (2013年10月20日 16时48分05秒)    (Detached)
2284.pts-3.linux    (2013年10月20日 16时14分55秒)    (Detached)
2276.pts-3.linux    (2013年10月20日 16时13分18秒)    (Detached)
4 Sockets in /var/run/screen/S-root.
```
**重新连接会话**  
```shell
$ screen -r 2433
```

### 用户
#### 查看用户所在的组
```shell
$ groups
users qlvl-corp semmetrix termwise ido sociolectormetry corpread mars aardvark
$ groups tao
tao: users qlvl-corp semmetrix termwise ido sociolectormetry corpread mars aardvark
```

`/etc/group`文件包含所有组，`/etc/group`的内容包括用户组（Group）、用户组口令、GID及该用户组所包含的用户（User）。  
每个用户组一条记录；格式：`group_name:passwd:GID:user_list`  
在/etc/group 中的每条记录分四个字段：
* 第一字段：用户组名称；
* 第二字段：用户组密码；
* 第三字段：GID
* 第四字段：用户列表，每个用户之间用,号分割；本字段可以为空；如果字段为空表示用户组为GID的用户名；
```shell
$ less /etc/group
root:x:0:root
users:x:100:kris,...,heidi,tao,mariana
aardvark:x:516:dirk,kris,...,heidi,tao,mariana
```

#### 用户和用户组操作
```
# 创建用户组
groupadd users
# 添加用户到用户组
gpasswd -a tao users
# 为用户组删除用户
gpasswd -d tao users

# 添加新用户：(# 是 root 用户的命令行提示符)
adduser tao (密码是 1121007)

# 添加用户组
$ sudo groupadd leiden
[sudo] password for tao:
# 添加已有用户到已有用户组，使此用户组成为该用户的附加用户组，可以使用带`-a`参数的`usermod`指令。
# `-a`代表`append`，也就是将用户添加到新用户组中而不必离开原有的其他用户组。不过需要与 -G 选项配合使用
$ sudo usermod -a -G leiden kris
# 而如果仅仅使用`-G`则会使已有用户离开所有组只加入到新添加的用户组。

如果要同时将用户的主要用户组修改，则直接使用`-g`选项
$ sudo usermod -a -G leiden kris

# 把用户添加到 sudo 组
usermod -aG sudo tao
# 使用 su 命令切换到新用户
su - tao
# 命令行提示符变成 $
# 删除用户user2
userdel user2
# 删除用户 user3，同时删除他的工作目录
userdel –r user3

# 更改文件所属
$ sudo chown tao:tao /home/tao/.ssh/authorized_keys
（tao:tao 用户和用户组）
# 更改权限
$ sudo chmod 644 authorized_keys
```

**bug**: 如果刚刚将一个用户添加到某个组， 用groups命令查看，会显示有这个组，但是用id命令查看则没有。而且在执行写文件操作时会出错。
```
enzocxt@Ubuntu-KUL:~$ sudo groupadd nsbt
enzocxt@Ubuntu-KUL:~$ sudo usermod -aG nsbt enzocxt
enzocxt@Ubuntu-KUL:~$ sudo usermod -aG nsbt tao
enzocxt@Ubuntu-KUL:~$ sudo chown root:nsbt /home/nsbt
enzocxt@Ubuntu-KUL:~$ sudo chmod 775 /home/nsbt
enzocxt@Ubuntu-KUL:~$ ls -al /home
total 24
drwxr-xr-x  6 root    root     4096 Feb 22 16:17 .
drwxr-xr-x 24 root    root     4096 Feb  8 06:12 ..
drwxrwxrwx  4 root    aardvark 4096 Mar  7  2018 aardvark
drwxr-xr-x 61 enzocxt enzocxt  4096 Feb 21 22:37 enzocxt
drwxrwxr-x  2 root    nsbt     4096 Feb 22 16:17 nsbt
drwxr-xr-x 32 tao     tao      4096 Sep  7 09:51 tao
enzocxt@Ubuntu-KUL:/home/nsbt$ cp ../enzocxt/.viminfo ./
cp: cannot create regular file './.viminfo': Permission denied
enzocxt@Ubuntu-KUL:/home$ id
uid=1000(enzocxt) gid=1000(enzocxt) groups=1000(enzocxt),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),113(lpadmin),128(sambashare),129(docker),1001(aardvark)
enzocxt@Ubuntu-KUL:/home$ grep 'nsbt' /etc/group
nsbt:x:1003:enzocxt,tao
```
Doing `su` to your own user gives you the new group affiliation:
```
enzocxt@Ubuntu-KUL:/home$ id
uid=1000(enzocxt) gid=1000(enzocxt) groups=1000(enzocxt),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),113(lpadmin),128(sambashare),129(docker),1001(aardvark),1003(nsbt)
```
然后就可以执行写操作了，[参考](https://askubuntu.com/questions/455000/group-permissions-allow-but-still-get-permission-denied)

#### 组内成员共享full permission的文件夹内，如何保证每个成员执行操作的文件的属性和文件夹属性相同？
由`nsbt`组的成员`enzocxt`拷贝进`/home/nsbt`文件夹的文件的所有者和组都是`enzocxt`。而文件夹`/home/nsbt`的所有者为`root`组为`nsbt`。
```
enzocxt@Ubuntu-KUL:/home$ ls -al
total 24
drwxr-xr-x  6 root    root     4096 Feb 22 16:17 .
drwxr-xr-x 24 root    root     4096 Feb  8 06:12 ..
drwxr-xr-x 61 enzocxt enzocxt  4096 Feb 22 16:23 enzocxt
drwxrwxr-x  2 root    nsbt     4096 Feb 22 16:56 nsbt
drwxr-xr-x 32 tao     tao      4096 Sep  7 09:51 tao
enzocxt@Ubuntu-KUL:/home/nsbt$ ls -al
-rw-rw-r-- 1 enzocxt enzocxt 133563 Feb 22 16:56 tutorial.pdf
```