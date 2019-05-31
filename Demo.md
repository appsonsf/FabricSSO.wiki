# Demo的访问

我在Azure上（使用了一个3Nodes的集群和一台运行基础设施服务的虚拟机）搭建了一个Demo（不保证会一直在线）。访问地址如下：

- 账户中心: <http://account.appsonsf.zyg.cloud>
- 管理后台: <http://sso-mc.appsonsf.zyg.cloud>
- 登录接口: <http://login.appsonsf.zyg.cloud>

如果你需要把自己的系统接入本SSO，那么可以参照IdentityServer4的文档：<https://identityserver4.readthedocs.io/en/latest/quickstarts/0_overview.html>

如果需要注册自己的用户，可能需要先阅读 [开发环境安装与配置里的注册账户](https://github.com/appsonsf/FabricSSO/wiki/Development#注册账户) 部分。相关模拟接口地址如下：

- 模拟用户信息服务接口: <http://mock-mdmapi.appsonsf.zyg.cloud/api/Contacts>
- 模拟短信发送服务接口: <http://mock-smsservice.appsonsf.zyg.cloud/api/MobileCode>
