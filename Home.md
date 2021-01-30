Welcome to the GraphSAGE wiki!
安装完docker之后，
将GraphSAGE项目拷贝到linux中，
docker常用命令：
1.退出终端
exit
2.查看所有容器
docker ps -a
3.启动已经停止的容器
docker start 16f91abb561d
4.docker容器后台运行，使用-d指定容器的运行模式
docker run -itd --name ubuntu-test ubuntu /bin/bash
5.停止容器
docker stop cbeab6605102
6.重启容器
docker restart cbeab6605102
7.后台启动时进入容器时，使用attach命令
docker attach f4c1ed1987e4
8.使用exec进入后台运行的容器，从容器中退出，不会导致容器的停止
docker exec -it d9d6240dffe1 /bin/bash



