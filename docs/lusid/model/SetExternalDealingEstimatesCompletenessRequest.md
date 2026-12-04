# com.finbourne.sdk.services.lusid.model.SetExternalDealingEstimatesCompletenessRequest
classname SetExternalDealingEstimatesCompletenessRequest
A declaration that the external dealing estimates of the fund named in the route are complete, or not, at a dealing point, made without resending any of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dealingPoint** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**complete** | **Boolean** |  | [default to Boolean]
**sourceSystem** | **String** |  | [optional] [default to String]
**reason** | **String** |  | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.SetExternalDealingEstimatesCompletenessRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime dealingPoint = OffsetDateTime.now();
Boolean complete = true;
@javax.annotation.Nullable String sourceSystem = "example sourceSystem";
@javax.annotation.Nullable String reason = "example reason";


SetExternalDealingEstimatesCompletenessRequest setExternalDealingEstimatesCompletenessRequestInstance = new SetExternalDealingEstimatesCompletenessRequest()
    .dealingPoint(dealingPoint)
    .complete(complete)
    .sourceSystem(sourceSystem)
    .reason(reason);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)