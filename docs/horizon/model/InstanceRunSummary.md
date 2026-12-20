# com.finbourne.sdk.services.horizon.model.InstanceRunSummary
classname InstanceRunSummary
The runs of one integration instance in the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**integrationType** | **String** | The integration type of the instance. | [default to String]
**instanceId** | **String** | The identifier of the instance. | [default to String]
**runSummary** | [**InstanceRunCounts**](InstanceRunCounts.md) |  | [default to InstanceRunCounts]

```java
import com.finbourne.sdk.services.horizon.model.InstanceRunSummary;
import java.util.*;
import java.lang.System;
import java.net.URI;

String integrationType = "example integrationType";
String instanceId = "example instanceId";
InstanceRunCounts runSummary = new InstanceRunCounts();


InstanceRunSummary instanceRunSummaryInstance = new InstanceRunSummary()
    .integrationType(integrationType)
    .instanceId(instanceId)
    .runSummary(runSummary);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)