配置


配置xbatch主要是配置如何登陆到要管理的机器，以及远端的服务器IP地址

## 配置主机登陆信息(/etc/xbatch/hosts)

修改需要管理的主机信息，配置文件为 /etc/xbatch/hosts

locallhost===22===root===None===None

同时执行以下操作

```
#ssh-keygen -t rsa (连续三次回车,即在本地生成了公钥和私钥,不设置密码)
#ssh-copy-id 127.0.0.1
```
`注`: /etc/xbatch/hosts 第五列只有在`/etc/xbatch/xbatch.conf`中`Useroot=Y`时生效
## 配置登陆远端服务器方式(/etc/xbatch/xbatch.conf)
> * (1)密码
> * (2)密钥(promote)默认

配置文件为`/etc/xbatch/xbatch.conf`
```
# UserKey 设置为Y时使用密钥登陆，设置为N时使用密码登陆
UseKey=Y
```

