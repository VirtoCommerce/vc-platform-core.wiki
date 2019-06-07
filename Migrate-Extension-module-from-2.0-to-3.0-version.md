### Introduction
This article describes how to migrate existing extension module from 2.0 to 3.0 version.

> NOTE: A sample module source code can be found here: https://github.com/VirtoCommerce/vc-platform-core/tree/dev/Modules/vc-module-customer/samples/VirtoCommerce.CustomerSampleModule.Web

### Migrating extension module to ASP.NET Core
For example, have project with name _Cart2Module.Web.csproj_ for _CartModule_.
First, need to migrate the project from ASP.NET to ASP.NET Core.
> please read this article https://docs.microsoft.com/en-us/aspnet/core/migration/proper-to-2x

Need to make changes in _Cart2Module.Web.csproj_
* Change xml signature to
```
<Project Sdk="Microsoft.NET.Sdk"> </Project>
```
* Then add _TargetFramework_, at the moment _netcoreapp2.2_ is latest as _PropertyGroup_ inside _Project_ 
```
<TargetFramework>netcoreapp2.2</TargetFramework>
```
* Add references NuGet packages(if you have) and dependencies from _module.manifest_ as _ItemGroup_
```
<ProjectReference Include="..\..\VirtoCommerce.CartModule.Core\VirtoCommerce.CartModule.Core.csproj" />
<ProjectReference Include="..\..\VirtoCommerce.CartModule.Data\VirtoCommerce.CartModule.Data.csproj" />
``` 
> look at example https://github.com/VirtoCommerce/vc-platform-core/blob/dev/Modules/vc-module-customer/samples/VirtoCommerce.CustomerSampleModule.Web/VirtoCommerce.CustomerSampleModule.Web.csproj

### Create _Cart2DbContext.cs_
* Need to add inheritance from _CartDbContext_
* Add overriding _OnModelCreating_ method
* Then need to map all extended models. 
Suppose, there are classes Cart2Entity.cs and _Cart2_ with signature:
```
public class Cart2 : ShoppingCart
{
    public string CartType { get; set; }
}
```
Then need to add mapping
```
modelBuilder.Entity<Cart2Entity>();
```
> look at example https://github.com/VirtoCommerce/vc-platform-core/blob/master/Modules/vc-module-customer/samples/VirtoCommerce.CustomerSampleModule.Web/Repositories/CustomerSampleDbContext.cs

### Create _DesignTimeDbContextFactory.cs_
* Create a class DesignTimeDbContextFactory.cs
* Inherite from _IDesignTimeDbContextFactory<Cart2DbContext>_
* Add CreateDbContext method with Cart2DbContext, example code can copy from https://github.com/VirtoCommerce/vc-platform-core/blob/master/Modules/vc-module-customer/samples/VirtoCommerce.CustomerSampleModule.Web/Repositories/DesignTimeDbContextFactory.cs#L8
* Change connection string for database in UseSqlServer. It need for migration.
> look at example: https://github.com/VirtoCommerce/vc-platform-core/blob/master/Modules/vc-module-customer/samples/VirtoCommerce.CustomerSampleModule.Web/Repositories/DesignTimeDbContextFactory.cs


### Change Cart2RepositoryImpl
* add queryable collection Cart2 to access data
```
public IQueryable<Cart2Entity> Cart2 => DbContext.Set<Cart2Entity>();
```
* remove OnModelCreating method
> look at example: https://github.com/VirtoCommerce/vc-platform-core/blob/master/Modules/vc-module-customer/samples/VirtoCommerce.CustomerSampleModule.Web/Repositories/CustomerSampleRepositoryImpl.cs

### Create Migration
* remove old migrations whicn generated for v. 2.0
* Create a migration with name InitialCart2, you could run a command from Console
```
Add-Migration InitialCart2 -Context VirtoCommerce.Cart2Module.Web.Repositories.Cart2DbContext -StartupProject VirtoCommerce.Cart2Module.Web  -Verbose -OutputDir Migrations
```

### Migration for backward extesebility v.2.0

### Change signature in _Module.cs_
* Need to change inheritance to interface _IModule_ , then add implementation methods: _Initialize, PostInitialize, Uninstall_ and property _ModuleInfo_
* Add all dependency injections to _Initialize_ method, like as _Cart2DbContext, Cart2RepositoryImpl_
