# 手动部署Demo

一旦你在Azure或本地(或第三方云)中搭建好运行环境，那么就可以开始部署FabricSSO的Demo。部署分为两种模式：手动部署和CI/CD部署。本文主要讲述手动部署模式。

## 配置RabbitMQ的Virtual Host

在基础设施服务配置好之后，对于RabbitMQ需要添加额外的Virtual Host：mdm，ms，sso2mdm

## 配置集群负载均衡

需要把从外部对集群应用的访问通过负载均衡器导向集群节点。本部署方式使用了集群Ingress模式，所以负载均衡只需要指向集群的Ingress即可。如果不需要SSL offloading这样的能力，使用4层负载均衡即可。
如果不使用Ingress模式，那么需要使用7层负载均衡分别为每个Web前端服务配置路由。
可以选用的负载均衡有：

* Azure Load Balancer
* Azure Application Gateway
* IIS ARR
* Nginx
  
根据选用的负载均衡器的不同，配置有所不同，具体配置请参考各自文档说明。

## 部署Traefik服务

用VS2019打开 <https://github.com/appsonsf/Infrastructure> 里面的Infrastructure.sln。

执行TraefikSfApp\Scripts里面的Get-TraefikBinary.ps1，Version参数值可浏览Traefik官网获得，比如当前最新稳定版本为1.7.12。执行完成后，确保TraefikSfApp\ApplicationPackageRoot\TraefikServicePkg\Code文件夹里面包含了traefik.exe这个文件。

根据情况配置TraefikSfApp\ApplicationPackageRoot\TraefikServicePkg\Code文件夹里面的traefik.toml，可能需要配置entryPoints.http的值，默认是8000，意味着负载均衡路由到Ingress的端口是8000。另外一个配置是clustermanagementurl，对于非安全集群是 <http://localhost:19080>。

在VS2019中发布TraefikSfApp到你的Demo集群中。

## 部署Common服务

用VS2019打开 <https://github.com/appsonsf/Common> 里面的Common.sln。

在VS2019中发布到CommonSfApp到你的Demo集群中。

## 部署Mock服务

用VS2019打开 <https://github.com/appsonsf/MockApi> 里面的MockApiSfApp.sln。

根据基础设施服务的配置情况，修改如下配置：

* RabbitMQ_HostAddress
* RabbitMQ_Username
* RabbitMQ_Password

在VS2019中发布MockApiSfApp到你的Demo集群中。

## 部署SSO相关服务

用VS2019打开 <https://github.com/appsonsf/FabricSSO> 里面的FabricSSO.sln。

根据基础设施服务的配置情况，修改如下配置：

* RabbitMQ_HostAddress
* RabbitMQ_Username
* RabbitMQ_Password
* RabbitMQ_mdm_HostAddress
* RabbitMQ_mdm_Username
* RabbitMQ_mdm_Password
* RabbitMQ_sso2mdm_HostAddress
* RabbitMQ_sso2mdm_Username
* RabbitMQ_sso2mdm_Password
* ConfigDb_ConnectionString
* IdSvr_IssuerUri：给SecurityTokenWeb服务分配的Url地址
* IdSvr_RequireHttps
* IdSvr_ScanLoginServiceUri：给ScanLoginService服务分配的Url地址
* RedisHost
* MC_HangfireDb_ConnectionString：需要提前在SQL Server创建数据库
* Diagnostics_ElasticsearchHost
* General_StaticFileSiteHost_AccountCenter：可为AccountCenterWeb服务的Url地址
* General_StaticFileSiteHost_SecurityToken：可为SecurityTokenWeb服务的Url地址
* General_StaticFileSiteHost_ManageConsole：可为ManageConsoleWeb服务的Url地址

在VS2019中发布 SsoSfApp 到你的Demo集群中。

## 配置Traefik

用安装了[REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)插件的VS Code打开[Traefik.http](.attachments/Traefik.http)文件，根据你的配置修改如下参数：

* urlPre
* urlSsoAccount
* urlSsoMC
* urlSsoLogin
* urlSsoSLS
* urlMockMdmApi
* urlMockSmsService

然后分布执行每个REST请求。

把上面涉及到各个域名，都指向负载均衡的IP。
