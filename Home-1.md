安装JDK
1. 卸载本机自带的 openjdk

# 使用rpm查找jdk的包

$ rpm -qa|grep openjdk

java-1.8.0-openjdk-headless-1.8.0.65-3.b17.el7.x86_64

java-1.8.0-openjdk-1.8.0.65-3.b17.el7.x86_64

java-1.7.0-openjdk-1.7.0.91-2.6.2.3.el7.x86_64

java-1.7.0-openjdk-headless-1.7.0.91-2.6.2.3.el7.x86_64





# 将上面openjdk的包删除

$ rpm -e --nodeps java-1.8.0-openjdk-headless-1.8.0.65-3.b17.el7.x86_64

$ rpm -e --nodeps java-1.8.0-openjdk-1.8.0.65-3.b17.el7.x86_64

$ rpm -e --nodeps java-1.7.0-openjdk-1.7.0.91-2.6.2.3.el7.x86_64

$ rpm -e --nodeps java-1.7.0-openjdk-headless-1.7.0.91-2.6.2.3.el7.x86_64



# 下载完成后进行解压

$ tar -zxvf jdk-8u191-linux-x64.tar.gz



# 将解压后的文件，移动到自己喜欢的路径下保存，我这里移动到/usr/local/下

$ mv jdk1.8.0_191 /usr/local/



# 修改环境变量，将以下内容添加到文件最后

$ vim /etc/profile

----------------------------------------------------------

# jdk env

JAVA_HOME=/usr/local/jdk1.8.0_191

JRE_HOME=$JAVA_HOME/jre

PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin

CLASSPATH=$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar:$JRE_HOME/lib/dt.jar

export JAVA_HOME JRE_HOME PATH CLASSPATH

----------------------------------------------------------



# 重载环境变量生效

$ source /etc/profile

ok，到此安装完成，查看java版本，出现如下结果则正常安装完成。