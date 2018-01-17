## 功能
<!-- vim-markdown-toc GFM -->
* [1 使用帮助](#1-使用帮助)
* [2 使用](#2-使用)
    * [2.1 命令行](#21-命令行)
        * [upload](#upload)
        * [download](#download)
    * [2.2 交互模式](#22-交互模式)
    * [2.3 二次开发接口](#23-二次开发接口)
        * [配置主机 hosts 文件](#配置主机-hosts-文件)
        * [执行命令](#执行命令)
        * [上传文件](#上传文件)

<!-- vim-markdown-toc -->


## 1 使用帮助

通过执行 xb 命令获取 xb 帮助手册

Execute xb for help

xb

## 2 使用

### 2.1 命令行
#### upload

上传文件

Usage:xb put local_file remote_dir

#### download

下载文件

Usage:xb get remote_file local_dir

### 2.2 交互模式

Usage:xb cmd

### 2.3 二次开发接口
#### 配置主机 hosts 文件
> * 清空配置
>   * xb hosts init
> * 获取配置 
>   * xb hosts get 
> * 添加配置
>   * xb hosts set host_group "127.0.0.1 127.0.0.2" root 22

日志在 /var/log/xbatch/xbatch_arch.log  日志在`------------` 之间
#### 执行命令

操作实例:`xb arch_ssh hosts commands`

hosts 为主机 IP 或者主机组

```
[root@meetbill ~]# xb arch_ssh all date
{
    "msg": "exe failed [['192.168.1.157', '192.168.1.29']]", 
    "stat": "ERR", 
    "fail_num": 2, 
    "return_msg": {
        "192.168.1.157": "", 
        "127.0.0.1": "Wed Jan 17 12:16:23 CST 2018\n", 
        "192.168.1.29": ""
    }, 
    "failip_list": [
        "192.168.1.157", 
        "192.168.1.29"
    ]
}
```

日志在 /var/log/xbatch/xbatch_arch.log  日志在`============` 之间
#### 上传文件

操作实例:`xb arch_ssh hosts commands`

hosts 为主机 IP 或者主机组

```
[root@meetbill ~]# xb arch_ssh all date
{
    "msg": "exe failed [['192.168.1.157', '192.168.1.29']]", 
    "stat": "ERR", 
    "fail_num": 2, 
    "return_msg": {
        "192.168.1.157": "", 
        "127.0.0.1": "Wed Jan 17 12:16:23 CST 2018\n", 
        "192.168.1.29": ""
    }, 
    "failip_list": [
        "192.168.1.157", 
        "192.168.1.29"
    ]
}
```
日志在 /var/log/xbatch/xbatch_arch.log  日志在`############` 之间

