## 部署方式：
支持在多台服务器上yum安装，apt安装，及编译安装nginx
## 特点：
可指定nginx版本
## yum部署教程
### 变量说明：
vim group_vars/main.yml
```bash

```
### 指定在哪些服务器上安装
vim /etc/ansible/hosts；
vim nginx.yml
### 执行指令：
```bash
ansible-playbook nginx.yml -v
```
## 编译部署教程
### 变量说明：
vim group_vars/main.yml
```bash
ngVer: 1.26.1   # 可指定nignx安装版本
ngInstallDir: /opt/nginx   # 自定义的nginx安装目录
ngPort: 7188  # 指定nginx使用的端口
ngServerName: localhost 
ngUser: nginx   # 自定义的nginx用户名
ngModule: --with-http_ssl_module --with-http_gzip_static_module --with-debug --with-http_stub_status_module --with-http_realip_module --with-http_addition_module --with-http_sub_module --with-http_dav_module --with-http_flv_module --with-http_mp4_module --with-http_gunzip_module --with-http_random_index_module --with-http_secure_link_module --with-http_auth_request_module --with-threads --with-stream --with-stream_realip_module --with-stream_ssl_module --with-stream_ssl_preread_module --with-http_slice_module --with-file-aio --with-http_v2_module
# 安装的nignx模块
```
### 执行指令：
```bash
ansible-playbook nginx_compile.yml -v
```