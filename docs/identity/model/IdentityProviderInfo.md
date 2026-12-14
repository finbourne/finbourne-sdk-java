# com.finbourne.sdk.services.identity.model.IdentityProviderInfo
classname IdentityProviderInfo
The identity provider details to configure SAML

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**issuer** | [**URI**](URI.md) | The issuer (also known as the Entity ID) of the identity provider | [default to URI]
**loginUrl** | [**URI**](URI.md) | The URL of the identity provider that users are sent to in order to sign in | [default to URI]
**x509Certificate** | **String** | The X509 signing certificate of the identity provider, as a base64 encoded DER certificate. A PEM certificate or a base64 encoded PEM certificate is also accepted and is converted to a base64 encoded DER certificate. Required when SAML is first configured with the identity provider&#39;s own values. When updating, omit it (or leave it empty) to keep the current certificate, or provide a different certificate to rotate it. A different certificate is also required when the identity provider&#39;s own values replace placeholder values. Ignored with placeholder values, which are saved with a new certificate whose private key is discarded | [optional] [default to String]

```java
import com.finbourne.sdk.services.identity.model.IdentityProviderInfo;
import java.util.*;
import java.lang.System;
import java.net.URI;

URI issuer = URI.create("http://example.com/issuer");
URI loginUrl = URI.create("http://example.com/loginUrl");
@javax.annotation.Nullable String x509Certificate = "example x509Certificate";


IdentityProviderInfo identityProviderInfoInstance = new IdentityProviderInfo()
    .issuer(issuer)
    .loginUrl(loginUrl)
    .x509Certificate(x509Certificate);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)