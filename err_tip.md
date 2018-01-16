## 日常错误提示

<!-- vim-markdown-toc GFM -->
* [1 执行命令时返回错误](#1-执行命令时返回错误)
    * [1.1 key not match](#11-key-not-match)
    * [1.2 EOFError](#12-eoferror)

<!-- vim-markdown-toc -->

## 1 执行命令时返回错误
### 1.1 key not match

```
Traceback (most recent call last):
  File "/usr/bin/xb", line 231, in SSH_cmd_silent
    ssh.connect(ip,port,username,pkey=key)
  File "/opt/X_operations/X_batch/bin/paramiko/client.py", line 327, in connect
    raise BadHostKeyException(hostname, server_key, our_server_key)
BadHostKeyException: Host key for server 192.168.1.157 does not match!
```
对应ssh 执行时错误
```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that the RSA host key has just been changed.
The fingerprint for the RSA key sent by the remote host is
d1:6b:41:74:fb:e7:e4:2e:e7:ae:cd:19:01:b1:05:31.
Please contact your system administrator.
Add correct host key in /root/.ssh/known_hosts to get rid of this message.
Offending key in /root/.ssh/known_hosts:8
RSA host key for 192.168.1.157 has changed and you have requested strict checking.
Host key verification failed.
```
~/.ssh/known_hosts 对应机器的 公钥发生变化，将此文件中的对应机器的记录删除即可

### 1.2 EOFError
```
Traceback (most recent call last):
  File "/usr/bin/xb", line 231, in SSH_cmd_silent
    ssh.connect(ip,port,username,pkey=key)
  File "/opt/X_operations/X_batch/bin/paramiko/client.py", line 307, in connect
    t.start_client()
  File "/opt/X_operations/X_batch/bin/paramiko/transport.py", line 465, in start_client
    raise e
EOFError
```
对应 ssh 信息
```
[root@meetbill bin]# ssh 192.168.1.29 "date"
Connection closed by 192.168.1.29
```
要连接的主机禁止 root 用户密码登陆时会出现此情况