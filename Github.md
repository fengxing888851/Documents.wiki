# **Github**

SSh远程登录Github：公钥认证方式

创建公钥/私钥对 : 

`ssh-keygen` 

`# 文件.ssh中id_rsa为私钥，id_rsa.pub为密钥，把公钥拷到github账号中的SSH-Keys中`

`ssh -T git@github.com`