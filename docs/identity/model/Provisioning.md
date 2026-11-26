# com.finbourne.sdk.services.identity.model.Provisioning
classname Provisioning
How users signing in through the identity provider are provisioned

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**roles** | [**ProvisioningRoles**](ProvisioningRoles.md) |  | [default to ProvisioningRoles]

```java
import com.finbourne.sdk.services.identity.model.Provisioning;
import java.util.*;
import java.lang.System;
import java.net.URI;

ProvisioningRoles roles = new ProvisioningRoles();


Provisioning provisioningInstance = new Provisioning()
    .roles(roles);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)