### 基本信息
#### 创建新的服务器
Launch Instance 之后要使用 ssh key pair，可以使用 AWS 创建新的秘钥对，也可以上传导入本机已有的。(最好在每次创建新实例之前，亚马逊控制台中已经有密钥对存在，否则创建的新实例没有绑定密钥对会很麻烦！！！)  
在亚马逊云的 console 中找到实例，然后拖动实例状态窗口到最后的 Security Groups 点击打开安全组设置。然后添加响应的安全组，比如 HTTP 协议，ssh 协议等。  
`Public IP: 35.177.211.245`  
`Public DNS: ec2-35-177-211-245.eu-west-2.compute.amazonaws.com`  
`Instance ID: i-01fc9097a5e69e393`  
第一次登录可能会出现如下错误：
```
$ ssh ubuntu@aws
...
Permission denied (publickey).
```
原因可能是本机(使用 ssh 命令链接服务器的计算机)未将该密钥对注册，导致使用 ssh 命令时在本机找不到密钥。  

旧的 AWS 服务器：  
`Public IP: 35.177.247.45`  
`Public DNS: ec2-35-177-247-45.eu-west-2.compute.amazonaws.com`  
`Instance ID: i-04878b9f4421cb3fd`  

#### ssh 登录
第一次只能用 __ubuntu__ 用户登录，登录之后重置 root 密码。  
```
ubuntu@ip-172-31-8-240:/$ cd root/
-bash: cd: root/: Permission denied
ubuntu@ip-172-31-8-240:/$ sudo passwd root
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully

ubuntu@ip-172-31-8-240:/$ su
Password:
root@ip-172-31-8-240:/#
```
成功切换到 root 用户

ssh 配置参考阿里云  
复制 authorized_keys 到`/root/.ssh/`目录之后，使用 root 登录可能会遇到问题：`Please login as the user "ubuntu" rather than the user "root"`。这个限制是亚马逊在你通过 ubuntu 创建 root 用户时对使用 ssh 登录 root 用户添加的限制。可以在复制到`/root/.ssh/authorized_keys`的文件中的限制去掉。然后就可以使用 root 用户登录 ssh 了。  

安装 Nginx MySQL PHP 参考阿里云  
MySQL ROOT 管理用户密码为常用七位密码，如忘记查找 1password。  

要将域名绑定到 AWS，去 GoDaddy 账户的 DNS Management 中添加 A 记录。  
