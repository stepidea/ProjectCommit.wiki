1. 下载[Git](https://git-scm.com/downloads)版本管理工具。
2. 配置Git：
   * 设置姓名：$ git config --global user.name "Name"
   * 设置邮箱：$ git config --global user.email "email"
   * 提高命令输出的可读性:$ git config --global color.ui auto
3. [GitHub](https://github.com/)上注册账号
   * 设置 SSH Key：$ ssh-keygen -t rsa -C "email"  #创建Github账户时配置的邮箱地址
   * 查看公开密钥的内容：$ cat ~/.ssh/id_rsa.pub  #并将内容复制到GitHub上
   * 验证是否配置成功：$ ssh -T git@github.com 