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
![安装SQL Server Express.png](.attachments/a1075ce1-2627-4b7e-b5f6-5e9888b37291.png)

## 安装RabbitMQ

RabbitMQ是MassTransit这个Event Bus所需的底层消息队列组件。当开发到Event Bus的内容的时候，就需要启动RabbitMQ。

MassTransit的开发向导见官网：<http://masstransit-project.com/MassTransit/>

RabbitMQ的开发向导见官网：<https://www.rabbitmq.com/documentation.html>

RabbitMQ需要有如下要求：

- 额外创建两个Virtual Host："sso2mdm"和"mdm"
- 本地调试的时候，guest/guest为默认账户密码，且能访问以上两个VH

## 安装Minio

Minio是一个对象存储服务，类似Azure Storage或者AWS S3。凡是在微服务中涉及到文件存储的地方都使用Minio。

虽然在FabricSSO中没有使用Minio，但是在未来即将开源的FabricEAP会使用到。

使用"accessKey": "A9D5AK5B8KJPVNHGNEZ2","secretKey": "nfiCNF3R0be3w8UD9xcAZlcJq4cYp3y4eT87WO0g"，以保证和源代码中的默认配置一致。

开发向导见官网：<https://docs.minio.io/docs/dotnet-client-quickstart-guide>

## 本地安装Elasticsearch服务器

本账号下开源的项目里的Service Fabric服务都使用到了[EventFlow](https://github.com/Azure/diagnostics-eventflow)作为日志聚合中间件，在当前的配置下，使用Elasticsearch作为日志存储库，所以需要在开发环境安装Elasticsearch。

Elasticsearch的安装具体[官方的安装向导](https://www.elastic.co/downloads/elasticsearch)。

## 本地安装Redis服务器

SignalR背板所需。通过 [Redis for Windows](https://github.com/MicrosoftArchive/redis) 来安装。

## 本地Nuget包

有一些依赖的函数库是作为Nuget来引用的，但是这些函数库仅在AppsOnSF中有用，所以并没有发布到nuget.org中去（不然那里都快变成垃圾场了）。有两者方式解决这个问题，一个是使用本地（或共享）目录来放置这些Nuget包，另外一个使用Nuget服务器来放置（可以自行搭建服务器，也可以直接使用Azure DevOps中的Packages功能。

如下函数库需要克隆或下载下面的Repos进行编译打包：

- [Common](https://github.com/appsonsf/Common) 这个Repos里面的：
  - AppsOnSF.Common.BaseServices
  - AppsOnSF.Common.Options
  - AppsOnSF.Common.Utilities
- [MsgContracts](https://github.com/appsonsf/MsgContracts) 这个Repos里面的：
  - Base.Mdm.Org.MsgContracts
  - Base.Csi.Sms.MsgContracts

注：Common的包未来有可能发布到nuget.org，发布后会在这里更新说明。

## 通用服务

一些依赖的基础服务需要通过源代码来自行（手动或者通过CD）部署到SF集群中。

- [Common](https://github.com/appsonsf/Common) 这个Repos里面的：
  - SimpleKeyValueService：一个基于有状态服务实现的简单键值KV存储，可以保存一些临时的简单数据，比如：手机验证码等
  - DataProtectionService：一个用于把ASP.NET Core DataProtection加密数据保存到有状态服务，简化了在SF集群中分布式环境的DataProtection的实现。
- [Infrastructure](https://github.com/appsonsf/Infrastructure) 这个Repos里面的：
  - [TraefikSfApp](https://github.com/appsonsf/Infrastructure/tree/master/TraefikSfApp)：如果你需要利用Traefik作为Ingress，那么可以发布此SfApp到SF集群中。
  - [MinioSfApp](https://github.com/appsonsf/Infrastructure/tree/master/MinioSfApp)：虽然Minio可以以二进制的方式运行，但是为了方便使用Minio，也可以发布此SfApp到SF集群中。

  注：SimpleKeyValueService计划会支持多分区。

## 模拟服务

由于FabricSSO会依赖一些额外的服务，这些服务的代码暂时没有放到AppsOnSF，所以目前暂时提供一些模拟功能以支持FabricSSO能顺利运行（完成Demo的过程）。

克隆或下载[MockApi](https://github.com/appsonsf/MockApi)，部署服务到SF集群，会获得如下两个服务：

- MdmDataDistributeApi：人员主数据接口。当用户访问FabricSSO的AccountCenter服务注册账号的时候，需要依赖这个接口提供的人员基础数据。需要手动访问这个接口把模拟的数据先写入（暂存在内存中），以便让AccountCenter服务调取。具体操作见下。
- SmsService：短信发送接口。在注册账号、手机验证码登录的时候，需要通过这个服务来发送手机验证码。在FabricSSO（通过EventBus）调用这个这个服务后，可以手动访问相关接口来得到验证码的值。具体操作见下。

## 运行和调试

预先启动RabbitMQ、SQL Server，Minio（FabricSSO可选）、ElasticSearch（可选）、Redis（调试模式可选）服务，并确保能够正常连接。

在SQL Server中预先创建名为"FabricSSO_MC_HangfireDb"的空数据库，因为Hangfire无法自动创建数据库。

克隆或下载源代码到本地，以管理员权限启动VS，打开FabricSSO.sln，把SsoSfApp设置为启动项目，按F5即可让VS把应用部署到本地集群，并启动调试。

各个Web服务的访问地址如下：

- 账户中心：[AccountCenterWeb](http://localhost:10101)
- 管理后台：[ManageConsoleWeb](http://localhost:10102)
- 登录接口：[SecurityTokenWeb](http://localhost:10103)

通过访问如下地址 <http://localhost:10102/api/IntialData/Seed?token=013469bb16a2404889bf3e613e429f06> 来初始化数据，以获得默认管理员账号，以便可以登录管理后台：sso_admin/FabricSSO

## 注册账户

要模拟账户注册，需要遵循如下步骤：

1. 往模拟用户信息服务接口 <http://localhost:10152/api/Contacts> 发送POST请求，传递类似如下body：

   ``` JSON
    {
        "Name":"YourName",
        "IdCardNo":"YourIdCardNo",
        "Mobile":"YourMobilePhoneNumber",
        "Number":"YourEmployeeNumber"
    }
   ```

   以上存储到模拟接口的人员基础数据，5分钟有效。

1. GET <http://localhost:10152/api/contacts/?idCardNo=YourIdCardNo>，来查看刚刚暂存的信息

1. 访问 <http://localhost:10101>，在对应的空格填入第1步填入的信息。

1. 点击“发送验证码”，访问模拟短信发送服务接口 <http://localhost:8618/api/MobileCode?mobile=YourMobilePhoneNumber> ，来获得验证码的值

1. 填入验证码，点击“提交”完成注册

1. 访问 <http://localhost:10103>，尝试用刚刚注册的账户进行登录
