AAD Authentication Flow
![image](https://user-images.githubusercontent.com/9427582/168941197-16dc195b-4bfe-487c-9928-0d68301b7d74.png)

AAD Setup
1.	New registration for client
 
![image](https://user-images.githubusercontent.com/9427582/168939270-a341854a-8eb0-4d86-80dc-07b8e69d5a19.png)

2.	Input data as below and click register:
a)	Name: .NET6TemplateClient
b)	Supported account types: Accounts in this organizational directory only (HK Electric UAT1 only – Single tenant)
c)	Redirect URI: Single-page application (SAP) https://xxxx.com
 
![image](https://user-images.githubusercontent.com/9427582/168939314-04a10340-4c31-4675-90f6-33ac6d31f90f.png)

3.	New registration for server
 
![image](https://user-images.githubusercontent.com/9427582/168939360-17c35d29-c1e1-48bd-825a-1898e63dfdc8.png)

4.	Input data as below and click register
a)	Name: .NET6TemplateServer
b)	Supported account types: Accounts in this organizational directory only (HK Electric UAT1 only – Single tenant)
c)	Redirect URI: Web https://xxxx.com
 
![image](https://user-images.githubusercontent.com/9427582/168939387-e7b9b9a1-336c-45e1-93c2-7e710c08b898.png)

5.	Expose an API=> Add a scope=> Save and continue
 
![image](https://user-images.githubusercontent.com/9427582/168939479-72789ac7-ee5e-4891-9c4b-6b950077f5b0.png)

6.	Input data as below and click Add scope
a)	Scope name: APIAccess
b)	Selected Admins and users
c)	Admin consent display name: AccessAllAPIs
d)	Admin consent description: Allow access API
 
![image](https://user-images.githubusercontent.com/9427582/168939508-b8d7444b-ecee-4d35-bd7c-de217ad43bac.png)

7.	Add a client application.
a)	Client ID: .NET6Template Client ID
b)	Selected authorized scopes: APIAccesss scope
 
![image](https://user-images.githubusercontent.com/9427582/168939532-aff437ce-39f8-4c97-87bd-936e5cd59a8a.png)

8.	Add API permission
 
![image](https://user-images.githubusercontent.com/9427582/168939551-049c6252-64de-44d5-9786-8b0e153ca4c8.png)

9.	Click My APIs and selected .NET6TemplateServer
 
![image](https://user-images.githubusercontent.com/9427582/168939576-728ea400-80b2-4f76-9db6-20f28e0ab537.png)

10.	Request API permissions, selected APIAccess, click Add permissions.
 
![image](https://user-images.githubusercontent.com/9427582/168939595-4fe27755-a3aa-439e-ae42-ca4b6a940968.png)


Code Level Settings
1.	Client side, input data in appsetting.json file.
a)	Authority: [https://logion.microsoftonline.com/{AAD](https://logion.microsoftonline.com/%7bAAD) Tenant ID}
b)	ClientId: .NET6TemplateClient ID
c)	ValiateAuthority: true
 
![image](https://user-images.githubusercontent.com/9427582/168939613-f44dded6-4d71-4d57-a94f-f93da780bc9b.png)

2.	Server side, input data in appsetting.json file.
a)	Instance: https://login.microsoftonline.com/
b)	Domain: ADD Name
c)	TenantId: ADD Tenant Id
d)	ClientId: .NET6TemplateServer Client Id
e)	Scopes: .NET6TemplateServer Application ID URI
f)	CallbackPath: /signin-oidc
![image](https://user-images.githubusercontent.com/9427582/168939632-236c7ef1-581c-4acc-b107-12f8e53dd7f8.png)
![image](https://user-images.githubusercontent.com/9427582/168939664-a6cb4cde-576d-48ed-a127-2c949cde847f.png)

