# com.finbourne.sdk.services.horizon.model.InstanceRunCounts
classname InstanceRunCounts
Run counts of one instance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **Integer** | The number of runs in the window: the sum of the status counts. | [default to Integer]
**statusCounts** | [**List&lt;InstanceRunStatusCount&gt;**](InstanceRunStatusCount.md) | The number of runs in each status that has at least one, most frequent first. | [default to List<InstanceRunStatusCount>]

```java
import com.finbourne.sdk.services.horizon.model.InstanceRunCounts;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer total = new Integer("100.00");
List<InstanceRunStatusCount> statusCounts = new List<InstanceRunStatusCount>();


InstanceRunCounts instanceRunCountsInstance = new InstanceRunCounts()
    .total(total)
    .statusCounts(statusCounts);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)