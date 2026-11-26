# com.finbourne.sdk.services.identity.model.ScimStatusResponse
classname ScimStatusResponse
Whether SCIM provisioning is enabled for the domain. Never includes the token

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **Boolean** | Whether SCIM is enabled, i.e. at least one SCIM API token is still valid | [optional] [default to Boolean]
**baseUrl** | [**URI**](URI.md) | The base URL to configure in the identity provider for SCIM. Null when SCIM is not enabled | [optional] [default to URI]

```java
import com.finbourne.sdk.services.identity.model.ScimStatusResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

Boolean enabled = true;
@javax.annotation.Nullable URI baseUrl = URI.create("http://example.com/baseUrl");


ScimStatusResponse scimStatusResponseInstance = new ScimStatusResponse()
    .enabled(enabled)
    .baseUrl(baseUrl);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)