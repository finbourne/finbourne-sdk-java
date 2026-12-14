# com.finbourne.sdk.services.horizon.model.AlertSnoozeResponse
classname AlertSnoozeResponse
A snooze on an alert. Active while Until is in the future.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**until** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**at** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**by** | **String** |  | [default to String]
**note** | **String** |  | [optional] [default to String]
**active** | **Boolean** |  | [default to Boolean]

```java
import com.finbourne.sdk.services.horizon.model.AlertSnoozeResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime until = OffsetDateTime.now();
OffsetDateTime at = OffsetDateTime.now();
String by = "example by";
@javax.annotation.Nullable String note = "example note";
Boolean active = true;


AlertSnoozeResponse alertSnoozeResponseInstance = new AlertSnoozeResponse()
    .until(until)
    .at(at)
    .by(by)
    .note(note)
    .active(active);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)