# com.finbourne.sdk.services.horizon.model.AlertSnoozeRequest
classname AlertSnoozeRequest
How long to silence an alert, and its rule on its instance, for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**until** | [**OffsetDateTime**](OffsetDateTime.md) | The instant the snooze ends. Must be in the future and at most 30 days away. | [default to OffsetDateTime]
**note** | **String** | Why the alert was snoozed, shown beside it. | [optional] [default to String]

```java
import com.finbourne.sdk.services.horizon.model.AlertSnoozeRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime until = OffsetDateTime.now();
@javax.annotation.Nullable String note = "example note";


AlertSnoozeRequest alertSnoozeRequestInstance = new AlertSnoozeRequest()
    .until(until)
    .note(note);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)