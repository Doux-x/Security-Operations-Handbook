# Linux 应急响应与安全排查手册

## 项目简介
本项目提供一套完整的 Linux 系统安全排查脚本和操作指南，适用于安全运维人员在应急响应时快速定位入侵痕迹。

## 适用场景
- 服务器被植入后门
- 发现异常进程或网络连接
- 系统被植入挖矿病毒
- 安全事件应急响应

## 环境要求
- Linux 操作系统（CentOS 7+ / Ubuntu 18.04+）
- root 权限或 sudo 权限

## 使用方法

### 1. 下载脚本
```bash
git clone https://github.com/Doux-x/linux-incident-response.git
cd linux-incident-response
chmod +x *.sh
