Welcome to the ueligo wiki!


欢迎使用 Ueligo ，本文档将帮助您快速上手。 

## 什么是 Ueligo ?

Ueligo 是一个高性能&简单的即时通讯框架，使用纯go语言开发。

## 安装

 

### 安装前提

安装前请确保你有以下的环境：

    1.安装go环境,要求go1.6以上
    2.安装git
    3.执行 go get -u github.com/kardianos/govendor ，进入根目录后执行
           govendor init 
           govendor add +external
           govendor sync 
    4.在mysql中创建webim数据库并导入webim.sql  ,修改worker/golang/db.toml连接配置
    5.执行 go run manager.go
    6. demo webim   http://localhost:9898/im

如要运行demo需安装好
- MySQL 

## 系统结构图
 
## Demo

- [小蝌蚪聊天室](https://github.com/gopeak/ueligo/wiki/)
- [webim](https://github.com/gopeak/ueligo/wiki/)
- [push server](https://github.com/gopeak/ueligo/wiki/) 

## 开发指南
  

 

## Api文档

- [Api文档](https://github.com/gopeak/ueligo/wiki/api)
 

