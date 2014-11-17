### samba 更换或关闭用户

1. 断开网络连接：cmd下，`net use * /delete /y`, 断开所有网络用户的链接.
2. 如果登录的时候勾选了保存用户, `control keymgr.dll `, 选择samba服务器的主机名删除.