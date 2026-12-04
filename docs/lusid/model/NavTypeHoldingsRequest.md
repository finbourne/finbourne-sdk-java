# com.finbourne.sdk.services.lusid.model.NavTypeHoldingsRequest
classname NavTypeHoldingsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**navTypeCode** | **String** | The code of the NAV type whose holdings are set. When not provided the primary NAV type is used. | [optional] [default to String]
**holdings** | [**List&lt;AdjustHoldingRequest&gt;**](AdjustHoldingRequest.md) | The complete set of target holdings for the NAV type&#39;s derived portfolio. | [default to List<AdjustHoldingRequest>]
**reconciliationMethods** | **List&lt;String&gt;** | Optional parameter for specifying a reconciliation method: e.g. FxForward. Available values: FxForward. | [optional] [default to List<String>]
**overrideMovementName** | **String** | Optional parameter to override movement name for the set holdings. | [optional] [default to String]
**overrideOffsetMovementName** | **String** | Optional parameter to create an additional offset movement for the set holdings with this new name and transaction type: CarryAsPnl. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.NavTypeHoldingsRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String navTypeCode = "example navTypeCode";
List<AdjustHoldingRequest> holdings = new List<AdjustHoldingRequest>();
@javax.annotation.Nullable List<String> reconciliationMethods = new List<String>();
@javax.annotation.Nullable String overrideMovementName = "example overrideMovementName";
@javax.annotation.Nullable String overrideOffsetMovementName = "example overrideOffsetMovementName";


NavTypeHoldingsRequest navTypeHoldingsRequestInstance = new NavTypeHoldingsRequest()
    .navTypeCode(navTypeCode)
    .holdings(holdings)
    .reconciliationMethods(reconciliationMethods)
    .overrideMovementName(overrideMovementName)
    .overrideOffsetMovementName(overrideOffsetMovementName);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)