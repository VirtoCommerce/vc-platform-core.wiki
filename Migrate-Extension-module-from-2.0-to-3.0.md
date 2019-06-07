### Introduction
This article describes how to migrate existing extension module from 2.0 to 3.0 version.

> NOTE: A sample module source code can be found here: https://github.com/VirtoCommerce/vc-platform-core/tree/dev/Modules/vc-module-customer/samples/VirtoCommerce.CustomerSampleModule.Web

### Migrating extension module
For example, have project with name Cart2Module.Web.csproj for CartModule.
First, need to migrate the project from ASP.NET to ASP.NET Core.
Need to make changes in Cart2Module.Web.csproj
* change 