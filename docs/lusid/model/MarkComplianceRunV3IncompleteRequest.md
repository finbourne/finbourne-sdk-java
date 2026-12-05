# com.finbourne.sdk.services.lusid.model.MarkComplianceRunV3IncompleteRequest
classname MarkComplianceRunV3IncompleteRequest
Marks a stalled V3 compliance run Incomplete.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **String** |  | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.MarkComplianceRunV3IncompleteRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String reason = "example reason";


MarkComplianceRunV3IncompleteRequest markComplianceRunV3IncompleteRequestInstance = new MarkComplianceRunV3IncompleteRequest()
    .reason(reason);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)