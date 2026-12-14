# com.finbourne.sdk.services.horizon.model.AlertActionResponse
classname AlertActionResponse
Who took an action on an alert, when, and the note they left.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**at** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**by** | **String** |  | [default to String]
**note** | **String** |  | [optional] [default to String]

```java
import com.finbourne.sdk.services.horizon.model.AlertActionResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime at = OffsetDateTime.now();
String by = "example by";
@javax.annotation.Nullable String note = "example note";


AlertActionResponse alertActionResponseInstance = new AlertActionResponse()
    .at(at)
    .by(by)
    .note(note);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)