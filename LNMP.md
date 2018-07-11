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
