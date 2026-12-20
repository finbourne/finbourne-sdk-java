# com.finbourne.sdk.services.horizon.model.InstanceRunStatusCount
classname InstanceRunStatusCount
How many runs have one status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **String** | The run status: Queued, Started, Completed, Errored or Interrupted. | [default to String]
**count** | **Integer** | The number of runs with that status. | [default to Integer]

```java
import com.finbourne.sdk.services.horizon.model.InstanceRunStatusCount;
import java.util.*;
import java.lang.System;
import java.net.URI;

String status = "example status";
Integer count = new Integer("100.00");


InstanceRunStatusCount instanceRunStatusCountInstance = new InstanceRunStatusCount()
    .status(status)
    .count(count);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)