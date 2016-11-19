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