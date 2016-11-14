#一、系统环境： Centos7 1406
所需软件：

    apache-tomcat-7.0.61.tar.gz
    httpd-2.2.29.tar.gz 
    mod_jk-1.2.31-httpd-2.2.x.so 
    jdk-7u67-linux-x64.rpm

下载mod_jk 对应httpd版本http://archive.apache.org/dist/tomcat/tomcat-connectors/jk/binaries/
下载jdkhttp://www.Oracle.com/technetwork/java/javase/downloads/jdk-6u25-download-346242.html
#二、安装httpd服务 （編譯安裝）

     tar xzvf httpd-2.2.29.tar.gz   
     cd httpd-2.2.29   
     ./configure --prefix=/usr/local/apache2 -enable-so -enable-rewrite  
     make && make install

#三、安装配置jdk开发环境  
##1.先看看OpenJDK的安装包

    $ rpm -qa |grep java
    tzdata-java-2013b-1.el6.noarch
    java-1.6.0-openjdk-1.6.0.0-1.61.1.11.11.el6_4.x86_64
    java-1.7.0-openjdk-1.7.0.19-2.3.9.1.el6_4.x86_64
##2.检查OpenJDK版本

    $ java -version
    java version "1.7.0_19"
    OpenJDK Runtime Environment (rhel-2.3.9.1.el6_4-x86_64)
    OpenJDK 64-Bit Server VM (build 23.7-b01, mixed mode)

##3.卸载Openjdk

##（1）用root用户登录终端

    $ su root
    $ rpm -e --nodeps java-1.7.0-openjdk-1.7.0.19-2.3.9.1.el6_4.x86_64
    $ rpm -e --nodeps java-1.6.0-openjdk-1.6.0.0-1.61.1.11.11.el6_4.x86_64# rpm -e --nodeps tzdata-java-2013b-1.el6.noarch
    $ rpm -ivh jdk-7u67-linux-x64.rpm

##（2）修改/etc/profile文件，添加JAVA开发环境需要的变量设置。  

        export JAVA_HOME=/usr/java/jdk1.7.0_67
        export CLASSPATH=.:$JAVA_HOME/jre/lib/rt.jar:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
        export PATH=$PATH:$JAVA_HOME/bin



   保存退出

    $source /etc/profile
   验证：

      $java -version
  提示：

    java version "1.7.0_67"
    Java(TM) SE Runtime Environment (build 1.7.0_67-b01)
    Java HotSpot(TM) 64-Bit Server VM (build 24.65-b04, mixed mode)

#四、安装tomcat 　　

    tar zxvf apache-tomcat-7.0.61.tar.gz -C /usr/local/
    ln -sf /usr/local/apache-tomcat-7.0.61/ /usr/local/tomcat   
    ln -sf /usr/local/tomcat/bin/startup.sh /usr/bin/tomcat-on 备注：快捷启动    
    ln -sf /usr/local/tomcat/bin/shutdown.sh /usr/bin/tomcat-off    快捷关闭

  ##修改/etc/profile文件，设置Tomcat服务需要使用的变量CATALINA_HOME。

　 　export $CATALINA_HOME=/usr/local/tomat
　 　export
     CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar:$CATALINA_HOME/lib/servlet-api.jar

##修改tomcat-users.xml文件，添加管理员账户“tomcat”设置。 

        vim /usr/local/tomcat/conf/tomcat-users.xml 


          <?xml version='1.0' encoding='utf-8'?> 
         <tomcat-users> 
            <role rolename="manager-gui"/>  
            <role rolename="admin-gui"/>  
            <user username="tomcat" password="tomcat" roles="manager-gui,admin-gui"/> 
        </tomcat-users>

  ##启动：

    $ tomcat-on
      Using CATALINA_BASE:   /usr/local/tomcat
      Using CATALINA_HOME:   /usr/local/tomcat
      Using CATALINA_TMPDIR: /usr/local/tomcat/temp
      Using JRE_HOME:        /usr/java/jdk1.7.0_67
      Using CLASSPATH:       /usr/local/tomcat/bin/bootstrap.jar:/usr/local/tomcat/bin/tomcat-juli.jar
      Tomcat started.

       $netstat -anpt | grep java
         tcp6       0      0 127.0.0.1:8005          :::*             LISTEN      18313/java 
         tcp6       0      0 :::8009                 :::*             LISTEN      18313/java
         tcp6       0      0 :::8080                 :::*             LISTEN      18313/java

另外如果不用apache做WEB服务，在防火墙上做如下操作：
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --permanent --add-port=80/tcp
firewall-cmd --permanent --add-forward-port=port=80:proto=tcp:toport=8080
或者：
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080

#五、 将Tomcat服务与Apache服务进行连接 
##（1） 安装mod_jdk模块。(下载下来文件直接改名） 
##（2） 配置文件
在Apache的conf目录新建立两个文件。
      mod_jk.conf和workers.properties文件。
      mod_jk.conf的内容是jk的配置文件，包括装载模块和日志信息以及指定解析的工作器和目录。   
      workers.properties是Tomcat wokers的配置文件。
#六、测试  创建显示系统时间的JSP测试网页。

   cd /usr/local/tomcat
   mv webapps webapps.bak
   ln -sf 'apache的網站路徑' webapps

   重启 apache 和tomcat服务。

    mkdir 'apache的網站路徑'/webs/ 
    vi /usr/local/apache2/htdocs/webs/showtime.jsp 
       <%@page language="java" import="java.util.*"%>
       Now,the time&date is : <%out.println(new Date());%>

