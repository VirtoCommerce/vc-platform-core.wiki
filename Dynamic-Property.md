# Introduction
Made changes in working with the Dynamic Properties, namely, divided values and meta-info.
It means, each model(which has dynamic properties) collect dynamic property values in separate table from meta-info.
This allowed to improved performance and to separate the logic on working with the properties. Allowed to reduce the size of models/data-transfer-objects.
> look at https://github.com/VirtoCommerce/vc-platform-core/blob/dev/Modules/vc-module-customer/VirtoCommerce.CustomerModule.Data/Model/MemberDynamicPropertyObjectValueEntity.cs