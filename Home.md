## xbatch

<!-- vim-markdown-toc GFM -->
* [1 依赖说明](#1-依赖说明)
* [2 功能说明](#2-功能说明)
* [3 使用手册](#3-使用手册)
* [4 部署平台演变](#4-部署平台演变)

<!-- vim-markdown-toc -->

xbatch 是一个管理许多机器的工具。可以批量批量上传和下载文件，运行脚本，修改文件和执行命令等。详细操作查看如下说明：
## 1 依赖说明
> * paramiko
> * pycrypto(paramiko依赖于pycrypto)
> * python-devel 和 gcc(pycrypto依赖于此环境)---除centos6.5外其他系统需要连网安装

xbatch 最终状态希望是个绿色包，无需其他依赖，目前主要是 pycryto 需要编译安装，大家有更好的办法可以提 issues 哈
## 2 功能说明
> * 主机组分类
> * 设置登陆远端主机的方式(密码/密钥)和跳转方式(比如使用普通用户登陆并跳转到root用户)
> * 批量执行远端主机命令
> * 批量上传或下载文件
> * 易用
>   *  获取远端执行命令状态(shell 获取时比较复杂) 

## 3 使用手册
> * [安装](https://github.com/BillWang139967/xbatch/wiki/install)
> * 使用
>   * [配置](https://github.com/BillWang139967/xbatch/wiki/config)
>   * [使用手册](https://github.com/BillWang139967/xbatch/wiki/funtion)
>   * [日常错误提示](https://github.com/BillWang139967/xbatch/wiki/err_tip)
> * [todo](https://github.com/BillWang139967/xbatch/wiki/todo)
> * 其他
>   * [jq 使用手册--shell 中对 json 处理](https://github.com/BillWang139967/xbatch/wiki/jq) 

## 4 部署平台演变
> * [部署平台演变](https://github.com/BillWang139967/xbatch/wiki/platform)