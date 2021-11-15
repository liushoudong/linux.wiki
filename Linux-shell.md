shell-->
  a. 什么是shell
     命令解释器，用于解释用户对操作系统的操作
     shell有很多:cat/etc/shells 查看
  b. linux的启动过程
     BIOS-MBR-BootLoader(grub)-kernal-systemd-系统初始化-shell
     
  c. shell脚本的格式
     为了组合命令和多次执行，使用脚本文件来保存需要执行的命令
     赋予该文件执行权限(chmod u+rx filename)
     声明 #!/bin/bash --> bash # 后面的内容是注释
                         ./ 使用系统自带的shell解释#!后面的/bin/bash
     标准的shell脚本要包含哪些元素:
        Sha-Bang:#!开头的那一行
        命令
        #开头的注释内容
        chmod u +rx filename 可执行的权限
        执行命令:
            bash ./filename.sh; -->在当前终端下面产生bash的子进程 不需要可执行权限
            ./ filename.sh; -->产生子进程再去运行 Sha-Bang 需要可执行权限
            source ./filename.sh; -->在当前的进程去运行的
            . filename.sh -->source命令的另外一种写法
        内建命令不需要创建子进程
        内建命令对当前shell生效

管道