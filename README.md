# 一个芯片检测公司的官方网站


## 安装nginx
- yum install nginx -y

## https证书
腾讯云 OpenCloudOS 服务器
html5静态页面
安装https免费证书： Let’s Encrypt 免费证书

 - yum install certbot python3-certbot-nginx -y

'''
[root@VM-0-8-opencloudos ~]# certbot --nginx -d xionghao.site -d www.xionghao.site
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Requesting a certificate for xionghao.site and www.xionghao.site

Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/xionghao.site/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/xionghao.site/privkey.pem
This certificate expires on 2026-09-27.
These files will be updated when the certificate renews.
Certbot has set up a scheduled task to automatically renew this certificate in the background.

Deploying certificate
Successfully deployed certificate for xionghao.site to /etc/nginx/conf.d/html5.conf
Successfully deployed certificate for www.xionghao.site to /etc/nginx/conf.d/html5.conf
Congratulations! You have successfully enabled HTTPS on https://xionghao.site and https://www.xionghao.site
'''
## 设置certbot的 证书自动续期更新
echo "0 3 * * * /usr/bin/certbot renew --quiet --deploy-hook 'systemctl reload nginx'" | crontab -


## docker 的确很好，简单学了个皮毛。docker按照mysql,tomcat,redis,nginx这些很方便；docker-mysql消耗内存还少

## docker mysql 安装

docker pull mysql:8.0

mkdir -p /data/mysql8/{conf,data,logs}

docker run -d \
--name mysql8 \
--restart always \
-p 3307:3306 \
-v /data/mysql8/data:/var/lib/mysql \
-v /data/mysql8/logs:/var/log/mysql \
-e MYSQL_ROOT_PASSWORD="xh123456" \
-e TZ=Asia/Shanghai \
-e MYSQL_CHARSET=utf8mb4 \
-e MYSQL_COLLATION=utf8mb4_unicode_ci \
--privileged \
mysql:8.0 \
--default-authentication-plugin=mysql_native_password

docker exec -it mysql8 mysql -uroot -pxh123456

-- 创建root@% 用户，密码和本地一致
CREATE USER 'root'@'%' IDENTIFIED BY 'xh123456';
-- 授予全部权限
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION;
-- 刷新权限
FLUSH PRIVILEGES;
exit;


### 宿主机安装mysql客户端
dnf install -y mysql
### 本地连接测试
mysql -h127.0.0.1 -uroot -pxh123456 -P3307

### 重启mysql容器
docker restart mysql8
### 停止mysql
docker stop mysql8
### 查看mysql日志
docker logs -f mysql8
### 删除容器（数据还在/data/mysql8/data）
docker rm -f mysql8


## docker安装tomcat8
docker pull tomcat:8-jdk8

docker run -d \
--name tomcat8 \
-p 8082:8080 \
tomcat:8-jdk8

### 进入tomcat容器终端
docker exec -it tomcat8 bash

### 容器内执行拷贝
cp -r webapps.dist/* webapps/

### 退出容器
exit