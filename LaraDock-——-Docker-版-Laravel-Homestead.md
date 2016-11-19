#系统要求

Laravel（http://laravelacademy.org/post/2720.html）
Docker Toolbox（https://www.docker.com/toolbox）
Git（下载）
Composer（https://getcomposer.org/download/）

#使用教程

##1）安装任意版本Laravel，或者使用已存在的Laravel项目
##2）在Laravel项目根目录下克隆LaraDock到docker目录：
##git clone https://github.com/LaraDock/laradock.git docker
##3）安装完Docker Toolbox后，将其安装目录放到系统路径，然后查看Docker IP地址：

如果你使用的是Linux：IP地址默认是127.0.0.1，因为容器可以直接在本地运行
如果你使用的是Mac或Windows并且使用的是docker-machine：输入 docker-machine ip {vm-name-here} 命令查看（默认IP是192.168.99.100）
如果你使用的是Mac或Windows并且使用的是boot2docker：输入 boot2docker ip命令查看