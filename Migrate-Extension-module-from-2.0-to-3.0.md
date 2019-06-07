### Introduction
This article describes how to migrate existing extension module from 2.0 to 3.0 version.

> NOTE: A sample module source code can be found here: https://github.com/VirtoCommerce/vc-platform-core/tree/dev/Modules/vc-module-customer/samples/VirtoCommerce.CustomerSampleModule.Web

### Migrating extension module
For example, have project with name _Cart2Module.Web.csproj_ for _CartModule_.
First, need to migrate the project from ASP.NET to ASP.NET Core.
> please read this article https://docs.microsoft.com/en-us/aspnet/core/migration/proper-to-2x

Need to make changes in _Cart2Module.Web.csproj_
* change xml signature to
```
<Project Sdk="Microsoft.NET.Sdk"> </Project>
```
* Then add _TargetFramework_, at the moment _netcoreapp2.2_ is latest as _PropertyGroup_ inside _Project_ 
```
<TargetFramework>netcoreapp2.2</TargetFramework>
```
* add references NuGet packages(if you have) and dependencies from _module.manifest_ as _ItemGroup_
```
<ProjectReference Include="..\..\VirtoCommerce.CartModule.Core\VirtoCommerce.CartModule.Core.csproj" />
<ProjectReference Include="..\..\VirtoCommerce.CartModule.Data\VirtoCommerce.CartModule.Data.csproj" />
``` 
> look at example https://github.com/VirtoCommerce/vc-platform-core/blob/dev/Modules/vc-module-customer/samples/VirtoCommerce.CustomerSampleModule.Web/VirtoCommerce.CustomerSampleModule.Web.csproj

### Change signature in _Module.cs_
* need to change inheritance to interface _IModule_ , then add implementation methods: _Initialize, PostInitialize, Uninstall_