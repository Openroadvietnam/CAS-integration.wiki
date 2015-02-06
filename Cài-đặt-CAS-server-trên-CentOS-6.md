# 1) Cập nhât hệ điều hành
```
yum install update
```

# 2) Cài đặt Java JDK / JRE

http://www.oracle.com/technetwork/java/javase/downloads/index.html 

Sử dụng Java JDK / JRE 7 http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html

Sử dụng bản jdk-7u75-linux-x64.rpm Upload lên server để cài đặt
```
rpm  -Uvh jdk-7u75-linux-x64.rpm
```

Kiểm tra phiên bản java:
```
java -version
```
Xóa file download về sau khi cài đặt
```
rm jdk-7u75-linux-x64.rpm -f
```
# 3) Cài đặt Tomcat 7

### Download apache-tomcat-7.0.57
```
cd /usr/share
wget http://mirrors.digipower.vn/apache/tomcat/tomcat-7/v7.0.57/bin/apache-tomcat-7.0.57.tar.gz
tar -xzf apache-tomcat-7.0.57.tar.gz
rm apache-tomcat-7.0.57.tar.gz -f
```

### Tạo file tomcat
```
cd /etc/init.d
vi tomcat
```
Lưu với dung sau:

```
#!/bin/bash
# description: Tomcat Start Stop Restart
# processname: tomcat
# chkconfig: 234 20 80

JAVA_HOME=/usr/java/jdk1.7.0_75
export JAVA_HOME
PATH=$JAVA_HOME/bin:$PATH
export PATH
CATALINA_HOME=/usr/share/apache-tomcat-7.0.57

case $1 in
start)
sh $CATALINA_HOME/bin/startup.sh
;;
stop)
sh $CATALINA_HOME/bin/shutdown.sh
;;
restart)
sh $CATALINA_HOME/bin/shutdown.sh
sh $CATALINA_HOME/bin/startup.sh
;;
esac
exit 0
```

### Cấu hình tomcat chạy dạng dịch vụ khi khởi động
```
chmod 755 tomcat
chkconfig --add tomcat
chkconfig --level 234 tomcat on
```

### Cấu hình firewall mở cộng 8080 để có thể truy cập
```
iptables -I INPUT 1 -p tcp --dport 8080 -j ACCEPT
service iptables save
service iptables restart
```

### Khởi động tomcat

```
service tomcat start
```
### Truy cập trình duyệt để kiểm tra.
http://ip:8080

