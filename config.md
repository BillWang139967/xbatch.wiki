配置

配置xbatch主要是配置如何登陆到要管理的机器，有两种方式进行登陆

    > * (1)密码
    > * (2)公钥(promote)默认

配置文件为`/etc/xbatch/hosts`

(1)Password

config the file /etc/xbatch/hosts

if remote host user is root

the column 5 can be set to None

locallhost===22===root===your-root's-password===None

(2)Public Key(promote)默认

config the file /etc/xbatch/xbatch.conf

modify the configuration file

add UseKey=Y

UseKey=Y

修改需要管理的主机信息，配置文件为 /etc/xbatch/hosts

config the file /etc/xbatch/hosts

locallhost===22===root===None===None
