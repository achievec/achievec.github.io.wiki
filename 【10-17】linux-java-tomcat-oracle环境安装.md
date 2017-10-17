### tomcat
- bin目录开启执行权限：`chmod u+x *.sh`
- 防火墙开放8080端口：修改`/etc/sysconfig/iptables`，添加一行`-A RH-Firewall-1-INPUT -m state --state NEW -m tcp -p tcp --dport 8080 -j ACCEPT`
- 重启防火墙`service iptables restart`

### oracle:
- 使用docker安装
	
### jdk：
- 使用openjdk，yum install 
- yum search java | grep jdk
- yum install java-1.7.0-openjdk	
	