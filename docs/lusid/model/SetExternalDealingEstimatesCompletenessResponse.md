# com.finbourne.sdk.services.lusid.model.SetExternalDealingEstimatesCompletenessResponse
classname SetExternalDealingEstimatesCompletenessResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**dealingPoint** | [**OffsetDateTime**](OffsetDateTime.md) | The dealing point the declaration is for: the exact date and time of the valuation point that reads the estimates. It can be declared before that valuation point exists. | [optional] [default to OffsetDateTime]
**complete** | **Boolean** | Whether the external dealing estimates at the dealing point are complete. False reopens a point that was complete. | [optional] [default to Boolean]
**sourceSystem** | **String** | The one sending system whose set is declared, as if it had sent its set with that completeness. Leave it out to declare the whole dealing point, whatever systems loaded it: every share class is then complete, or not, and one with no estimates is complete with no flow. | [optional] [default to String]
**shareClassCompleteness** | **Map&lt;String, Boolean&gt;** | Whether the external dealing estimates of each share class of the fund are complete at the dealing point once the declaration is applied, keyed by the share class&#39;s LUSID instrument id. | [optional] [default to Map<String, Boolean>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.SetExternalDealingEstimatesCompletenessResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId fundId = new ResourceId();
OffsetDateTime dealingPoint = OffsetDateTime.now();
Boolean complete = true;
@javax.annotation.Nullable String sourceSystem = "example sourceSystem";
@javax.annotation.Nullable Map<String, Boolean> shareClassCompleteness = new Map<String, Boolean>();
@javax.annotation.Nullable List<Link> links = new List<Link>();


SetExternalDealingEstimatesCompletenessResponse setExternalDealingEstimatesCompletenessResponseInstance = new SetExternalDealingEstimatesCompletenessResponse()
    .fundId(fundId)
    .dealingPoint(dealingPoint)
    .complete(complete)
    .sourceSystem(sourceSystem)
    .shareClassCompleteness(shareClassCompleteness)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)