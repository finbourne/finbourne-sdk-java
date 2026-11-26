# com.finbourne.sdk.services.identity.model.IdentityProviderInfoResponse
classname IdentityProviderInfoResponse
The identity provider details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**issuer** | **String** | The issuer (also known as the Entity ID) of the identity provider | [optional] [default to String]
**loginUrl** | **String** | The URL of the identity provider that users are sent to in order to sign in | [optional] [default to String]
**x509Certificate** | **String** | The X509 signing certificate of the identity provider currently in use, as a base64 encoded DER certificate | [optional] [default to String]
**x509CertificateExpiry** | [**OffsetDateTime**](OffsetDateTime.md) | The expiry of the X509 certificate currently in use | [optional] [default to OffsetDateTime]
**x509CertificateThumbprint** | **String** | The base64url encoded SHA-256 thumbprint of the X509 certificate currently in use | [optional] [default to String]

```java
import com.finbourne.sdk.services.identity.model.IdentityProviderInfoResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String issuer = "example issuer";
@javax.annotation.Nullable String loginUrl = "example loginUrl";
@javax.annotation.Nullable String x509Certificate = "example x509Certificate";
@javax.annotation.Nullable OffsetDateTime x509CertificateExpiry = OffsetDateTime.now();
@javax.annotation.Nullable String x509CertificateThumbprint = "example x509CertificateThumbprint";


IdentityProviderInfoResponse identityProviderInfoResponseInstance = new IdentityProviderInfoResponse()
    .issuer(issuer)
    .loginUrl(loginUrl)
    .x509Certificate(x509Certificate)
    .x509CertificateExpiry(x509CertificateExpiry)
    .x509CertificateThumbprint(x509CertificateThumbprint);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)