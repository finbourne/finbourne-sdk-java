# com.finbourne.sdk.services.lusid.model.RecloseClosedPeriodResponse
classname RecloseClosedPeriodResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**versionAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt at which every version the re-close wrote was published. Null for a preview, or when nothing changed. | [optional] [default to OffsetDateTime]
**changes** | [**List&lt;ReclosedClosedPeriod&gt;**](ReclosedClosedPeriod.md) | Every Closed Period the re-close versions, in effective order: the one re-closed, each later one whose cut-offs it raised, and the first one after those, whose cut-offs are unchanged but whose activity moves back into the re-closed periods. | [optional] [default to List<ReclosedClosedPeriod>]

```java
import com.finbourne.sdk.services.lusid.model.RecloseClosedPeriodResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable OffsetDateTime versionAsAt = OffsetDateTime.now();
@javax.annotation.Nullable List<ReclosedClosedPeriod> changes = new List<ReclosedClosedPeriod>();


RecloseClosedPeriodResponse recloseClosedPeriodResponseInstance = new RecloseClosedPeriodResponse()
    .versionAsAt(versionAsAt)
    .changes(changes);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)