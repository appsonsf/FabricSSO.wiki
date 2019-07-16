FabricSSO has been deployed on Azure（using a cluster including 3 nodes, and a VM running infrastructure service）. It is just for demo purpose (no guarantee that it is online always). The access URL is in below：

* Account center: https://sso-account.zyg.cloud 
* Management Console: https://sso-mc.zyg.cloud 
* Login API: https://sso-login.zyg.cloud 

If you want to integrate your system with FabricSSO, please refer the document of IdentityServer4：https://identityserver4.readthedocs.io/en/latest/quickstarts/0_overview.html

If you want to register users of your own, please read the part of “Register an account” in the document “[Install and confirgure development environment](https://github.com/appsonsf/FabricSSO/wiki/Install-and-confirgure-development-environment)”. 

The mock APIs related to the FabricSSO is the following:

* Mock API about user information: https://mock-mdmapi.zyg.cloud/api/Contacts 
* Mock API about SMS: https://mock-smsservice.zyg.cloud/api/MobileCode
