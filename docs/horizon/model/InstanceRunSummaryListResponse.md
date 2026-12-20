# com.finbourne.sdk.services.horizon.model.InstanceRunSummaryListResponse
classname InstanceRunSummaryListResponse
Run counts by status for each integration instance that ran in the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**windowHours** | **Integer** | The length of the window, in hours, ending now. | [default to Integer]
**values** | [**List&lt;InstanceRunSummary&gt;**](InstanceRunSummary.md) | One entry per instance with at least one run in the window. | [default to List<InstanceRunSummary>]

```java
import com.finbourne.sdk.services.horizon.model.InstanceRunSummaryListResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer windowHours = new Integer("100.00");
List<InstanceRunSummary> values = new List<InstanceRunSummary>();


InstanceRunSummaryListResponse instanceRunSummaryListResponseInstance = new InstanceRunSummaryListResponse()
    .windowHours(windowHours)
    .values(values);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)