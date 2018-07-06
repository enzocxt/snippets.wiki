### LNMP (Linux, Nginx, MySQL, PHP)
#### 使用AMH主机面板安装 LNMP/Nginx
[AMH安装页面](https://amh.sh/install.htm)  
在阿里云服务器上安装失败！！！

#### 安装 Nginx
```
安装前先使用下面的命令更新源列表
$ sudo apt-get update
安装命令
$ sudo apt-get install nginx
安装好之后，使用下面的命令来搜索 Nginx 相关文件
$ dpkg -S nginx
nginx-common: /etc/logrrotate.d/ngnx
nginx-common: /etc/nginx/snippets
...
nginx-common: /etc/init.d/nginx
...
```
可以从命令显示结果看出 Nginx 的默认安装位置是`/etc/nginx`目录，其配置文件`nginx.conf`也在该目录下。并且在`/etc/init.d`下有 nginx 的启动程序，该目录下的程序都会在系统开始时启动。  
启动命令:  
```
$ sudo /etc/init.d/nginx start
$ sudo service nginx start
```
#### 安装 MySQL
`$ sudo apt-get install mysql-server`  
MySQL ROOT 管理用户密码为七位常用密码，查看1password。  

#### 安装 php7.0
`$ sudo apt-get -y install php7.0-fpm php-mysql`  
php-fpm 是一个 PHP FastCGI 管理器，是 PHP 源码的一个补丁。旨在将 FastCGI 进程管理整合进 PHP 中，新版 PHP 已经集成 php-fpm。  

在阿里云 ECS 服务器上安装 vsftpd 搭建 FTP 服务器
`# apt-get install vsftpd`

测试是否安装成功
`# service vsftpd start`
如果失败，首先检查 FTP 端口 20,21 是否被占用
`# netstat -natp | grep 20, netstat -natp | grep 21`
配置 vsftpd
文件结构：（Ubuntu）
1，/etc/vsftpd.conf 配置文件 （其它系统或安装情况可能会在 /etc/vsftpd/vsftpd.conf）
2，/etc/ftpusers （/etc/vsftpd/ftpusers）
ftpusers 里面装着本地用户列表，它的限制最大，是一个黑名单。凡是在用户列表中的用户，FTP账号是
不能使用。比如：root用户,如果ftpusers含有一个root用户且前面没有加#号。即表示FTP账号中禁止
使用root登录，即黑名单。因此如果你想要使用root账号来进行FTP登录，则需要在ftpusers文件中的
root前面加上#号，表示允许root用户作为FTP账号来登录。一般建议创建一个新的账号作为FTP账号。
3，/etc/user_list 或 /etc/vsftpd/user_list （没有这两个文件）

为FTP服务器添加指定账号
1.假设我的网站根目录 /var/www/html，并且我想用 webFTP 作为账号，password 作为密码。
2.使用命令添加账号以及赋予权限。
命令为：useradd webFTP -d /var/www/html -g ftp -s /sbin/nologin
-d 表示目录，必须为相对的根路径；
-g 指定分组 ftp;
-s 指定该用户不能反悔上一级；
命令：passwd webFTP（设置FTP账号密码）
3.给 /var/www/html 目录赋值 ftp 用户组权限权限。
命令为：chmod 773 /var/www/html

Filezilla 连接时出现 530 Login incorrect 错误
编辑文件 /etc/pam.d/vsftpd
注释禁用一下内容 auth required pam_shells.so

---------------------------------- error -------------------------------------
```
sudo: unable to resolve host iZwz9auskg5pl2ssika93sZ
在 /etc/hosts 中添加一行：127.0.0.1 iZwz9auskg5pl2ssika93sZ
https://askubuntu.com/questions/59458/error-message-sudo-unable-to-resolve-host-user

配置文件中打开了匿名访问（anonymous=YES)
# vsftpd
500 OOPS: bad bool value in config file for: allow_writeable_chroot
注释这行变量之后
# vsftpd
500 OOPS: run two copies of vsftpd for IPv4 and IPv6
500 OOPS: could not bind listening IPv4 socket
500 OOPS: vsftpd: not configured for standalone, must be started from inetd
```
