# Install Visual Studio 2017/2019

Install the latest version of Visual Studio 2017/2019（Community version is enough）. Please make sure to select the following workloads：
* ASP.NET and web development
* Azure development
* .NET Core cross-platform development

# Install and Configure Service Fabric SDK
After launching Web Platform Installer，please search “Service Fabric”. Install the latest version of “Microsoft Azure Service Fabric SDK”.

When the installation is completed, the icon of Service Fabric will be seen in System Tray. Create local cluster（it’s ok to include 1 node, or 5 nodes）.

When creating local cluster, the data will be saved on C disk by default. If you want to change the data location, please open the folder “C:\Program Files\Microsoft SDKs\Service Fabric\ClusterSetup\NonSecure”, and update the path in file ClusterManifestTemplate.json.

For Azure Service Fabric development guide, please refer the official site：https://docs.microsoft.com/zh-cn/azure/service-fabric/.

# Install SQL Server 2017 Express
During the process of the SQL Server，please use the default instance name (like SQLEXPRESS). Add the user “Network Service” as administrator, so Service Fabric cluster can access the database by the integrated security authentication.   

# Install RabbitMQ
RabbitMQ is required by MassTransit (a free, open source, lightweight message bus for creating distributed applications using the .NET framework), as message queue on lower layer. When development the module of Event Bus，we need to start the RabbitMQ.

MassTransit’s official website：[http://masstransit-project.com/MassTransit/](http://masstransit-project.com/MassTransit/)

RabbitMQ’s document on the official webiste：[https://www.rabbitmq.com/documentation.html](https://www.rabbitmq.com/documentation.html)

The requirements for RabbitMQ：
* Create two Virtual Hosts："sso2mdm" and "mdm"
* During the debugging process in local, please make sure that the username/password is guest/guest. And this user can access the above virtual hosts.

# Install Minio
# Install Elasticsearch server locally
# Install Redis server locally
# Some local Nuget packages
# Some common services
# Mock API
# Run and debug locally
# Register an account