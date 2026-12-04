# com.finbourne.sdk.services.lusid.model.SetHoldingsForNavTypesResponse
classname SetHoldingsForNavTypesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**successes** | [**Map&lt;String, AdjustHolding&gt;**](AdjustHolding.md) | The NAV types for which holdings were successfully set, keyed by NAV type code. | [optional] [default to Map<String, AdjustHolding>]
**failed** | [**Map&lt;String, ErrorDetail&gt;**](ErrorDetail.md) | The NAV types for which set holdings failed, keyed by NAV type code, with the reason for each failure. | [optional] [default to Map<String, ErrorDetail>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.SetHoldingsForNavTypesResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable Map<String, AdjustHolding> successes = new Map<String, AdjustHolding>();
@javax.annotation.Nullable Map<String, ErrorDetail> failed = new Map<String, ErrorDetail>();
@javax.annotation.Nullable List<Link> links = new List<Link>();


SetHoldingsForNavTypesResponse setHoldingsForNavTypesResponseInstance = new SetHoldingsForNavTypesResponse()
    .successes(successes)
    .failed(failed)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)