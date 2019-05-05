# 开发环境安装与配置

## 安装Visual Studio 2017/2019

安装Visual Studio 2017/2019最新版本（Community即可）
选择安装如下Workloads（工作负载）：

- ASP.NET and web development
- Azure development
- .NET Core cross-platform development

## 安装配置Service Fabric SDK

安装启动Web Platform Installer后，搜索“Service Fabric”，安装“Microsoft Azure Service Fabric SDK”的最新版本。

安装完成后，在System Tray中应该可以看到Service Fabric的“花瓣”图标，创建本地集群（可以是1Node也可以是5Node）。

创建本地集群的时候，默认会在C盘保存数据，如果希望改到其他地方，那么需要修改C:\Program Files\Microsoft SDKs\Service Fabric\ClusterSetup\NonSecure文件夹里面的ClusterManifestTemplate.json文件的指向路径。

Service Fabric的开发向导见官网：<https://docs.microsoft.com/zh-cn/azure/service-fabric/>

## 安装SQL Server 2017 Express

安装数据库时候，需要使用默认实例名(SQLEXPRESS)。同时把“Network Service”添加为管理员，以便Service Fabric的集群可以通过集成方式访问数据库。如下图：
![安装SQL Server Express.png](attachments/安装SQL-Server-Express-a1075ce1-2627-4b7e-b5f6-5e9888b37291.png)

## 安装RabbitMQ

RabbitMQ是MassTransit这个Event Bus所需的底层消息队列组件。当开发到Event Bus的内容的时候，就需要启动RabbitMQ。

MassTransit的开发向导见官网：<http://masstransit-project.com/MassTransit/>

RabbitMQ的开发向导见官网：<https://www.rabbitmq.com/documentation.html>

## 安装Minio

Minio是一个对象存储服务，类似Azure Storage或者AWS S3。凡是在微服务中涉及到文件存储的地方都使用Minio。

虽然在FabricSSO中没有使用Minio，但是在未来即将开源的FabricEAP会使用到。

使用"accessKey": "A9D5AK5B8KJPVNHGNEZ2","secretKey": "nfiCNF3R0be3w8UD9xcAZlcJq4cYp3y4eT87WO0g"，以保证和源代码中的默认配置一致。

开发向导见官网：<https://docs.minio.io/docs/dotnet-client-quickstart-guide>

## 本地安装Elasticsearch服务器

具体见官方的安装向导

## 本地安装Redis服务器

SignalR 背板所需。通过 [Redis for Windows](https://github.com/MicrosoftArchive/redis) 来安装。

## 本地Nuget包

TBD
