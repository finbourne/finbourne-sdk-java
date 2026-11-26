# com.finbourne.sdk.services.identity.model.SamlConfigurationResponse
classname SamlConfigurationResponse
The SAML configuration of the domain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**idp** | [**IdentityProviderInfoResponse**](IdentityProviderInfoResponse.md) |  | [optional] [default to IdentityProviderInfoResponse]
**lusid** | [**CustomerSsoLinks**](CustomerSsoLinks.md) |  | [optional] [default to CustomerSsoLinks]
**provisioning** | [**Provisioning**](Provisioning.md) |  | [optional] [default to Provisioning]

```java
import com.finbourne.sdk.services.identity.model.SamlConfigurationResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

IdentityProviderInfoResponse idp = new IdentityProviderInfoResponse();
CustomerSsoLinks lusid = new CustomerSsoLinks();
Provisioning provisioning = new Provisioning();


SamlConfigurationResponse samlConfigurationResponseInstance = new SamlConfigurationResponse()
    .idp(idp)
    .lusid(lusid)
    .provisioning(provisioning);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)