# com.finbourne.sdk.services.horizon.model.AlertNoteRequest
classname AlertNoteRequest
The optional note left when acknowledging or dismissing an alert.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**note** | **String** | Why the action was taken, shown beside the alert. | [optional] [default to String]

```java
import com.finbourne.sdk.services.horizon.model.AlertNoteRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String note = "example note";


AlertNoteRequest alertNoteRequestInstance = new AlertNoteRequest()
    .note(note);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)