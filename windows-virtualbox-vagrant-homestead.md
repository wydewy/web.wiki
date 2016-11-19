#一、virtualbox
官網下載安裝
#二、vagrant
官網下載安裝
#三、homestead
##1.添加盒子
      https://atlas.hashicorp.com/laravel/boxes/homestead/versions/0.x.x/providers/virtualbox.box 下载保存到path，然后通过
      vagrant box add laravel/homestead path 添加

##2.安装Composer(我選擇不安，因爲本地不想要php環境)
如果安了composer，運行下面的命令安裝homestead的命令行工具：

     composer global require "laravel/homestead=~2.0"

##3.通过 GitHub 安装 Homestead

你还可以通过克隆仓库代码来实现 Homestead 安装。将仓库克隆到用户目录下的 Homestead 目录，这样 Homestead 盒子就可以作为所有其他 Laravel 项目的主机：

      cd ~
      git clone https://github.com/laravel/homestead.git Homestead

克隆完成后，在 Homestead 目录下运行 bash init.sh 命令来创建 Homestead.yaml 配置文件，Homestead.yaml 配置文件文件位于 ~/.homestead 目录：

      bash init.sh

##4.启动 Vagrant Box

配置好 Homestead.yaml 文件后，在 Homestead 目录下运行 vagrant up 命令，Vagrant 将会启动虚拟机并自动配置共享文件夹以及 Nginx 站点。
如果你是在Homestead盒子启动之后进行了上述修改，需要运行 vagrant reload --provision 更新虚拟机上的Nginx配置。
销毁该机器，可以使用 vagrant destroy –force 命令。

#四、其他參考：
      http://laravelacademy.org/post/5781.html