# com.finbourne.sdk.services.identity.model.AddSamlConfigurationRequest
classname AddSamlConfigurationRequest
A request to create or update the SAML configuration of the domain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**idp** | [**IdentityProviderInfo**](IdentityProviderInfo.md) |  | [default to IdentityProviderInfo]
**provisioning** | [**Provisioning**](Provisioning.md) |  | [default to Provisioning]

```java
import com.finbourne.sdk.services.identity.model.AddSamlConfigurationRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

IdentityProviderInfo idp = new IdentityProviderInfo();
Provisioning provisioning = new Provisioning();


AddSamlConfigurationRequest addSamlConfigurationRequestInstance = new AddSamlConfigurationRequest()
    .idp(idp)
    .provisioning(provisioning);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)