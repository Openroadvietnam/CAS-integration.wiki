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


# 4) Cài đặt và cấu hình OpenLdap trên máy chủ CentOS

### Cài đặt OpenLdap
Thực hiện cài đặt các gói openldap-servers, openldap-clients
```
yum -y install openldap openldap-clients openldap-servers
```

### Cấu hình OpenLdap
Sử dụng lệnh slappasswd để sinh ra password dạng băm dùng để đăng nhập vào tài khoản quản trị OpenLDAP (ở đây sử dụng password là 123456). Copy lại password đã được băm này.
```
# slappasswd
New password:
Re-enter new password:
{SSHA}5lPFVw19zeh7LT53hQH69znzj8TuBrLv
```

### Chỉnh sửa file olcDatabase={2}bdb.ldif như sau:
```
[root]# cd /etc/openldap/slapd.d/cn\=config
[root]# vi olcDatabase\=\{2\}bdb.ldif
```
Nếu thuộc tính olcRootPW không tồn tại, tạo ra nó. Sau đó thiết lập giá trị là băm bạn tạo ra từ slappasswd. Ví dụ:
```
olcRootPW: {SSHA}5lPFVw19zeh7LT53hQH69znzj8TuBrLv
```

Tìm hai dòng sau
```
olcSuffix: dc=my-domain,dc=com
...
olcRootDN: cn=Manager,dc=my-domain,dc=com
```
Sửa lại trường olcSuffix, olcRootDN cho đúng với tên miền đã định trước (ở đây là dc=openroad, dc =vn đối với tên miền là openroad.vn)

Thêm hai dòng sau vào cuối file để giới hạn người xem các hash mật khẩu của người dùng khác.

```
olcAccess: {0}to attrs=userPassword by self write by dn.base="cn=Manager,dc=openroad,dc=vn" write by anonymous auth by * none
olcAccess: {1}to * by dn.base="cn=Manager,dc=openroad,dc=vn" write by self write by * read
```

### ­Tiếp theo cần chỉnh sửa file olcDatabase={1}monitor.ldif với trường olcAccess mặc định sẽ là dc=my-domain, dc=com cần chỉnh sửa để phù hợp với tên domain 

### Khởi động openldap:
```
service slapd start
```
### Để khởi động openldap cùng hệ thống sử dụng lệnh:
```
chkconfig slapd on
chkconfig --add slapd
chkconfig --level 234 slapd on
```

### Mở cổng 389 đẻ bên ngoài có thể truy cập vào LDAP
```
iptables -I INPUT 1 -p tcp --dport 389 -j ACCEPT
service iptables save
service iptables restart
```
