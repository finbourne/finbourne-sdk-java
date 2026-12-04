# com.finbourne.sdk.services.lusid.model.SetHoldingsForNavTypesRequest
classname SetHoldingsForNavTypesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**navTypes** | [**List&lt;NavTypeHoldingsRequest&gt;**](NavTypeHoldingsRequest.md) | The holdings to set, one entry per NAV type. Each entry names its NAV type and contains the target holdings and optional reconciliation and movement overrides for it. A NAV type may appear only once. | [default to List<NavTypeHoldingsRequest>]

```java
import com.finbourne.sdk.services.lusid.model.SetHoldingsForNavTypesRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<NavTypeHoldingsRequest> navTypes = new List<NavTypeHoldingsRequest>();


SetHoldingsForNavTypesRequest setHoldingsForNavTypesRequestInstance = new SetHoldingsForNavTypesRequest()
    .navTypes(navTypes);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)