# com.finbourne.sdk.services.lusid.model.HoldingEntitlementsResponse
classname HoldingEntitlementsResponse
The holding entitlements that were upserted, and the failures for those that could not be.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**Map&lt;String, HoldingEntitlement&gt;**](HoldingEntitlement.md) | The collection of successfully upserted entitlements | [optional] [default to Map<String, HoldingEntitlement>]
**failed** | [**Map&lt;String, ErrorDetail&gt;**](ErrorDetail.md) | The collection of error information for entitlements that could not be upserted | [optional] [default to Map<String, ErrorDetail>]

```java
import com.finbourne.sdk.services.lusid.model.HoldingEntitlementsResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable Map<String, HoldingEntitlement> values = new Map<String, HoldingEntitlement>();
@javax.annotation.Nullable Map<String, ErrorDetail> failed = new Map<String, ErrorDetail>();


HoldingEntitlementsResponse holdingEntitlementsResponseInstance = new HoldingEntitlementsResponse()
    .values(values)
    .failed(failed);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)