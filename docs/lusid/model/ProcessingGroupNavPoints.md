# com.finbourne.sdk.services.lusid.model.ProcessingGroupNavPoints
classname ProcessingGroupNavPoints
The NAV points of a Processing Group in a window, each with the members due at it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**processingGroupId** | **String** | The internal identifier of the Processing Group, which does not change while the group exists and is not reused by a group deleted and created again with the same scope and code. Runs and history are keyed on it. | [optional] [default to String]
**values** | [**List&lt;ProcessingGroupNavPoint&gt;**](ProcessingGroupNavPoint.md) | The NAV points in the window, in order, each with the members due at it. | [optional] [default to List<ProcessingGroupNavPoint>]
**runsFrom** | [**OffsetDateTime**](OffsetDateTime.md) | The instant the Processing Group runs from: when it was created, or when its schedule, time zone, date exceptions, extra NAV points, member overrides, fund list, list exception filter, workflow or run-as user last changed. A scheduled run starts no NAV point before it. The read still returns earlier NAV points, which can be started by hand. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.ProcessingGroupNavPoints;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String processingGroupId = "example processingGroupId";
@javax.annotation.Nullable List<ProcessingGroupNavPoint> values = new List<ProcessingGroupNavPoint>();
@javax.annotation.Nullable OffsetDateTime runsFrom = OffsetDateTime.now();


ProcessingGroupNavPoints processingGroupNavPointsInstance = new ProcessingGroupNavPoints()
    .processingGroupId(processingGroupId)
    .values(values)
    .runsFrom(runsFrom);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)