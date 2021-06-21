# [logo] wagtail
本项目期望在ambari-server and HDP基础之上，构建支持飞腾和鲲鹏CPU平台，麒麟和UOS操作系统的大数据生态组件管理工具以及组件安装包。

## 介绍

### 设计

### 架构

### 原理

## 里程碑

我们最终希望能够在ambari管理系统和HDP的基础上进行页面以及后台优化。在此之前，我们首先希望原有的ambari-server和HDP能支持在pk，pu，kk，ku平台上运行，所以有如下几项工作需要完成：

* 适配支持arm平台的麒麟和UOS操作系统的安装源
* 拓展ambari支持的服务组件，制作对应服务组件的RPM/DEB安装包
* 拓展ambari支持的服务组件，开发对应服务组件的service插件以及脚本

## 展示

## 文档

### Quick start

RPM源配置：

```
vi /etc/yum.repos.d/ambari.repo
[ambari-2.7.4.0]
name=ambari-2.7.4.0
baseurl=http://xxxxx/ambari/
gpgcheck=0
gpgkey=http://xxxxx/ambari/RPM-GPG-KEY/RPM-GPG-KEY-Jenkins
enabled=1
priority=1

vi /etc/yum.repos.d/hdp.repo
[HDP-3.1.4.0]
name=Hortonworks Data Platform Version - HDP-3.1.4.0
baseurl=http://xxxxx/hdp/
gpgcheck=0
gpgkey=http://xxxxx/hdp/RPM-GPG-KEY/RPM-GPG-KEY-Jenkins
enabled=1
priority=1

vi /etc/yum.repos.d/hdp-util.repo
[HDP-UTILS-1.1.0.22]
name=Hortonworks Data Platform Version - HDP-UTILS-1.1.0.22
baseurl=http://xxxxx/hdp-utils/
gpgcheck=0
gpgkey=http://xxxxx/hdp-utils/RPM-GPG-KEY/RPM-GPG-KEY-Jenkins
enabled=1
priority=1

yum clean all;yum makecache;yum repolist

yum install java-1.8.0-openjdk-devel
echo "CentOS Linux release 7.9.2009 (Core)" > /etc/kylin-release
yum install ambari-server
ambari-sever setup
set JAVE_HOME :/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.242.b08-1.h5.ky10.aarch64
ambari-server start
```
### 开发者指导

RPM package transform guide:



### FAQ

## 鸣谢

## 联系我们

