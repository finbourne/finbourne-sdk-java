# com.finbourne.sdk.services.lusid.model.ComplianceBreachV3RunResponse
classname ComplianceBreachV3RunResponse
One compliance run that saw a breach: the run, when it completed, and the result it had for the breach's rule and  portfolio.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**completedAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**result** | **String** | Available values: Success, Warning, Failure. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceBreachV3RunResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId runId = new ResourceId();
OffsetDateTime completedAt = OffsetDateTime.now();
@javax.annotation.Nullable String result = "example result";


ComplianceBreachV3RunResponse complianceBreachV3RunResponseInstance = new ComplianceBreachV3RunResponse()
    .runId(runId)
    .completedAt(completedAt)
    .result(result);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)