# com.finbourne.sdk.services.identity.model.CustomerSsoLinks
classname CustomerSsoLinks
The details of LUSID as the service provider, to be entered into the identity provider to configure SAML

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**assertionConsumerServiceUrl** | **String** | The URL that the identity provider sends SAML responses to (also known as the reply URL) | [optional] [default to String]
**entityId** | **String** | The Entity ID (also known as the audience) of LUSID as the service provider | [optional] [default to String]
**relayState** | **String** | The default relay state to configure in the identity provider, so that users are sent to the domain after signing in | [optional] [default to String]

```java
import com.finbourne.sdk.services.identity.model.CustomerSsoLinks;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String assertionConsumerServiceUrl = "example assertionConsumerServiceUrl";
@javax.annotation.Nullable String entityId = "example entityId";
@javax.annotation.Nullable String relayState = "example relayState";


CustomerSsoLinks customerSsoLinksInstance = new CustomerSsoLinks()
    .assertionConsumerServiceUrl(assertionConsumerServiceUrl)
    .entityId(entityId)
    .relayState(relayState);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)